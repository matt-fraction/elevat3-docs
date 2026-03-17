# STR / CoStar (STAR) Data Integration — Implementation Plan

Automate the STAR data pipeline from manual Excel-based workflow to automated ingestion, fix the current overwrite bug, and build portfolio-level scorecard reporting.

---

## Table of Contents

- [Current State](#current-state)
- [Priority Fixes](#priority-fixes)
- [Ingestion Automation](#ingestion-automation)
- [Scorecard Reporting](#scorecard-reporting)
- [Schema Considerations](#schema-considerations)
- [CoStar API Research](#costar-api-research)

---

## Current State

### What exists today

**Database schema** — `current_str` and `snapshot_str` tables already store the core STAR metrics:

| Column | Description |
|---|---|
| `str_occ` | Property occupancy % |
| `str_cs_occ` | Competitive set occupancy % |
| `str_mpi` | Market Penetration Index (occ / cs_occ × 100) |
| `str_adr` | Average Daily Rate |
| `str_cs_adr` | Competitive set ADR |
| `str_ari` | Absolute Rate Index (adr / cs_adr × 100) |
| `str_revpar` | Revenue Per Available Room |
| `str_cs_revpar` | Competitive set RevPAR |
| `str_rgi` | Revenue Generation Index (revpar / cs_revpar × 100) |

Keyed on `(brand_id, property_id, str_date)` with day-of-week.

**Current workflow (manual):**

```
1. Revenue manager downloads STAR report from CoStar portal (monthly)
2. Opens report in Excel
3. Transposes data into Elevat3's upload format (StrUpload.xlsx template)
4. Uploads property-by-property through the UI
5. Data is upserted into current_str (safe — fixed 2025-04-23)
6. Separately maintains a "scorecard" Excel spreadsheet by hand
   that rolls up STAR data across portfolios/brands/RMs
```

**Upload infrastructure:** The upload flow goes through `service.template.js` → `parseUpload()`, which routes by type (`STR`, `Budget`, `Forecast`, `Events`, `Actuals`) to the appropriate upsert method in `service.report.js`. Upload templates are stored in OneDrive (`StrUpload.xlsx`, `BudgetUpload.xlsx`, etc.) and downloaded via Microsoft Graph API.

### What's broken

1. **STR upload — partially fixed, still losing data on prod.** The delete-then-insert was replaced with `onConflictDoUpdate` on 2025-10-03 (deployed to prod). But the `COALESCE` null-safety wrappers were added on 2026-01-30 and **have NOT been deployed to prod** — they're sitting on the develop branch. On prod, if an upload has null/empty values for some metrics, those nulls overwrite existing good data. This matches the December 2025 report of data still disappearing. **Additionally, `current_actuals` still uses delete-then-insert and IS still losing data** — see [Fix 2](#fix-2-current_actuals-still-uses-delete-then-insert--data-loss-risk) below.

2. **Manual process doesn't scale** — at 150 hotels, someone spends hours per month downloading, transposing, and uploading STAR reports one property at a time.

3. **Scorecard is a separate spreadsheet** — portfolio rollups are maintained by hand instead of computed from the data already in the database.

---

## Priority Fixes

### Fix 1: STR upsert — Partially fixed, COALESCE not deployed

The STR overwrite fix had **three stages**, and the version on prod is still missing null-safety:

| Date | Commit | What it did | On prod? |
|---|---|---|---|
| **2025-04-23** | `c2fb870` | Commented out the date range filters — but left a bare `DELETE WHERE brand_id AND property_id` with **no date bounds**. This actually made it worse: it deleted ALL STR rows for the property regardless of date, then reinserted only the uploaded dates. | ✅ Yes (but superseded) |
| **2025-10-03** | `83fca2b` | Replaced delete-then-insert with `onConflictDoUpdate` for STR, budget, forecast, and events. **The real structural fix.** Deployed to prod on 2025-10-03. | ✅ Yes |
| **2026-01-30** | `de2e807` | Added `COALESCE` wrappers to prevent null/empty values from overwriting existing good data. | ❌ **Only on develop — NOT on prod** |

**What's on prod right now** (commit `83fca2b`'s version):
```js
.onConflictDoUpdate({
  target: [currentSTR.brandId, currentSTR.propertyId, currentSTR.strDate],
  set: {
    strOcc: sql`EXCLUDED.str_occ`,           // ← overwrites with null if upload has null!
    strADR: sql`EXCLUDED.str_adr`,           // ← same problem
    // ... all fields use EXCLUDED directly, no COALESCE
  },
})
```

**What's on develop** (commit `de2e807`'s version — the fix):
```js
.onConflictDoUpdate({
  target: [currentSTR.brandId, currentSTR.propertyId, currentSTR.strDate],
  set: {
    strOcc: sql`COALESCE(EXCLUDED.str_occ, current_str.str_occ)`,    // ← keeps existing value if upload has null
    strADR: sql`COALESCE(EXCLUDED.str_adr, current_str.str_adr)`,    // ← safe
    // ... all fields wrapped in COALESCE
  },
})
```

**This explains the December issue.** If an upload file has null/empty values for some metrics (e.g., a partial month upload where some columns aren't filled), the prod version overwrites existing good data with nulls. It doesn't wipe the whole table anymore (that was fixed in October), but it silently nulls out individual fields. To the user, this looks like data disappearing.

**Action needed:** Deploy `de2e807` (the COALESCE fix) to prod. It's been sitting on develop since 2026-01-30.

**Current upsert status by table (what's on PROD):**
- ⚠️ `current_str` — `onConflictDoUpdate` **without** `COALESCE` — nulls overwrite good data
- ⚠️ `current_budget` — `onConflictDoUpdate` **without** `COALESCE` — same issue
- ⚠️ `current_forecast` — `onConflictDoUpdate` **without** `COALESCE` — same issue
- ✅ `current_events` — `onConflictDoUpdate` (only has one field `eventsNotes`, less risk)

**What's on develop but not prod:**
- ✅ `current_str` — `onConflictDoUpdate` **with** `COALESCE`
- ✅ `current_budget` — `onConflictDoUpdate` **with** `COALESCE`
- ✅ `current_forecast` — `onConflictDoUpdate` **with** `COALESCE`

### Fix 2: `current_actuals` still uses delete-then-insert — DATA LOSS RISK

**This is likely what the requirements doc ("the upload currently overwrites all data") is referring to.** The STR/budget/forecast/events tables were already fixed by the time the requirements doc was written (Feb 2026), but actuals was not.

**File:** `service.report.js` line 211, `upsertCurrentActualsDataPoints()`

This method deletes a **date range** before inserting:

```js
// Delete existing rows within date range
await dbInstance
  .delete(currentActuals)
  .where(
    and(
      eq(currentActuals.brandId, brandId),
      eq(currentActuals.propertyId, propertyId),
      gte(currentActuals.actualsCurrDate, formattedStartDate),
      lte(currentActuals.actualsPrevDate, formattedEndDate),
    ),
  );

// Insert new data
const response = await dbInstance.insert(currentActuals).values(preparedDataPoints);
```

**The problem:** If the incoming data covers fewer dates than the delete range, rows are permanently lost. The delete range is calculated as:
- From UI uploads: previous year Jan 1 through next year Dec 31 (up to 3 years of data)
- From microservice: current year Jan 1 through next year Dec 31

This is likely the root cause of the **Hilton 2025→2026 data loss** — if a Hilton upload sends "yesterday forward" data, the delete wipes the full date range but the insert only covers recent dates. Everything else is gone.

**Recommended fix:** Convert to `onConflictDoUpdate` like the budget/forecast/STR methods:

```js
const response = await dbInstance
  .insert(currentActuals)
  .values(preparedDataPoints)
  .onConflictDoUpdate({
    target: [currentActuals.brandId, currentActuals.propertyId, currentActuals.actualsCurrDate],
    set: {
      actualsPrevDate: sql`COALESCE(EXCLUDED.actuals_prev_date, current_actuals.actuals_prev_date)`,
      actualsDOW: sql`COALESCE(EXCLUDED.actuals_dow, current_actuals.actuals_dow)`,
      actualsTransientRooms: sql`COALESCE(EXCLUDED.actuals_transient_rooms, current_actuals.actuals_transient_rooms)`,
      actualsTransientRevenue: sql`COALESCE(EXCLUDED.actuals_transient_revenue, current_actuals.actuals_transient_revenue)`,
      actualsGroupRooms: sql`COALESCE(EXCLUDED.actuals_group_rooms, current_actuals.actuals_group_rooms)`,
      actualsGroupRevenue: sql`COALESCE(EXCLUDED.actuals_group_revenue, current_actuals.actuals_group_revenue)`,
      actualsRedemptions: sql`COALESCE(EXCLUDED.actuals_redemptions, current_actuals.actuals_redemptions)`,
      actualsTotalRooms: sql`COALESCE(EXCLUDED.actuals_total_rooms, current_actuals.actuals_total_rooms)`,
      actualsTotalRevenue: sql`COALESCE(EXCLUDED.actuals_total_revenue, current_actuals.actuals_total_revenue)`,
      actualsGrpBlkTotal: sql`COALESCE(EXCLUDED.actuals_grp_blk_total, current_actuals.actuals_grp_blk_total)`,
      actualsGrpADR: sql`COALESCE(EXCLUDED.actuals_grp_adr, current_actuals.actuals_grp_adr)`,
    },
  });
```

**Effort:** ~30 min — copy the pattern from `upsertCurrentBudgetDataPoints()`. **Impact:** Stops actuals data loss.

### Fix 3: Snapshot tables use delete-then-insert (acceptable)

All `snapshot_*` tables use the delete-then-insert pattern, but scoped to a single `effective_date`:

```js
// Delete existing rows that match the incoming data
await trx.delete(snapshotOTB)
  .where(and(
    eq(snapshotOTB.brandId, brandId),
    eq(snapshotOTB.propertyId, propertyId),
    eq(snapshotOTB.effectiveDate, effectiveDate)  // scoped to ONE day
  ));
// Insert the new data
const response = await trx.insert(snapshotOTB).values(preparedDataPoints);
```

This is **less risky** than the actuals pattern because:
- The delete is scoped to exactly one effective_date (today's snapshot)
- The insert replaces exactly that same scope
- This is intentional "replace today's snapshot" behavior
- All within a transaction, so it's atomic

**Tables using this pattern:**
- `snapshot_otb` (line 139)
- `snapshot_stly` (line 163)
- `snapshot_shop` (line 187)
- `snapshot_actuals` (line 255)
- `snapshot_budget` (line 315)
- `snapshot_forecast` (line 370)
- `snapshot_str` (line 431)
- `snapshot_events` (line 484)

**No action needed** — this is the correct behavior for daily snapshot replacement. Could be converted to upserts for marginal safety improvement, but the current approach works because the scope is tight and transactional.

### Upsert status summary (PROD as of 2026-01-25)

| Table | Pattern on PROD | Risk | Action |
|---|---|---|---|
| `current_str` | ⚠️ `onConflictDoUpdate` **no COALESCE** | **MEDIUM** — nulls overwrite good data | Deploy `de2e807` from develop |
| `current_budget` | ⚠️ `onConflictDoUpdate` **no COALESCE** | **MEDIUM** — same | Deploy `de2e807` from develop |
| `current_forecast` | ⚠️ `onConflictDoUpdate` **no COALESCE** | **MEDIUM** — same | Deploy `de2e807` from develop |
| `current_events` | ✅ `onConflictDoUpdate` | Low | OK (single field) |
| **`current_actuals`** | ❌ **Delete date range → insert** | **HIGH — full data loss** | **Convert to upsert (not written yet)** |
| `snapshot_*` (all 8) | ⚠️ Delete by effective_date → insert | Low — scoped + transactional | Acceptable as-is |

### Fix 4: Bulk upload support

Allow uploading STAR data for multiple properties in a single file, instead of one property at a time. The CoStar STAR report already contains multiple properties — the current UI forces the user to split it up manually.

**Approach:**
- Accept a multi-property Excel/CSV upload
- Parse property identifiers from the file (property code or name)
- Match to Elevat3 `property_id` via a lookup
- Upsert all properties in one transaction
- Return a summary: "Updated 47 properties, 3 not matched (list them)"

**Effort:** ~1 day. **Impact:** Cuts upload time from hours to minutes.

---

## Ingestion Automation

### Option A: Scheduled email parsing (recommended first step)

If CoStar delivers STAR reports via scheduled email (many customers configure this), Elevat3 can automate the entire pipeline:

```
CoStar Portal                     Elevat3
┌──────────────┐                 ┌─────────────────────────────┐
│ Scheduled    │   email w/      │  Email watcher              │
│ STAR report  │──attachment────▶│  (e.g., AWS SES + Lambda    │
│ (monthly)    │                 │   or dedicated inbox poll)   │
└──────────────┘                 └──────────┬──────────────────┘
                                            │ extract attachment
                                 ┌──────────▼──────────────────┐
                                 │  STAR Parser                 │
                                 │  - Identify report format    │
                                 │  - Extract property codes    │
                                 │  - Parse metrics per date    │
                                 │  - Normalize to schema       │
                                 └──────────┬──────────────────┘
                                            │ upsert
                                 ┌──────────▼──────────────────┐
                                 │  PostgreSQL                  │
                                 │  current_str / snapshot_str  │
                                 └──────────┬──────────────────┘
                                            │ trigger
                                 ┌──────────▼──────────────────┐
                                 │  Scorecard rollup refresh    │
                                 └─────────────────────────────┘
```

**Implementation:**
1. Set up a dedicated email address (e.g., `star-reports@elevat3.io`)
2. Configure CoStar to send monthly STAR reports to that address
3. Email watcher polls the inbox (or receives via webhook) and extracts Excel/CSV attachments
4. Parser identifies the STAR report format and extracts metrics
5. Upsert into the database
6. Trigger scorecard materialized view refresh
7. Notify the team via Slack/Teams: "STAR data updated for 47 properties — January 2026"

This follows the same pattern already being built for IHG and Hilton report automation.

### Option B: Shared drive watcher (fallback)

If email delivery isn't available, watch a shared drive location:

```
Shared Drive (OneDrive/GDrive/S3)     Elevat3
┌──────────────┐                      ┌─────────────────────┐
│ /star-reports│   file watcher       │  STAR Parser        │
│ /2026-01/    │──(poll or event)────▶│  (same as Option A) │
│  report.xlsx │                      └─────────────────────┘
└──────────────┘
```

**Implementation:**
- Poll a known directory path on a schedule (e.g., check daily for new files)
- Or use cloud storage events (S3 event notifications, OneDrive webhooks)
- Process any new files through the same parser
- Move processed files to an `archive/` subfolder

### Option C: CoStar API (investigate but don't count on it)

See [CoStar API Research](#costar-api-research) below. Likely not viable for data retrieval.

### STAR report format parsing

CoStar STAR reports come in a few standard formats. The parser needs to handle:

**Weekly STAR report (most common):**
- Excel file with property-level metrics
- Columns: Date (or week ending), Occ %, ADR, RevPAR for both subject property and competitive set
- Index columns: MPI, ARI, RGI (pre-computed ratios)
- Usually organized with one property per sheet or one property per section

**Monthly STAR report:**
- Same metrics, aggregated to monthly level
- May include running year-to-date figures

**Daily STAR report (if subscribed):**
- Daily granularity — most useful for Elevat3's day-level schema
- Not all properties subscribe to daily reports

**Parser strategy:**
- Use the `script_config` JSONB field on the `properties` table to store per-property STAR format configuration (which columns map to which metrics, header row location, property identifier location)
- Start with the most common format and hard-code the mapping
- Add format variants as encountered
- Consider AI-assisted parsing (per requirements doc) for handling edge cases and new formats

---

## Scorecard Reporting

### What the scorecard is today

A manually maintained Excel spreadsheet that rolls up STAR data across:
- **Portfolios** (owner groups)
- **Brands** (Marriott, Hilton, IHG, etc.)
- **Revenue managers** (individual RM assignments)
- **Senior directors** (roll-up of RM portfolios)

Used in monthly revenue calls and executive reviews.

### Replace with computed views + UI screen

The data is already in the database. The scorecard is just GROUP BY queries on different dimensions. All the join keys already exist:

- `properties.owner_group_id` → portfolio grouping
- `properties.brand_id` → brand grouping
- `properties.rm_owner_id` → revenue manager grouping
- `users` table has the RM hierarchy

**Backend — materialized views:**

```sql
-- Portfolio-level scorecard
CREATE MATERIALIZED VIEW scorecard_portfolio AS
SELECT
  og.group_name AS portfolio,
  DATE_TRUNC('month', s.str_date) AS month,
  COUNT(DISTINCT s.property_id) AS property_count,
  ROUND(AVG(s.str_occ), 1) AS avg_occ,
  ROUND(AVG(s.str_cs_occ), 1) AS avg_cs_occ,
  ROUND(AVG(s.str_mpi), 1) AS avg_mpi,
  ROUND(AVG(s.str_adr), 2) AS avg_adr,
  ROUND(AVG(s.str_cs_adr), 2) AS avg_cs_adr,
  ROUND(AVG(s.str_ari), 1) AS avg_ari,
  ROUND(AVG(s.str_revpar), 2) AS avg_revpar,
  ROUND(AVG(s.str_cs_revpar), 2) AS avg_cs_revpar,
  ROUND(AVG(s.str_rgi), 1) AS avg_rgi
FROM current_str s
JOIN properties p ON s.property_id = p.property_id
JOIN owner_groups og ON p.owner_group_id = og.owner_group_id
GROUP BY og.group_name, DATE_TRUNC('month', s.str_date);

-- Refresh after each STAR data upload
REFRESH MATERIALIZED VIEW CONCURRENTLY scorecard_portfolio;

-- Similar views for brand-level, RM-level, and senior director-level
```

**Frontend — scorecard page:**

| Portfolio | Month | Hotels | Occ% | CS Occ% | MPI | ADR | CS ADR | ARI | RevPAR | CS RevPAR | RGI |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ABC Hotels | Jan 2026 | 12 | 68.2 | 71.5 | 95.4 | $128 | $135 | 94.8 | $87 | $97 | 90.1 |
| XYZ Group | Jan 2026 | 8 | 72.1 | 69.3 | 104.0 | $142 | $139 | 102.2 | $102 | $96 | 106.3 |

With filters for: portfolio, brand, RM, date range. Drill-down from portfolio → individual properties.

**Year-over-year in the scorecard:**

```sql
-- YoY comparison
SELECT
  this_year.portfolio,
  this_year.month,
  this_year.avg_rgi AS rgi_current,
  last_year.avg_rgi AS rgi_prior,
  ROUND(this_year.avg_rgi - last_year.avg_rgi, 1) AS rgi_change
FROM scorecard_portfolio this_year
LEFT JOIN scorecard_portfolio last_year
  ON this_year.portfolio = last_year.portfolio
  AND this_year.month = last_year.month + INTERVAL '1 year';
```

---

## Schema Considerations

### Current schema is adequate for the data

The `current_str` / `snapshot_str` tables already capture all STAR metrics with proper types (`numeric(10,2)`). No schema changes needed for the data itself.

### Changes needed for automation

1. **Add `ingested_at` timestamp** — track when each row was loaded, for debugging ingestion issues:
   ```sql
   ALTER TABLE current_str ADD COLUMN ingested_at TIMESTAMPTZ DEFAULT NOW();
   ```

2. **Add `source` column** — track how the data was ingested (manual upload, email parser, API):
   ```sql
   ALTER TABLE current_str ADD COLUMN source VARCHAR(30) DEFAULT 'manual_upload';
   -- values: 'manual_upload', 'email_parser', 'shared_drive', 'api'
   ```

3. **Consider consolidation** — per the database optimization doc, `current_str` and `snapshot_str` should eventually merge into a single `str_data` table. But this is part of the broader Phase 2 DB refactor, not specific to STAR automation.

### STR data volume is small

STAR data is monthly (or at most weekly/daily for premium subscribers). At 1,000 hotels:
- Monthly: 1,000 × 12 months × ~30 days = ~360K rows/year
- Daily: 1,000 × 365 = ~365K rows/year

This is trivial volume. No partitioning or TimescaleDB needed — standard PostgreSQL handles this easily.

---

## CoStar API Research

### What's available

**CoStar/STR offers two API directions:**

1. **Data Submission API** — allows hotels/chains to *submit* their performance data to STR for benchmarking. This is how STR collects the data that goes into STAR reports. Elevat3's hotels likely already submit data through their brand's PMS integration.

2. **Data Retrieval** — STR does not offer a general-purpose API for retrieving STAR report data. STAR reports are delivered through:
   - The **STR portal** (manual download)
   - **Scheduled email delivery** (Excel/PDF attachments)
   - **CoStar Suite** (their analytics platform)
   - **Custom data feeds** (enterprise contracts, very expensive)

### Why API retrieval is unlikely

- STR's business model is selling benchmarking data. A retrieval API would make it too easy to redistribute.
- STAR reports contain competitive set data that STR aggregates and anonymizes — they're protective of this.
- Custom data feeds exist for large enterprise clients (major brands, REITs) but are priced at enterprise levels ($50K+/year) and require direct contracts with CoStar's enterprise sales team.

### Recommended approach

1. **Don't pursue the API path initially** — the ROI isn't there for 150 hotels
2. **Automate via email parsing** — this is how most revenue management systems (including IDeaS, Duetto) handle STAR data
3. **Revisit API at scale** — at 1,000+ hotels, a custom data feed from CoStar may become cost-justified. By then, Elevat3 may also have enough leverage to negotiate favorable terms.

### Questions to ask CoStar

If pursuing the API route later:
- Is there a data retrieval API available for partner integrations?
- What's the pricing model for custom data feeds?
- Can STAR reports be delivered to an SFTP endpoint instead of email?
- Is there a webhook/event notification when new STAR data is available?
- What's the data format for API/feed delivery (JSON, CSV, XML)?

---

## Implementation Order

| Step | What | Effort | Impact |
|---|---|---|---|
| 1 | **Deploy `de2e807` to prod** — COALESCE fix for STR/budget/forecast null overwrites | ~0 (deploy only) | **Critical** — stops STR/budget/forecast data corruption from null uploads |
| 2 | **Fix `current_actuals` upsert** — convert delete-range to `onConflictDoUpdate` with COALESCE | ~30 min | **Critical** — stops actuals data loss (likely root of Hilton bug) |
| 3 | Bulk multi-property STR upload | ~1 day | Cuts upload time from hours to minutes |
| 4 | STAR report parser | ~2-3 days | Reusable for email and shared drive ingestion |
| 5 | Email-based auto-ingestion | ~2 days | Eliminates manual download/upload entirely |
| 6 | Scorecard materialized views | ~1 day | Replaces manual Excel scorecard |
| 7 | Scorecard UI screen | ~2-3 days | Filterable by portfolio/brand/RM with YoY |
| 8 | Add `ingested_at` + `source` columns | ~30 min | Ingestion audit trail |

Step 1 is a zero-effort deploy — the code is already written and on develop since 2026-01-30, just not deployed to prod. Step 2 is a ~30 min code change copying the pattern from the other tables. Both should ship ASAP. Steps 3-5 align with the IHG/Hilton report automation work (same email parsing infrastructure). Steps 6-7 are independent frontend/backend work.
