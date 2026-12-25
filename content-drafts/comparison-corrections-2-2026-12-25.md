# Corrections for five more comparisons (LIVE 2026-12-26, checked on the public pages)

Thirty-seven changes. Checked on December 25, 2026 against the pricing pages of Clay, Apollo, RB2B, Warmly, ZoomInfo and Gong, and against our own vendor profiles. Spotlight.ai's site refuses automated reads, so its $20 and $40 prices come from a search result showing its pricing page and FAQ; they match our profile.

## Decide first
**Three rows change winner**, marked in bold:
1. Apollo + Smartlead vs Clay, total cost: Clay to Tie.
2. Spotlight.ai vs Gong, data quality: Spotlight.ai to Tie.
3. Spotlight.ai vs Gong, AI features: Spotlight.ai to Tie.

**Two verdicts change direction as a result:** Spotlight.ai no longer "wins on AI analysis depth", and RB2B's free plan is no longer a reason to pick it for naming people.

## Also found on our profiles, not drafted
- **Apollo:** says 275M+ contacts and "1 million users in 2023". Apollo's pricing page now says 240M contacts and 600,000 companies.
- **Clay:** the opportunities section still says "building out its own sequencer would…", but it has one, and the same profile says so elsewhere.

## Left alone (no source, but not shown to be wrong)
Setup times ("under 4 hours", "2–4 weeks", "within 48 hours", "1–2 weeks") and Gong's "significant share of the Fortune 1000".

## Corrections

### diy-apollo-smartlead-vs-clay (#190)

**1. Pricing transparency.** Wrong Clay prices ($54, $185); leaves out Flex and the sequencer.

- Now: Apollo: Apollo Basic at $49/month plus Smartlead Base at $39/month is $88/month for a working outbound stack. Clay restructured its pricing in March 2026 around a unified Actions metric with zero-markup data pass-through: Launch starts at $54/month on annual billing (180,000 actions/year, or $167/month on monthly billing) and Growth at $185/month annual. The old Starter/Explorer plan names and their $149-$499 price points no longer exist. The sticker gap is real for pre-revenue companies and it narrows the moment you add the enrichment providers, personalisation tooling and CRM sync middleware that Clay replaces in the DIY stack.
- New: Apollo: Apollo Basic at $49 a month (billed annually) plus Smartlead Base at $39 is $88 a month. Clay's Flex plan is $50 a month, Launch $167 and Growth $446 (Launch and Growth billed annually). Clay now includes its own email sequencer, so a small team may not need a separate sending tool.

**2. Data quality / product depth.** "15–25% higher email deliverability" and "97 other providers" have no source.

- Now: Clay: Clay's enrichment waterfall — running a contact through Clearbit, Apollo, ZoomInfo, LinkedIn, and 97 other providers in sequence with fallback logic to maximize match rate — produces materially higher contact data completeness than Apollo alone. Teams that have run A/B comparisons consistently report 15–25% higher email deliverability on Clay-enriched contact lists versus Apollo-only lists due to better email validation and mobile data layering.
- New: Clay: Clay can try many data providers in turn until one has the answer, and says it connects to more than 200. That usually finds more contacts than a single database. Test both on a sample of your own list, because we have found no independent figure for the difference.

**3. Integration breadth.** Old provider count; leaves out that CRM sync needs Growth.

- Now: Clay: Clay integrates natively with 100+ enrichment providers, HubSpot, Salesforce, Smartlead, Instantly, and HeyReach — replacing the middleware layer that the DIY stack requires to connect its components. Apollo+Smartlead's integration surface covers CRM sync and basic sending but requires Zapier or n8n as middleware for enrichment triggers, CRM field updates, and reply routing that Clay handles natively.
- New: Clay: Clay connects to more than 200 data providers and to Smartlead, Instantly and HeyReach. Automatic CRM updates start on the Growth plan. The Apollo and Smartlead pair often needs Zapier or n8n to pass data between tools.

**4. Total cost of ownership.** Clay's win used a Growth price of $185; it is $446. **Changes the winner from Clay to Tie.**

- Now: Clay: The fully loaded comparison flips once operator time is priced. Apollo Professional ($99/month) plus Smartlead Pro ($94/month) plus middleware ($50-$200) plus a standalone enrichment tool ($100-$300) totals roughly $343-$693/month — at or above Clay's Growth tier at $185/month annual, which consolidates all of it. Teams that audit this honestly consistently find the DIY stack more expensive above about 1,000 enriched contacts a month.
- New: Tie: On price alone the pair is cheaper: $88 a month against $167 for Clay Launch, or $446 for Growth if you need CRM sync. Clay can still cost less overall if it replaces a separate enrichment tool and hours of upkeep. Add up what you would really pay for those before deciding.

