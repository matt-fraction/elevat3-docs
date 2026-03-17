# Elevat3 Product Roadmap

> Consolidated from: Feb 2026 Requirements Summary, March 16 2026 Houston whiteboard sessions (parts 1 & 2), March 16 2026 meeting notes. Cross-referenced against existing research in `epics/`.

---

## Phase 2 — Foundation & Automation (Current Priority)

### Epic 1: Data Pipeline Stabilization & Automation
**Priority: CRITICAL — prerequisite for everything else**
**Existing docs:** `epics/str-costar/implementation-plan.md`

The current workflow is fragile and manual: analysts download brand reports, email them with specific subject lines, and scripts ingest them. Multiple known bugs and brittleness issues need to be resolved before scaling.

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 1.1 | Fix email subject line case sensitivity | Not started | Fails on lowercase letters, wrong dashes, extra spaces |
| 1.2 | Support both CSV and Excel ingestion | In progress | Choice downloads as CSV; automation currently converts to Excel |
| 1.3 | Create single reporting email alias | Not started | One email for all brand reports; change display name per brand |
| 1.4 | Fix STLY (Same Time Last Year) calculations | Not started | Needs to be calculated in system and added to xlsx exports |
| 1.5 | Fix data upload overwrite behavior | Not started | Uploads currently overwrite all data; should append/upsert only |
| 1.6 | Fix Marriott feed changes | Not started | New format needs to be handled |
| 1.7 | Add IHG brand ingestion | Not started | New brand to add to portal |
| 1.8 | Automate Hilton report ingestion | Not started | Currently pulled manually; only sends "yesterday forward" |
| 1.9 | Automate Choice report ingestion | Not started | **Deadline: finalize by April 1, 2026** (per Nilesh) |
| 1.10 | Automate Marriott report ingestion | Not started | **Deadline: finalize by April 1, 2026** (per Nilesh); Marriott is "resisting" |
| 1.11 | Expand to additional brands | Not started | BW, Wyndham, G6 (Oyo), Hyatt, independent hotels — 15-17 total Excel formats |
| 1.12 | AI-assisted format normalization | Not started | Use AI to parse/normalize various spreadsheet formats into unified feed |
| 1.13 | Support 7-day operation | Not started | Currently M-F; ideal is daily (night audit by 3AM, email by 6AM, RM response by 10:30) |

### Epic 2: Data Pipeline Observability & Monitoring
**Priority: HIGH**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 2.1 | Pipeline step visibility | Not started | See status of each step in data pipeline |
| 2.2 | Error logs per subcomponent | Not started | Why failures happen, what data is missing |
| 2.3 | Fix false "active" status reporting | Not started | Currently reports "active" even when errors occur |
| 2.4 | Automated testing against brand source data | Not started | Test against brand xls from prior month, at least weekly with fresh prod data |
| 2.5 | SMS phone number for 2FA testing + prod | Not started | Needed for testing login flows |

### Epic 3: Database Architecture Enhancement
**Priority: HIGH — blocks scale and new data types**
**Existing docs:** `epics/database/schema-optimization.md`

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 3.1 | Fix actuals vs OTB table separation | Researched | The 2025→2026 Hilton problem where historical data wasn't recognized as actuals |
| 3.2 | Replace hardcoded snapshot_shop columns | Researched | Normalize to rate_shop_snapshots table (Priority 1 in schema doc) |
| 3.3 | Fix unsafe delete-range-then-insert on current_actuals | Researched | Replace with upsert pattern |
| 3.4 | Support intraday granularity | Researched | Multiple timestamped snapshots per day |
| 3.5 | Proper indexing for scale | Researched | 500M+ records across 1000+ hotels |
| 3.6 | Add reservation activity table structure | Researched | Entirely new data type; see `epics/reservation-activity/storage-architecture.md` |

### Epic 4: Daily Detail Screen
**Priority: TOP PRIORITY (per Elevat3 team — Nilesh, Tiffany, Denita)**
**Existing docs:** none

