# Elevat3 Hotel Revenue Management — Requirements Summary

We have built a hotel revenue management software system using a React/typescript/nodejs/postgres stack on Digital Ocean. This project is midstream and the requirements below reflect enhancements to the system.

# Phase 2:

## Rate Shop

- **Build proprietary rate shopping capability** to replace dependency on Lighthouse Rate Insight / Amadeus 360
- **Scrape rates from multiple public channels:** Booking.com, Expedia, Priceline, and the relevant brands (Marriott.com, Hilton.com, Choice, IHG to start) - each scraper needs to be built and tested
- **Competitor set per property** — each hotel defines ~6 competitor hotels; total would be 2500+ competitors to be scraped from the above channels
- **Multiple rate views:** lowest available rate, rack rate, rates by room type, rates for different lengths of stay (1 night, 2 nights, 5 nights, etc.)
- **Rate shop frequency:** daily by default with manual on-demand refresh; eventually auto-refresh when intraday pickup triggers suggest a rate change is needed
- **365-day forward look for brand data;** ideally we want to scrape the prices for each day over the next year! This would likely require managing many scraping agents
- **Preserve rate history snapshots** — store rate data over time to show rate evolution (who dropped rate yesterday, 3 days ago, 7 days ago, same time last year)
- **Rate evolution dashboard** — visualize how rates have changed over time for a property and its comp set
- **Explore API options first** (Booking.com developer API, Expedia API, GDS/Travelport) before falling back to screen scraping
- **Integrate rate shop with intraday pickup** — when pickup data refreshes, simultaneously update rate shop data so RMs can see pricing alongside demand signals

## Data Automation & Report Ingestion

- **Automate IHG reports** — currently received via email and manually assembled by analysts; next major brand to add to the portal
- **Automate Hilton reports** — currently pulled manually; need to address the fact that Hilton only sends "yesterday forward" (no full-year historical dump like Choice/Marriott)
- **Expand to additional brands** — Best Western, Wyndham, Hyatt, and others: 15–17 total excel formats to ingest across brands and independent hotel systems
- **Automate independent hotel systems** — approximately 6 major systems beyond the big brands, each with unique formats
- **AI-assisted format normalization** — potentially use AI to parse and normalize the various spreadsheet formats into a unified data feed, replacing the current manual copy-paste-and-reformat workflow

## STR / CoStar (STAR) Data Integration

- **Automate STAR data import** — currently manually downloaded from CoStar, transposed into a spreadsheet, and uploaded property-by-property into the UI once per month
- **Investigate CoStar/STR API** — CoStar has a data *submission* API but may not have a data *retrieval* API; need to explore options and pricing
- **Fallback: read from shared drive** — if no API, automate reading STAR Excel files from a shared drive location
- **Key STAR metrics:** occupancy, ADR (average daily rate), RevPAR (revenue per available room)
- **Fix current upload behavior** — the upload currently overwrites all data in the database; it should append/amend (add new month only)
- **Portfolio performance reporting** — automate the manual "scorecard" report that rolls up STAR data across portfolios, brands, revenue managers, and senior directors; currently maintained in a separate Excel spreadsheet by hand
- **Enable STAR-based queries** — pull by portfolio, hotel, brand, revenue manager; support year-over-year comparisons

## User Management & Role-Based Access Control (RBAC)

- **Redesign user roles and permissions** — the current setup was piecemeal and doesn't properly support the hierarchy of access needed
- **Role hierarchy:** standalone hotel users (see only their hotel), revenue managers (see assigned portfolio), senior RMs (see all ~100+ hotels, filter by portfolio/brand/RM), administrators
- **Read vs. edit permissions** — all internal users can view all hotels (needed for coverage/backup), but editing should be restricted by role
- **Portfolio filtering** — senior RMs need to filter views by assigned revenue manager, brand, or property group for 1:1 meetings and revenue calls
- **User onboarding flow** — redesign hotel onboarding screens and process (Ankita working on new designs)
- **Subscription-based feature gating** — users can subscribe to just the BI tool, just Rate Shop, or both; control access by user role/subscription tier
- **Support for future subscribers** — plan for external hotel clients who are not Elevat3 revenue management customers but subscribe to the tool

## Database Architecture Enhancement