**5. Verdict.** "Most teams" has no source.

- Now: in a single platform — which is most teams above the seed stage.
- New: in a single platform.

**6. When to choose the first.** $167 less $88 is $79.

- Now: the $200/month savings between DIY and Clay is meaningful to your burn rate — start with the DIY stack, build a Clay workflow in a free trial, and migrate when the operator time cost exceeds the subscription savings.
- New: the difference of about $80 a month between the pair and Clay Launch matters — start with the pair, try a Clay workflow on its free plan, and move when upkeep takes more time than it saves.

**7. When to choose the first.** Clearbit is no longer sold on its own; HubSpot bought it in 2023.

- Now: exceeds what Apollo+Clearbit would cost for the same data — run the per-contact unit economics comparison before auto-renewing.
- New: is more than another data provider would charge for the same data — compare the cost per contact before you renew.

**8. Article text.** True once the rows above are fixed.

- Now: The plan names, prices and credit math below reflect Clay's earlier plans and have not been recalculated.
- New: Prices on this page were updated in December 2026.

### clay-vs-apollo (#77)

**9. Data Breadth and Accuracy.** Old counts (100+ and 275M+); leaves out Apollo's own waterfall enrichment.

- Now: Clay: Clay's waterfall enrichment pulls from 100+ providers (Clearbit, Apollo, LinkedIn, Hunter, Prospeo, and more), routing to the next source if the first fails. Apollo's database of 275M+ contacts is deep but a single source — gaps in mobile numbers and enterprise firmographics are not filled by a fallback. For GTM teams where data quality directly drives reply rates, Clay's waterfall architecture has a measurable edge.
- New: Clay: Clay can check more than 200 data providers and moves to the next one if the first has no answer. Apollo relies mainly on its own database, which it puts at 240M contacts, and also offers waterfall enrichment. If data quality drives your results, test both on a sample of your own list.

**10. Sequencing and Sending.** Says Clay cannot send email. It can.

- Now: Apollo: Apollo has a native sequence builder, power dialer, and LinkedIn step support. Clay has no native sending layer — it integrates with Smartlead, Instantly, or Apollo as the downstream sender. If sequencing is the primary job, Apollo is a complete answer; Clay is not.
- New: Apollo: Apollo has an email sequencer and a dialer built in. Clay now has its own email sequencer too: up to 1,000 active leads on Flex and no limit on Launch. Apollo is still the fuller answer if reps also make calls.

**11. Pricing at Scale.** Wrong Clay prices; Clay does not charge per seat, which matters for bigger teams.

- Now: Apollo: Apollo's $49/month Basic plan bundles data, sequencing and a dialer. Clay restructured its pricing in March 2026 around a unified Actions metric with zero-markup data pass-through: Launch starts at $54/month on annual billing (180,000 actions/year, or $167/month on monthly billing) and Growth at $185/month annual. The old Starter/Explorer plan names and their $149-$499 price points no longer exist. That makes the comparison per-action rather than plan-versus-plan: for teams under about 2,000 contacts a month Apollo's all-in cost is still consistently lower, while Clay's advantage appears at enrichment volumes where waterfall accuracy reduces wasted credits.
- New: Apollo: Apollo Basic is $49 a seat a month, billed annually, with data, sequences and email in one plan. Clay is $50 a month for Flex, $167 for Launch and $446 for Growth (Launch and Growth billed annually), with no charge per seat. Against Launch, Apollo is cheaper for up to three people. For a larger team, compare the seat total with Clay's credits.

**12. AI and Personalization Quality.** "Powered by Claude" and "cannot match" have no source here. (I am made by Anthropic, so please check this one.)