Digital replacement for the current "bible" spreadsheet. This is the primary working screen for revenue managers.

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 4.1 | Variance to yesterday | Not started | Day-over-day change |
| 4.2 | On-the-books snapshot | Not started | Current OTB including group/unsold |
| 4.3 | High demand indicator | Not started | PU/SO outside of 21 days — revenue pace to STLY |
| 4.4 | Low demand indicator | Not started | Within 31 days — define by revenue pace to STLY |
| 4.5 | Monthly summary OTB | Not started | Rolled-up monthly view |
| 4.6 | Transient/group pace | Not started | Separate pace tracking for transient vs group |
| 4.7 | STLY pace comparison | Not started | Same-time-last-year pace |
| 4.8 | Comp shop rates integration | Not started | Requires rate shop data |
| 4.9 | OI occupancy | Not started | |
| 4.10 | Hurdle rates | Not started | |
| 4.11 | Last year STAR data | Not started | Requires STR integration |
| 4.12 | Link to Performance Dashboard Heatmap | Not started | |
| 4.13 | Link to Segment Drilldown | Not started | Default: current month vs same month LY |
| 4.14 | Res Quality Control attachment (xls) | Not started | |
| 4.15 | Sortable and filterable | Not started | |

### Epic 5: Ownership Daily Summary / Rollup
**Priority: TOP PRIORITY (per Elevat3 team)**
**Existing docs:** none

Consolidation of existing data into an owner-facing summary. Currently maintained manually in a separate Excel spreadsheet.

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 5.1 | Current month OTB (90-day window) | Not started | |
| 5.2 | Hotel summary grid | Not started | Hotel Name, OCC, ADR, REV, Budget columns |
| 5.3 | Monthly totals | Not started | Total for every month |
| 5.4 | Annual totals | Not started | Total for year |
| 5.5 | Variance to yesterday for portfolio | Not started | Portfolio-level variance |
| 5.6 | 3-day pickup snapshot per hotel | Not started | |
| 5.7 | Forecast LY / Forecast STLY | Not started | |
| 5.8 | Portfolio performance scorecard | Not started | Roll up STAR data across portfolios, brands, RMs, senior directors |

### Epic 6: Rate Shop
**Priority: HIGH — Lighthouse transition starts June 2026**
**Existing docs:** `epics/rate-shop/` (backend-api-research.md, implementation-plan.md, lighthouse-ui-analysis.md)

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 6.1 | Booking.com API integration | Researched | API confirmed available and strong; recommended as first integration |
| 6.2 | Expedia API integration | Researched | API TBD |
| 6.3 | Priceline integration | Researched | For cross-OTA visibility |
| 6.4 | Brand.com scraping | Not started | Marriott.com, Hilton.com, Choice, IHG to start |
| 6.5 | Competitor set management | Not started | ~6 competitors per hotel; 2500+ total to scrape |
| 6.6 | Multiple rate views | Not started | BAR (best avail), rack rate, by room type, by LOS (1, 2, 5 nights) |
| 6.7 | 365-day forward look | Not started | Current month more common; full 365 is audit mode |
| 6.8 | Daily default + manual on-demand refresh | Not started | |
| 6.9 | Rate history snapshots | Not started | Who dropped rate yesterday, 3/7 days ago, same time LY |
| 6.10 | Rate evolution dashboard | Not started | Visualize rate changes over time for property + comp set |
| 6.11 | Calendar heat map view (P0) | Researched | Per implementation plan |
| 6.12 | Table view (P1) | Researched | |
| 6.13 | Chart view (P2) | Researched | |
| 6.14 | Day detail modal (P3) | Researched | |

