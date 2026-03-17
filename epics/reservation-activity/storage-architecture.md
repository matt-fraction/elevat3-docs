# Reservation Activity Data — Storage Architecture

How to store, retrieve, and compare reservation activity data and intraday pickup snapshots across multiple years at scale.

---

## Design Principle: Two Storage Patterns, One Database

Reservation activity involves two fundamentally different data shapes. Both live in the same PostgreSQL instance — TimescaleDB is an extension, not a separate database.

| Data Shape | Pattern | Storage | Why |
|---|---|---|---|
| **Reservation records** | Mutable entities with lifecycle | Standard PG tables + partitioning | Queried by confirmation #, guest, segment, status; records are updated as status changes |
| **Pickup snapshots + rate-shop snapshots** | Append-only time-series | TimescaleDB hypertables | Queried by time range, compressed, continuous aggregates, year-over-year comparisons |

---

## Schema Design

### Standard PostgreSQL Tables

#### `reservations`

One row per reservation, updated with current status. This is the source-of-truth for all booking data.

```sql
CREATE TABLE reservations (
  id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  property_id           VARCHAR(20) NOT NULL,          -- Elevat3 property ID
  pms_source            VARCHAR(30) NOT NULL,          -- 'hotelkey', 'marriott', 'hilton', etc.
  confirmation_no       VARCHAR(30) NOT NULL,          -- PMS confirmation number
  external_reference_id VARCHAR(50),                   -- OTA/external booking reference

  -- Booking details
  booking_date          DATE NOT NULL,
  booking_time          TIME,
  booking_status        VARCHAR(20) NOT NULL,          -- booked, checked_in, checked_out, cancelled, no_show
  cancellation_date     DATE,
  cancellation_no       VARCHAR(30),

  -- Stay details
  check_in_date         DATE NOT NULL,
  check_out_date        DATE NOT NULL,
  night_count           SMALLINT GENERATED ALWAYS AS (check_out_date - check_in_date) STORED,
  room_type_code        VARCHAR(20),
  room_type_name        VARCHAR(100),
  room_number           VARCHAR(10),
  adult_count           SMALLINT,
  child_count           SMALLINT,

  -- Guest
  guest_first_name      VARCHAR(100),
  guest_last_name       VARCHAR(100),

  -- Segmentation
  market_segment        VARCHAR(50),
  market_code           VARCHAR(20),
  rate_code             VARCHAR(20),
  rate_plan_name        VARCHAR(100),
  source                VARCHAR(50),                   -- booking channel
  source_name           VARCHAR(100),
  sub_source            VARCHAR(50),
  company_code          VARCHAR(30),
  company_name          VARCHAR(100),
  promo_code            VARCHAR(30),

  -- Revenue
  total_revenue         DECIMAL(10,2),
  total_taxes           DECIMAL(10,2),
  commission_amount     DECIMAL(10,2),
  currency              CHAR(3) DEFAULT 'USD',
  guarantee_method      VARCHAR(30),

  -- Metadata
  ingested_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  UNIQUE (property_id, pms_source, confirmation_no)
) PARTITION BY RANGE (check_in_date);

-- Create partitions by quarter
CREATE TABLE reservations_2024_q1 PARTITION OF reservations
  FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');
CREATE TABLE reservations_2024_q2 PARTITION OF reservations
  FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');
-- ... repeat per quarter, automate with pg_partman

-- Indexes for common query patterns
CREATE INDEX idx_res_property_checkin ON reservations (property_id, check_in_date);
CREATE INDEX idx_res_property_booking ON reservations (property_id, booking_date);
CREATE INDEX idx_res_property_status ON reservations (property_id, booking_status);
CREATE INDEX idx_res_market_code ON reservations (property_id, market_code);
CREATE INDEX idx_res_source ON reservations (property_id, source);
CREATE INDEX idx_res_rate_code ON reservations (property_id, rate_code);
CREATE INDEX idx_res_company ON reservations (property_id, company_code);
```

**Partitioning strategy:** Range-partition by `check_in_date` (quarterly). This aligns with the most common query pattern — "show me bookings for stays in Q2 2026." PostgreSQL prunes irrelevant partitions automatically.

**Why not partition by `booking_date`?** Most analytics are stay-date-centric (occupancy, pickup, pace). Booking-date queries still work — they just scan more partitions. If booking-date queries become a bottleneck, add a secondary partitioned materialized view.

#### `reservation_daily_rates`

Per-night rate breakdown for each reservation. Separate table because a reservation has 1–N nights.

