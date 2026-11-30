# Funding queue 2026-11-30 (weekly auto-ingest email, 2 candidates)

## APPLIED
- Published funding_event #802 Sierra, round, 2026-11-23: $1.75B Series F (stage field "Series D+") at $30B, led by Greenoaks and Lightspeed. Vendor 328, category 276. Sources: sierra.ai/blog/series-f-30b (primary, says "we're raising") + TechCrunch (says "has raised"). Pre/post-money and closing status not stated by either.
- Trashed #803 Rune (defense tech, out of scope): a re-import of #770, trashed Nov 23.
- Feed check: Sierra listed once for 2026-11-23, no duplicate (company, date) pairs. Q4 2026 rounds: Siena 17, Rox 100, Dreamteam 53, Sierra 1,750 = $1,920M (provisional).

## PROPOSED (not applied)
1. Sierra follow-through: vendor 328 funding fields/take/SWOT, posts 658 and 348, comparisons 349, 364, 467 and 390, vendor 361. All still give $15.8B as the current valuation. total_raised is not restated by Sierra: do not add 1,750 to ~1,600 without a source.
2. inc/cron-jobs.php:122: dedupe uses post_status 'any', which skips trash, so trashed items are re-imported. Fix: an explicit status list including 'trash'.

## APPLIED 2026-11-30 (both proposals, user-approved)
1. Sierra: vendor 328 (round, valuation, date 20261123, take, weakness, content), post 658 (table, position, multiple), post 348 (dated update note only), comparisons 349, 364, 467, 390, vendor 361. total_raised text is now "~$1.6B before the Nov 2026 Series F"; the numeric field stays 1600 as a lower bound. Comparison 349 "Valuation/ARR efficiency": Sierra -> Tie (~75x vs ~64x, Decagon's an unaudited third-party estimate).
   Left as dated history: posts 355, 365, 351, 470, 642, 787.
2. inc/cron-jobs.php dedupe now includes trash. Live = repo (sha f4ffe3e6).

## OPEN
- Post 658 prediction 1 ("Sierra does not publish an ARR figure before June 30, 2027") has resolved incorrect: $400M+ stated by Sierra on Oct 30, 2026 ($200M on Aug 31, before publication). Not annotated yet.
