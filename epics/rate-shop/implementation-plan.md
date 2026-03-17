# Rate Shop — Implementation Plan

## Overview

Build a proprietary rate shopping view in Elevat3, replacing the dependency on Lighthouse Rate Insight / Amadeus 360. The UI will be powered by mock JSON data initially, with the API/database integration coming later.

**Priority order**: Calendar heat map view (P0) → Table view (P1) → Chart view (P2) → Day detail modal (P3)

## Reference

- **Lighthouse UI analysis**: `./lighthouse-ui-analysis.md`
- **Requirements doc**: `../Elevat3_Requirements_Summary_Feb2026.md` (Phase 2 — Rate Shop section)
- **Screenshots**: `./lighthouse-rates-walkthrough.gif`, `./02-calendar-hover-tooltips.gif`, `./03-day-detail-modal.gif`, `./04-chart-and-table-views.gif`, `./05-filter-dropdowns.gif`

## Key Requirements from Elevat3 (vs. Lighthouse clone)

Per the requirements doc, Elevat3's rate shop needs:

1. **Multiple channels**: Booking.com, Expedia, Priceline, and brand sites (Marriott.com, Hilton.com, Choice, IHG)
2. **Competitor set per property**: ~6 competitor hotels per property
3. **Multiple rate views**: lowest available rate, rack rate, rates by room type, different LOS (1, 2, 5 nights, etc.)
4. **365-day forward look** — calendar should support navigating months far into the future
5. **Rate history snapshots** — store rate data over time to show rate evolution (who dropped rate yesterday, 3 days ago, 7 days ago, same time last year)
6. **Rate evolution dashboard** — visualize how rates have changed over time for a property and its comp set
7. **Daily refresh default** with manual on-demand refresh
8. **Integration with intraday pickup** (future) — when pickup data refreshes, update rate shop data alongside demand signals

## File Structure

Following existing codebase patterns (V2 design system):

```
src/
├── pages/
│   └── RateShop.jsx                          # Page wrapper
├── components/
│   └── rateshop/
│       ├── RateShopView.jsx                  # Main container (manages view state)
│       ├── RateShopFilters.jsx               # Filter bar (channel, LOS, guests, etc.)
│       ├── RateShopCalendar.jsx              # Calendar heat map view (P0)
│       ├── RateShopCalendarCell.jsx           # Individual day cell with color coding
│       ├── RateShopCalendarTooltip.jsx        # Hover popover for calendar cell
│       ├── RateShopTable.jsx                 # Table view (P1)
│       ├── RateShopChart.jsx                 # Chart view — rate spread + occupancy (P2)
│       ├── RateShopDayDetail.jsx             # Day detail modal (P3)
│       ├── RateShopDayDetailEvolution.jsx     # Rate evolution line chart tab
│       ├── RateShopDayDetailPace.jsx          # Pace/booking curve tab
│       └── RateShopViewToggle.jsx            # Calendar/Chart/Table toggle icons
├── api/
│   └── api.rateshop.js                       # API service (mock data initially)
├── hooks/
│   └── hook.rateshop.js                      # React Query hooks
└── data/
    └── mockRateShopData.js                   # Mock JSON data
```

## Mock Data Structure