```sql
CREATE TABLE reservation_daily_rates (
  reservation_id    UUID NOT NULL REFERENCES reservations(id),
  rate_date         DATE NOT NULL,
  rate_amount       DECIMAL(10,2),
  original_rate     DECIMAL(10,2),
  taxes             DECIMAL(10,2),
  commission        DECIMAL(10,2),
  currency          CHAR(3) DEFAULT 'USD',
  room_type_code    VARCHAR(20),

  PRIMARY KEY (reservation_id, rate_date)
) PARTITION BY RANGE (rate_date);
```

#### `reservation_events_raw`

Raw webhook/file payloads for debugging and replay. Append-only, purge after 90 days.

```sql
CREATE TABLE reservation_events_raw (
  id            BIGSERIAL PRIMARY KEY,
  property_id   VARCHAR(20) NOT NULL,
  pms_source    VARCHAR(30) NOT NULL,
  event_type    VARCHAR(30) NOT NULL,     -- 'reservation', 'group', 'cancellation'
  payload       JSONB NOT NULL,
  received_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (received_at);

-- Auto-purge partitions older than 90 days via pg_partman or cron
```

### TimescaleDB Hypertables

#### `pickup_snapshots`

Append-only time-series. A worker computes these from the `reservations` table every 4 hours.

```sql
CREATE TABLE pickup_snapshots (
  property_id      VARCHAR(20) NOT NULL,
  stay_date        DATE NOT NULL,           -- which future date we're tracking
  snapshot_at      TIMESTAMPTZ NOT NULL,     -- when this reading was taken
  rooms_on_books   SMALLINT NOT NULL,
  transient_rooms  SMALLINT,
  group_rooms      SMALLINT,
  revenue_on_books DECIMAL(12,2),
  adr              DECIMAL(8,2),
  available_rooms  SMALLINT                 -- total inventory minus OOO
);

SELECT create_hypertable('pickup_snapshots', 'snapshot_at');

-- Compression after 90 days (10-20x reduction)
ALTER TABLE pickup_snapshots SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'property_id, stay_date',
  timescaledb.compress_orderby = 'snapshot_at'
);

SELECT add_compression_policy('pickup_snapshots', INTERVAL '90 days');

-- Index for the most common query: "show pickup for property X, stay dates in range"
CREATE INDEX idx_pickup_prop_stay ON pickup_snapshots (property_id, stay_date, snapshot_at DESC);
```

#### `rate_shop_snapshots`

Competitor rate data polled from OTA APIs. Same time-series pattern.

```sql
CREATE TABLE rate_shop_snapshots (
  property_id      VARCHAR(20) NOT NULL,      -- Elevat3 property (the hotel)
  competitor_id    VARCHAR(20) NOT NULL,       -- comp set member
  channel          VARCHAR(20) NOT NULL,       -- 'booking', 'expedia', 'priceline'
  check_in_date    DATE NOT NULL,
  los              SMALLINT NOT NULL DEFAULT 1,
  guests           SMALLINT NOT NULL DEFAULT 2,
  snapshot_at      TIMESTAMPTZ NOT NULL,       -- when this rate was fetched
  room_type        VARCHAR(80),
  rate             DECIMAL(8,2),               -- null if sold out
  taxes            DECIMAL(8,2),
  fees             DECIMAL(8,2),
  currency         CHAR(3) DEFAULT 'USD',
  sold_out         BOOLEAN NOT NULL DEFAULT FALSE,
  cancellation     VARCHAR(30),                -- 'refundable', 'non_refundable'
  board_type       VARCHAR(30)                 -- 'none', 'breakfast', 'all_inclusive'
);

SELECT create_hypertable('rate_shop_snapshots', 'snapshot_at');

ALTER TABLE rate_shop_snapshots SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'property_id, competitor_id, channel',
  timescaledb.compress_orderby = 'snapshot_at'
);

SELECT add_compression_policy('rate_shop_snapshots', INTERVAL '90 days');

CREATE INDEX idx_rateshop_prop_date ON rate_shop_snapshots
  (property_id, check_in_date, snapshot_at DESC);
```

---

## How the Pieces Connect

```
                    ┌─────────────────────────────────────────────┐
                    │           PostgreSQL Instance                │
                    │                                             │
  HotelKey          │  ┌─────────────────────┐                   │
  Webhook ─────────────▶ reservation_events_raw (raw log, 90d)   │
       │            │  └──────────┬──────────┘                   │
       │            │             │ normalize                     │
       │            │  ┌──────────▼──────────┐                   │
       └────────────────▶ reservations        (mutable, 7yr)     │
                    │  │  + reservation_daily │                   │
                    │  │    _rates            │                   │
                    │  └──────────┬──────────┘                   │
  Email/SFTP ───────────────────▶│                               │
  (other PMS)       │             │                               │
                    │             │ worker (every 4hr)             │
                    │  ┌──────────▼──────────┐                   │
                    │  │ pickup_snapshots     │ ◀── TimescaleDB   │
                    │  │ (hypertable)         │     hypertable    │
                    │  └─────────────────────┘                   │
                    │                                             │
  OTA APIs ─────────────────────────────────┐                    │
  (Booking/Expedia/ │             │ worker (every 4-6hr)          │
   Priceline)       │  ┌──────────▼──────────┐                   │
                    │  │ rate_shop_snapshots  │ ◀── TimescaleDB   │
                    │  │ (hypertable)         │     hypertable    │
                    │  └─────────────────────┘                   │
                    └─────────────────────────────────────────────┘
```

