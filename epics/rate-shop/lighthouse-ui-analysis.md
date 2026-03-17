# Lighthouse Rate Insight — UI Analysis

## Overview

Lighthouse (app.mylighthouse.com) provides a "Rates" view for hotel revenue managers to compare their property's rates against a defined competitor set across booking channels. The core URL pattern is:
```
/hotel/{hotelId}/rates?compsetId=1&los=1&maxPersons=2&month=2026-02
```

The Rates section is one of several top-level nav items: **Overview | Rates | BI**

Under the Rates dropdown there are sub-pages:
- **Rates** (main rate shop view — this analysis)
- **Strategy**
- **Events**
- **Parity**
- **Ranking**

---

## Layout & Navigation

### Top Navigation Bar
- Lighthouse logo (left)
- Main nav: Overview | Rates (dropdown) | BI
- Hotel selector dropdown (right): "HPYBT - Home2 Suites By H..." with chevron
- Settings gear icon
- User/profile icon

### Secondary Toolbar (below nav)
- **Month navigation**: `< > February 2026 v` (prev/next arrows + month picker dropdown)
- **View toggle**: 3 icon buttons — Calendar | Chart | Table
- **Export** dropdown button
- **Refresh rates** button (with sync icon, blue/primary)

### Filter Bar (below secondary toolbar)
All are dropdown buttons in a horizontal row:
1. **Rate type**: Best flex (default) | Lowest flex | Lowest | 3rd Party
2. **Channel**: Brand.com | Booking.com (default, with brand icon) | Expedia | Priceline | All Channels
3. **Device**: Desktop (default) | Mobile web | Mobile app
4. **Length of stay**: 1 night (default) | 2 nights | 3 nights | 4 nights | 5 nights | 6 nights | 7 nights+
5. **Guests**: 1 guest | 2 guests (default) | 3 guests | 4 guests | 6 guests
6. **Room type**: Any room (default) | Suite | Apartment
7. **Meal plan**: Any meal (default) | Room only | Bed and breakfast | Half board | Full board | All inclusive
8. **Comp set**: Primary compset (default) | Secondary compset

Right side of filter bar:
- **Calendar settings** button (calendar view only)
- **Compare** button + **Table settings** button (table view only)
- **"Updated X hours ago"** timestamp

---

## View 1: Calendar View (Default)

URL: `...&view=` (no view param, or `calendar`)

### Layout
- 7-column grid (Sunday–Saturday)
- Each day is a colored cell containing:
  - Day number (top-left)
  - **My hotel's rate** in large text center (e.g., "$ 119")
  - **% vs. Comp** label at bottom (e.g., "+18% vs. Comp")
  - Small event/flag icons when applicable (top-right corner)

