# Database Schema Optimization

Analysis of the current PostgreSQL schema (`elevat3-api/src/db/drizzle/schema/`) with recommendations for optimization before scaling to 1,000+ hotels and adding reservation activity + rate-shop features.

**Current state:** 22 tables across Drizzle ORM schemas, serving ~150 hotels. No partitioning, UUID primary keys on high-volume tables, and a current/snapshot duplication pattern that causes the known Hilton 2025→2026 data transition bug.

---

## Priority 1 — Fix Before New Features Ship

### 1.1 `snapshot_shop` — Hardcoded column layout blocks rate-shop

**File:** `schema.snapshotShop.js`

The competitive shopping table uses numbered columns for competitor data:

```js
shopPropertyLabel1: varchar('property_1_label', { length: 100 }),
shopPropertyRate1: varchar('property_1_rate', { length: 10 }),
// ... repeated through property_10_label / property_10_rate
```

**Problems:**
- **Capped at 10 competitors** — can't add an 11th without a schema migration
- **Rates are varchar, not numeric** — can't compute averages, medians, min/max without casting. `'$109'` vs `'109.00'` vs `'sold out'` — no type safety
- **Labels repeated on every row** — "Hampton Inn" stored 365× per property per year instead of once in a lookup table
- **No dimensions** — no room type, channel, LOS, or cancellation policy. Just a flat rate
- **Can't query across competitors** — "show me all dates where Hampton Inn was cheaper" requires knowing which column number it's in, which varies per property

**Recommendation:** Replace with the normalized `rate_shop_snapshots` table (see `epics/reservation-activity/storage-architecture.md`). One row per competitor per date per channel, with typed numeric columns. Migrate existing data with a one-time ETL script.

**When:** Before rate-shop feature goes live. The new rate-shop UI already expects normalized data (see `mockRateShopData.js` — each competitor is an object in an array, not a numbered column).

---

### 1.2 `log_event` — Unbounded growth, over-indexed

**File:** `schema.logEvent.js`

The logging table has 5 indexes and no retention policy:

```
idx_log_event_timestamp    — useful
idx_log_event_service      — useful
idx_log_event_level        — low value (6 enum values = low cardinality)
idx_log_event_trace_id     — useful
uq_log_event_trace_timestamp — unique constraint
```

Application logs grow fast. At even modest logging rates (1,000 events/day), this is 365K rows/year with 5 B-tree indexes to maintain on every insert.

**Recommendations:**
1. **Drop `idx_log_event_level`** — a 6-value enum index rarely helps the query planner. Combine with other predicates instead: `WHERE service = 'x' AND level = 'error'` uses the service index
2. **Add retention policy** — partition by `timestamp` (monthly) and auto-drop partitions older than 90 days. Or move logging to an external service (Sentry is already set up for errors)
3. **Consider replacing UUID PK** with `bigserial` — every log insert generates a random UUID and updates 5 indexes

**When:** Quick win — can be done now with a single migration.

---

## Priority 2 — Structural Refactor (Phase 2 DB Work)

### 2.1 Current/snapshot table duplication — the root of the Hilton bug

There are 5 pairs of nearly identical tables:

| `current_*` table | `snapshot_*` table |
|---|---|
| `current_actuals` | `snapshot_actuals` |
| `current_budget` | `snapshot_budget` |
| `current_forecast` | `snapshot_forecast` |
| `current_str` | `snapshot_str` |
| `current_events` | `snapshot_events` |

Each `snapshot_*` table is the same schema as its `current_*` counterpart plus `effective_date` and `snapshot_daily_id`. Every schema change must be applied to both tables.

**The Hilton 2025→2026 problem:** When a stay date passes from "future" to "past," OTB data needs to transition to actuals. The separate table design means this transition is a **data movement operation** (delete from one table, insert into another), not a simple query. When this process fails or the timing is wrong, historical data doesn't get recognized as actuals.

**Contributing factor discovered in code review:** `upsertCurrentActualsDataPoints()` in `service.report.js` (line 211) uses a **delete-date-range-then-insert** pattern. It deletes all rows from previous-year Jan 1 through next-year Dec 31, then inserts only the incoming data. If the incoming data covers fewer dates than the delete range (e.g., Hilton sends "yesterday forward" only), rows outside that range are permanently lost. The other `current_*` tables (`str`, `budget`, `forecast`, `events`) already use safe `onConflictDoUpdate` with `COALESCE` — actuals is the only one still doing delete-then-insert. **This should be fixed immediately** by converting to the same `onConflictDoUpdate` pattern. See `epics/str-costar/implementation-plan.md` for the full upsert audit and recommended fix code.