---

## Key Query Patterns

### 1. Intraday Pickup (last 24 hours)

"How many rooms were picked up today for each stay date?"

```sql
SELECT
  stay_date,
  rooms_on_books - LAG(rooms_on_books) OVER (
    PARTITION BY property_id, stay_date
    ORDER BY snapshot_at
  ) AS pickup
FROM pickup_snapshots
WHERE property_id = 'CAB92'
  AND snapshot_at >= NOW() - INTERVAL '24 hours'
ORDER BY stay_date, snapshot_at;
```

### 2. 7-Day Pickup

"How many net new bookings in the last 7 days for each stay date?"

```sql
WITH bounds AS (
  SELECT
    stay_date,
    FIRST_VALUE(rooms_on_books) OVER w AS otb_7d_ago,
    LAST_VALUE(rooms_on_books) OVER w AS otb_now
  FROM pickup_snapshots
  WHERE property_id = 'CAB92'
    AND snapshot_at >= NOW() - INTERVAL '7 days'
  WINDOW w AS (
    PARTITION BY stay_date
    ORDER BY snapshot_at
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  )
)
SELECT DISTINCT
  stay_date,
  otb_now - otb_7d_ago AS pickup_7d
FROM bounds
ORDER BY stay_date;
```

### 3. Same-Time-Last-Year Pace Comparison

"How does current OTB compare to same point last year for the same stay-date offset?"

```sql
WITH this_year AS (
  SELECT stay_date, rooms_on_books
  FROM pickup_snapshots
  WHERE property_id = 'CAB92'
    AND stay_date BETWEEN '2026-06-01' AND '2026-06-30'
    AND snapshot_at = (
      SELECT MAX(snapshot_at) FROM pickup_snapshots
      WHERE property_id = 'CAB92'
        AND snapshot_at <= NOW()
    )
),
last_year AS (
  SELECT stay_date, rooms_on_books
  FROM pickup_snapshots
  WHERE property_id = 'CAB92'
    AND stay_date BETWEEN '2025-06-01' AND '2025-06-30'
    AND snapshot_at = (
      SELECT MAX(snapshot_at) FROM pickup_snapshots
      WHERE property_id = 'CAB92'
        AND snapshot_at <= NOW() - INTERVAL '1 year'
    )
)
SELECT
  ty.stay_date,
  ty.rooms_on_books AS otb_this_year,
  ly.rooms_on_books AS otb_last_year,
  ty.rooms_on_books - ly.rooms_on_books AS variance
FROM this_year ty
JOIN last_year ly ON ty.stay_date - INTERVAL '1 year' = ly.stay_date
ORDER BY ty.stay_date;
```

### 4. Market Segment Breakdown

"Revenue by market segment for stays in March 2026" — standard relational query on `reservations` table.

```sql
SELECT
  market_segment,
  COUNT(*) AS bookings,
  SUM(total_revenue) AS revenue,
  AVG(total_revenue / NULLIF(night_count, 0)) AS avg_adr
FROM reservations
WHERE property_id = 'CAB92'
  AND check_in_date BETWEEN '2026-03-01' AND '2026-03-31'
  AND booking_status NOT IN ('cancelled', 'no_show')
GROUP BY market_segment
ORDER BY revenue DESC;
```

### 5. Booking Window Analysis

"Distribution of bookings by advance purchase window" — derived from reservation data.

```sql
SELECT
  CASE
    WHEN check_in_date - booking_date BETWEEN 0 AND 3 THEN '0-3 days'
    WHEN check_in_date - booking_date BETWEEN 4 AND 7 THEN '4-7 days'
    WHEN check_in_date - booking_date BETWEEN 8 AND 14 THEN '8-14 days'
    WHEN check_in_date - booking_date BETWEEN 15 AND 30 THEN '15-30 days'
    WHEN check_in_date - booking_date BETWEEN 31 AND 60 THEN '31-60 days'
    ELSE '60+ days'
  END AS booking_window,
  COUNT(*) AS bookings,
  AVG(total_revenue / NULLIF(night_count, 0)) AS avg_adr
FROM reservations
WHERE property_id = 'CAB92'
  AND check_in_date BETWEEN '2026-01-01' AND '2026-12-31'
  AND booking_status NOT IN ('cancelled', 'no_show')
GROUP BY 1
ORDER BY MIN(check_in_date - booking_date);
```