### Epic 7: STR / CoStar (STAR) Data Integration
**Priority: HIGH**
**Existing docs:** `epics/str-costar/implementation-plan.md`

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 7.1 | Investigate CoStar/STR API | Researched | Has submission API; retrieval API unclear |
| 7.2 | Automate STAR data import | Researched | Currently manual download/transpose/upload per property per month |
| 7.3 | Fix upload to append/upsert | Researched | COALESCE null-safety fix identified |
| 7.4 | Bulk upload support | Researched | |
| 7.5 | Email-based automation fallback | Researched | If no API available |
| 7.6 | Internal view: RM performance vs goals | Not started | Hotel by hotel + whole portfolio + by brand |
| 7.7 | External view: Owner dashboard | Not started | |
| 7.8 | Scorecard materialized views | Researched | Automate the manual portfolio scorecard |

### Epic 8: User Management & RBAC
**Priority: MEDIUM**
**Existing docs:** `epics/user-management/granular-permissions-assessment.md`

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 8.1 | Role hierarchy implementation | Researched | ADMIN, TEAM_LEAD, TEAM_MEMBER, SO_USER |
| 8.2 | Data-scoping by role | Researched | Standalone hotel users, RMs, senior RMs, admins |
| 8.3 | Read vs edit permissions | Not started | All internal users can view; editing restricted by role |
| 8.4 | Portfolio filtering for senior RMs | Not started | Filter by RM, brand, property group |
| 8.5 | Fix UI to assign hotels to people | Not started | Mentioned in meeting notes as needed feature |
| 8.6 | Subscription-based feature gating | Not started | BI tool only, Rate Shop only, or both |
| 8.7 | Support for external subscribers | Not started | Non-Elevat3 RM clients |

### Epic 9: Onboarding Improvements
**Priority: MEDIUM**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 9.1 | Onboarding tracker | Not started | ClickUp or similar — currently "a lot of chasing hotel owners" |
| 9.2 | Automated login request sending | Not started | Log into request portal + send automatically |
| 9.3 | Onboard new clients through portal | Not started | Self-service onboarding flow |
| 9.4 | Better docs/to-dos/agent helper | Not started | Help streamline the chase process |
| 9.5 | Redesign onboarding screens | Not started | Ankita working on new designs |

### Epic 10: Website & Branding
**Priority: LOW**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 10.1 | Website refresh | Not started | Update external site to match internal app branding |
| 10.2 | Internal/external brand consistency | Not started | |

---

## Phase 3 — Advanced Analytics & Real-Time Data

### Epic 11: Reservation Activity Data Ingestion
**Priority: HIGH — foundational for Phase 3 analytics**
**Existing docs:** `epics/reservation-activity/` (api-research.md, storage-architecture.md)

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 11.1 | HotelKey API integration | Researched | Datastream API with push/webhook and pull models |
| 11.2 | Choice reservation activity via email/API | Not started | |
| 11.3 | Hilton via Hotel Key | Not started | |
| 11.4 | Marriott reservation activity | Not started | May support scheduled email; unclear |
| 11.5 | Local install option for property owners | Not started | New app needed for some properties |
| 11.6 | PMS outbound email discovery | Not started | Investigate what each PMS can email automatically |
| 11.7 | Normalize 15-17 different formats | Not started | Map all brand/PMS formats to unified schema |
| 11.8 | Key fields capture | Not started | Booking date/time, conf#, guest, company, arrival/departure, nights, room type, market segment, rate code, channel, ADR, cancellation date, booking window, LOS, guest origin |
| 11.9 | Market segment hierarchy | Not started | Umbrella segment → accounts → rate codes |
| 11.10 | 7-year history storage | Researched | ~500M records for 2000 hotels; partitioning strategy defined |
| 11.11 | Single record per reservation (booked vs cancelled) | Not started | Not a full event log |

