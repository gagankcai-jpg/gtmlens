# Acquired vendors: false tracker entries (checked Dec 23, 2026)

**Status: approved Dec 23, 2026 (four vendors and the Bootstrapped rows). The tracker rule was approved and added later the same day.

**Checked:** 60 profiles, 69 deal records and all 102 tracker rows. Five profiles are marked Acquired.

**Cause:** the tracker builds a row from each profile's stage and last-round date. When a profile is changed to "Acquired", its old funding round is relabelled as an acquisition, unless a deal record with the same date is linked to the profile.

| Vendor | What the tracker shows | What is true | Proposed fix |
|---|---|---|---|
| Warmly (100) | Second M&A row: Feb 1, 2024, $23M | No such deal. Last round was $6M Series A+, Feb 2025; Series A was $11M, Oct 19, 2023. HubSpot deal announced Jun 30, 2026 | Add both rounds as their own records. Set the profile date to Jun 30, 2026 and clear the $23M round size. Change total raised from $23M (no source) to about $22M (HubSpot's page) |
| Highspot (332) | Second M&A row: Jan 13, 2022, $248M | That was the Series F at $3.5B. The merger with Seismic completed Aug 18, 2026 | Add the Series F as a round. Set the profile date to Aug 18, 2026, clear the round size, replace the dead source link |
| Pipedrive (184) | Second M&A row: Apr 1, 2020 | Vista's majority investment was announced Nov 12, 2020, already in the tracker | Correct the profile date and link record 299 to the profile |
| Salesloft (104) | The Clari merger twice, both Dec 3, 2025 | One deal | Link record 317 to the profile |
| Chorus (153) | One row, Jul 12, 2021 | Correct | None |

**Same error on the profiles:** Warmly shows "Acquired · $23M · Feb 2024", Highspot "Acquired · $248M · Jan 2022" and Pipedrive "Acquired · Apr 2020". The date fixes correct these too.

**Effect on totals:** the headline and rolling figures are not affected. Of the six quarters in the chart, only Q4 2025 changes: 6 events becomes 5, dollars unchanged. In the full list, $271M is wrongly labelled as acquisitions ($248M Highspot, $23M Warmly).

**The other way round:** no profile of an acquired company is missing the Acquired label. Cresta is correctly still Series D+ because its deal is pending.

## Preventing a repeat
Three options:
1. **Recommended:** a small tracker rule. If a profile is Acquired and has a linked acquisition record, do not build a second row from the profile.
2. Rely on a checklist whenever a vendor is marked Acquired. No code, but this is how the errors got in.
3. Stop building rows from profiles and make every deal its own record. Cleanest, but it means creating about 50 records.

With option 1, the last private round must still be added as its own record first, or it disappears from the tracker. Cresta ($125M, Nov 2024) will need this when its deal closes.

## Separate finding, not part of these fixes
Eight "Bootstrapped" rows are not deals and have no source. Most dates look like placeholders (five are January 1): lemlist, Tally, PhantomBuster, Expandi, HeyReach, RB2B, Instantly, Smartlead. They carry no dollars. Suggested: remove them from the tracker and drop the date from those profiles. lemlist's real event, the $90M secondary of Dec 2026, is not equity raised by the company, so it needs the non-equity type still to be decided.

## Sources
- Warmly Series A+: https://www.warmly.ai/p/blog/warmly-closes-17-million-in-series-a
- Warmly Series A: https://techcrunch.com/2023/10/19/warmly-pivots-from-zoom-tool-to-directing-warm-leads-to-sales/
- Warmly total raised: https://offers.hubspot.com/startups/agentic-gtm-warmly
- Highspot Series F: https://www.highspot.com/blog/highspot-closes-248-million-series-f-round-to-accelerate-growth-and-product-innovation
- Pipedrive and Vista: https://www.pipedrive.com/en/newsroom/sales-crm-pipedrive-announces-majority-investment-from-vista-equity-partners
- Clari and Salesloft: https://salesloft.com/company/newsroom/clari-salesloft-merger