### Color Coding (configurable via Calendar Settings)
Cells are color-coded based on "My price vs. Competitors' price":
- **Green**: My rate is at or below competitor median
- **Yellow/Beige**: My rate is moderately above competitors
- **Pink/Red**: My rate is significantly above competitors (threshold: 10% higher by default)
- **Orange**: Special highlight (e.g., today's date — Feb 25)
- **Gray/White (no color)**: Sold out

### Special States
- **"Sold out"** — gray text, no price shown, no background color
- **Today's date** — highlighted with orange circle on the day number
- **Flag icons** — small country flag (e.g., US flag) appears on some cells
- **Event icons** — small calendar icon on cells with events (e.g., Feb 14 Valentine's Day, Feb 16 Presidents' Day)

### Calendar Settings Modal
- Title: "Calendar settings"
- Controls color gradient for "My price vs. Competitors' price"
- Three-segment color bar: green → yellow → red
- Two dropdowns:
  - Comparison basis: "Competitor price" (dropdown)
  - Threshold: "10% higher" (dropdown)
- Cancel / Apply buttons

### Cell Hover Tooltip
Hovering on a calendar cell shows a rich popover:
- **Header**: "Sunday February 1, 2026" (full date)
- **Summary stats**: "84% My OTB" | "$101 Median comp rate"
- **Competitor table** with columns: Property | Rate | (booking link icon) | Room type
  - Lists all competitors sorted by rate (highest to lowest)
  - **Subject hotel highlighted in blue** (e.g., "Home2 Suites By Hilton Baytown $119")
  - Each competitor shows: name (truncated), rate, cart/booking icon, room type (truncated)
  - Competitors: Staybridge Suites ($189), TownePlace Suites ($139), Home2 Suites ($119, blue), SpringHill Suites ($119), Hampton Inn ($103), Comfort Suites ($99), Hilton Garden Inn ($99), Holiday Inn Express ($89), La Quinta ($65)

### Click-through: Day Detail Modal
Clicking a calendar cell opens a modal overlay:
- Header: "< > Thursday February 5, 2026" (with prev/next day arrows)
- Expand icon (top-right) + Close X
- Two tabs: **Rates evolution** | **Pace**

#### Rates Evolution Tab
- Subtitle: "Best flex · Booking.com · 1 night · 2 guests · Primary compset"
- Line chart showing rate evolution over leadtime (x-axis: 30 → 0 days out)
- Y-axis: Dollar amounts ($60 - $285)
- Each competitor is a separate line with different colors/styles (solid, dashed, dotted)
- Lines show "x" markers for rate changes
- Subject hotel line is bold/blue
- Legend at bottom lists all hotels with line style indicators
- Also shows "OTB" in legend

#### Pace Tab
- Shows "OTB rooms sold" occupancy curve
- Y-axis: Occupancy percentage (0% - 100%)
- X-axis: Leadtime by month (Mar 2025 → Feb 2026)
- Legend: Transient (light blue) | Groups (blue) | Last year (solid black) | Inventory excl. OOO (dashed gray)
- Curve shows booking pace building up over time

---

## View 2: Chart View

URL: `...&view=chart`

### Rate Spread Chart (top)
- Title: "Rate spread"
- Y-axis left: Dollar amounts ($65 - $285)
- Y-axis right: Market demand percentage (45% - 70%)
- X-axis: Dates (Feb 1, 2026 → Feb 27, 2026)
- **Yellow/orange shaded band**: Range of competitor rates (the "spread")
- **Green line with dots**: Median comp rate
- **Blue line with dots (bold)**: Subject hotel rate
- Individual competitor lines shown as thin colored lines
- Gray bar chart overlay shows market demand percentage
- Weekend columns highlighted with light gray background
- Legend at bottom: Median comp rate | Market demand | Subject hotel | each competitor
- "x" markers indicate rate changes/sold out

### Occupancy Chart (bottom)
- Title: "Occupancy"
- Y-axis: 0% - 100%
- X-axis: Dates matching above chart
- Gray bar chart showing occupancy percentage per day

---

## View 3: Table View

URL: `...&view=table`

### Table Structure
- Full-width data table, one row per day of the month
- Sticky first columns (date, My OTB)
- Horizontally scrollable for all competitor columns

### Columns (left to right):
1. **Row chart icon** — small line chart icon, clickable → opens day detail modal
2. **Date** — "Sun 02/01", "Mon 02/02", etc.
3. **My OTB** — occupancy percentage (e.g., "84%", "100%")
4. **Market demand** — percentage with colored indicator dot (for recent/future dates)
5. **Home2 Suites By Hilton Baytown** (subject hotel) — rate with cart icon (e.g., "$ 119 🛒")
6. **Holiday Inn Express & Suite...** — rate with cart icon, colored text
7. **Staybridge Suites Houston East -** — rate with cart icon
8. **Hilton Garden Inn Houston-Baytown** — rate
9. **Hampton Inn Houston Baytown** — rate with cart icon
10. **TownePlace Suites by Marriott** — rate
11. **Comfort Suites Baytown I - 10** — rate
12. **SpringHill Suites by Marriott** — rate
13. **La Quinta by Wyndham Houston Baytown East** — rate (last column)

### Rate Cell States
- **Normal rate**: "$ 119 🛒" — black text with shopping cart icon (links to booking site)
- **Colored rates**: Green text = below comp, Red text = above comp, Black = neutral
- **Sold out**: Gray "Sold out" text
- **LOS restriction**: "LOS2", "LOS3" — indicates minimum length of stay required
- **Today's row**: Highlighted with orange badge on the date cell (e.g., "Wed 02/25" in orange pill)

### Additional Table Features
- **Compare button**: Opens "Create a comparison" popover with two dropdown selectors ("Select a value" vs. "Select a comparison") + Cancel/Apply
- **Table settings button**: Opens panel with checkboxes to toggle:
  - Market demand
  - Primary compset (group toggle)
  - Individual competitor hotels (each toggleable)
  - "Show rate comparison side-by-side" checkbox (by default shows in separate row)
- **Column headers are clickable/sortable** (button elements for each hotel name)

---

## Data Model Summary

Based on the UI, the rate shop data model needs:

### Property / Hotel
- Hotel ID, name, code (e.g., HPYBT)
- Associated comp sets (primary, secondary)
- Each comp set contains ~6-9 competitor hotels

### Rate Data Point
- Date (stay date)
- Hotel (subject or competitor)
- Channel (Brand.com, Booking.com, Expedia, Priceline)
- Device (Desktop, Mobile web, Mobile app)
- Rate type (Best flex, Lowest flex, Lowest, 3rd Party)
- Length of stay (1-7+ nights)
- Number of guests (1-6)
- Room type (Any, Suite, Apartment)
- Meal plan (Any, Room only, B&B, Half board, Full board, All inclusive)
- **Rate amount** (dollar value)
- **Room type name** (e.g., "King Studio Suite - Heart...", "Queen Room with Accessi...")
- **Availability status** (available, sold out, LOS restriction)
- **Booking URL** (link to OTA for that specific rate)

### Derived/Computed
- Median competitor rate
- % vs. comp (my rate vs. median comp rate)
- Market demand % (per date)
- My OTB (on-the-books occupancy %)
- Rate evolution history (snapshots over leadtime)
- Pace / booking curve data

### Rate History / Snapshots
- Rate data captured at different points in time (leadtime)
- Used for the "Rates evolution" chart (30-day leadtime view)
- Shows how rates changed as the stay date approached

---

## Color Semantics

### Calendar Cell Colors
| Color | Meaning |
|-------|---------|
| Green | My rate ≤ median comp rate |
| Light green | My rate slightly above comp |
| Yellow/Beige | My rate moderately above comp |
| Pink/Salmon | My rate above comp (approaching threshold) |
| Red/Dark pink | My rate significantly above comp (>10% threshold) |
| Orange | Today's date / highlight |
| Gray/White | Sold out or no data |

### Table Rate Text Colors
| Color | Meaning |
|-------|---------|
| Green | Rate below subject hotel |
| Red | Rate above subject hotel |
| Black | Neutral / subject hotel's own rate |
| Gray | Sold out |

---

## Key UX Patterns

1. **Month-based navigation** — data is organized by month with prev/next arrows
2. **Filter-first design** — all rate parameters are set via the filter bar before viewing data
3. **Three complementary views** of the same data — Calendar (quick visual), Chart (trends), Table (detailed comparison)
4. **Click-to-drill** — calendar cells → day detail modal with rate evolution + pace charts
5. **Hover for context** — calendar cells show competitor breakdown on hover
6. **Direct booking links** — cart icons in table link directly to OTA booking pages
7. **Configurable color coding** — calendar settings let users adjust the price comparison threshold
8. **Column visibility** — table settings let users show/hide specific competitors
9. **Refresh on demand** — "Refresh rates" button for manual rate refresh
10. **Export capability** — export dropdown for data extraction
