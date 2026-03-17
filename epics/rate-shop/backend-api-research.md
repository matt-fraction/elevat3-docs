# Rate Shop — Backend API Research

Research into OTA APIs for building the rate-shop backend. Elevat3 is building its own rate-shopping product (competing with Lighthouse/OTA Insight), so we aggregate rates directly from each OTA rather than using a third-party aggregator.

This document evaluates each OTA API for its ability to provide competitor rate data for the rate-shop feature.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Booking.com Demand API](#bookingcom-demand-api)
- [Expedia RAPID API](#expedia-rapid-api)
- [Priceline Partner Solutions API](#priceline-partner-solutions-api)
- [Brand.com / Direct Channels](#brandcom--direct-channels) *(pending research)*

---

## Architecture Overview

All OTA integrations follow the same pattern:

```
┌─────────────┐     ┌──────────────────┐     ┌──────────────────────┐
│   React UI  │────▶│  elevat3-api     │────▶│  Rate Shop Worker    │
│  (existing) │     │  GET /rateshop   │     │  (cron poller)       │
└─────────────┘     └──────────────────┘     └──────────┬───────────┘
                           │                            │
                    ┌──────▼──────┐          ┌──────────▼───────────┐
                    │  PostgreSQL │          │  Channel Adapters    │
                    │  - snapshots│          │  ├─ BookingAdapter   │
                    │  - comp sets│          │  ├─ ExpediaAdapter   │
                    │  - history  │          │  ├─ PricelineAdapter │
                    └─────────────┘          │  └─ BrandAdapter     │
                                             └──────────────────────┘
```

**Key design principles:**

1. **Channel adapter pattern** — Each OTA implements a common interface: `fetchRates(propertyIds, checkin, checkout, guests) → NormalizedRate[]`
2. **Normalized rate schema** — All adapters output the same shape regardless of source OTA, matching the mock data structure already in the UI
3. **Snapshot pipeline** — A cron worker polls rates on a schedule (default: every 4–6 hours) and stores snapshots in PostgreSQL. The UI reads cached data, never calls OTA APIs directly.
4. **Comp-set management** — Each Elevat3 property has a comp set with per-channel property ID mappings (e.g., Booking.com ID 10004, Expedia ID 98765)

**Normalized rate output per adapter:**

```js
{
  channelId: "booking",           // which OTA
  propertyId: 10004,              // OTA-specific property ID
  checkin: "2026-03-16",
  checkout: "2026-03-17",
  guests: 2,
  rates: [
    {
      roomType: "Standard Queen Room",
      ratePlanName: "Non-refundable",
      totalPrice: 109.00,
      currency: "USD",
      taxes: 12.50,
      fees: 3.00,
      netPrice: 93.50,            // if available
      soldOut: false,
      losRestriction: null,
      mealPlan: null,
      cancellationPolicy: "non_refundable",
    },
    // ... more room types / rate plans
  ],
  fetchedAt: "2026-03-16T10:30:00Z",
}
```

---

## Booking.com Demand API

**Status:** Research complete
**API Version:** 3.2 (latest, live)
**Docs:** https://developers.booking.com/demand/docs
**Base URL (prod):** `https://demandapi.booking.com/3.2`
**Base URL (sandbox):** `https://demandapi-sandbox.booking.com/3.2`

### Access Requirements

- Must be a registered **Booking.com Managed Affiliate Partner**
- Requires a signed contract via a Booking.com Account Manager
- Credentials obtained through **Partner Centre**:
  - **API key token** (used as Bearer token)
  - **X-Affiliate-Id** (integer, passed as header)
- Not a self-serve signup — requires business relationship
- No sandbox-specific keys; same credentials work for both environments

### Authentication

```
POST /accommodations/availability
Authorization: Bearer <API_KEY_TOKEN>
X-Affiliate-Id: <AFFILIATE_ID>
Content-Type: application/json
```

### Relevant Endpoints

#### `POST /accommodations/search`

Finds properties with availability matching search criteria. Returns the **best available price** per property.

**Key request params:**
| Param | Type | Required | Notes |
|---|---|---|---|
| `checkin` | string (date) | Yes | yyyy-mm-dd, up to 500 days out |
| `checkout` | string (date) | Yes | 1–90 days after checkin, up to 500 days out |
| `guests.number_of_adults` | integer | Yes | ≥ 1 |
| `guests.number_of_rooms` | integer | Yes | ≥ 1 |
| `guests.children` | int[] | No | Array of children ages |
| `guests.allocation` | object[] | No | Exact room-level guest allocation |
| `accommodations` | int[] | No | Specific property IDs (max 100) |
| `city` / `country` / `region` / `coordinates` | various | No | At least one location param OR `accommodations` required |
| `currency` | string | No | ISO 4217 (e.g., "USD") |
| `extras` | string[] | No | `"extra_charges"`, `"products"` |
| `filters` | object | No | 13 filter properties available |
| `rows` | integer | No | 10–100, multiples of 10 |
| `page` | string | No | Pagination token from `next_page` |
| `booker.country` | string | Yes | ISO2 country code |
| `booker.platform` | string | Yes | `"android"`, `"desktop"`, `"ios"`, `"mobile"`, `"tablet"` |

**Response:** Array of `AccommodationsSearchDataOutput` with 7 properties per result (property ID, name, pricing summary, etc.)

**Rate-shop usage:** Good for initial discovery — find which properties exist in an area. Less useful for ongoing rate checks since it returns only the best price, not all room types.

#### `POST /accommodations/availability` ⭐ Primary endpoint for rate-shop

Real-time availability, prices, and charges for up to **50 property IDs**.

**Key request params:**
| Param | Type | Required | Notes |
|---|---|---|---|
| `accommodations` | int[] | Yes | Up to 50 property IDs |
| `checkin` | string (date) | Yes | yyyy-mm-dd |
| `checkout` | string (date) | Yes | Must be after checkin |
| `guests.number_of_adults` | integer | Yes | ≥ 1 |
| `guests.number_of_rooms` | integer | Yes | ≥ 1 |
| `guests.children` | int[] | No | Array of ages |
| `booker.country` | string | Yes | ISO2 |
| `booker.platform` | string | Yes | Platform enum |
| `extras` | string[] | No | `"extra_charges"` for tax/fee breakdown |
| `filters` | object | No | 3 filter properties |

**Response:** Array of `AccommodationsAvailabilityDataOutput` with 6 properties per result — includes product-level pricing (multiple room types and rate plans per property).

**Rate-shop usage:** This is the primary endpoint. Query competitor property IDs with specific dates/guests to get rate data. Each call returns all available products per property.

#### `POST /accommodations/details`

Static property info — name, address, photos, facilities, room details. Max 100 IDs per request.

**Rate-shop usage:** One-time fetch when setting up comp sets. Cache locally. Use `accommodations/details/changes` to detect updates (checks last 24 hours).

#### `POST /accommodations/chains`

Returns chain/brand mappings (e.g., "Radisson Hotel Group" → "Radisson Blu", "Park Inn").

**Rate-shop usage:** Useful for displaying brand logos/names in the UI comp set.

### Rate Limits

- **Sandbox:** 50 requests per minute
- **Production:** Contractual — not publicly documented, negotiated with Account Manager

### Sandbox Environment

6 test properties available:

| Sandbox ID | Name | Location | Testing Scenario |
|---|---|---|---|
| 10507360 | Demand API Sandbox Hotel Orion | Amsterdam, NL | Multiple rate plans, meals, cancellation policies |
| 12337 | Apartment in Cefalú | Cefalú, IT | Meal plan & cancellation testing |
| 42709 | Test Otel Istanbul | Istanbul, TR | Tax breakdowns, prepayment flows |
| 3427703 | Ray's Lyon Property | Lyon, FR | Low-availability, mixed refund policies |
| 4462291 | Demand API Test Hotel | Leiden, NL | Multi-room bookings |
| 476508 | "Home" Apartment | Vincennes, FR | Minimum stay restrictions |

**Important:** Sandbox property IDs must NOT be used against the production URL (returns errors).

### Fit Assessment for Rate-Shop

#### What maps well to our needs

| Requirement | Booking.com Support | Notes |
|---|---|---|
| Competitor rates by date | ✅ `/availability` with specific property IDs | Up to 50 properties per call |
| Guest count variants | ✅ `guests.number_of_adults`, `children` | Direct param |
| LOS variants | ✅ Via `checkin`/`checkout` delta | No explicit LOS param — derive from date range |
| Room type breakdown | ✅ Multiple products returned per property | With `extras: ["products"]` |
| Tax/fee breakdown | ✅ With `extras: ["extra_charges"]` | Separates taxes, fees, base price |
| Currency control | ✅ `currency` param | ISO 4217 |
| 365-day forward look | ✅ Up to 500 days out | Exceeds our requirement |
| Sandbox for dev | ✅ 6 test properties | Same auth, different base URL |

#### Gaps and limitations

| Gap | Impact | Mitigation |
|---|---|---|
| **Booking.com rates only** | Cannot show Expedia/Priceline/Brand.com rates | Need separate integrations per channel |
| **No historical data** | API is real-time only — no rate evolution endpoint | Must build snapshot pipeline: poll on cron, store in PostgreSQL |
| **No rate-shop endpoint** | Must assemble rate-shop from availability calls | One call per date × comp set = ~30 calls for a month view |
| **Rate limits are tight** | 50 req/min sandbox; production TBD | Server-side caching mandatory; cannot call on every page load |
| **Affiliate onboarding** | Requires signed contract, not self-serve | Business development dependency — needs Account Manager |
| **LOS = separate calls** | Each LOS variant requires a different checkin/checkout pair | Budget API calls carefully; default to LOS=1 and fetch others on demand |
| **No "sold out" signal in search** | Must infer from empty availability response | Check if property returns zero products |
| **Booker context required** | Must pass `booker.country` and `booker.platform` | Rates may vary by booker country — standardize on a consistent booker profile for fair comparison |

#### API call budget estimate

For one property's comp set (6 competitors + self = 7 properties), one month:

| Scenario | Calls | Notes |
|---|---|---|
| 30 days × 1 LOS | 30 | One `/availability` call per day (all 7 props fit in one call) |
| 30 days × 3 LOS variants | 90 | 3 calls per day |
| 30 days × 3 LOS × 4 guest configs | 360 | Likely too many — fetch on demand |
| **Recommended default** | **30–90** | LOS=1 always, LOS=2 and LOS=5 on demand |

At 50 req/min sandbox limit, a single month refresh takes ~1–2 minutes. Production throughput TBD.

For 100 properties × 30 days = 3,000 calls per refresh cycle. At even 200 req/min production, that's 15 minutes per full refresh — manageable with a worker queue.

### Integration Notes

- All endpoints use **HTTPS POST** (not GET)
- Responses are JSON
- Pagination via `next_page` token in metadata
- Property IDs are integers (not strings)
- `booker.platform` affects pricing — use `"desktop"` as the standard for rate comparison fairness
- `booker.country` affects tax display — standardize on the property's country for consistency

---

## Expedia RAPID API

**Status:** Research complete
**Docs:** https://developers.expediagroup.com/rapid/api/explorer
**Base URL (prod):** `https://api.ean.com/v3`
**Base URL (test):** `https://test.ean.com/v3`

### Access Requirements

- Must apply to become an **Expedia Group partner** — not self-serve
- Requires partner approval and a dedicated **business development manager**
- Credentials (API Key + Shared Secret) issued via the Expedia **Partner Portal**
- API keys start in **restricted development mode** until a site review is passed and production is approved
- Launch requirements differ by partner type (B2B standalone, B2C standalone, Vrbo)

### Authentication

**HMAC Signature Authentication** — more complex than Booking.com's Bearer token.

```
Authorization: EAN APIKey=yourAPIKey,Signature=sha512Hash,timestamp=yourUNIXTimestamp
```

Signature is generated by:
1. Concatenate: `APIKey + SharedSecret + UNIXTimestampInSeconds`
2. Hash with unsalted SHA-512
3. Timestamp validated within a 5-minute window (requires NTP-synced clock)

### Relevant Endpoints

#### `GET /properties/availability` ⭐ Primary endpoint for rate-shop

Returns rates on available room types for up to **250 properties** per request. Returns rate details including promos, refundability, cancellation penalties, and full price breakdown.

**Key request params:**
| Param | Type | Required | Notes |
|---|---|---|---|
| `property_id` | string[] | Yes | **1–250 property IDs** per request |
| `checkin` | string (date) | Yes | Up to **365 days** out (some partners: 500) |
| `checkout` | string (date) | Yes | Max stay: **28 nights** (365 for vacation rentals) |
| `occupancy` | string[] | Yes | Format: `numberOfAdults[-childAge1,childAge2]`. Up to **8 rooms** |
| `currency` | string | Yes | ISO 4217 |
| `country_code` | string | Yes | Traveler's POS country (ISO 3166-1 alpha-2) |
| `language` | string | Yes | BCP47 (e.g., `en-US`) |
| `rate_plan_count` | number | Yes | Rate plans per property (1–250) |
| `sales_channel` | string | Yes | `website`, `agent_tool`, `mobile_app`, `mobile_web`, `meta`, `cache` |
| `sales_environment` | string | Yes | `hotel_package`, `hotel_only`, `loyalty` |
| `filter` | string[] | No | `refundable`, `expedia_collect`, `property_collect`, `loyalty`, `deal` |
| `amenity_category` | string[] | No | e.g., `free_breakfast`, `swimming_pool` |
| `travel_purpose` | string | No | `leisure` or `business` |
| `include` | string[] | No | `unavailable_reason`, `rooms.rates.marketing_fee_incentives`, etc. |

**Response structure:**

Array of Property objects, each containing:

- `property_id`, `status` (`available` / `partially_unavailable`), `score`
- `rooms[]` — each with `id`, `room_name`, `rates[]`
- Each **rate** includes:
  - `id`, `status`, `available_rooms` (count of remaining rooms)
  - `refundable` (boolean), `current_refundability`
  - `merchant_of_record` (`expedia` or `property`)
  - `bed_groups` — bed type/size/quantity
  - `cancel_penalties` — array with `currency`, `start`, `end`, `amount`, `nights`
  - `promotions` — value-adds and deals
  - `occupancy_pricing` keyed by occupancy string:
    - **`nightly`** — array of per-night charges, each with `type` (`base_rate`, `tax_and_service_fee`, `property_fee`, `sales_tax`, etc.), `value`, `currency`
    - **`totals`** — aggregates in both `billable_currency` and `request_currency`:
      - `inclusive` (total with taxes/fees)
      - `exclusive` (base rate only)
      - `property_inclusive` (all fees including property-collected)
      - `strikethrough` (pre-discount)
      - `marketing_fee` (commission)
      - `property_fees` (resort fees, mandatory fees/taxes)
    - **`fees`** — `mandatory_fee`, `resort_fee`, `mandatory_tax` breakdowns

#### `GET /properties/content`

Static property data (name, address, star rating, images, amenities, rooms). Supports **1–250 property IDs** per request.

#### `GET /properties/{property_id}/rooms/{room_id}/rates/{rate_id}`

**Price Check** — confirms price validity before booking. Returns `MATCHED` or updated price.

### Rate Limits

Rate limits are calculated based on **Load = properties × rooms × nights** per request.

**Response headers provided:**
| Header | Description |
|---|---|
| `Rate-Limit-Day-Remaining` | Remaining daily capacity (percentage) |
| `Rate-Limit-Day-Reset` | Timestamp when daily capacity resets |
| `Rate-Limit-Minute-Remaining` | Remaining per-minute capacity (percentage) |
| `Rate-Limit-Minute-Reset` | Timestamp when per-minute capacity resets |
| `Rate-Limit-Reduction-Status` | `inactive` or `active` (minute limit reduced) |

**Key behavior:**
- When daily limit is exhausted, per-minute limit is **reduced by 80%**
- Returns HTTP 429 when exceeded
- **No specific numeric limits published** — they are partner-specific based on traffic-to-revenue ratio
- Recalculated monthly (~3 month lookback)
- New partners get a generous initial allowance for 3 months
- Temporary increases available through Partner Connect representative

**⚠️ Critical concern for rate-shop:** Limits are tied to **revenue ratio**. A rate-shop use case (high query volume, zero bookings through Expedia) would result in an unfavorable ratio and progressively tighter limits.

### Sandbox / Test Environment

- Test endpoint: `https://test.ean.com/v3`
- Bookings against test endpoint do NOT result in real reservations or charges
- `Test` header controls response behavior: `standard`, `service_unavailable`, `unknown_internal_error`, `no_availability`, `forbidden`

### Fit Assessment for Rate-Shop

#### What maps well to our needs

| Requirement | Expedia Support | Notes |
|---|---|---|
| Competitor rates by date | ✅ `/properties/availability` | **250 properties per call** — best batch size of all three OTAs |
| Guest count variants | ✅ `occupancy` param with age-level detail | Up to 8 rooms per request |
| LOS variants | ✅ Via `checkin`/`checkout` delta | Max 28 nights per query |
| Room type breakdown | ✅ Multiple rooms + rates per property | Includes bed groups, amenities |
| Tax/fee breakdown | ✅ Nightly charge-level breakdown | `base_rate`, `tax_and_service_fee`, `property_fee`, `sales_tax` per night |
| Nightly rate breakdown | ✅ Per-night pricing arrays | Better granularity than Booking.com |
| Currency control | ✅ `currency` param | Plus `billable_currency` conversion |
| Cancellation details | ✅ `cancel_penalties` with date windows | More structured than Booking.com |
| Available rooms count | ✅ `available_rooms` field | Useful for demand signals |
| Forward availability | ✅ 365 days (some partners 500) | Meets requirement |
| Sandbox | ✅ Full test environment | Multiple test modes |

#### Gaps and limitations

| Gap | Impact | Mitigation |
|---|---|---|
| **Expedia rates only** | Single channel | Combine with other adapters |
| **No historical data** | Real-time only | Same snapshot pipeline as Booking.com |
| **Revenue-linked rate limits** | Rate-shop = high volume, zero revenue → limits will tighten | Negotiate specific rate-shop terms in partner agreement; use `sales_channel=cache` |
| **HMAC auth complexity** | More implementation effort than simple Bearer token | One-time setup; code samples available in multiple languages |
| **Partner onboarding** | Requires approval + site review for production | Start process early |
| **Terms of use risk** | Pure rate-shopping without booking intent may violate terms | Must clarify with Expedia during partner negotiations |
| **LOS max 28 nights** | Can't query ultra-long stays in one call | Acceptable — rate-shop rarely needs >7 night LOS |

#### API call budget estimate

For one property's comp set (7 properties), one month:

| Scenario | Calls | Notes |
|---|---|---|
| 30 days × 1 LOS | **30** | All 7 props fit in one call (250 max) |
| 30 days × 3 LOS | **90** | Still one call per date per LOS |
| **Recommended** | **30–90** | Same as Booking.com |

**Key advantage:** 250 properties per call means you could batch **~35 comp sets** into a single API call (35 × 7 = 245 properties). For 150 hotels, that's ~5 calls per date instead of 150. This dramatically reduces total call volume compared to Booking.com's 50-property limit.

### Integration Notes

- All endpoints use **HTTPS GET** (not POST like Booking.com)
- Responses must accept `gzip` encoding
- Property IDs are strings (not integers like Booking.com)
- `sales_channel=cache` may be appropriate for rate-shop polling — discuss with Expedia
- `include=unavailable_reason` useful for understanding why a property shows no availability
- Response includes `links.price_check` with tokenized URLs that expire — not relevant for rate-shop (no booking flow)

---

## Priceline Partner Solutions API

**Status:** Research complete
**Docs:** https://docs.pricelinepartnersolutions.com/
**Base URL (prod):** `https://api.rezserver.com/api/hotel/`
**Base URL (sandbox):** `https://api-sandbox.rezserver.com/api/hotel/`

### Access Requirements

- Must apply via "Become a Partner" form at pricelinepartnersolutions.com
- Application asks for: company details, website URL, daily booking volume, estimated annual volume (USD), target markets, distribution channels
- Credentials (`refid` + `api_key`) assigned after partner agreement
- Certain features require activation by Account Manager (mobile rates, member deals, POS-based pricing)
- Not self-serve — requires partner relationship

### Authentication

**Simple query parameter auth** — the simplest of the three OTAs.

```
GET /api/hotel/getExpress.Availability?refid=YOUR_REFID&api_key=YOUR_API_KEY&...
```

No signatures, no Bearer tokens — just `refid` and `api_key` as query params on every request.

### Relevant Endpoints

#### `GET /api/hotel/getExpress.Availability` ⭐ Best rate per property

Returns a **single best rate per property** — optimized for search-results display. Faster than Express.Results.

**Key request params:**
| Param | Type | Required | Notes |
|---|---|---|---|
| `check_in` | date | Yes | YYYY-MM-DD or MM/DD/YYYY |
| `check_out` | date | Yes | YYYY-MM-DD or MM/DD/YYYY |
| `refid` | string | Yes | Partner reference ID |
| `api_key` | string | Yes | API key |
| `format` | string | Yes | `json2` recommended |
| `hotel_ids` | string | Conditional | Comma-separated PPN hotel IDs |
| `city_id` | integer | Conditional | PPN city ID (alternative to hotel_ids) |
| `airport_code` | string | Conditional | Alternative to hotel_ids |
| `latitude` / `longitude` | float | Conditional | Geo search with `radius` (default 25mi) |
| `adults` | integer | No | Default 2 (1–36 total occupants) |
| `children` | integer | No | Default 0 |
| `rooms` | integer | No | Default 1 (1–9, max 4 per room) |
| `currency` | string | No | ISO 4217, default USD |
| `customer_nationality` | string | No | ISO2 for POS-based regional pricing |
| `inventory_types` | string | No | Filter by source: `AGD` (Agoda), `BKG` (Booking.com), `PCLN` (Priceline) |
| `distribution_types` | string | No | `PUBLIC`, `PRIVATE`, `FLEXIBLE_BENCHMARK` |
| `free_cancellation` | boolean | No | Filter for free-cancel rates only |
| `limit` | number | No | Limit number of hotels returned |
| `sort_by` | string | No | `gs`, `sr`, `lp`, `hp`, `ds`, `mp` |

#### `GET /api/hotel/getExpress.Results` — All rates per property

Returns **multiple rates from multiple properties** — all room types and rate plans. Better for rate-shop depth but slower.

Same params as Express.Availability, plus:
| Param | Type | Notes |
|---|---|---|
| `rate_limit` | integer | Limit rates per hotel |

#### `GET /api/hotel/getExpress.MultiContract`

Drill-down into a single property for all confirmed rates. Takes a `ppn_bundle` token from Express.Results.

#### Content Download APIs

- `getBOF2.Downloads.Hotel.Hotels` — Full hotel catalog in batches of 5,000 with `resume_key` pagination
- `getBOF2.Downloads.Hotel.Cities` — City IDs for city-based searches
- `getBOF2.Downloads.Hotel.Rooms` — Room-level static content (title, description, bedding, photos, amenities)

### Response Format (Rate Data)

**Hotel-level:** Hotel ID, name, star rating, location, guest score

**Room-level:** Room ID, title, description, square footage, bedding data (bed types + counts), photos

**Rate-level (per room):**
- `source`, `rate_type`, `commission_type` (NET or COMMISSION)
- `distribution_type` (PUBLIC, PRIVATE, FLEXIBLE_BENCHMARK)
- `payment_type` (PREPAID or POSTPAID)
- `board_type` (NONE, BREAKFAST, ALL_INCLUSIVE)
- `inventory_type` — **AGD, BKG, or PCLN** (reveals which underlying OTA supplies the rate)
- `program_types` — MOBILE_EXCLUSIVE, MEMBER_DEALS, etc.
- `available_rooms` — rooms remaining at this rate
- `refund_type` — FULL, PARTIAL, NONE
- `cancellation_details` — array of cancellation windows with dates, penalty nights, refund amounts

**Price breakdown (three currency variants: baseline USD, source currency, display currency):**
- `*_price` — per room/night, no taxes
- `*_sub_total` — base price all rooms/nights
- `*_taxes` — tax amount
- `*_property_fee` — prepaid property fees
- `*_processing_fee` — processing fees
- `*_total` — total at booking
- `display_all_in_total` — grand total including all prepaid + postpaid
- `night_price_data` — **array of per-night prices**
- `mandatory_fee_details` — detailed fee/tax breakdown with type, name, description, amounts
- `benchmark_price_details` — savings percentage vs. retail benchmark

### Rate Limits

**Not publicly documented.** Presumably set per-partner during onboarding. Must confirm with Account Manager.

**API timeouts documented:**
- Search endpoints: ~60 second suggested timeout
- Booking endpoints: avg 18.9s, 95th percentile 27.8s, max 180s

### Sandbox / Test Environment

- Full sandbox at `https://api-sandbox.rezserver.com/api/hotel/`
- Uses same credentials (`refid` + `api_key`)
- Sandbox bookings tracked separately in Sales API

### Fit Assessment for Rate-Shop

#### What maps well to our needs

| Requirement | Priceline Support | Notes |
|---|---|---|
| Competitor rates by date | ✅ Express.Availability + Express.Results | Best rate or all rates per property |
| Guest count variants | ✅ `adults`, `children`, `rooms` | Simple integer params |
| Room type breakdown | ✅ Express.Results returns all room types | With bedding, photos, amenities |
| Tax/fee breakdown | ✅ Full breakdown with mandatory fee details | Three currency variants |
| Nightly rate breakdown | ✅ `night_price_data` array | Per-night granularity |
| Currency control | ✅ `currency` param | Default USD |
| Cancellation details | ✅ Structured cancellation windows | Dates, penalties, refund amounts |
| Board type | ✅ `board_type` field | NONE, BREAKFAST, ALL_INCLUSIVE |
| City-wide search | ✅ `city_id` returns all hotels in a city | Good for market-level scans |
| Inventory source visibility | ✅ `inventory_type` shows AGD/BKG/PCLN | Reveals underlying OTA source |
| Sandbox | ✅ Full sandbox environment | Same credentials |

#### Gaps and limitations

| Gap | Impact | Mitigation |
|---|---|---|
| **Rate limits undocumented** | Cannot estimate call budget feasibility | Must negotiate during partner onboarding |
| **Forward availability undocumented** | Unknown max search window | Must test/confirm — likely 12–18 months |
| **Max hotel_ids undocumented** | Unknown batch size limit | May hit URL length constraints; test empirically |
| **No historical data** | Real-time only | Same snapshot pipeline |
| **Partner onboarding required** | Not self-serve | Third partner agreement to negotiate |
| **Terms of use risk** | Rate-shopping without booking intent may violate terms | Same concern as Expedia — clarify during partner negotiations |
| **Aggregated OTA rates, not direct** | Shows Priceline's supply pricing, not hotel's own BAR | Acceptable — this IS the Priceline channel rate |

#### Unique advantages

1. **Multi-source inventory:** `inventory_type` field reveals whether a rate comes from Priceline, Booking.com, or Agoda. This provides cross-OTA visibility from a single API.
2. **City-wide search:** `city_id` search returns all available hotels in a city in one call — excellent for initial market scans and comp-set discovery.
3. **Simplest auth:** Just query params — no HMAC signatures or Bearer tokens.
4. **Benchmark pricing:** `benchmark_price_details.saving_percentage` shows how a rate compares to retail — useful competitive intelligence.
5. **Two search tiers:** Express.Availability (fast, best-rate-only) for bulk polling; Express.Results (slower, all rates) for deep dives.

### Integration Notes

- All endpoints use **HTTPS GET** with query parameters
- Property IDs are PPN-specific (need mapping from Booking.com/Expedia IDs)
- `inventory_types=PCLN` to isolate Priceline-only rates (exclude BKG/AGD pass-through)
- `distribution_types=PUBLIC` for standard publicly available rates
- Bulk hotel catalog download available via `getBOF2.Downloads.Hotel.Hotels` (batches of 5,000)
- `format=json2` for modern JSON response format

---

## Brand.com / Direct Channels

**Status:** Pending research

*(To be filled in after API evaluation — covers Marriott.com, Hilton.com, IHG, Choice, Wyndham direct booking APIs or scraping alternatives)*

---

## Cross-Channel Comparison

| Criteria | Booking.com | Expedia | Priceline | Brand.com |
|---|---|---|---|---|
| API available? | ✅ Demand API v3.2 | ✅ RAPID API v3 | ✅ PPN Express API | ? |
| Auth model | Bearer token + Affiliate ID | HMAC SHA-512 signature | Query param (refid + api_key) | ? |
| Auth complexity | Simple | Complex (timestamp + hash) | Simplest | ? |
| HTTP method | POST | GET | GET | ? |
| Rate data granularity | Room type + rate plan | Room + rate + nightly breakdown | Room + rate + nightly breakdown | ? |
| Max properties per call | 50 | **250** | Undocumented | ? |
| Rate limits | 50/min sandbox, TBD prod | Revenue-linked (undisclosed) | Undocumented | ? |
| Rate limit concern | Tight but known | High volume + zero revenue = bad ratio | Unknown | ? |
| Historical rates | ❌ Real-time only | ❌ Real-time only | ❌ Real-time only | ? |
| Nightly breakdown | ❌ Total only | ✅ Per-night charges | ✅ `night_price_data` | ? |
| Tax/fee detail | ✅ With extras param | ✅ Charge-type-level | ✅ Mandatory fee details | ? |
| Cancellation data | Basic | ✅ Date windows + penalties | ✅ Date windows + refund amounts | ? |
| Available rooms count | ❌ | ✅ `available_rooms` | ✅ `available_rooms` | ? |
| Board/meal type | ❌ | ✅ Via amenity categories | ✅ `board_type` field | ? |
| Sandbox | ✅ 6 test properties | ✅ Full test endpoint | ✅ Full sandbox | ? |
| Onboarding | Contract required | Contract + site review | Contract required | ? |
| Forward availability | 500 days | 365 days (some: 500) | Undocumented | ? |
| Max LOS per query | 90 nights | 28 nights | Undocumented | ? |
| Cross-OTA visibility | ❌ Booking.com only | ❌ Expedia only | ✅ Shows AGD/BKG/PCLN source | ? |
| City-wide search | ✅ Via city param | ✅ Via geography | ✅ Via city_id (all hotels) | ? |
| Bulk content download | ❌ | ✅ Property catalog file | ✅ 5,000/batch with pagination | ? |

### Key Takeaways

1. **Start with Booking.com** — simplest auth, well-documented, largest global OTA. Good first adapter to build patterns against.

2. **Expedia is the most feature-rich** — best batch size (250 props), nightly breakdowns, available room counts, structured cancellation data. But revenue-linked rate limits are the biggest risk for a pure rate-shop use case.

3. **Priceline is uniquely valuable** — the `inventory_type` field reveals whether a rate comes from Priceline, Booking.com, or Agoda. A single Priceline integration potentially gives visibility into 3 OTA channels. Also has the simplest auth model.

4. **All three require partner agreements** — none are self-serve. Start the business development conversations early, in parallel.

5. **None provide historical data** — the snapshot pipeline (cron polling → PostgreSQL) is mandatory infrastructure regardless of which OTAs are integrated.

6. **Terms of use is the elephant in the room** — all three APIs are designed for search-to-book flows. Pure rate-shopping (high query volume, zero bookings) likely violates standard partner terms. This must be explicitly negotiated in each partner agreement. Lighthouse/OTA Insight have these agreements — it's doable, but it's a business negotiation, not a technical problem.

### Recommended Integration Order

1. **Booking.com** — first, to prove the architecture and ship the feature with one live channel
2. **Priceline** — second, for the cross-OTA visibility bonus (BKG + AGD + PCLN in one API)
3. **Expedia** — third, for the richest data and largest US inventory
4. **Brand.com** — last, as direct channel APIs are likely the most complex (per-brand integration)
