# Site review 2026-12-22 (PROPOSE-ONLY, nothing applied)

Method: crawl of 159 sitemap URLs plus internal links; screenshots at 1568px and 390px; two research passes covering 60 vendors, Dec 1-22. Quiet results for most vendors rest on one search each.

## Health
All URLs 200, no PHP errors, median 0.39s, no duplicate titles or descriptions. 17 titles over 70 characters.
Weekly auto-ingest email arrived Dec 7, not Dec 14 or 21. Cause unknown (WP login needed).
Search Console, Dec 7: "Blocked due to access forbidden (403)". A Googlebot user agent gets 200 on / and /vendors/clay/. URL list needed.

## A. Data: confirmed changes
| Where | Now | Should be | Source |
|---|---|---|---|
| vendor 68 Claude | Series D+, $965B, Opus 5.5, Sonnet 5.5 | Public (Nasdaq: ANT). IPO priced Nov 18 at $83, closed Nov 20, ~$93.5B gross incl. option. Opus 5.6 $4/$20, Sonnet 5.6 $2/$10 | anthropic.com/news/ipo-close; platform.claude.com pricing |
| vendor 68 SWOT | 200K context; "Gemini 2.0 Pro", "Llama 3.1"; $61.5B valuation | Rewrite against current docs | same |
| vendor 361 OpenAI | GPT-6.2 Astra as flagship | GPT-6.3 Astra $8/$40 (Dec 11) | developers.openai.com changelog |
| vendor 360 Gemini | Argon $4/$20 current | Argon deprecated Dec 15 (routes to Carbon); add Helium $1.50/$7.50 (Dec 18) | aistudio.google.com changelog |
| comparison 464, quiz stack-rules.json | same model names | follow the above | same |
| vendor 88 Salesforce | "results are due December 2" | FQ3 revenue $11.63B +13%; FY27 guide $46.25-46.40B; no Agentforce ARR in the release | Salesforce release |
| vendor 74 HubSpot | nothing after Nov 12 | Tofu team agreement (Dec 8, not closed); seats-plus-credits test in Europe; net new ARR negative this year (Dec 9, company-stated) | tofuhq.com; Barclays transcript |
| vendor 89 ZoomInfo | latest deal DoubleO.ai | acquired Lavender Dec 10, terms undisclosed; tracker event | zoominfo.com newsroom |
| vendor 63 Clay | Free, then Launch $167 | add Flex $50/mo (Dec 8) | clay.com/pricing |
| vendor 181 lemlist | Bootstrapped, 2022 | $90M all-secondary, Noteus Partners, closed Dec 2; no new money to the company; $65M ARR (company-stated) | lemlist.com blog |
| post 820 Nov column | Five9 "agreeing to buy" Level AI | closed Nov 24, $325.0M cash | Five9 8-K |
| market caps | HubSpot ~$12B, ZoomInfo ~$1.2B, Salesforce ~$171B (Aug) | ~$7.9B, ~$0.7B, ~$124B (Dec 21) | CompaniesMarketCap (aggregator) |
| check by eye | Typeform $25, Instantly Hypergrowth $97 | live pages differ, internally inconsistent | vendor pages |
| verify | Default last round 2024-07-22 | Series A reported Jun 16 2026 | ContentGrip (single source) |

Stacks contradict the profiles: pre-seed cites Clay $149, Instantly $37, Attio $34; seed cites Clay $149 beside $167. Series A and Enterprise stacks last edited Apr-May; Series B and C Jul 4.
Old profiles: tally, expandi (May); sable, alta, netomi, relevance-ai, dreamdata, actively-ai (Jul). Comparisons 6sense-vs-demandbase and phantombuster-vs-heyreach (Apr); 18 more dated Aug.
Leads, do not publish: Decagon ~$6B talks; $5B Series E; OpenAI "$11B closed".

## B. Design: defects
1. Mobile map: 41 of 60 dots squashed (e.g. 31x31 renders 31x8). Flex column item without flex-shrink:0 on .gl-mm2-dot__chip. Axis labels cut off.
2. Report banner title is dark (rgb 26,32,44) on blue. .gl-ih-title has no colour, so the theme heading colour wins.
3. Homepage flagship pairs the Q4 headline with the Q2 2026 map image (front-page.php:24, hard-coded slug).
4. Latest deals strip sits against the left edge on wide screens: .gl-pulse-strip margin 1.25rem 0 overrides .glhp-boxed margin auto (style.css:3173).
5. "Top scale" ranks 6sense ($5.2B) above Clay ($7.1B) and omits Sierra ($30B): every valuation of $5B+ scores 88 (inc/market-map.php:19).
6. Post cover crops its own GTMLENS band, then a second banner repeats the title.
7. Vendor page shows "Total raised $1.6B" next to a $1.75B round (Sierra).
8. Low-contrast greys: 192 text elements on the tracker, 73 on the homepage (mobile audit, WCAG AA).

## C. Design: improvements
- Homepage mobile is 11,679px tall; map 3,155px, vendor categories 2,384px. Tracker is 26,911px.
- No site search. Quiz is "5 minutes" on the homepage, "90 seconds" on its page.
- Latest Comparisons is not sorted by update date. Pending deals are not marked in the deals strip.
- Vendor takes stack dated updates; the current view is hard to find.
- Map needs label collision handling and a list view on phones; tenth category for Q1 2027.

## APPLIED 2026-12-22 (user-approved)
- 79 text and field edits across 16 records (payload: monitor/apply/2026-12-22.json). Events #831 (Anthropic $65B, May 28; previously derived from the vendor row) and #832 (Lavender, Dec 10). Anthropic IPO shows as an 'ipo' row derived from vendor 68; excluded from GTM totals.
- Six design fixes live (style.css, front-page.php, single-vendor.php, inc/market-map.php); live = repo.
- Extra corrections found while applying: HubSpot CFO handover date (Feb 11, 2027, not Nov 30); lemlist's unsourced ~$15M raised removed; quiz Clay entry $54 -> Flex $50 ($54 was only the actions component of Launch); Typeform $28 annual; Instantly Hypergrowth $107; stale Clay, Instantly, Attio, HubSpot, lemlist and Artisan prices in the seed and pre-seed stacks.
- Not applied: HubSpot net-new-ARR and Europe pricing-test claims (transcript could not be opened); Default Series A date (single source).
- Still open: map label collisions; section C improvements; Series A/B/C and Enterprise stacks not re-verified.

## CHECKED 2026-12-23 (live)
- All 79 edits were applied. 72 read back exactly or as intended blanks; the other 7 were deliberately replaced later (ZoomInfo and lemlist text, dates, seed stack, one deleted Claude line confirmed gone). Both events are live. 159 URLs return 200.
- Closed since: map label collisions, search, quiz wording, pending badges, phone list, Default Series A date (May 27, 2026, Default's own post), weekly import (ran Dec 21).
- Still open: homepage "Latest comparisons" sorts by publish date, not update date; 17 titles over 70 characters; Series A, B, C and Enterprise stack text not re-verified; old profiles (actively-ai, dreamdata, netomi, relevance-ai: Jul 4; alta, sable: Jul 23); comparisons 6sense-vs-demandbase and phantombuster-vs-heyreach (Apr 30) and 16 from Aug; Search Console 403 list (needs the owner's login).
- HubSpot net-new-ARR and Europe pricing-test claims remain unpublished on purpose (source could not be opened).