- Now: Clay: Claygent (Clay's AI agent layer, powered by Claude) can research a prospect's LinkedIn, recent posts, company news, and funding history to generate a contextually personalized email — a level of AI enrichment Apollo's AI writing assistant cannot match as of Q1 2026. Apollo's AI features accelerate template-based personalization; Clay's enable research-based personalization.
- New: Clay: Clay's research agent, Claygent, can look up a prospect's company news and funding and use it to write a more specific email. Apollo also has an AI assistant and agents. We have not compared the output, but Clay gives you more control over what gets researched.

**13. CRM and Ecosystem Integration.** Says Clay needs Zapier or a webhook; Growth includes CRM sync.

- Now: Tie: Both integrate with HubSpot and Salesforce, though the integration quality differs: Apollo has native two-way sync; Clay connects via webhook or Zapier/Make for most CRM targets. Neither has a native CRM. For teams standardized on HubSpot, Apollo's native sync is less friction; for teams with custom CRM setups or Attio/Folk, Clay's webhook model is more flexible.
- New: Tie: Both connect to HubSpot and Salesforce. Apollo includes core integrations from Basic. Clay's automatic CRM sync starts on Growth, at $446 a month. If keeping the CRM up to date is the main job, Apollo gets you there for less.

**14. Valuation and Longevity Risk.** Our Clay profile says $317M, not $319M; "1M+ users" dates from 2023.

- Now: Tie: Apollo is a Series D company with a $1.6B valuation, 1M+ users and $251M raised — but that valuation was set in August 2023 and it has not raised since. Clay has moved the other way: a $115M Series D in September 2026 priced it at $7.1B, more than double the $3.1B of its August 2025 Series C, taking total funding to roughly $319M. Both are well capitalised; the live question is whether Clay can grow into an expanding multiple while Apollo's is three years stale.
- New: Tie: Apollo was valued at $1.6B in August 2023 and has not announced a round since. Clay raised $115M in September 2026 at $7.1B, taking its total to about $317M. Neither looks short of money. Clay has more growth to live up to, and Apollo's valuation is over three years old.

**15. When to choose the first.** Same as the sequencing row.

- Now: where Clay orchestrates enrichment and feeds a dedicated sending tool.
- New: where Clay handles enrichment and sends through its own sequencer or a tool such as Smartlead.

### rb2b-vs-warmly (#107)

**16. Verdict.** Free plan does not identify people; HubSpot already owns Warmly.

- Now: RB2B wins on person-level identification and free-tier accessibility for SMB teams; Warmly — which HubSpot agreed to acquire in June 2026 — still wins on account-level signal depth and workflow orchestration, but is now effectively a HubSpot-first bet.
- New: RB2B suits small teams that want to know who visited their site, from $79 a month. Warmly, which HubSpot bought in June 2026, does more with each visitor, including chat and automated follow-up, but starts at $10,000 a year and is likely to favor HubSpot users.

**17. Pricing transparency.** "100 person-level identifications" free and "$700/month" are both out of date.

- Now: RB2B: RB2B's free tier (100 person-level identifications per month as of Q1 2026) is the most generous in the category and requires no credit card. Warmly's pricing starts around $700/month for the Team tier — a significant entry cost that is justified for mid-market teams but steep for early-stage companies.
- New: RB2B: Both publish prices. RB2B's free plan identifies 150 companies a month but no people. Naming people starts at $79 a month (300 visitors), and business emails at $149. Warmly starts at $10,000 a year.

**18. ICP fit for SMB.** Says the free plan is enough for person-level outreach.

- Now: RB2B: RB2B is the default recommendation for companies under 50 employees with website traffic between 1,000–10,000 monthly visitors. The free tier is sufficient for most early-stage outbound motions, and the Slack-to-LinkedIn workflow requires zero infrastructure investment.
- New: RB2B: RB2B is the easier start for a small company with US traffic. The free plan shows whether the right companies visit; you need Starter to see people. Names are available for US visitors only.

**19. ICP fit for enterprise.** Leaves out that the extra signals are a paid add-on.

- Now: Warmly: Warmly's account-level signal aggregation — combining website visits, G2 intent, Bombora B2B intent, and job change signals — is what enterprise revenue operations teams need for territory-based prioritization. RB2B's person-level alerts are tactically useful but not sufficient for account-based programs at enterprise scale.
- New: Warmly: Warmly combines website visits with lead routing, CRM sync and live chat, which suits a larger sales team. Intent data, hiring and funding signals cost another $10,000 a year.

**20. Data quality / product depth.** Refers to Clearbit data we could not confirm; no match rates.

- Now: Warmly: Warmly enriches identified accounts with Clearbit and LinkedIn data, overlays third-party intent signals, and scores accounts based on composite visit-plus-intent patterns. RB2B's identification accuracy is high for person-level matching but the enrichment layer beyond name and LinkedIn profile is thin compared to Warmly's stack.
- New: Warmly: Warmly identifies companies and contacts and adds routing and follow-up. RB2B says its lower plans identify 15–20% of visitors and Pro+ 35–45%. We found no comparable figure for Warmly, so run both on your own site before you choose.

**21. Integration breadth.** Says RB2B has no direct CRM connection.

- Now: Warmly: Warmly integrates natively with Salesforce, HubSpot, Outreach, Salesloft, and Slack with bidirectional record sync. RB2B's primary integration surface is Slack alerts and a Zapier connection; CRM sync is webhook-based and requires configuration.
- New: Warmly: Warmly includes CRM sync and more than 40 integrations. RB2B connects to HubSpot, Salesforce, Clay and Zapier from its Pro plan, at $149 a month; cheaper plans only send alerts to Slack or Teams.

**22. AI-native features.** States a closing date we cannot confirm; leaves out the price.

- Now: Warmly: Warmly added AI-driven account prioritisation in 2025 that scores inbound intent signals and surfaces the highest-probability accounts for SDR outreach. Since the HubSpot acquisition closed on June 30, 2026 that roadmap has been folded into HubSpot's own agent packaging, which was itself repackaged in July 2026 when Breeze was retired in favour of Agent Hub. RB2B's AI remains limited to identity-matching accuracy — no generative or scoring layer.
- New: Warmly: Warmly sells AI chat and an agent that qualifies visitors, on plans from $20,000 a year. HubSpot now owns it, so expect it to fit HubSpot's own agents over time. RB2B sticks to identifying visitors.

**23. Total cost of ownership.** "$700/month floor", "4–5x" and "frequently yes" are wrong or have no source.

- Now: RB2B: For companies under 100 employees, RB2B's free-to-$149/month range is materially cheaper than Warmly's $700/month floor. The question is whether Warmly's signal depth generates enough incremental pipeline to justify the 4–5x cost premium — for teams with active SDRs and an ABM motion, the answer is frequently yes.
- New: RB2B: RB2B costs $948 a year on Starter and from $1,788 on Pro. Warmly starts at $10,000. Warmly is worth the gap only if you will use its chat, routing and follow-up, not just the visitor list.

**24. When to choose the second.** Wrong: RB2B's plans go up to 2.5 million visitors a month. (Delete.)

- Now: - Your website traffic exceeds 10,000 monthly unique visitors and RB2B's identification volume caps are constraining your workflow.
- New: (delete)

### apollo-vs-zoominfo (#109)

**25. Verdict.** ZoomInfo's new prices are out.

- Now: Apollo wins on published, stable pricing and remains the rational default for SMB and mid-market prospecting; ZoomInfo is still materially deeper on enterprise direct dials, org charts and intent — but it is repricing from seats to hybrid consumption from late Q3 2026, so sign it with migration protection and price-equivalence in writing rather than trusting the current model to survive your contract.
- New: Apollo is the better default for small and mid-sized companies: it costs less to start and its pricing has not just changed. ZoomInfo is still deeper on direct phone numbers, org charts and intent data at large companies. It published new credit-based prices in December 2026, from $3,000 a year, so existing customers should get price protection in writing before moving to them.

**26. Pricing-model stability.** Stops at the August announcement.

- Now: Apollo: ZoomInfo announced on Aug 5, 2026 that it is moving from seat-based licensing to hybrid consumption pricing, starting late Q3 with migrations running through 2027. Get price-equivalence commitments for your current usage profile in writing before agreeing to migrate.
- New: Apollo: ZoomInfo announced in August 2026 that it was moving away from seat licenses, with customers moving over through 2027. In December it published the new packages: credits, or an unmetered option with fair-use limits. If you are an existing customer, get a written price for your current usage before you move.

**27. Vendor risk.** Market value was $1.2B in August.

- Now: Tie: Uncomfortable on both sides. ZoomInfo is profitable but flat — Q2 2026 revenue $310.4M, up 1.2% YoY, market cap about $1.2B in late Aug 2026 and down roughly 63% in a year. Apollo is private on a $1.6B valuation set in Aug 2023 with no round since. Keep change-of-control clauses tight either way.
- New: Tie: Both carry some risk. ZoomInfo is profitable but barely growing, and its market value was about $0.7B on December 21, 2026. Apollo is private, on a $1.6B valuation from August 2023 with no round announced since. Ask both for a change-of-control clause.

**28. Article text.** Same.

- Now: It means the contract you sign this quarter is priced on a model the vendor has already announced it is replacing, and it means your bill will eventually track agent-driven query volume rather than headcount.
- New: In December 2026 it published the result: packages from $3,000 a year (Starter) and $10,000 (Pro), bought in credits, plus an unmetered option with fair-use limits. Your bill can now follow what you use, not how many people you have.

**29. Article text.** ZoomInfo now starts at $3,000; an Apollo seat is $588 a year.

- Now: and the whole thing costs a rounding error of a ZoomInfo contract
- New: and one seat costs far less than a ZoomInfo contract

**30. Article text.** Out of date.

- Now: and a market capitalization that stood at roughly $1.2B in late August 2026, down about 63% over twelve months and far below its 2021 peak
- New: and a market capitalization of about $0.7B on December 21, 2026, far below its 2021 peak

### spotlight-ai-vs-gong (#187)

**31. Verdict.** Follows from the rows below.

- Now: Spotlight.ai wins on AI analysis depth, pricing, and product velocity for mid-market teams evaluating net-new; Gong wins on enterprise integration breadth, historical data moat, and the organizational trust that comes from 5,000+ customer companies.
- New: Spotlight.ai is the cheaper choice and publishes its prices, which suits a smaller team buying its first call analysis tool. Gong is the safer choice for a large sales team: it connects to more tools and says it has more than 5,000 customers. We have found no independent test of which analyzes calls better.

**32. Pricing transparency.** "40–60% below" and Gong's "$1,400–$1,600" have no source.

- Now: Spotlight.ai: Spotlight.ai publishes pricing with a per-seat model that community benchmarks put at 40–60% below Gong's equivalent package. Gong's pricing is entirely sales-quoted with no published list price; enterprise contracts typically start at $1,400–$1,600 per seat per year with annual commitments and multi-product bundle pressure from Gong's sales team.
- New: Spotlight.ai: Spotlight.ai publishes prices: $20 per user a month for conversation intelligence and $40 for deal intelligence, billed annually. Gong publishes none. It says it charges per user plus a platform fee based on team size.

**33. Data quality / product depth.** "Head-to-head community comparisons" has no source. **Changes the winner from Spotlight.ai to Tie.**

- Now: Spotlight.ai: Spotlight.ai's LLM-native transcript analysis — built on modern transformer architecture rather than retrofitted onto legacy NLP — produces more accurate topic detection, objection identification, and sentiment analysis than Gong's equivalent features based on head-to-head community comparisons in 2025. Gong's strength is not analysis quality but the breadth of downstream workflows it enables: deal inspection, pipeline risk scoring, and forecast call-out built on seven years of model training data.
- New: Tie: Both transcribe calls, pick out topics and flag deal risk. We have found no independent test of accuracy, so run both on the same set of your own calls.

**34. AI-native features.** "More accurate" and "architectural debt" have no source. **Changes the winner from Spotlight.ai to Tie.**

- Now: Spotlight.ai: Spotlight.ai's core product is AI-native — every feature is designed around LLM inference on call transcripts rather than added as a feature layer on top of a recording platform. AI-generated call summaries, next-step extraction, and deal risk signals from conversation patterns are more accurate and configurable in Spotlight than Gong's equivalent Gong AI features, which carry architectural debt from the pre-LLM era.
- New: Tie: Spotlight.ai was built around newer AI models from the start. Gong has added AI across a larger product. Being newer does not prove better results, and we have not compared them.

**35. Total cost of ownership.** "$25,000–$35,000" does not fit Spotlight.ai's own prices; the Gong range has no source.

- Now: Spotlight.ai: For a 20-rep sales team, Spotlight.ai's all-in cost including implementation is estimated at $25,000–$35,000/year. A comparable Gong deployment — license, implementation partner fees, and ongoing admin overhead — typically lands at $60,000–$90,000/year. The 2–3x TCO gap is Spotlight's primary wedge and the reason its sales motion is winning competitive deals against Gong renewals.
- New: Spotlight.ai: At list price, 20 users cost $4,800 a year for conversation intelligence or $9,600 for deal intelligence. Gong does not publish prices, so ask for a quote that includes the platform fee and setup before you compare.

**36. Vendor risk / ecosystem.** Says Spotlight.ai raised "about $20M". Our profile removed that figure as unsourced.

- Now: Gong: Gong's scale — a customer base it reports in the thousands, roughly $584M raised and established revenue — makes it a safer vendor-risk bet than Spotlight.ai, a company founded in 2022 with about $20M raised competing against an incumbent with a large funding and scale advantage. The counterweight is Gong's own overhang: a $7.25B valuation set in 2021, no IPO, and an acquisition arguably more probable than a listing. Enterprise buyers on a three-year horizon should weight both.
- New: Gong: Gong is the safer long-term choice: it says it has more than 5,000 customers and it has raised about $584M. Spotlight.ai was founded in 2022 and says it raised only a small angel round, then grew on customer revenue. Gong has its own question marks: a $7.25B valuation from 2021 and no date for going public.

**37. When to choose the first.** No source for "more accurate".

- Now: AI-native transcript quality — more accurate topic detection, objection tagging, and sentiment analysis — is your primary use case rather than
- New: Call summaries and topic tracking are your main need, rather than