### Epic 12: Intraday Pickup Tracking
**Priority: HIGH — key differentiator**
**Existing docs:** none (storage architecture covers snapshots)

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 12.1 | Pull reservation activity every 4 hours | Not started | Calculate delta between successive pulls |
| 12.2 | Store intraday snapshots with timestamps | Not started | Enable STLY comparisons of intraday patterns |
| 12.3 | Retain intraday history (365 days ideal, 3-4 months minimum) | Not started | |
| 12.4 | Pickup alerts on significant activity | Not started | e.g., 30% of remaining inventory picked up |
| 12.5 | Alert delivery: widget + email + Microsoft Teams | Not started | Teams preferred; include actionable buttons |
| 12.6 | Integrate with rate shop | Not started | When pickup refreshes, simultaneously update rate shop data |
| 12.7 | Auto-refresh rate shop on pickup trigger | Not started | When intraday pickup suggests rate change needed |

### Epic 13: Dashboards & Screens
**Priority: HIGH**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 13.1 | Cancellation dashboard | Not started | Heat-map alerts (e.g., "3 cancellations in 7 days for June 3") |
| 13.2 | Booking/pickup heat map | Not started | Trend visualization (e.g., "64 reservations picked up for May") |
| 13.3 | Room type production report | Not started | Performance by room type over a period |
| 13.4 | Booking window analysis | Not started | Breakdown by advance purchase window (1-3 days, 7, 60+ days) |
| 13.5 | Length of stay report | Not started | Distribution and average LOS |
| 13.6 | Market segment breakdown | Not started | Drill from umbrella segments to rate plans/accounts |
| 13.7 | Widget/homepage dashboard | Not started | Nilesh's vision: personalized homepage with alert widgets, summary stats |
| 13.8 | OTA performance section | Not started | Per-hotel scores from Booking.com/Expedia extranets; requires OTA credentials |
| 13.9 | Performance dashboard heatmap | Not started | Linked from Daily Detail |

---

## Phase 4 — Intelligence & Expansion

### Epic 14: AI / Agentic Features
**Priority: FUTURE**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 14.1 | AI agents for data sourcing/scraping | Not started | Agentic AI for automated data collection |
| 14.2 | Natural language queries against data | Not started | "Ask questions against data" |
| 14.3 | AI-generated email summaries to owners | Not started | Feed emails with rationales to agent |
| 14.4 | Anomaly detection and highlighting | Not started | Point out anomalies automatically |
| 14.5 | Agentic event highlighting | Not started | AI identifies and flags relevant events |
| 14.6 | AI email processing | Not started | Use AI to process incoming brand emails |
| 14.7 | Support agent for RMs | Not started | Based on Tiffany's documentation/procedures |
| 14.8 | Agentic AI to read Island browser | Not started | Per Nilesh — interact with Island browser for data |
| 14.9 | Rate adjustment suggestions | Not started | AI recommends rate change; one-click confirm via Teams |

### Epic 15: Events & Demand Strategy
**Priority: FUTURE**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 15.1 | AI-powered event discovery | Not started | Auto-identify events in each hotel's market |
| 15.2 | Event calendar per hotel | Not started | Auto-suggest with yes/no confirmation + manual entry |
| 15.3 | Event-triggered booking alerts | Not started | Monitor whether bookings pick up around events |
| 15.4 | Event-based rate strategy | Not started | Rank events by impact, provide pricing recommendations |
| 15.5 | Demand calendar integration | Not started | Combine events with STAR, pace, and pickup data |

### Epic 16: Sales & Marketing Tools
**Priority: FUTURE**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 16.1 | MAR (Minimum Acceptable Rate) calculator | Not started | Complex formulas based on ADR, rack, occupancy |
| 16.2 | Integration with sales tools | Not started | Delphi, Calibri, Lanyon/Cvent, Marriott CI/TY |
| 16.3 | Unified revenue + sales presentation | Not started | For clients subscribing to both services |
| 16.4 | VP of Sales discovery session | Not started | Requirements gathering needed first |

### Epic 17: Forecasting Engine
**Priority: FUTURE — depends on historical data accumulation**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 17.1 | Predictive forecasting engine | Not started | "We expect this hotel to book $X in this time frame" |
| 17.2 | Formula-driven predictions | Not started | Elevat3 team to educate dev team on RM formulas |
| 17.3 | Pattern learning from historical data | Not started | Explicitly later-phase; needs core data infrastructure first |

