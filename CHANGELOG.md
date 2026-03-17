# Changelog

## 2026-03-17 — Initial creation from existing docs

### What happened

We had been working off the February 2026 requirements summary and building out research docs (rate shop, reservation activity, STR/CoStar, user management, database optimization) in the weeks leading up to the March 16 Houston meeting. After yesterday's in-person session produced two whiteboard transcripts and the Elevat3 team's meeting notes, we decided to incorporate everything together into a consolidated roadmap and put it all under version control as a standalone repo.

### Steps taken

1. **Read and synthesized all source material:**
   - `Elevat3_Requirements_Summary_Feb2026.md` — structured requirements from three earlier Zoom calls
   - `Whiteboard-session-d0ada4d0-3858.md` — transcript from March 16 Houston in-person meeting (part 1)
   - `Elevat3-Whiteboard-session-part-2-763d2c2b-4272.md` — transcript from same meeting (part 2)
   - `Fraction Elevat3 Meeting notes 03162026 Houston.xlsx - Sheet1.pdf` — Elevat3 team's own meeting notes (PDF export of spreadsheet)

2. **Read all existing research docs** that had been created in prior sessions:
   - `new-features/rate-shop/` — API research, UI implementation plan, Lighthouse analysis
   - `new-features/reservation-activity-data/` — HotelKey API research, storage architecture
   - `new-features/str-costar-integration/` — implementation plan
   - `new-features/user-management/` — granular permissions assessment
   - `improvements/database-schema-optimization.md` — schema optimization recommendations

3. **Created `roadmap.md`** — master roadmap with 18 epics across 4 phases, consolidating every idea from all sources. Includes feature tables with status, a gap analysis of 14 items that had no prior documentation, key dates/deadlines, and a people directory.

4. **Moved docs out of `elevat3-ui`** — docs are cross-cutting (they reference the API, UI, mailer, etc.) so they don't belong inside any single repo. Moved from `elevat3-ui/docs/` to `fraction/docs/`.

5. **Reorganized directory structure** — replaced the inconsistent `new-features/` + `improvements/` + loose files layout with:
   - `meetings/` — raw source material (transcripts, notes) with date-prefixed filenames
   - `epics/` — one folder per epic, containing all research, plans, and assets
   - `roadmap.md` at the top level

6. **Updated all internal cross-references** — every `docs/new-features/...` and `docs/improvements/...` path in roadmap.md and schema-optimization.md was updated to the new `epics/...` paths. Verified zero stale references remain.

7. **Renamed to `elevat3-docs`** and initialized as a standalone git repo connected to `git@github.com:matt-fraction/elevat3-docs.git`.

### Gap analysis — new items captured

These items emerged from the March 16 Houston meeting but had no existing documentation prior to this session:

1. Daily Detail Screen — the core RM working screen (TOP PRIORITY)
2. Ownership Daily Summary / Rollup — owner-facing consolidated view (TOP PRIORITY)
3. Data Pipeline Observability — error logs, status visibility, false-active bug
4. Email ingestion fixes — case sensitivity, CSV support, single alias
5. STLY calculation in system
6. Lighthouse June 2026 transition deadline
7. 7-day operations (currently M-F only)
8. Onboarding improvements — tracker, automated requests, portal
9. Testing/QA process — automated testing, SMS for 2FA
10. AI/Agentic features — Island browser, support agent, anomaly detection
11. All Phase 3 dashboards — cancellation, heat maps, booking window, LOS, etc.
12. Choice April 1 deadline, Marriott April 1 deadline
13. Night audit → email → RM response timing requirements
14. Local install option for reservation activity on property owner computers