- **Audit existing database design** — review the table structure originally designed by Ken and maintained by Henry (who was learning SQL at the time); ensure it can support the scale and complexity ahead
- **Fix actuals vs. on-the-books table separation** — the current design stores data in separate "actuals" and "on the books" tables, causing issues when data rolls from future to past (specifically the Hilton 2025→2026 problem where historical data wasn't recognized as actuals)
- **Add reservation activity as a new table/data structure** — this is entirely new data that doesn't exist in the system today
- **Support intraday granularity** — current schema assumes one data point per day per property; needs to support multiple timestamped snapshots per day
- **Proper indexing for scale** — design indexes to support fast queries across 500M+ records
- **Consider storing intraday stream separately** from end-of-day summaries while maintaining alignment between the two

## Website & Branding

- **Website refresh** — update the external-facing Elevat3 website to match the new internal application's branding and design language
- **Internal/external brand consistency** — ensure the BI tool's look and feel aligns with the public brand



# Phase 3:

## Reservation Activity Data

- **Ingest reservation activity as a new core data set** — this does not exist in the database today; it is the foundational data layer that powers most downstream analytics and screens
- **Support multiple brand formats** — reservation activity reports differ across every brand and independent PMS; need to map and normalize all of them. Overall need to handle 15-17 different excel data formats and support ingestion of each.
- **Key data fields to capture:** booking date/time, confirmation number, guest name, company, arrival/departure dates, number of nights, room type, market segment, rate code/rate plan, booking source/channel, ADR/revenue, cancellation date, booking window (days before arrival), length of stay, guest address/origin (IP-based for OTAs)
- **Market segment hierarchy** — support the umbrella segment (e.g., "Local Negotiated") breaking down into accounts and then into individual rate codes; mapping varies per hotel
- **Store 7 years of reservation activity history** — plan database capacity for ~2,000 hotels × 7 years × ~50–100 reservation events/day (~500 million records)
- **Two event types matter:** new bookings and cancellations (check-in/check-out/no-show are operational, not revenue management)
- **Single record per reservation** — maintain one record updated with current status (booked vs. cancelled with timestamp), not a full event log

## Intraday Pickup Tracking

- **Pull reservation activity multiple times per day** (e.g., every 4 hours) to calculate intraday pickup — a key differentiator vs. competitors (only SoftCube does this currently)
- **Calculate pickup as delta** — compare reservation counts at successive pulls (e.g., 10 rooms at 8 AM → 12 rooms at noon = 2 pickup)
- **Store intraday snapshots with timestamps** — enable same-time-last-year comparisons of intraday pickup patterns
- **Retain intraday history for up to 365 days** (ideal) or at minimum 3–4 months
- **Trigger alerts on significant pickup** — e.g., if 30% of remaining inventory is picked up, send a notification
- **Alert delivery via widget + email + Microsoft Teams** — widget on the BI homepage as primary, with push notifications to Teams (preferred over email for authentication reasons); Teams messages should include actionable buttons (confirm/cancel rate change)

## Dashboards & Screens

- **Daily Detail screen** — digital version of the current "bible" spreadsheet showing: yesterday's pickup, 7-day pickup, current on-the-books (including group/unsold), same-time-last-year pace, comp shop rates, OI occupancy, hurdle rates, STAR data from last year; sortable and filterable
- **Cancellation dashboard** — track cancellations over time, with heat-map-style alerts (e.g., "3 cancellations in last 7 days for June 3rd — investigate")
- **Booking heat map** — similar heat-map view for pickup trends (e.g., "64 reservations picked up for May — what's happening?")
- **Room type production report** — how different room types are performing over a given period
- **Booking window analysis** — breakdown of bookings by advance purchase window (1–3 days, 7 days, 60+ days out)
- **Length of stay report** — distribution of booking lengths and average LOS
- **Market segment breakdown** — drill from umbrella segments down to individual rate plans/accounts (powered by reservation activity data)
- **Widget/homepage dashboard** — Nilesh's vision for a personalized homepage with alert widgets, summary stats, and quick-access info per property
- **OTA performance section** — per-hotel performance scores and metrics from OTA extranets (Booking.com, Expedia); requires username/password access to each OTA's backend

#Phase 4 and beyond

## Events & Demand Strategy

- **AI-powered event discovery** — use AI/search to automatically identify events in each hotel's market (concerts, sports, conferences, etc.)
- **Event calendar per hotel** — auto-suggest events with "Add to hotel — yes/no" confirmation; also allow manual event entry by users
- **Event-triggered booking alerts** — when an event is on the calendar, monitor whether bookings are picking up or not, and notify the RM either way
- **Event-based rate strategy** — rank events by expected impact (low/high) and provide strategy recommendations (e.g., suggested pricing adjustments or restrictions); shortcut for RMs who should be doing this but aren't
- **Demand calendar integration** — incorporate event impact into the overall demand picture alongside STAR data, pace, and pickup

## Sales & Marketing Tools

- **MAR (Minimum Acceptable Rate) calculator** — given ADR, rack rate, occupancy, and other factors, calculate the lowest acceptable group rate for a given period; involves complex formulas
- **Integration with sales tools** — the sales team uses Delphi, Calibri, Lanyon/Cvent, and Marriott's CI/TY system; need to understand their workflows before building
- **Unified revenue + sales presentation** — when clients subscribe to both revenue management and sales/marketing, the data should be presented as a unified product during joint revenue calls
- **Bring in VP of Sales** for requirements discovery on this module

## Forecasting (Future Phase)

- **Predictive forecasting engine** — once sufficient reservation activity history is collected and the system has "learned" patterns, generate revenue/booking forecasts per hotel (e.g., "we expect this hotel to book $X in this time frame")
- **Formula-driven** — Elevat3 team will educate the dev team on the revenue management formulas that drive forecasting
- **Dependent on historical data accumulation** — this is explicitly a later-phase item that requires the core data infrastructure to be in place first

## Internal Communication & Alerts

- **Bulletin board feature** — internal announcements that appear on the widget/homepage and trigger email notifications to the ~42–45 revenue managers (e.g., "We're changing X policy" or other team-wide alerts)
- **Intraday pickup alerts** — push notifications via widget, email, and Teams when significant booking activity occurs
- **Rate adjustment suggestions** — future AI agent capability that recommends a rate change and allows one-click confirmation via Teams

