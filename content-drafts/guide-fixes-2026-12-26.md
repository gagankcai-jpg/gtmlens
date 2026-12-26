# Fixes for the remaining guides (LIVE 2026-12-26, checked on the public pages)

Eighty-eight changes across six guides and two pages. In code samples, ⏎ marks a line break.

## Most important
1. **Smartlead campaign (#164): sending volume.** The guide tells readers to send up to 150 emails a day per inbox. Smartlead recommends 25–30, and our own toolkit page says 30–40. Following the guide could get a reader's domains blocked. It also promises 27 meetings a week; Smartlead's data points to two or three replies.
2. **Build an AI sales agent (#112): broken code.** The sample uses an AI model retired on November 30, 2026, and an outdated Apollo request. It fails if copied today.
3. **Clay waterfall (#138): cost.** The guide says 1,000 rows cost about $43. Clay's credit system has changed, and readers would run out of credits partway.

## Decide first
- **Learning path page:** "assembled from interviews with 30+ people doing the work". Keep it only if you did the interviews. The draft changes it to "The path below is the one we suggest."
- **Claude:** the changes to #112 and #166 update Claude model names, prices and code. They are facts from Anthropic's documentation, and they remove two unsourced quality claims. The writer is made by Anthropic, so please check them.

## On hold, not changed
Passages that recommend Claude by name: "Pattern B: DIY on Claude" in #170 (only its unsourced numbers change), and similar lines on the GTM engineering pages.

## Checked, no change needed
#167 (vet a tool in 30 minutes) and #169 (stack audit). They quote no vendor prices. Their score ranges are our own.

## Left alone (no source, but not shown to be wrong)
Match rates and "88–92% coverage" in the Clay guide, warm-up settings and inbox placement targets in the Smartlead guide, reply-sorting accuracy in #112, and the pay ranges and job counts on "What is GTM engineering".

## Not tested
I checked the code against the vendors' documentation. I did not run it.

## Changes

### Smartlead 30-day campaign (#164)

Checked against: smartlead.ai FAQ pages, pricing and State of Cold Email data (850M emails, Jan–Jun 2026); glockapps.com/pricing

**1.** **Most important fix.** Smartlead recommends 25–30 cold emails a day per mailbox. This page says up to 150.

- Now: At the end of day 30, you should be sending 450–1,350 emails per day across nine inboxes and seeing a 2–3% positive reply rate on a well-targeted list.
- New: By day 30 you should be sending about 225–270 emails a day across nine inboxes. That is 25–30 for each inbox, the most Smartlead recommends.

**2.** Google Domains no longer exists; Squarespace took it over in 2023.

- Now: from Google Domains or Namecheap
- New: from Namecheap or another registrar

**3.** Same as the first change.

- Now: These conservative limits apply only during warmup — you'll increase them after day 14.
- New: Thirty a day is also the ceiling after warmup, so do not raise it.

**4.** Price has changed.

- Now: ($29/month for the basic plan)
- New: (from $59/month, billed annually)

**5.** Recalculated.

- Now: This supports 50–100 new contacts entering the sequence per day across nine inboxes.
- New: At 270 emails a day and four emails a person, that is about 65 new contacts a day.

**6.** No source.

- Now: This is the structure that consistently produces 2–3% positive reply rates without burning the sequence:
- New: A common structure:

**7.** Same as the first change.

- Now: Day 17: 50 emails/day per inbox (450 total)
- New: Day 17: 20 emails/day per inbox (180 total)

**8.** Smartlead says start new mailboxes at about 15.

- Now: Day 15: 30 emails/day per inbox (270 total across 9 inboxes)
- New: Day 15: 15 emails/day per inbox (135 total across 9 inboxes)

**9.** Same.

- Now: Day 19: 80 emails/day per inbox (720 total)
- New: Day 19: 25 emails/day per inbox (225 total)

**10.** Same.

- Now: Day 21: 100 emails/day per inbox (900 total)
- New: Day 21: 25 emails/day per inbox (hold for the rest of the week)

**11.** Same.

- Now: Target: 50-150 emails/day per inbox depending on list size
- New: Target: 25-30 emails/day per inbox

**12.** Same.

- Now: Recommended for sustained deliverability: 80 emails/day
- New: Need more volume? Add inboxes, not emails per inbox

**13.** Same.

- Now: Maximum safe limit: 150 emails/day (above this, spam rates climb)
- New: Keep cold and warmup emails together under about 50/day

**14.** Thirty is now the normal level.

- Now: Drop sending to 30 emails/day per inbox.
- New: Drop sending to 10 emails/day per inbox.

**15.** The volume and reply rate were both wrong.

- Now: At a 2–3% positive reply rate on 900 daily emails, expect 18–27 positive replies per day at full volume. This is a real pipeline number — do not let them sit in Smartlead.
- New: Replies will be few, so do not let them sit in Smartlead.

**16.** The page promises 27 meetings a week. Smartlead's data points to two or three replies.

- Now: At full volume (days 22–30), with 9 inboxes at 80 emails/day each: 720 emails/day, 3,600 emails/week. On a 2.5% positive reply rate: 90 positive replies per week. On a 30% reply-to-meeting conversion: 27 meetings per week. These numbers assume a well-targeted list, clean deliverability, and replies handled within 2 hours. Miss any of those three conditions and the numbers fall significantly.
- New: At full volume, nine inboxes at 30 emails a day send 1,350 a week, enough for about 335 new contacts. Smartlead's own data says a typical sender gets one reply for every 135 contacts, and the best 10% get one for every 38. That is about two or three replies a week, or about nine if you do very well, and not every reply is a yes. To get more, add inboxes and improve the list.

**17.** A typical reply rate is already below 1%.

- Now: If positive reply rate drops below 1%, it's a list quality problem, not a copy problem.
- New: If your reply rate falls well below where it started, suspect the list before the wording.

**18.** We have no Glockapps profile; the link goes to the vendor list. (Delete.)

- Now: The Glockapps vendor profile covers inbox placement testing in depth.
- New: (delete)

### Build an AI sales agent (#112)

Checked against: platform.claude.com (model retirements and pricing), docs.apollo.io, api.smartlead.ai, n8n.io/pricing

**19.** **Most important fix.** This model was retired on November 30, 2026, so the sample fails.

- Now: "model": "claude-sonnet-4-5"
- New: "model": "claude-sonnet-5-6"

**20.** Still works, but the newer model costs a tenth as much.

- Now: "model": "claude-haiku-4-5"
- New: "model": "claude-haiku-5-5"

**21.** Both named models are retired.

- Now: (Sonnet 3.7 for personalization, Haiku 3.5 for classification tasks)
- New: (Sonnet 5.6 for writing, Haiku 5.5 for sorting replies)

**22.** Retired models; the quality claim has no source.

- Now: Use Claude Sonnet 3.7 for personalization. Haiku 3.5 costs 5x less but produces noticeably lower-quality personalization on nuanced ICPs — the savings are not worth the quality degradation in the email opening line, which is where personalization matters most.
- New: Use Sonnet 5.6 for the writing. Haiku 5.5 costs about 20 times less, so try both on 20 of your own contacts and keep the cheaper one if you cannot tell the difference.

**23.** Retired model.

- Now: Pass it to Claude Haiku 3.5 (fast, cheap, sufficient for classification)
- New: Pass it to Claude Haiku 5.5

**24.** True once the figures below change.

- Now: The plan figures and budget math below reflect Apollo's earlier pricing.
- New: The guide was updated in December 2026.

**25.** Same.

- Now: model names and pricing below have moved, while the workflow patterns still hold.
- New: the models and prices below were updated in December 2026.

**26.** No source for the models or the $2,000.

- Now: Most are black boxes running on GPT-4o or Claude with a CRM integration slapped on top and a $2,000/month price tag.
- New: Most do not say which AI models they use, and few publish prices.

**27.** "Teams… have validated" is a research claim with no source.

- Now: The architecture below is production-grade. It is not a toy demo. Teams running this stack at 500–2,000 outbound contacts per day have validated the core pattern. The total cost at that scale is $180–$420/month in infrastructure — versus $24,000+/year for a junior SDR or $8,000–24,000/year for a commercial AI SDR platform.
- New: The design below is a starting point, not a finished product. Test it on a small list, with a person checking every email, before you send in volume.

**28.** Old plan limits.

- Now: Apollo's Basic plan ($49/month) gives you 1,000 export credits per month. Professional ($99/month) gives 2,000. For higher volumes, Apollo's API pricing is $0.01–$0.04 per enriched contact depending on data type. Budget $100–$200/month for Apollo enrichment at 2,000–5,000 contacts/month.
- New: Apollo's Basic plan ($49 a seat each month, billed annually) includes 2,500 credits a month, and Professional ($79) includes 4,000. Phone numbers use more credits than emails.

**29.** Half the runs stated.

- Now: ($20/month for 5,000 executions)
- New: (from €20/month for 2,500 runs)

**30.** Wrong method and address, per Apollo's documentation.

- Now: // Method: GET ⏎ // URL: https://api.apollo.io/v1/people/match
- New: // Method: POST ⏎ // URL: https://api.apollo.io/api/v1/people/match

**31.** Apollo now takes the key in a header.

- Now: // Headers: { "Content-Type": "application/json", "Cache-Control": "no-cache" }
- New: // Headers: { "Content-Type": "application/json", "x-api-key": "{{ $env.APOLLO_API_KEY }}" }

**32.** Same. (Delete.)

- Now: "api_key": "{{ $env.APOLLO_API_KEY }}",
- New: (delete)

**33.** Smartlead takes the key in the address.

- Now: /leads
- New: /leads?api_key={{ $env.SMARTLEAD_API_KEY }}

**34.** Same. (Delete.)

- Now: "api_key": "{{ $env.SMARTLEAD_API_KEY }}",
- New: (delete)

**35.** Wrong plan name; limits missing.

- Now: Smartlead's $39/month Basic plan supports unlimited sending accounts
- New: Smartlead's $39/month Base plan covers 2,000 contacts and 6,000 emails a month, with unlimited sending accounts

**36.** Recalculated.

- Now: ~$40 (1,000 contacts at $0.04 average)
- New: $49 (Basic plan, billed annually)

**37.** Recalculated.

- Now: Claude Sonnet 3.7 personalization: ~$15 (estimated 1,500 input tokens + 500 output tokens per contact; $3/M input, $15/M output at Sonnet pricing)
- New: Claude Sonnet 5.6 writing: about $8 (1,500 input and 500 output tokens per contact, at $2 and $10 per million)

**38.** A 30% reply rate is not realistic.

- Now: Claude Haiku 3.5 reply classification: ~$2 (assuming 30% reply rate, 300 replies at minimal tokens)
- New: Claude Haiku 5.5 reply sorting: under $1

**39.** Plan name.

- Now: $39/month (Basic)
- New: $39/month (Base)

**40.** Recalculated.

- Now: ~$116/month
- New: about $117/month, plus your own time

**41.** Neither vendor lists a price.

- Now: Commercial AI SDR platforms (11x, Artisan) list at $2,000–$5,000/month for comparable contact volumes. The self-built stack runs at roughly 5–10% of list price. Even factoring in the GTM engineer's time to build and maintain (estimate 20 hours initial build, 3–5 hours/month maintenance), the economics are favorable for teams sending more than 500 contacts/month.
- New: 11x and Artisan do not publish prices for outbound; we estimate about $5,000–$6,000 a month. Your own build costs far less in software, but allow about 20 hours to set it up and 3–5 hours a month to keep it running.

### HubSpot forecast scores (#166)

Checked against: platform.claude.com pricing; HubSpot pricing and developer posts

**42.** HubSpot API keys no longer exist, and the paid product is not needed for this setup.

- Now: You need a HubSpot Operations Hub Professional subscription ($800/month) or above to access the Workflows and custom property features this playbook requires. Alternatively, a HubSpot API key with access to the Deals, Contacts, Engagements, and Timeline endpoints is sufficient for the n8n integration.
- New: You need a HubSpot access token that can read deals, contacts and activity and write deal properties. You do not need HubSpot's Data Hub (formerly Operations Hub, from $720 a month), because n8n does that work.

**43.** Retired model, old price, and a total that contradicts the page's own sum.

- Now: (claude-haiku-3 model for cost efficiency). Scores each deal based on engagement context. At $0.25 per million input tokens and $1.25 per million output tokens (Haiku pricing as of April 2026), scoring 1,000 deals weekly costs approximately $40–60/month including the prompt overhead.
- New: (Haiku 5.5, the cheapest current model). It scores each deal from its activity. At $0.10 per million input tokens and $0.50 per million output tokens, scoring 1,000 deals a week costs less than $1 a month.

**44.** Newer and a tenth of the price.

- Now: "model": "claude-haiku-4-5"
- New: "model": "claude-haiku-5-5"

**45.** Matches the first change.

- Now: {{$env.HUBSPOT_API_KEY}}
- New: {{$env.HUBSPOT_ACCESS_TOKEN}}

**46.** Warns readers about an endpoint with an end date.

- Now: // Query params: limit=50, offset=0
- New: // Query params: limit=50, offset=0 ⏎ // Note: HubSpot says numbered (v1-v3) endpoints lose support in September 2027. Plan to move.

**47.** Same.

- Now: (claude-haiku-4-5 as of April 2026)
- New: (Haiku 5.5, December 2026)

**48.** Recalculated.

- Now: (1,000 x $0.25/1M) + (60 x $1.25/1M) = $0.00025 + $0.000075 = $0.000325 per deal.
- New: (1,000 x $0.10/1M) + (60 x $0.50/1M) = $0.0001 + $0.00003 = $0.00013 per deal.

**49.** Recalculated.

- Now: 52,000 scorings/year x $0.000325 = $16.90/year in API costs.
- New: 52,000 scorings/year x $0.00013 = about $7/year in API costs.

**50.** Recalculated.

- Now: approximately $260/year ($22/month) for 1,000 deals scored weekly.
- New: about $250/year ($21/month) for 1,000 deals scored weekly. Almost all of it is n8n.

**51.** No headline figure exists; the quality claim has no source.

- Now: The $50/month figure in the headline uses Sonnet rather than Haiku, which gives meaningfully better reasoning on ambiguous deal signals but costs approximately 5x more per token. For most pipelines below 2,000 deals, start with Haiku and upgrade to Sonnet if you find the reasoning explanations are not actionable enough for managers to use in forecast calls.
- New: Sonnet 5.6 costs about 20 times more per token, or about $11 a month at this volume. Start with Haiku, and try Sonnet if managers find the explanations too thin to use.

### Clay waterfall (#138)

Checked against: clay.com/pricing; Clay documentation on actions and data credits

**52.** True once the figures below change.

- Now: The plan names, prices and credit math below reflect Clay's earlier plans and have not been recalculated.
- New: The guide was updated in December 2026.

**53.** The $0.006 figure goes.

- Now: At those rates a Professional credit costs about $0.02–0.025, not the $0.006 used below.
- New: At those rates a Professional credit costs about $0.02–0.025.

**54.** Old credit system.

- Now: Total credit cost per fully enriched row runs $0.08–$0.22 depending on how many layers fire. Compare that to a single ZoomInfo bulk export at $0.15–$0.40 per row with no fallback logic.
- New: Clay says a fully enriched record usually takes 6–20 data credits, at a few cents each, plus one action for each step that runs. Connecting your own provider accounts removes the data credit cost, but not the action.

**55.** The Pro plan no longer exists.

- Now: Pro plan or above ($149/month, 25,000 credits). The waterfall logic requires conditional columns, which are available on Pro.
- New: Launch plan ($167/month billed annually, with 2,500 data credits and 15,000 actions a month). You can practice on the free plan, which allows waterfalls but only 100 data credits a month.

**56.** Clay lists it on the free plan too.

- Now: Included on Pro plan.
- New: Included on every plan.

**57.** Old credit system.

- Now: 1 credit per person match ($0.006 on Pro plan).
- New: one action, plus data credits if you use Clay's own Apollo connection.

**58.** Same.

- Now: varies by contract. On Clay's reseller pricing, expect 5–10 credits per ZoomInfo person enrichment ($0.03–$0.06). This is why you condition it: running ZoomInfo on every row regardless of Apollo coverage would cost 5x more per row.
- New: varies by contract. Clay shows the credit cost before you run the column. Run it only on the rows Apollo missed, so you do not pay twice for the same person.

**59.** Same.

- Now: 3–5 credits per enrichment.
- New: one action, plus data credits unless you use your own account.

**60.** Same.

- Now: // Cost: 10 credits per Claygent run (~$0.10)
- New: // Cost: 1 action per run, plus data credits that depend on the AI model

**61.** Same.

- Now: // Cost: 2-3 credits per row (~$0.01-0.02)
- New: // Cost: 1 action per row, plus data credits that depend on the AI model

**62.** Same.

- Now: Here is the math for a 1,000-row table on a Pro plan ($0.006/credit):
- New: Here is how often each layer runs on a 1,000-row table:

**63.** Same.

- Now: 1,000 rows x 1 credit = 1,000 credits ($6.00). All rows fire.
- New: runs on all 1,000 rows.

**64.** Same.

- Now: 300 Apollo misses x 7 credits = 2,100 credits ($12.60). Fires on ~30% of rows.
- New: runs on about 300 rows.

**65.** Same.

- Now: 150 ZoomInfo misses x 4 credits = 600 credits ($3.60). Fires on ~15% of rows.
- New: runs on about 150 rows.

**66.** Same.

- Now: 100 PDL misses x 10 credits = 1,000 credits ($6.00). Fires on ~10% of rows.
- New: runs on about 100 rows.

**67.** Same.

- Now: 1,000 rows x 2.5 credits = 2,500 credits ($15.00). Fires on all rows.
- New: runs on all 1,000 rows.

**68.** The old total suggests $43. Readers would run out of credits partway.

- Now: 7,200 credits ($43.20) for 1,000 rows = $0.043/row average.
- New: about 2,550 actions. At 6–20 data credits a record, 1,000 rows would also need 6,000–20,000 data credits. Launch includes 2,500 a month, so use your own provider accounts, a larger plan or a top-up.

**69.** Old cost; the gain has no source.

- Now: Clay's LinkedIn URL finder costs 3 credits but improves downstream match rates by 15–25 percentage points.
- New: it usually improves the match rate of every later layer.

**70.** Clearbit is no longer sold on its own.

- Now: (Apollo or Clearbit)
- New: (Apollo, for example)

**71.** We have no such profile. (Delete.)

- Now: The People Data Labs vendor profile covers PDL's data model and when it outperforms Apollo.
- New: (delete)

### Choosing a CRM (#168)

Checked against: HubSpot, Attio, Salesforce and Pipedrive pricing

**72.** Old prices; the two-user limit is missing.

- Now: up to 1,000 contacts, 1 pipeline, basic deal tracking. The upgrade path to Starter ($18/month/seat) and then Pro ($800/month) is predictable and each tier adds meaningful functionality rather than just unlocking existing features behind a paywall.
- New: up to 1,000 contacts, two users and basic deal tracking. Starter is $20 a seat each month, or less with annual billing. Sales Hub Professional is $90 a seat, billed annually, plus a $1,500 setup fee.

**73.** It does have a free plan.

- Now: Attio's pricing starts at $34/seat/month. It does not have a free tier as of April 2026.
- New: Attio has a free plan for up to three seats. Plus is $40 a month with one seat, then $35 for each extra seat. Custom objects need Pro, at $100 a month and $79 a seat (all billed annually).

**74.** Old prices.

- Now: The minimum viable Salesforce setup costs $150–300/seat/month plus implementation time.
- New: Salesforce starts at $25 a user, but the main sales plans run from $195 to $550 a user each month (billed annually), plus setup time.

**75.** Pipedrive now has AI on every plan; the migration claim has no source.

- Now: The problem is the roadmap: Pipedrive's AI features are significantly behind HubSpot and Attio, and their integration ecosystem is narrower. More practically, Pipedrive's switching cost is real — their data export format requires significant manipulation to import cleanly into HubSpot or Salesforce. Teams that start on Pipedrive and need to move at Series A or B consistently report the migration as more painful than expected. Given that HubSpot Free offers comparable functionality at no cost, there is no strong reason to choose Pipedrive for a new deployment in 2026.
- New: Lite is $14 a seat, and AI call notes come with every plan. But email sequences and automations start on Growth, now $39 a seat, and the company announced a restructuring in October 2026. HubSpot's free plan covers the basics for two people, so start there unless a simple pipeline is all you need.

### Why AI sales agents fail (#170)

Checked against: smartlead.ai data; our Artisan profile

**76.** No source.

- Now: AI SDR vendors raised over $200 million in 2025. Their pitch is consistent:
- New: The pitch from AI SDR vendors is consistent:

**77.** The results described have no source.

- Now: The reality, based on operator-reported outcomes across GTM communities through Q1 2026, is more complicated: most AI SDR deployments produce worse results than a well-run human SDR motion, and several patterns of failure appear again and again regardless of which vendor you use.
- New: The reality is more complicated. We have found little independent evidence that these tools beat a well-run human team, and the same problems come up with most of them.

**78.** The page's own sum gives the bad list more replies (25 against 15), not fewer.

- Now: The AI SDR on the bad list sends 10x more emails to get fewer useful conversations.
- New: The bad list needs ten times the emails to get fewer than twice the replies.

**79.** No source for either rate.

- Now: The human's emails convert at 4–6%; the AI's at 0.5–1.5%. The math might still favor AI on volume, but the quality signal
- New: For comparison, Smartlead's data puts the typical cold email reply rate at 0.74% of contacts. More volume can make up for a low rate, but the quality signal

**80.** No source.

- Now: This approach produces conversion rates in the 5–10% positive reply range on the named account list because the personalization is genuine and the targeting is tight.
- New: This approach should get more replies per person because the personalization is genuine and the targeting is tight.

**81.** No source. The rest of this section, which recommends Claude by name, is on hold.

- Now: But it is a realistic 3–4x productivity multiplier for a human SDR. An SDR using this workflow can write 60–80 personalized emails per day instead of 20–25. At a 3–5% positive reply rate, that is 2–4 additional positive replies per day versus the baseline.
- New: But it can save a rep a lot of research and drafting time. Measure it: count emails sent and replies for two weeks with it and two weeks without.

**82.** Artisan's site now describes Ava handling replies and booking meetings itself.

- Now: Artisan's model (as of Q1 2026) is the closest to the "AI SDR" promise while avoiding most of the failure modes. The architecture: an AI agent handles prospecting, research, and draft generation. A human SDR reviews every draft before it sends and handles every reply.
- New: Artisan can work this way: its AI finds prospects, researches them and drafts messages. For this pattern to work, have a person approve every draft and handle every reply. Artisan can also run without that step, so check how it is set up.

**83.** No source for the price comparison.

- Now: This hybrid model costs more than fully automated AI SDR ($6,000–8,000/month for Artisan depending on volume, versus $2,000–4,000 for fully automated alternatives). But the outcome quality is materially better because the human-in-the-loop catches bad drafts, handles nuanced replies, and maintains brand voice consistency.
- New: Artisan does not publish prices; we estimate about $6,000 a month, plus the reviewer's time. In return, a person catches bad drafts and handles difficult replies.

### What is GTM engineering (page) (#206)

Checked against: our stack pages; Clay

**84.** Claygent belongs to Clay.

- Now: Claude's Claygent, AI SDR vendors
- New: Clay's Claygent, AI SDR vendors

**85.** Clearbit is no longer sold on its own.

- Now: (Apollo, Clearbit, LinkedIn, Prospeo, Hunter)
- New: (Apollo, LinkedIn, Prospeo, Hunter)

**86.** Matches our stacks.

- Now: HubSpot (seed through Series B)
- New: HubSpot (seed through Series C)

### Learning path (page) (#208)

Checked against: our stack pages

**87.** **Your call.** Keep the original if you did the interviews.

- Now: The path below is what we have observed practitioners take in 2024–2026 — assembled from interviews with 30+ people doing the work.
- New: The path below is the one we suggest.

**88.** No source.

- Now: that costs under $300/month and outperforms most off-the-shelf AI SDRs at the cold-start phase.
- New: that costs under $300/month in software.
