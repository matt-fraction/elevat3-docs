# Reservation Activity Data — API Research

Research into PMS APIs for ingesting reservation activity data. The goal is to replace manual email-based report ingestion with direct API integrations where available, starting with HotelKey.

Per the requirements doc, Elevat3 needs to ingest reservation activity across 15–17 different brand/PMS formats. This document evaluates each PMS API as a potential data source.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [HotelKey Datastream API](#hotelkey-datastream-api)
- [Other PMS / Brand Systems](#other-pms--brand-systems) *(pending research)*

---

## Architecture Overview

Reservation activity data flows into Elevat3 via two patterns, depending on the PMS:

```
Pattern A: Webhook / Push (preferred)          Pattern B: File Ingestion (fallback)
┌──────────┐    webhook     ┌─────────────┐   ┌──────────────┐   ETL    ┌─────────────┐
│  HotelKey│───────────────▶│  elevat3-api │   │  Email/SFTP  │────────▶│  elevat3-api │
│  PMS     │  real-time     │  /webhooks   │   │  Excel/CSV   │  parse  │  /ingest     │
└──────────┘                └──────┬───────┘   └──────────────┘         └──────┬───────┘
                                   │                                           │
                            ┌──────▼───────┐                            ┌──────▼───────┐
                            │  PostgreSQL  │                            │  PostgreSQL  │
                            │  reservation │                            │  reservation │
                            │  _activity   │                            │  _activity   │
                            └──────────────┘                            └──────────────┘
```

**Key design principles:**

1. **Normalized reservation schema** — All sources (API or file) normalize into the same database table, regardless of origin PMS
2. **Single record per reservation** — One row per confirmation number, updated with current status (booked vs. cancelled with timestamp), not a full event log
3. **Intraday capability** — For API-integrated PMS systems (like HotelKey), store multiple timestamped snapshots per day to enable intraday pickup tracking
4. **7-year retention** — Plan for ~500M records at scale (2,000 hotels × 7 years × ~50–100 events/day)

**Target reservation record schema (normalized across all sources):**

```js
{
  propertyId: "CAB92",                    // Elevat3 property ID
  pmsSource: "hotelkey",                  // which PMS the data came from
  confirmationNo: "HK-12345678",          // PMS confirmation number
  externalReferenceId: "BDC-98765",       // OTA/external booking reference
  bookingDate: "2026-03-10",
  bookingTime: "14:30:00",
  bookingStatus: "booked",                // booked | checked_in | checked_out | cancelled | no_show
  cancellationDate: null,
  cancellationNo: null,
  checkInDate: "2026-04-15",
  checkOutDate: "2026-04-17",
  nightCount: 2,
  roomType: "Standard King",
  roomTypeCode: "SK",
  roomNumber: "204",
  adultCount: 2,
  childCount: 0,
  guestFirstName: "John",
  guestLastName: "Smith",
  companyCode: "CORP01",
  companyName: "Acme Corp",
  marketSegment: "Corporate",
  marketCode: "CORP",
  rateCode: "BAR",
  ratePlanName: "Best Available Rate",
  source: "Booking.com",                  // booking channel
  subSource: "BDC_MOBILE",
  dailyRates: [                           // per-night breakdown
    { date: "2026-04-15", amount: 129.00, taxes: 15.48, currency: "USD" },
    { date: "2026-04-16", amount: 139.00, taxes: 16.68, currency: "USD" },
  ],
  totalRevenue: 268.00,
  totalTaxes: 32.16,
  commissionAmount: 40.20,
  promoCode: null,
  guaranteeMethod: "credit_card",
  ingestedAt: "2026-03-10T14:35:00Z",     // when Elevat3 received this record
}
```

---

## HotelKey Datastream API

**Status:** Research complete
**Docs:** https://hk-data.hotelkeyapp.com/
**PMS Core Docs:** https://hkpms-docs.hotelkeyapp.com/
**API Type:** Postman-published documentation

### Overview

HotelKey (HK) is a cloud-based PMS platform. Its **Datastream API** provides real-time event streaming for reservation activity, group blocks, housekeeping, maintenance, statistics, and more. It also has an **RMS Workflow** with endpoints for reading and updating pricing.

### Delivery Models

HK supports two integration patterns:

#### Push Model (Webhooks) — Recommended

HK sends event payloads to an Elevat3-provided webhook URL whenever qualifying events occur in the PMS.

- **Elevat3 provides:** Webhook URL + authentication details
- **HK configures:** Event routing to Elevat3's URL (on-demand configuration by HK team)
- **Delivery:** Real-time, as events occur
- **Retry policy:** Automatic retries on delivery failure (details TBD with HK)
- **Acknowledgment:** Webhook must respond with HTTP 200 to confirm receipt
- **HTTP methods:** Supports both PUT and POST

**Auth options for the webhook:** HK supports BASIC auth, OAuth, API Keys, or custom authentication for the webhook URL. Elevat3 chooses which auth to use on their receiving endpoint.

**Example push payload:**
```json
{
  "property_id": "test596-7826-42da-a6f3-6f840a028ece",
  "property_code": "PT01",
  "type": "reservation",
  "reservation": {
    "id": "fb7f0877-1a0f-4496-9e87-b319916dtest"
    // ... full reservation payload (see fields below)
  }
}
```

#### Poll Model

Elevat3 actively queries HK for event data on a schedule.

- **Elevat3 calls:** HK endpoints periodically to pull events
- **Scheduling:** On Elevat3's own schedule (e.g., every 4 hours for intraday pickup)
- **Auth:** `hk-info` and `hk-token` headers on every request

### Supported Event Types

| Event Type | Real-Time Stream | Refresh Stream | Description |
|---|---|---|---|
| **Reservations** | ✅ | ✅ | Bookings, check-ins, check-outs, cancellations, no-shows, stay modifications |
| **Groups** | ✅ | ✅ | Group block creation, transactions, closures |
| **House Accounts** | ✅ | ✅ | House account events |
| **Housekeeping** | ✅ | ✅ | Room status changes |
| **Maintenance** | ✅ | ✅ | Maintenance work orders |
| **Statistics & Balances** | ✅ | ✅ | Property-level stats |
| **Property Info** | ✅ | ✅ | Property metadata changes |
| **Account Receivable** | ✅ | ✅ | AR events |
| **Direct Bill Invoice** | ✅ | ✅ | Direct billing events |
| **LDB Settlement** | ✅ | ✅ | Settlement events |
| **Advance Deposit** | ✅ | ✅ | Deposit events |

### Authentication

Header-based authentication on all API requests:

```
hk-info: {{hk-info}}
hk-token: {{hk-token}}
```

Credentials are provisioned by HotelKey during integration setup.

### Reservation Event Payload

**Qualifying events that trigger a reservation payload:**
- Reservation booked
- Reservation checked in
- Reservation checked out
- Reservation cancelled
- Reservation no-show
- Stay extension/reduction post-check-in

#### Header Fields

| Field | Type | Description |
|---|---|---|
| `id` | String (UUID) | Unique reservation ID in HK platform |
| `stream_id` | String | Name of the configured datastream |
| `property_id` | String (UUID) | Property UUID in HK platform |
| `property_code` | String (4–10 chars) | Property code in HK platform |
| `type` | String | Payload identifier — `"reservation"` for reservation events |
| `total_items` | Integer | Count of total payloads in refresh stream |
| `item_number` | Integer | Current payload number out of total_items |
| `timezone` | String | Property timezone |
| `time_zone_offset` | String | UTC offset |
| `business_date` | String | Property business date |

#### Reservation Detail Fields

| Field | Type | Description |
|---|---|---|
| `reservation_no` | String (8–10 chars) | Reservation confirmation number |
| `external_reference_id` | String | External/OTA booking reference |
| `booking_date` | String | Date reservation was created |
| `booking_time` | String | Time reservation was created |
| `booking_status` | String | Status: booked, checked-in, checked-out, cancelled, no-show |
| `check_in_date` | String | Expected check-in date |
| `check_out_date` | String | Expected check-out date |
| `actual_check_in` | String | Actual check-in timestamp (UTC) |
| `actual_check_out` | String | Actual check-out timestamp (UTC) |
| `actual_check_in_local` | String | Actual check-in in property local time |
| `actual_check_out_local` | String | Actual check-out in property local time |
| `cancellation_date` | String | Cancellation date (nullable) |
| `cancellation_no` | String | Cancellation number (nullable) |
| `room_number` | String | Assigned room number |
| `old_room_number` | String | Previous room number (if room move) |
| `room_count` | Integer | Number of rooms |
| `room_type` | String | Room type name |
| `room_type_id` | String (UUID) | Room type UUID |
| `rate_plan` | String | Rate plan name |
| `room_rate` | Double | Room rate amount |
| `adult_count` | Integer | Number of adults |
| `child_count` | Integer | Number of children |
| `source` | String | Booking source code |
| `source_name` | String | Booking source name (e.g., "Walk-in", "Booking.com") |
| `sub_source` | String | Booking sub-source code |
| `booking_sub_source` | String | Booking sub-source name |
| `market_segment` | String | Market segment name |
| `market_code` | String | Market segment code associated with the rate code |
| `company_code` | String | Company code |
| `company_name` | String | Company name |
| `promo_code` | String | Promo code |
| `voucher_number` | String | Voucher number |
| `guaranteed` | Boolean | Whether reservation is guaranteed |
| `guarantee_method_code` | String | Guarantee method code |
| `guarantee_method_name` | String | Guarantee method name |
| `tax_exempt` | Boolean | Tax exemption flag |
| `comments` | String | Reservation comments |
| `username` | String | User who last updated the reservation |
| `created_username` | String | User who created the reservation |
| `change_events` | Array | List of events/changes on this reservation |

#### Nightly Rate Breakdown Fields (per night in reservation)

| Field | Type | Description |
|---|---|---|
| `rate_date` | String (date) | Date the rate applies to |
| `rate_amount` | Double | Rate amount for this night (excluding taxes) |
| `original_rate_amount` | Double | Original rate amount (before adjustments) |
| `currency` | String | Currency code (e.g., USD) |
| `total_taxes` | Double | Total tax amount for this night |
| `commission_amount` | Double | Commission amount |
| `room_type_code` | String | Room type code for this night |
| `room_type_name` | String | Room type name for this night |

#### Payment Fields (per payment method)

| Field | Type | Description |
|---|---|---|
| `payment_method` | String | Payment method name |
| `masked_card_number` | String | Masked card number |
| `card_type` | String | Card type (Visa, Mastercard, Amex) |
| `expiry_date` | String | Card expiry date |
| `is_virtual_card` | Boolean | Whether this is a virtual card |
| `company_code` | String | Direct bill company code |
| `company_name` | String | Direct bill company name |

#### Guest Fields

| Field | Type | Description |
|---|---|---|
| `first_name` | String | Guest first name |
| `last_name` | String | Guest last name |
| Additional guest fields | Various | Address, email, phone, etc. |

#### Transaction/Folio Fields

| Field | Type | Description |
|---|---|---|
| `transactions_file` | URL | Downloadable link for full transaction array (when payload > 10 MB) |
| `amount` | Double | Transaction amount |

### RMS Workflow Endpoints (Bonus)

HK provides endpoints specifically designed for Revenue Management System integration:

#### `GET /v4/hotelbrand/properties/{property_id}/rate-codes/{ratePlanId}/derived-pricing-periods`

**Get Current Pricing** — Returns current rates per room type, per date, with per-person pricing.

**Response includes:**
- `room_type_id` — UUID of the room type
- `periods[]` — array of pricing periods, each with:
  - `start_date`, `end_date`
  - `derived` — whether pricing is derived from a parent rate
  - `prices[]` — per-date pricing with `price_1P` through `price_5P` (per-person pricing for 1–5 guests)

**Example response:**
```json
{
  "derived_pricing_periods": [{
    "room_type_id": "b76b95c9-6900-40b7-af15-055470afaf32",
    "periods": [{
      "start_date": "2023-01-27T00:00:00.000Z",
      "end_date": "2024-01-27T00:00:00.000Z",
      "derived": false,
      "prices": [{
        "date": "2023-01-27T00:00:00.000Z",
        "price_1P": 105,
        "price_2P": 105,
        "price_3P": 105,
        "price_4P": 105,
        "price_5P": 105
      }]
    }]
  }]
}
```

Returns up to **365 days** of pricing in a single call.

#### `POST /v4/hotelbrand/properties/{property_id}/calendar/rates/update`

**Update Pricing** — Push rate changes back to the PMS. This enables Elevat3 to eventually automate rate updates from the rate-shop feature.

**Request body:**
```json
[{
  "days_of_week": ["monday","tuesday","wednesday","thursday","friday","saturday","sunday"],
  "include_floating": true,
  "date_from": "2023-09-21T00:00:00Z",
  "date_to": "2023-09-21T00:00:00Z",
  "price_1P": 10.99,
  "room_type_id": "59468a30-d68b-4b25-937e-a03fb064b50e",
  "rate_code_id": "8d08abc8-f54f-44af-b5a7-694d908add05",
  "rate_code_name": "Best Available Rate",
  "rate_code_code": "BAR",
  "room_type_name": "Classic Queen Bed",
  "room_type_code": "CQB"
}]
```

### Fit Assessment for Reservation Activity

#### Requirements mapping

| Requirement | HK Support | Notes |
|---|---|---|
| Booking date/time | ✅ `booking_date`, `booking_time` | Direct fields |
| Confirmation number | ✅ `reservation_no` | 8–10 character string |
| Guest name | ✅ `first_name`, `last_name` | In guest data |
| Company | ✅ `company_code`, `company_name` | Direct fields |
| Arrival/departure dates | ✅ `check_in_date`, `check_out_date` | Plus actual check-in/out timestamps |
| Room type | ✅ `room_type`, `room_type_id`, `room_type_code` | Name, UUID, and code |
| Market segment | ✅ `market_segment`, `market_code` | Segment name + rate-code-level code |
| Rate code/plan | ✅ `rate_plan` | Rate plan name |
| Booking source/channel | ✅ `source`, `source_name`, `sub_source`, `booking_sub_source` | Multi-level source tracking |
| ADR/revenue | ✅ `rate_amount`, `original_rate_amount`, `total_taxes` | Per-night breakdown |
| Cancellation date | ✅ `cancellation_date`, `cancellation_no` | Nullable — only populated on cancel |
| Booking status | ✅ `booking_status` | booked, checked-in, checked-out, cancelled, no-show |
| Length of stay | ⚠️ Derived | Calculate from `check_in_date` / `check_out_date` |
| Booking window | ⚠️ Derived | Calculate from `booking_date` vs. `check_in_date` |
| Number of nights | ⚠️ Derived | Count entries in nightly rate breakdown |
| Guest origin/IP | ❌ Not available | Not in PMS data — would need OTA-level data |
| Commission | ✅ `commission_amount` | Per-night breakdown |

#### What makes HK ideal for intraday pickup

The **Push Model** (webhooks) is perfect for intraday pickup tracking:

1. HK pushes reservation events to Elevat3 in **real-time** as they occur
2. No polling delay — better than the 4-hour interval in the requirements
3. Each event includes full reservation state with timestamp
4. Elevat3 calculates pickup as delta: rooms at time T1 → rooms at time T2
5. Same webhook handles bookings AND cancellations — both event types that matter for revenue management

This is **significantly better than file-based ingestion** where you can only calculate pickup at whatever interval you pull reports.

#### Gaps and open questions

| Question | Impact | Who to ask |
|---|---|---|
| **Which Elevat3 properties use HotelKey?** | HK integration only works for HK-powered hotels. Other brands/PMS systems still need file ingestion. | Elevat3 team |
| **Historical data backfill** | Can we pull 7 years of historical reservation data via the Refresh Stream, or only forward from integration date? | HotelKey |
| **Rate limits** | What are the rate limits on Poll Model endpoints? | HotelKey |
| **Cost** | Is Datastream API access included in the PMS license, or a separate charge? | HotelKey |
| **Webhook reliability** | What's the retry policy? Max retries? Dead letter queue? | HotelKey |
| **Payload size** | For large transactions, data is offloaded to a downloadable file (`transactions_file` URL). How long are these URLs valid? | HotelKey |
| **Multi-property setup** | Is one webhook URL per property, or can a single webhook receive events for all properties? | HotelKey |
| **Group block detail** | Does the Group event payload include individual reservation-level data, or only block-level aggregates? | HotelKey |

### Integration Recommendations

1. **Start with Push Model** — Set up a webhook endpoint in elevat3-api to receive HK events. This gives real-time data with zero polling overhead.

2. **Use Refresh Stream for backfill** — The `total_items` / `item_number` fields suggest a paginated bulk export capability. Use this for initial historical data load.

3. **Store raw payloads temporarily** — Log the full HK payload to a raw events table before normalizing, for debugging and reprocessing.

4. **Normalize to common schema** — Transform HK fields to the Elevat3 reservation schema so the same downstream analytics work regardless of PMS source.

5. **RMS rate push is a future differentiator** — The `Update Pricing` endpoint means Elevat3 could close the loop: detect pickup → recommend rate change → push rate to PMS. This is a competitive advantage over Lighthouse (which is read-only).

---

## Other PMS / Brand Systems

**Status:** Pending research

Per the requirements doc, Elevat3 needs to support 15–17 different formats across major brands and independent hotel systems. For systems without APIs, the fallback is automated file ingestion (email parsing, SFTP, shared drive).

### Known systems to evaluate

| System | Type | Current Ingestion | API Available? |
|---|---|---|---|
| **HotelKey** | Cloud PMS | *(new — API above)* | ✅ Datastream API |
| **Marriott** | Brand | Manual Excel assembly | ? |
| **Hilton** | Brand | Manual pull ("yesterday forward" only) | ? |
| **IHG** | Brand | Email reports, manually assembled | ? |
| **Choice** | Brand | File-based | ? |
| **Best Western** | Brand | TBD | ? |
| **Wyndham** | Brand | TBD | ? |
| **Hyatt** | Brand | TBD | ? |
| ~6 independent PMS systems | Various | Various Excel formats | ? |

*(To be filled in as each system is evaluated)*