### Epic 18: Internal Communication & Alerts
**Priority: FUTURE**
**Existing docs:** none

| # | Feature | Status | Notes |
|---|---------|--------|-------|
| 18.1 | Bulletin board feature | Not started | Internal announcements on homepage + email to ~45 RMs |
| 18.2 | Intraday pickup push notifications | Not started | Widget + email + Teams |
| 18.3 | Rate adjustment confirmation via Teams | Not started | One-click actionable buttons |

---

## Key Dates & Deadlines

| Date | Milestone |
|------|-----------|
| April 1, 2026 | Finalize Choice automation |
| April 1, 2026 | Finalize Marriott automation |
| June 2026 | Begin transition off Lighthouse (rate shop must be ready) |

## Key People

| Name | Role | Notes |
|------|------|-------|
| Nilesh | Elevat3 leadership | Sets priorities; automation and Lighthouse transition are top focus |
| Tiffany | Revenue Manager | Has documentation/procedures that could feed AI support agent |
| Denita | Revenue Manager | Helped define Daily Detail and Ownership priorities |
| Bhavin | Elevat3 | Present at Houston meeting |
| Dilan | Elevat3 | Discussed future state/AI |
| Praveen | Elevat3 | Present at Houston meeting |
| Henry | Developer | Built current DB schema (learning SQL at the time) |
| Ankita | Designer | Working on new onboarding screen designs |
| Matt (Fraction) | Engineering Manager | Remote participant; contract engineering manager |

## Research Already Completed (epics/)

| Area | Doc | Summary |
|------|-----|---------|
| Rate Shop | `epics/rate-shop/backend-api-research.md` | OTA API research — Booking.com recommended first |
| Rate Shop | `epics/rate-shop/implementation-plan.md` | UI implementation plan with 4-phase prioritization |
| Rate Shop | `epics/rate-shop/lighthouse-ui-analysis.md` | Lighthouse UI as design reference |
| Reservation Activity | `epics/reservation-activity/api-research.md` | HotelKey Datastream API research |
| Reservation Activity | `epics/reservation-activity/storage-architecture.md` | PostgreSQL partitioning + TimescaleDB strategy |
| STR/CoStar | `epics/str-costar/implementation-plan.md` | Current state, 3 critical fixes, email automation |
| User Management | `epics/user-management/granular-permissions-assessment.md` | Role hierarchy and permission matrix |
| Database | `epics/database/schema-optimization.md` | Priority 1/2/3 schema fixes |

## Gap Analysis: What Was NOT Previously Captured

The following items emerged from the March 16 Houston meeting but had **no existing documentation**:

1. **Daily Detail Screen** (Epic 4) — TOP PRIORITY; the core RM working screen
2. **Ownership Daily Summary / Rollup** (Epic 5) — TOP PRIORITY; owner-facing consolidated view
3. **Data Pipeline Observability** (Epic 2) — error logs, status visibility, false-active bug
4. **Email ingestion fixes** (Epic 1, items 1.1-1.3) — case sensitivity, CSV support, single alias
5. **STLY calculation in system** (Epic 1, item 1.4)
6. **Lighthouse June transition deadline** — hard date driving rate shop urgency
7. **7-day operations** (Epic 1, item 1.13) — currently M-F only
8. **Onboarding improvements** (Epic 9) — tracker, automated requests, portal
9. **Testing/QA process** (Epic 2, items 2.4-2.5) — automated testing, SMS for 2FA
10. **AI/Agentic features** (Epic 14) — Island browser, support agent, anomaly detection
11. **All Phase 3 dashboards** (Epic 13) — cancellation, heat maps, booking window, LOS, etc.
12. **Choice April 1 deadline, Marriott April 1 deadline**
13. **Night audit → email → RM response timing requirements**
14. **Local install option** for reservation activity on property owner computers