```js
// mockRateShopData.js

export const mockCompetitors = [
  { id: "comp-1", name: "Holiday Inn Express & Suites", brand: "IHG" },
  { id: "comp-2", name: "Staybridge Suites", brand: "IHG" },
  { id: "comp-3", name: "Hampton Inn", brand: "Hilton" },
  { id: "comp-4", name: "TownePlace Suites", brand: "Marriott" },
  { id: "comp-5", name: "Comfort Suites", brand: "Choice" },
  { id: "comp-6", name: "La Quinta", brand: "Wyndham" },
];

export const mockRateData = {
  propertyId: "CAB92",
  propertyName: "Quality Inn Near Chico State",
  month: "2026-02",
  lastUpdated: "2026-02-25T10:30:00Z",
  days: [
    {
      date: "2026-02-01",
      dayOfWeek: "Sun",
      myRate: 119,
      myOTB: 84,               // occupancy %
      marketDemand: null,       // only available for near-term dates
      soldOut: false,
      medianCompRate: 101,
      pctVsComp: 18,           // +18%
      competitors: [
        {
          id: "comp-1",
          rate: 89,
          soldOut: false,
          roomType: "Queen Room with Accessibility",
          losRestriction: null,
          bookingUrl: "https://...",
        },
        // ... one entry per competitor
      ],
    },
    // ... one entry per day of month
  ],
};

// Rate evolution data for day detail modal
export const mockRateEvolution = {
  date: "2026-02-05",
  // Snapshots taken at different leadtimes (days before stay date)
  snapshots: [
    { leadtime: 30, myRate: 119, competitors: { "comp-1": 89, "comp-2": 139, ... } },
    { leadtime: 28, myRate: 119, competitors: { "comp-1": 95, "comp-2": 139, ... } },
    { leadtime: 25, myRate: 129, competitors: { "comp-1": 109, "comp-2": 145, ... } },
    // ... through leadtime: 0
  ],
};

// Pace/booking curve data for day detail modal
export const mockPaceData = {
  date: "2026-02-05",
  snapshots: [
    { date: "2025-03-01", transientRoomsSold: 2, groupRoomsSold: 0, totalInventory: 80 },
    { date: "2025-04-01", transientRoomsSold: 5, groupRoomsSold: 0, totalInventory: 80 },
    // ... building up to stay date
  ],
  lastYear: [
    { date: "2024-03-01", transientRoomsSold: 3, groupRoomsSold: 1, totalInventory: 80 },
    // ...
  ],
};
```

## Implementation Steps

### Phase 1: Calendar Heat Map View (P0 — build first)

#### Step 1: Scaffold page + route
- Create `src/pages/RateShop.jsx` — simple page wrapper with Header
- Add route to `src/routes/Routes.jsx` under `PrivateRoutesV2`
- Add "Rate Shop" to sidebar navigation in `src/components/layout/Sidebar.jsx`

#### Step 2: Mock data + hooks
- Create `src/data/mockRateShopData.js` with full month of mock rate data
- Create `src/api/api.rateshop.js` — returns mock data (swap for real API later)
- Create `src/hooks/hook.rateshop.js` — React Query hook wrapping the API call

```js
// hook.rateshop.js
export const useFetchRateShopData = ({ propertyId, month, channel, los, guests }) =>
  useQuery({
    queryKey: ['rateShopData', propertyId, month, channel, los, guests],
    queryFn: () => fetchRateShopData({ propertyId, month, channel, los, guests }),
    enabled: !!propertyId && !!month,
  });
```

#### Step 3: RateShopView container
- Manages current view (calendar/chart/table), filter state, selected month
- Uses `useURLState` for bookmarkable filter state
- Wraps with `WithProperty` context for property selection

#### Step 4: Filter bar
- `RateShopFilters.jsx` — horizontal row of dropdowns using `StyledSelect` or MUI `Button` with `Menu`
- Filters for this phase:
  - **Channel**: Booking.com, Expedia, Priceline, Brand.com, All Channels
  - **Length of stay**: 1-7 nights
  - **Guests**: 1-4
- Simpler than Lighthouse (no device, room type, meal plan, compset for now)
- "Refresh rates" button (disabled/decorative for mock data)
- "Updated X ago" timestamp from mock data

#### Step 5: Calendar heat map
- `RateShopCalendar.jsx` — 7-column CSS grid (Sun–Sat)
- `RateShopCalendarCell.jsx` — individual day cell:
  - Day number (top-left)
  - Rate in large centered text (e.g., "$119")
  - "% vs. Comp" at bottom (e.g., "+18% vs. Comp")
  - Background color based on rate vs. median competitor rate:
    - **Green**: my rate ≤ median comp
    - **Yellow**: my rate 1-10% above median comp
    - **Red/Pink**: my rate >10% above median comp
    - **Gray/no color**: sold out
  - Today's date highlighted with accent color
  - "Sold out" text for sold-out dates

#### Step 6: Calendar cell hover tooltip
- `RateShopCalendarTooltip.jsx` — MUI `Popover` or `Tooltip` with custom content
- Shows on hover:
  - Full date header
  - My OTB % | Median comp rate
  - Table of all competitors sorted by rate: name, rate, room type
  - Subject hotel highlighted in accent color

### Phase 2: Table View (P1)