### 6. Cancellation Heatmap

"Which stay dates have had the most cancellations recently?"

```sql
SELECT
  check_in_date AS stay_date,
  COUNT(*) AS cancellations_7d
FROM reservations
WHERE property_id = 'CAB92'
  AND booking_status = 'cancelled'
  AND cancellation_date >= CURRENT_DATE - 7
GROUP BY check_in_date
HAVING COUNT(*) >= 2
ORDER BY cancellations_7d DESC;
```

---

## Storage Estimates

### At 150 hotels (current)

| Table | Rows/year | Raw Size | Compressed | Notes |
|---|---|---|---|---|
| `reservations` | ~5.5M | ~1.6 GB | N/A (standard PG) | 100 events/day × 150 × 365 |
| `reservation_daily_rates` | ~11M | ~1 GB | N/A | ~2 nights avg per reservation |
| `reservation_events_raw` | ~5.5M | ~4 GB | N/A | Purged after 90 days (~1.4M retained) |
| `pickup_snapshots` | ~330M | ~15 GB | **~1 GB** | 150 × 365 × 6 polls/day |
| `rate_shop_snapshots` | ~118M | ~16 GB | **~1 GB** | See rate-shop doc |
| **Total** | | ~38 GB raw | **~9 GB effective** | Fits on existing instance |

### At 1,000 hotels (target)

| Table | Rows/year | Raw Size | Compressed | Notes |
|---|---|---|---|---|
| `reservations` | ~36.5M | ~11 GB | N/A | |
| `reservation_daily_rates` | ~73M | ~7 GB | N/A | |
| `reservation_events_raw` | ~36.5M | ~25 GB | N/A | 90-day purge → ~9M retained |
| `pickup_snapshots` | ~2.2B | ~100 GB | **~7 GB** | TimescaleDB 15x compression |
| `rate_shop_snapshots` | ~14.4B | ~2 TB | **~130 GB** | TimescaleDB 15x compression |
| **Total** | | ~2.1 TB raw | **~180 GB effective** | Mid-tier RDS instance |

### At 1,000 hotels, 7-year retention

| Table | 7-year total | Effective (compressed) |
|---|---|---|
| `reservations` | ~77 GB | 77 GB (uncompressed, partitioned) |
| `pickup_snapshots` | ~700 GB raw | **~50 GB** |
| `rate_shop_snapshots` | ~14 TB raw | **~910 GB** |
| **Total** | ~15 TB raw | **~1 TB effective** |

TimescaleDB compression makes the difference between a $2,000/mo database and a $200/mo one.

---

## Continuous Aggregates (TimescaleDB)

For dashboards that don't need per-snapshot granularity, create materialized rollups that auto-refresh:

```sql
-- Daily pickup summary (auto-refreshed)
CREATE MATERIALIZED VIEW pickup_daily
WITH (timescaledb.continuous) AS
SELECT
  property_id,
  stay_date,
  time_bucket('1 day', snapshot_at) AS day,
  MAX(rooms_on_books) AS max_otb,
  MIN(rooms_on_books) AS min_otb,
  MAX(rooms_on_books) - MIN(rooms_on_books) AS daily_pickup,
  MAX(revenue_on_books) AS max_rev_otb,
  MAX(adr) AS max_adr
FROM pickup_snapshots
GROUP BY property_id, stay_date, time_bucket('1 day', snapshot_at);

SELECT add_continuous_aggregate_policy('pickup_daily',
  start_offset => INTERVAL '7 days',
  end_offset => INTERVAL '1 hour',
  schedule_interval => INTERVAL '1 hour'
);
```

These serve the dashboard queries instantly without scanning raw data.

---

## Infrastructure Recommendation

| Scale | Instance | Storage | Monthly Cost (estimate) |
|---|---|---|---|
| 150 hotels (now) | Existing PG instance + TimescaleDB extension | ~10 GB effective | ~$0 incremental |
| 500 hotels | DO Managed DB, 4 vCPU / 16 GB RAM | ~60 GB effective | ~$100-150/mo |
| 1,000 hotels | DO Managed DB, 8 vCPU / 32 GB RAM | ~180 GB effective | ~$200-400/mo |
| 1,000 hotels, 7yr | DO Managed DB, 8 vCPU / 32 GB RAM + S3 cold tier | ~1 TB effective | ~$300-500/mo |

TimescaleDB is available as an extension on most managed PostgreSQL providers (including Digital Ocean). No separate infrastructure needed.
