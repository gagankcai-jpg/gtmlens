# Toolkit page changes (LIVE 2026-12-26, checked on the public page)

Page: /gtm-engineering/toolkit/ (#207). Nineteen text changes and a shorter search description. Checked against our six stack pages and current vendor profiles, not against vendors' sites again. The rule: this page should never recommend a tool at a size where its profile says wait or skip (decisions/2026-12-23-stacks-follow-profiles.md).

## Not drafted: on hold
Two passages favor Claude without a source. The owner put this kind of wording on hold on December 24, and the writer is made by Anthropic, so they are left alone:
- Section 3: "Claude from Anthropic is the dominant model in the category — it powers Clay's Claygent, most production AI SDR systems, and the call-intelligence features in Gong."
- Section 8: "a custom build using Claude + n8n + Clay… costs less, gives you full control over the prompt, and breaks less".

## Left alone (our opinion, or no source)
Mailbox advice (30 days of warm-up, 30–40 emails a day per mailbox), "3–6 months" to change CRM, and "the mistakes practitioners make… are remarkably consistent".

## Search description
- Now (227 characters): the current excerpt lists all eight slots.
- New (138): The eight kinds of tool a sales and marketing stack needs, which ones we would pick at each company stage, and which to leave until later.

## Changes

**1. 1. Enrichment.** "Most teams" has no source.

- Now: Apollo and ZoomInfo are the major underlying data providers; you can use them standalone, but most teams running a serious motion compose them through Clay.
- New: Apollo and ZoomInfo are large data providers. You can use either on its own, or through Clay.

**2. 1. Enrichment.** Our stacks add Clay beside Apollo, and ZoomInfo at Series C. "The only provider" has no source.

- Now: The day you hire your first full-time SDR or the day you need to enrich on a non-trivial signal (job changes, funding, technographics), you graduate to Clay. ZoomInfo is for enterprise teams with named-account programs and a budget to match — it is the only provider with the breadth and accuracy to support tier-1 ABM at scale.
- New: When you hire your first full-time SDR, or need signals such as job changes and funding, add Clay next to Apollo, provided someone will own it. Consider ZoomInfo once you have a large calling team and sell into big companies; in our stacks it first appears at Series C.

**3. 1. Enrichment.** The $40K figure predates ZoomInfo's published prices.

- Now: ZoomInfo is the right pick at enterprise scale, but for a Series A team paying $40K/year, you are subsidizing data accuracy you will never measurably use. The same dollar spent on Clay credits + Apollo will outperform on coverage of the accounts that actually matter to you. Buy ZoomInfo when you can name 200+ target accounts and have a real ABM motion to feed; not before.
- New: ZoomInfo now publishes prices, from $3,000 a year for Starter and $10,000 for Pro, so it is no longer out of reach for a small team. It is still an extra cost if Apollo already covers your accounts. Try it on a list of your own target accounts and compare the phone numbers before you commit.

**4. 2. Orchestration.** Our Zapier profile says buy for non-technical teams under 25,000 tasks a month.

- Now: Zapier is the right pick only if you're building a single-step workflow (form → Slack notification, calendar booking → CRM record) and want it done in 90 seconds with no operational burden.
- New: Zapier suits a non-technical team that wants the most app connections and the least setup. Check the cost once you pass about 25,000 tasks a month, because you pay for each task.

**5. 3. Model layer.** HubSpot dropped the Breeze brand in July 2026. The rest of this section is about Claude, GPT and Gemini and is on hold.

- Now: (Clay, Smartlead, HubSpot Breeze)
- New: (Clay, Smartlead, HubSpot)

**6. 4. CRM.** Our stacks keep HubSpot up to $50M in revenue.

- Now: HubSpot is the default for startups under $20M ARR — fast to set up, strong native integrations, generous free tier. Salesforce is the enterprise standard; if you're selling six-figure deals or running named-account programs, you'll end up here whether you want to or not.
- New: HubSpot is our default from pre-seed to Series C: quick to set up, with a free tier to start on. Salesforce is the enterprise standard, and it makes sense once you have complex territories, approvals or quoting, or when large customers require it.

**7. 4. CRM.** Same. The $5M and $20M limits also contradicted each other.

- Now: Pick HubSpot if you're under $5M ARR and want zero customization burden. Pick Salesforce only if you have an admin (full-time or fractional) — without one it becomes a swamp.
- New: Pick HubSpot if you want one system that a small team can run, up to about $50M ARR. Pick Salesforce above that, or earlier if buyers or your board require it, and only if you have an admin.

**8. 5. Outbound.** "Overtaken" and "dominant" have no source. Our Outreach profile says wait below 200 reps, not 20.

- Now: Smartlead has overtaken Instantly as the dominant cold-email sender in 2026, on the strength of its native HubSpot sync, infinite mailbox rotation, and AI personalization features. HeyReach is the LinkedIn equivalent. Apollo includes a sequencer that's adequate for teams under five reps; Outreach and Salesloft are the enterprise incumbents (worth the cost only if you have 20+ reps).
- New: Smartlead and Instantly are the main cold email tools. We pick Smartlead because it gives a technical team more control. HeyReach does the same job for LinkedIn. Apollo includes a sequencer that is enough for a small team. Outreach and Salesloft are built for large sales teams; for a new Outreach contract, we would wait until you have about 200 reps.

**9. 5. Outbound.** Our stacks add HeyReach at Series B, not seed.

- Now: For seed and Series A teams, Smartlead + HeyReach is the modern default — lower cost than Outreach, more deliverability infrastructure than Apollo, native AI features that the incumbents are still adding. Reach for Outreach or Salesloft only when your team is large enough that the workflow tooling (call recording, deal coaching, forecasting integration) becomes the bottleneck — not the sending capacity.
- New: For seed and Series A teams, start with Smartlead alone. Add HeyReach at Series B, when several people run LinkedIn outreach. Look at Outreach or Salesloft only when managing a large team, not sending email, is the problem: call coaching, deal tracking and forecasting in one contract.

**10. 6. Signals.** The free plan does not name people; Warmly's owner and price are missing.

- Now: RB2B is the breakout — person-level identification of US-based website visitors with a generous free tier. Warmly covers similar ground with a more polished workflow layer (Slack alerts, automated outreach triggers).
- New: RB2B identifies website visitors. The free plan names companies only; paid plans, from $79 a month, name individual people in the US. Warmly adds chat and automated follow-up, starts at $10,000 a year, and is now owned by HubSpot.

**11. 6. Signals.** Our stacks no longer include Warmly, and our 6sense profile says 50 or more salespeople.

- Now: Every Series A team should have RB2B installed (the free tier alone is enough to start). Add Warmly when you have 3+ reps and need automation around the alerts. Reach for 6sense or Demandbase only when you're running tier-1 ABM with a defined target list of 200+ accounts and a budget over $80K/year for intent data.
- New: If you sell in the US and get steady website traffic, install RB2B's free plan to see which companies visit, then decide whether names are worth $79 a month. Consider Warmly only if you will use its chat and follow-up and already run HubSpot. Leave 6sense and Demandbase until you have about 50 sales reps, a named-account program and someone to run it.

**12. 7. Call analysis.** Factors.ai is a marketing attribution tool, not a call recorder. Sybill, our pick at Series B and C, is missing.

- Now: Chorus (now part of ZoomInfo) is the close second. Factors.ai is the AI-native challenger expanding from analytics into intelligence. Spotlight.ai is the new entrant with a sharper agentic angle.
- New: Chorus now comes with every ZoomInfo package. Sybill and Spotlight.ai are cheaper options that publish their prices.

**13. 7. Call analysis.** "$1,400/seat/month" is wrong: that figure was a yearly estimate. Our Gong profile says 50 or more account executives.

- Now: Below that, the cost ($1,400/seat/month for Gong) doesn't justify the value — you can review calls manually. Above 10 reps, Gong becomes load-bearing infrastructure; below that, Factors.ai or Spotlight.ai at half the cost is the right pragmatic pick.
- New: Below that, review calls by hand. From about 10 account executives, start with Sybill, from $30 a user a month. Consider Gong at 50 or more account executives with an active coaching program. Gong does not publish prices, so get a quote that includes its platform fee.

**14. 8. AI agents.** "Most-Googled" has no source; now matches both profiles. The next sentence, which recommends building with Claude, is on hold.

- Now: 11x is the most-Googled name with mixed practitioner reviews. Artisan is the closest competitor with a similar pitch.
- New: 11x and Artisan are the best-known names. We would skip 11x for now, unless you are a large company that can run a short pilot with an exit clause. Artisan is the easier pilot for a small team.

**15. How to assemble.** The list jumps from Series A to Enterprise.

- Now: See the Series A Stack recipe.
- New: See the Series A Stack recipe.
  - Series B: Add HeyReach (LinkedIn), Sybill (call analysis) and Factors.ai (marketing attribution). About $3,100–$7,000/month. See the Series B Stack recipe.
  - Series C: Add ZoomInfo for the calling team, and stay on HubSpot. About $7,700–$15,200/month. See the Series C Stack recipe.

**16. How to assemble.** The failure rate has no source.

- Now: It is the most-pitched category in 2026 and the one with the highest failure rate among practitioners.
- New: It is heavily pitched, and we have found little independent evidence of results.

**17. Anti-pattern 2.** The three prices do not match our stacks, and self-hosted n8n has no licence fee.

- Now: Teams will spend $1,500/month on Clay, $400 on Smartlead, and $500 on RB2B — and then connect them with manual CSV exports and a Notion page tracking which spreadsheet got copied where. The orchestration tool that would tie this together costs $20/month self-hosted. Skipping it does not save money; it spends a GTM engineer's afternoon every Friday for a year.
- New: Teams pay for Clay, Smartlead and RB2B, then connect them with manual CSV exports and a spreadsheet of what was copied where. A tool that ties them together starts at about $20 a month. Skipping it does not save money if someone spends hours each week moving files.

**18. Anti-pattern 3.** Our stacks say about $50M, not Series B. The other figures have no source.

- Now: Series A teams who pick it because "we will need it eventually" lose 3–6 months to setup, fight against its data model, and end up using a third of the features. Pick HubSpot or Attio at Series A; migrate to Salesforce at Series B if you must.
- New: Teams that pick it because "we will need it eventually" pay for setup and administration long before they need them. Pick HubSpot or Attio at Series A, and stay there until about $50M ARR unless buyers or your board require Salesforce.

**19. Anti-pattern 5.** ZoomInfo now has a $3,000 plan, so it no longer belongs on this list.

- Now: ZoomInfo, 6sense, Demandbase, Gong, Outreach — all excellent at scale, all overkill at Series A.
- New: 6sense, Demandbase, Gong and Outreach are built for large teams and are too much for Series A.
