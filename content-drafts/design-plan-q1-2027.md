# Design plan, Q1 2027 (draft, 2026-12-22)

Companion to `ai-gtm-market-map-q1-2027-plan.md`. **Phase 1 went live 2026-12-22.** Decisions A and B: the recommended options (see decisions/2026-12-22-design-plan-q1-2027.md). **Phase 2 items 7–9 went live 2026-12-22**: phones get the list; names are placed by script with no overlaps; category colours were dropped as a key (rings show vendor type). Item 10 belongs in the Q1 report. **Phase 3 is partly live** (Dec 23 check below).

## Goal
A reader on a phone can find a vendor, see our current view of it, and trust what is pending or dated, without scrolling through history.

## What we measured (Dec 22)
| | Now | Target |
|---|---|---|
| Homepage height at 390px | 11,679px (map 3,155; vendor categories 2,384) | about 7,000px |
| Funding tracker height at 390px | 26,911px, about 100 cards at once | under 6,000px on load |
| Text below WCAG AA contrast (mobile audit) | 192 elements on the tracker, 73 on the homepage | 0 on both |
| Vendor profiles with dated updates below older text | 33 of 60; median 243 words before the latest update | current view in the first screen |
| Vendor profiles with no labelled verdict | 33 of 60 | 0 |
| Site search | Works at `/?s=` and covers vendors; no search box anywhere | box in the header |

## Phase 1: before the map (small, independent)
1. **Search box in the header.** Search exists; add the form to the desktop menu and the mobile drawer. Label results by type (Vendor, Comparison, Insight). Done when a search for "Sierra" can be started from any page.
2. **Contrast.** Replace `#94a3b8` (about 2.6:1 on white; 18 uses in style.css, 2 in front-page.php) with the existing `--gl-text-muted` `#5A6272`. Then re-run the audit, which also flagged map chip colours.
3. **Pending deals.** (Built without a new field: a note that starts with "PENDING" marks the deal.) Show a "Pending" badge in the tracker and the homepage strip. Today "pending" appears only in the note, and Q4's $7.6B includes Braze's $5.66B, which has not closed. Show closed and pending totals separately.
4. **Tracker length.** Show 20 events, then "Show more". Filters and search still act on every event.
5. **One banner per report.** Hide the cover image on the article page and keep the title banner, which holds the page's H1. The cover stays on cards and social previews.
6. **Quiz wording.** The homepage says 5 minutes, the quiz page says 90 seconds. Time it, then use one figure.

## Phase 2: with the Q1 2027 map
7. **Phone view of the map.** Below 600px, replace the scatter plot with a list: categories as expandable rows, vendors sorted by scale, each with its type and one figure. Remove the separate "Vendor Categories" block on phones, which repeats it.
8. **Desktop map labels.** Show names only where they fit; use hover or focus for the rest. Done when no visible label overlaps a dot or another label at 1024, 1280 and 1568px.
9. **Category colours.** Five of the 14 categories share one grey. Give each its own colour or drop colour as a key.
10. **Two category systems.** The interactive map has 14 categories; the written map will have 10. Add a short table to the Q1 report showing how they line up. No theme change is needed for the tenth category: the interactive map already has CRM.

## Phase 3: vendor pages
11. **Current view first.** Add a short field: our view in 2–3 sentences, a verdict (buy / pilot / wait / skip, and for whom) and the date it was last reviewed. It sits above the analyst take. Dated updates move into a "What changed" list, newest first. The original take stays below, labelled with its date.
    - Start with the 9 profiles that have two or more updates, then the other 24 with one, then the rest.
    - A profile without the field looks the same as today.
12. **Logos.** All 60 profiles have an empty logo field, so pages fall back to initials and favicons. Decide whether to add them.

## Decisions needed
**A. What phones show instead of the map**
1. *List (recommended).* Readable, quick to scan, removes a duplicate section.
2. *Smaller plot, leaders only.* Keeps the visual, hides most vendors.
3. *Keep the plot.* No work; 60 dots in about 250px stay hard to read.

**B. How the current view gets written**
1. *New field, written per vendor (recommended).* Most accurate; about 60 short pieces that need your review.
2. *Move the latest update to the top automatically.* No writing, but updates are news items, not verdicts.
3. *Rewrite each take in full.* Cleanest page, loses the visible record of what we got wrong.

## Risks
- Changes go straight to the live theme; there is no staging site and no PHP on this machine. Ask Hostinger for a staging copy before Phase 2, or deploy one file at a time with the hash check used on Dec 22.
- Phase 3 is mostly editorial. A thin "current view" written in bulk would be worse than none.

## Not in this plan
Rebrand, new page templates, theme change, newsletter design.

## Status check, 2026-12-23 (measured on the live site)
| Item | Status | Measured |
|---|---|---|
| 1–6 Phase 1 | Done | 0 low-contrast text on home, tracker and a vendor page; tracker 5,902px on a phone |
| 7–9 Phase 2 | Done | 0 label overlaps at 1024, 1280, 1568px; phone homepage 7,651px against a target of about 7,000px |
| 10 Category table | Waiting | belongs in the Q1 report, last week of January 2027 |
| 11 Current view | Partly done | 12 of 60 profiles. 22 with one update and 26 with none remain. 23 of 60 have no verdict of any kind (target 0) |
| 11 "Current view in the first screen" | Done Dec 23 | moved under the vendor name: starts 335px down on a phone (was 1,062) and 267px on desktop (was 652). The verdict starts at 702–757px on an 800px phone screen, so shorter phones need a scroll to see it |
| 12 Logos | No decision | all 60 empty |
