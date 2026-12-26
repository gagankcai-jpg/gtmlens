# Fixes for five articles (LIVE 2026-12-26, checked on the public pages)

Twenty-five changes. The three playbooks are step-by-step guides, so they are corrected in place. The Vista article is a dated analysis, so it gets a visible correction at the top as well.

## Decide first
1. **RB2B playbook, EU advice (change 9).** The page says a filter in n8n or Make "eliminates your GDPR exposure". It cannot, because the filter runs after RB2B has already processed the visit. This is the most important fix. It is not legal advice; a lawyer should confirm the setup.
2. **Vista article, "the buyers we work with" (change 22).** Keep it if it is true. The draft changes it to "buyers who plan for them".

## Not changed (no source, but not shown to be wrong)
- RB2B: the 15–25% fit, 8–18% reply and 25–40% meeting rates, and the advice to try Warmly or Leadfeeder for EU traffic.
- HeyReach: acceptance rates, account-age risk and the other LinkedIn figures.
- Vista: the R&D and price-rise percentages, and the predictions about who is bought next.

## Changes

### RB2B playbook (#140)

Checked against: rb2b.com/pricing and /faq

**1.** Free and Pro limits are wrong; Slack is on every plan.

- Now: Pro plan ($149/month). The free plan limits you to 10 identifications per month and does not include the Slack or CRM integrations. The Pro plan allows unlimited identifications (subject to their data availability, not a hard cap you set).
- New: Pro plan, from $149/month for 600 identified visitors, then 25 cents for each extra one. The free plan covers 150 companies a month, names no people, and includes Slack. Starter ($79/month) names people but has no HubSpot or Salesforce connection.

**2.** Salesforce no longer needs Zapier.

- Now: RB2B has a native HubSpot integration; Salesforce requires a Zapier or Make middleware step.
- New: RB2B connects directly to both from the Pro plan.

**3.** RB2B describes its method differently, and its stated match rates have changed.

- Now: RB2B's pixel makes a reverse identity match between your site visitor's browser fingerprint and LinkedIn profile data. It does not access your visitors' LinkedIn cookies directly — it cross-references anonymized browser signals against RB2B's proprietary identity graph, which is built from users who have voluntarily connected their LinkedIn profile to RB2B's network (often via other RB2B customer sites they have visited). This is a probabilistic match, not a deterministic one. RB2B reports an identification rate of 20–35% of US business traffic — meaning roughly 1 in 4 visitors gets identified. The other 3 remain anonymous.
- New: RB2B says it matches visitors against a network of publisher sites, using cookies, device IDs and IP addresses. Some matches will be wrong, so check before you contact anyone. RB2B says it identifies 15–20% of visitors on Starter and Pro, and 35–45% on Pro+ (from $199/month). It names people in the US only.

**4.** New rate; the old range was also back to front.

- Now: a site getting 500 business visitors per week will generate 100–75 Slack messages per week (at 20–35% identification rate).
- New: a site with 500 US business visitors a week would get about 75–100 Slack messages a week on Pro (at 15–20%).

**5.** Same.