**Root cause:** Treating "current vs. historical" as a **storage concern** instead of a **query-time concern**, compounded by the unsafe delete-range pattern on actuals.

**Recommendation — unified tables:**

```sql
-- Instead of current_actuals + snapshot_actuals, one table:
CREATE TABLE actuals (
  actuals_id        BIGSERIAL PRIMARY KEY,
  property_id       VARCHAR(20) NOT NULL,
  brand_id          VARCHAR(20) NOT NULL,
  effective_date    DATE NOT NULL,            -- when this snapshot was taken
  actuals_date      DATE NOT NULL,            -- which stay date this data is about
  -- ... all the actuals columns ...

  UNIQUE (property_id, brand_id, effective_date, actuals_date)
);

-- "Current" is just the latest effective_date:
CREATE VIEW current_actuals_v AS
SELECT DISTINCT ON (property_id, actuals_date) *
FROM actuals
ORDER BY property_id, actuals_date, effective_date DESC;
```

**Benefits:**
- One table to maintain per data type (5 tables instead of 10)
- No data transition needed — a row is a row regardless of whether the stay date is past or future
- `snapshot_daily` stays as the orchestration record linking effective_date to processing status
- The Hilton bug disappears — there's no "actuals vs. OTB" boundary in storage

**Migration path:**
1. Create new unified tables
2. Populate from both current and snapshot tables
3. Create views matching the old table names for backward compatibility
4. Migrate application code to use the new tables directly
5. Drop the views and old tables

**When:** Phase 2 database refactor. This is the biggest change and should be done alongside the intraday support work (which also needs `effective_date` to become a timestamp for multiple snapshots per day).

---

### 2.2 `snapshot_stly` is redundant

**File:** `schema.snapshotSTLY.js`

This table stores same-time-last-year actuals as separate rows. But this data already exists in `snapshot_actuals` — it's just last year's data.

**Problems:**
- Double storage for historical actuals
- Consistency risk — if actuals are corrected, STLY may not be updated
- Another table to maintain in schema changes
- Column names are different (`stly_transient_rooms` vs `actuals_transient_rooms`) even though they hold the same data

**Recommendation:** STLY should be a **query pattern**, not a separate table:

```sql
-- Current year actuals for a property
SELECT * FROM actuals
WHERE property_id = 'CAB92'
  AND actuals_date BETWEEN '2026-03-01' AND '2026-03-31';

-- Same query, shifted 1 year back = STLY
SELECT * FROM actuals
WHERE property_id = 'CAB92'
  AND actuals_date BETWEEN '2025-03-01' AND '2025-03-31';
```

If STLY queries are performance-sensitive, create a materialized view that auto-refreshes, rather than a separate table that requires its own ingestion pipeline.

**When:** With the unified table refactor (2.1). Once actuals and OTB are in one table, STLY becomes trivial.

---

### 2.3 `snapshot_otb` — needs intraday support

**File:** `schema.snapshotOTB.js`

Currently keyed on `(brand_id, property_id, effective_date, otb_date)` with a UNIQUE constraint. This means **one snapshot per day per stay-date** — the schema physically cannot store intraday snapshots.

The requirements call for multiple snapshots per day (every 4 hours) for pickup tracking. The unique constraint on `effective_date` (a DATE, not TIMESTAMP) blocks this.

**Recommendation:** When refactoring:
- Change `effective_date` to `TIMESTAMPTZ` (or add a separate `snapshot_at TIMESTAMPTZ` column)
- Update the unique constraint to include the timestamp
- This naturally becomes the `pickup_snapshots` hypertable from the storage architecture doc

**When:** Phase 2 — prerequisite for intraday pickup feature.

---

## Priority 3 — Best Practices for New Tables

These don't require changes to existing tables. Just apply to new tables going forward.

### 3.1 Don't repeat `brand_id` on every row