#### Step 7: Table view
- `RateShopTable.jsx` — using MUI `DataGrid` or custom `StyledTable`
- Columns: Date | My OTB | Market Demand | My Hotel Rate | Competitor 1 Rate | ... | Competitor N Rate
- Row per day of month
- Color-coded rate cells (green = below my rate, red = above my rate)
- "Sold out" and "LOS2/LOS3" states
- Today's row highlighted
- Horizontally scrollable for all competitor columns
- Row click → opens day detail modal (Phase 4)

#### Step 8: View toggle
- `RateShopViewToggle.jsx` — 3 icon buttons (Calendar, Chart, Table)
- Persists selected view in URL state

### Phase 3: Chart View (P2)

#### Step 9: Rate spread chart
- `RateShopChart.jsx` using Nivo `@nivo/line`
- Top chart: "Rate Spread"
  - Y-axis: Dollar amounts
  - X-axis: Dates in month
  - Shaded band showing competitor rate range (min → max)
  - Green line: median comp rate
  - Blue bold line: my hotel rate
  - Optional: individual competitor lines
  - Gray bars: market demand % (secondary Y-axis)
- Bottom chart: "Occupancy"
  - Bar chart showing OTB occupancy % per day

### Phase 4: Day Detail Modal (P3)

#### Step 10: Day detail modal
- `RateShopDayDetail.jsx` — MUI `Dialog` triggered by clicking a calendar cell or table row
- Header: date with prev/next navigation arrows
- Two tabs: "Rates Evolution" | "Pace"

#### Step 11: Rate evolution chart
- `RateShopDayDetailEvolution.jsx` using Nivo `@nivo/line`
- Line chart: X-axis = leadtime (30 → 0 days out), Y-axis = rate
- One line per competitor + subject hotel (bold blue)
- Shows how each hotel's rate changed as the stay date approached

#### Step 12: Pace / booking curve
- `RateShopDayDetailPace.jsx` using Nivo `@nivo/line`
- Occupancy curve building up over time
- Legend: Transient, Groups, Last year, Inventory excl. OOO

---

## Design Decisions

### Simplified vs. Lighthouse
For V1, we simplify several things:
- **No device filter** (Desktop/Mobile) — not relevant for Elevat3's initial use
- **No meal plan filter** — US hotels rarely differentiate by meal
- **No room type filter** — start with "best available rate" only
- **No secondary compset** — just primary compset for now
- **No Compare feature** — defer to later
- **No Calendar settings modal** — use sensible defaults (10% threshold for color coding)
- **No Parity/Strategy/Events/Ranking sub-pages** — just the core Rates view

### What we ADD beyond Lighthouse
- **365-day forward navigation** — month picker should go far into the future
- **Rate history snapshots** — rate evolution chart shows historical rate changes
- **Tighter integration with existing Elevat3 data** — OTB comes from Elevat3's own data, not from OTAs

### Tech Choices
- **Charts**: Use existing Nivo library (already in the project: `@nivo/line`, `@nivo/bar`)
- **Design**: V2 design system with `theme.palette.ds.*` tokens
- **State**: `useURLState` for filters so views are bookmarkable
- **Data**: React Query with mock data that follows the same shape the real API will return

## Component Dependencies

```
RateShop (page)
└── WithProperty (context wrapper)
    └── RateShopView (container)
        ├── RateShopFilters (filter bar)
        ├── RateShopViewToggle (calendar/chart/table)
        ├── RateShopCalendar (P0)
        │   ├── RateShopCalendarCell (per day)
        │   └── RateShopCalendarTooltip (hover popover)
        ├── RateShopTable (P1)
        ├── RateShopChart (P2)
        └── RateShopDayDetail (P3 — modal)
            ├── RateShopDayDetailEvolution
            └── RateShopDayDetailPace
```

## Colors / Theming

Calendar cell color mapping (using design system tokens):
```
Green  → rate ≤ median comp        → theme.palette.success.light or custom green
Yellow → rate 1-10% above comp     → theme.palette.warning.light or custom amber
Red    → rate >10% above comp      → theme.palette.error.light or custom pink/salmon
Gray   → sold out                  → theme.palette.ds.bg or neutral gray
Orange → today's date accent       → theme.palette.ds.accent or custom orange
```

Rate text in table:
```
Green text  → competitor rate below my rate
Red text    → competitor rate above my rate
Black text  → neutral / my own rate
Gray text   → sold out
```