- Now: 20–35% of US business traffic identified by LinkedIn profile.
- New: 15–20% of visitors on Starter and Pro, 35–45% on Pro+ (RB2B's own figures).

**6.** The old sum came to about 0.2%, not "0.2–2.5%".

- Now: Multiply through: 27% identification x 20% ICP fit x 13% response x 32% meeting = approximately 0.2–2.5% of total website visitors convert to a meeting.
- New: Multiply through: 18% identified x 20% good fit x 13% reply x 32% meet = about 0.15%, or one to two meetings for every 1,000 US business visitors.

**7.** The page's own numbers do not support "a similar conversion rate".

- Now: RB2B can get you to a similar conversion rate on visitors who never filled a form — but only if your SDRs are fast and the outreach is relevant.
- New: RB2B will convert far fewer than that, so treat it as an addition to your forms. It works best when reps are quick and the message is relevant.

**8.** RB2B does not name people in the EU at all.

- Now: Their EU identification rates are materially lower (estimated 5–12% versus 20–35% for US traffic), making the product significantly less useful for EU-heavy sites regardless of legal considerations.
- New: It names people in the US only, so it is of little use for a site with mostly EU visitors. Company identification works worldwide, and RB2B says you need a consent tool if you use it outside the US.

**9.** **Most important fix.** The current advice says a later filter "eliminates your GDPR exposure". It cannot.

- Now: use the ip_country filter in your n8n/Make workflow to exclude EU visitors from RB2B processing entirely (filter out IP countries in the EU member state list). This eliminates your GDPR exposure and does not meaningfully reduce your addressable market if you are US-focused.
- New: set RB2B to US-only in your account settings, and ask your lawyer whether the script should load for EU visitors at all. A filter in n8n or Make is not enough, because it runs after RB2B has already processed the visit.

**10.** Follows from the new rates.

- Now: The 65–80% of visitors RB2B cannot identify remain anonymous.
- New: Most visitors will stay anonymous.

**11.** Clearbit is no longer sold on its own.

- Now: (Clearbit Reveal, Warmly's company-level identification)
- New: (RB2B's own company-level identification, or Warmly's)

**12.** No source. (Delete.)

- Now: Most teams with decent traffic and a responsive SDR motion hit break-even in the first 30 days.
- New: (delete)

### HeyReach playbook (#165)

Checked against: heyreach.io/pricing and /integrations

**13.** Plan names and prices are wrong.

- Now: Agency plan ($79/month per LinkedIn account, or $199/month for up to 5 accounts). The multi-account features that make safe scaling possible require at least the 3-account tier.
- New: Growth plan: $79/month for each LinkedIn account, or $59 each from 10 accounts. Annual billing costs about 20% less. The Agency plan ($999/month) covers 25 accounts. Every plan can run several accounts.

**14.** Salesforce is now listed as an integration.

- Now: HeyReach has a native HubSpot integration and a Salesforce integration via webhook.
- New: HeyReach lists integrations with both HubSpot and Salesforce.

**15.** I could not confirm $99.

- Now: Each account needs Sales Navigator ($99/month) for the audience building step.
- New: Each account needs LinkedIn Sales Navigator for the audience building step; check its current price with LinkedIn.

### Default playbook (#139)

Checked against: default.com/pricing

**16.** Price has doubled and seats cost extra.

- Now: Growth plan or above ($500/month). The ICP scoring logic and multi-path routing require Default's conditional branching, which is a paid feature.
- New: Growth plan or above: $12,000/year, plus $540 a year for each rep who receives routed leads. There is no free plan listed.

### Vista playbook (#426)

Checked against: press reports of December 2021; our Salesloft profile

**17.** Adds a visible correction. "Three acquisitions" counted Clari, which merged with Salesloft.

- Now: Vista Equity Partners has acquired three GTM software companies in five years and merged two of them into a single revenue platform in 2025.
- New: Correction (Dec 2026): this article first dated Vista's Salesloft deal to August 2024. It was December 2021. That puts the usual five-to-seven-year exit window at 2026–2028, sooner than the article implied. We also removed a claim about the price paid for Clari.

Vista Equity Partners bought control of two GTM software companies, Pipedrive and Salesloft, and in December 2025 Salesloft merged with Clari.

**18.** Wrong date.

- Now: Salesloft (Aug 2024, ~$2.3B)
- New: Salesloft (Dec 2021, ~$2.3B)

**19.** Follows from the date; Drift has since closed.

- Now: The first move post-close was Drift, which Salesloft had acquired in early 2024 — Drift's chat business was de-emphasized and rolled into Salesloft's go-to-market motion. The second move, 14 months later, was Clari.
- New: The first big move was Drift, another Vista company, which Salesloft took over in February 2024. Drift was shut down in March 2026. The second was Clari, in December 2025.

**20.** The merger closed on December 3, 2025.

- Now: Salesloft + Clari merger (Nov 2025)
- New: Salesloft + Clari merger (Dec 2025)

**21.** The "haircut" has no source, and the call analysis came from Clari, not Drift.

- Now: Vista picked Clari up at a haircut (terms undisclosed, but secondary-market signals suggest well below the 2021 mark), merged it into Salesloft, and now has a sequencer + forecasting + conversation-intelligence (via Drift's leftover assets) bundle
- New: Salesloft and Clari merged on undisclosed terms, which gives Vista a stake in one company with sequencing, forecasting and call analysis

**22.** **Your call:** "the buyers we work with" is a claim about your work. Keep it if it is true.

- Now: the buyers we work with who plan for them keep their leverage, the ones who don't end up surprised at renewal.
- New: buyers who plan for them keep their leverage.

**23.** Same date.

- Now: Pipedrive 2020, Salesloft 2024, and Salesloft+Clari 2025
- New: Pipedrive 2020, Salesloft 2021, and Salesloft + Clari 2025

### Q4 AI SDR map (#654)

Checked against: our Artisan profile; the article's own text

**24.** Artisan raised $25M in April 2025.

- Now: the two vendors whose names defined the category — has not raised since November 2024.
- New: the two vendors whose names defined the category — has not raised since April 2025.

**25.** Same.

- Now: Nov 2024
- New: 11x: Nov 2024. Artisan: Apr 2025