Every existing table includes `brand_id` alongside `property_id`, but `brand_id` is already on the `properties` table. This denormalization:
- Wastes ~20 bytes per row across billions of future rows
- Creates a consistency risk if a property changes brands
- Requires updating every table if a brand is renamed

**For new tables:** Only include `property_id`. Join through `properties` when brand filtering is needed. At query time:

```sql
SELECT rs.* FROM rate_shop_snapshots rs
JOIN properties p ON rs.property_id = p.property_id
WHERE p.brand_id = 'marriott';
```

If this join is a performance concern, create a covering index or materialized view — don't denormalize brand onto every row of a billion-row table.

### 3.2 Use `bigserial` instead of UUID for high-volume tables

Existing tables use `uuid` primary keys (`gen_random_uuid()`). For the new high-volume tables:

| PK type | Size | Insert perf | Index perf |
|---|---|---|---|
| UUID | 16 bytes | Random → index fragmentation | Larger B-trees |
| BIGSERIAL | 8 bytes | Sequential → append-only | Compact, cache-friendly |

At 14B rows/year (rate-shop snapshots), the difference is ~112 GB of index overhead.

**For new tables:** Use `bigserial` for primary keys. UUIDs are fine for entity tables (users, properties) where distributed generation matters, but not for append-only time-series data.

### 3.3 Partition new high-volume tables

No existing tables are partitioned. At current scale (~150 hotels), this is fine. At 1,000+ hotels with intraday data:

| Table | Rows/year | Partition strategy |
|---|---|---|
| `reservations` | ~36M | Range by `check_in_date` (quarterly) |
| `pickup_snapshots` | ~2.2B | TimescaleDB hypertable by `snapshot_at` |
| `rate_shop_snapshots` | ~14.4B | TimescaleDB hypertable by `snapshot_at` |
| `reservation_events_raw` | ~36M | Range by `received_at` (monthly, 90-day purge) |

See `epics/reservation-activity/storage-architecture.md` for full schema definitions with partitioning.

### 3.4 Use `numeric` for money, not `varchar`

The existing `snapshot_shop` table stores rates as `varchar(10)`. All new rate/revenue columns should use `numeric(10,2)` or `decimal(10,2)` to enable:
- Aggregation (SUM, AVG, MIN, MAX) without casting
- Comparison operators (`WHERE rate < 150`)
- Type safety (can't accidentally store "sold out" in a rate column)

---

## Schema Change Summary

### Tables to add (new features)

| Table | Type | Feature |
|---|---|---|
| `reservations` | PG partitioned | Reservation activity |
| `reservation_daily_rates` | PG partitioned | Per-night rate breakdown |
| `reservation_events_raw` | PG partitioned (90d purge) | Webhook payload log |
| `pickup_snapshots` | TimescaleDB hypertable | Intraday pickup tracking |
| `rate_shop_snapshots` | TimescaleDB hypertable | Competitor rate data |
| `comp_sets` | Standard PG | Competitor property mappings |
| `comp_set_members` | Standard PG | Per-channel property IDs |

### Tables to consolidate (refactor)

| Before (10 tables) | After (5 tables + views) |
|---|---|
| `current_actuals` + `snapshot_actuals` | `actuals` + `current_actuals_v` (view) |
| `current_budget` + `snapshot_budget` | `budgets` + `current_budget_v` (view) |
| `current_forecast` + `snapshot_forecast` | `forecasts` + `current_forecast_v` (view) |
| `current_str` + `snapshot_str` | `str_data` + `current_str_v` (view) |
| `current_events` + `snapshot_events` | `events` + `current_events_v` (view) |

### Tables to retire

| Table | Replaced by |
|---|---|
| `snapshot_shop` | `rate_shop_snapshots` |
| `snapshot_stly` | Query pattern on unified `actuals` table |
| `snapshot_otb` | `pickup_snapshots` (TimescaleDB) |

### Tables unchanged

| Table | Notes |
|---|---|
| `users` | Fine as-is |
| `properties` | Fine as-is |
| `brands` | Fine as-is |
| `owner_groups` | Fine as-is |
| `property_tracker` | Fine as-is |
| `user_properties` | Fine as-is |
| `refresh_tokens` | Fine as-is |
| `snapshot_daily` | Stays as orchestration record |
| `log_event` | Add partitioning + retention, drop low-value index |
