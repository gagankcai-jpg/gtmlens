# Vendor views, batch 4 draft: Smartlead, Typeform, Hightouch

**Status: approved by Gagan as drafted, Dec 23, 2026. Published the same day with the profile fixes.

Same format as earlier batches. Only "Our view", "Verdict" and "Last reviewed" would be published. These are desk judgements: no product was tested and no customer was interviewed. Vendor pages were read on Dec 23.

| Vendor | Verdict | For whom |
|---|---|---|
| Smartlead | Buy | Teams sending thousands of cold emails a month, with someone technical |
| Typeform | Pilot | Marketing teams that want more people to finish a form |
| Hightouch | Buy | Companies that already keep customer data in a warehouse |

---

## 1. Smartlead (profile 67)

**Our view:** Smartlead sends cold email at volume for a low, published price, and every plan allows unlimited sending accounts. The Pro plan covers 90,000 emails a month for $78 on annual billing. It rewards people who like to configure things, so the quality of your setup and your list will matter more than the tool.

**Verdict: Buy**, for teams sending more than about 2,000 cold emails a month with someone technical to run it. Test it for 30 days on your own domains before paying for a year. **Skip** if you send small numbers of personal emails, or your security team needs formal certifications we could not confirm.

**Last reviewed:** December 23, 2026

- **Rests on:** Smartlead's pricing page (Base $32, Pro $78, Smart $144, Prime $315 a month on annual billing).
- **Before publishing:** "low" is relative to per-seat tools such as Outreach. Our claim that Smartlead beats others on delivery has no source, so the view does not repeat it. This matches the stack pages, which list Smartlead at every tier up to Series C.

## 2. Typeform (profile 157)

**Our view:** Typeform makes forms that ask one question at a time, and many teams choose it because the result looks polished. Check the response limits first: the $28 Basic plan covers only 100 responses a month, while $56 buys 1,000. It now also sells automated follow-up through Growth Flow, from $266 a month, which puts it in competition with inbound tools such as Default.

**Verdict: Pilot**, for marketing teams with a form that matters. Run it against your current form and compare how many people finish. **Skip** if a free form tool does the job, or if you mainly need to send demo requests to the right rep.

**Last reviewed:** December 23, 2026

- **Rests on:** Typeform's pricing page, annual billing: Basic $28 (100 responses), Plus $56 (1,000), Business $91 (10,000), Growth Flow $266 (10,000).
- **Before publishing:** the profile says one-question forms "consistently" get more completions. We have no source for that, so the verdict asks readers to measure it. "Many teams choose it because the result looks polished" is also our impression; cut it if you want only sourced statements.

## 3. Hightouch (profile 447)

**Our view:** Hightouch takes customer data you already keep in a warehouse, such as Snowflake or BigQuery, and sends it to your ad, email and CRM tools. If you have the warehouse and someone who looks after it, this is a sound choice, and a free plan with two active syncs lets you check that it works. Its newer AI marketing agents are a separate decision, so do not let them drive the purchase.

**Verdict: Buy**, for companies with a working data warehouse and a data team. **Pilot** the AI marketing products separately, with a control group. **Skip** if you have no warehouse yet.

**Last reviewed:** December 23, 2026

- **Rests on:** Hightouch's pricing page (free plan with two active syncs; everything else is quote-only and usage-based); $150M Series D at $2.75B (April 29, 2026).
- **Before publishing:** paid prices are not public, so the view cannot say whether it is good value. Census, owned by Fivetran, is the main alternative and could be named if you want one.

---

## Profile fixes to make with these

### Smartlead: four statements are out of date
- "No prospecting layer" and "absence of a built-in contact database". It now sells SmartProspect, a contact database: $59 a month extra on Base and Pro, included on Smart and Prime. Smartlead claims 300M+ profiles.
- "CRM integrations are webhook-based and require middleware". Its integrations page lists direct connections for Salesforce (two-way), Pipedrive, Attio and Zoho.
- "SOC 2 Type II is not confirmed as of Q1 2026". Still not confirmed; update the date.
- "Total raised: N/A (bootstrapped, estimated)" should read "Not disclosed".

### Typeform: one statement is out of date
- "Lead-routing and scoring are not native". Its pricing page now lists automated lead scoring and routing.
- Add a December 2026 entry: Growth Flow and Research Flow (June), usability testing (December 8).

### Hightouch: we missed an acquisition
- Hightouch bought **Strata**, which builds integrations with AI agents, on October 9, 2026. Price not disclosed. It is missing from the profile, which we updated on October 29, and from the funding tracker.
- "Batch, not streaming" and "needs Segment for event collection". It now sells its own event collection, real-time personalization and identity resolution. We have not tested how fast they are.

## Closest calls
1. **Typeform:** Pilot. The existing take says it is "the right buy" for campaign forms, so this is a step down. My reason is that its main benefit is easy to measure and we have no evidence for it.
2. **Smartlead:** Buy, although its delivery advantage is unproven. The case rests on price and volume.

## Sources
- https://www.smartlead.ai/pricing · https://www.smartlead.ai/smartprospect · https://www.smartlead.ai/integrations
- https://www.typeform.com/pricing · https://www.globenewswire.com/news-release/2026/12/08/3417252/0/en/typeform-launches-ai-powered-usability-testing-to-uncover-hidden-product-friction.html
- https://hightouch.com/pricing · https://hightouch.com/blog/hightouch-acquires-strata · https://hightouch.com/platform/events
