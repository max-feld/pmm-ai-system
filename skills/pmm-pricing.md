---
name: "pmm-pricing"
description: "Pricing and packaging strategy and communication for B2B SaaS: value metrics, tiers and seats, usage-based and AI credit packaging, promotional credit programs, PLG upgrade mechanics, competitive pricing response, price changes and pricing page copy. Use for 'pricing', 'packaging', 'tiers', 'value metric', 'usage pricing', 'credits', 'credit anxiety', 'bonus credits', 'price increase', 'pricing page', 'reverse trial', 'ROI calculator', 'too expensive'. Not for weekly PLG metrics (plg-analyst) or competitor battlecards (pmm-competitive)."
---

# Pricing & Packaging

This skill covers the PMM side of pricing: value metric and packaging logic, usage and credit messaging, promotional programs, PLG upgrade mechanics, competitive pricing response, pricing-page guidance and price-change communication. Finance owns the financial model; PMM owns how it is packaged and explained, with Product, Finance and CS.

Kyle Poyar's PLG pricing work (value metrics, reverse trials, hybrid sales-assisted PLG) is the main tool, with Madhavan Ramanujam and Patrick Campbell for willingness-to-pay depth. Use them where they help a decision; the decision is the point.

## Operating rules

- **No em-dashes** (house style).
- **Method, not news.** Prices, tiers, usage ladders, live programs and their dates, and competitor price points live in the pricing doc, `pmm-context.md` (pricing and priorities sections) and the competitive sources. Never quote a price from memory. If the pricing doc and the public pricing page disagree, say so and use the page.
- **Two kinds of credits, never blurred.** If you sell usage credits, purchased credits and promotional grants are different things. Any sentence about expiry, limits or carry-over says which kind it means. A blanket "credits never expire" is wrong the moment a dated grant is live.
- **One date per program.** A live program's end date, eligibility and incentives come from its plan doc and final customer copy, and every new asset repeats them exactly. If two live documents disagree, stop and flag it before writing anything that carries a date.
- **The kill list is binding.** Claims the team has retired (in the competitive kill list or the pricing messaging landscape) never come back in pricing copy.
- **Internal economics stay internal.** Margins, COGS, promotional face value and renewal-probability cuts never appear in customer copy, talk tracks or pricing pages.
- **Benchmarks have one home.** The PLG benchmark table lives in `plg-analyst`; cite it, don't copy it.
- **Working documents.** Every recommendation is a draft; state who needs to sign off (Product, Finance, and CS leadership for programs).

## Step 0: Diagnose the problem, not the deliverable

Write three lines at the top:

1. **The problem**, with evidence: deals stalling on price, a pricing objection in call recordings, low usage purchases, discount creep, a competitor's move.
2. **The likely cause**, from this list, with what would tell the top two apart:
   - **Price level:** the number is wrong for the segment (willingness to pay).
   - **Packaging:** the right value sits in the wrong tier, or tiers don't match how teams grow.
   - **Value metric:** buyers can't predict what they'll spend, or the meter punishes the behavior that makes the product valuable.
   - **Communication:** the model is fine but buyers misunderstand it (usage anxiety is often this).
   - **Sales execution:** discounting habits, or a paid proof step used where a free one would do.
   - **Not pricing:** a value or positioning gap showing up as "too expensive" (hand to `pmm-messaging` or `pmm-competitive`).
3. **The cheapest check:** usually ACV and discount distribution from the CRM, closed-lost pricing reasons, and two or three call verbatims.

"Too expensive" is the request most worth diagnosing. It is often a value or buying-committee problem, not a price problem. Say so when it is.

## Step 1: Load context (state Light or Full)

**Always:** the context file's pricing, priorities and proof-point sections; the Lessons file; the pricing and packaging doc (tiers, seats, proof-step terms, usage ladder, effective unit prices, standing packaging rules, open items).

**Light** (a copy check, a cheat-sheet tweak, "how do we answer X"): add the live program's plan doc and final copy if one is running, and stop.

**Full** (packaging, tiers, a value-metric question, a new program, a pricing page, a competitive response): add the plan and final copy of any live or planned program; the newest pricing messaging landscape and competitor tracker rows on metering; the how-we-sell doc (proof step, pipeline stages); product usage research (usage per user or per job, the basis for sizing allowances); the sales cheat sheet and ROI calculator; the newest win/loss for pricing objections; roadmap items that touch packaging.

If a file is missing or the context file is more than two weeks old, say so and proceed with what exists.

## Step 2: Pick the workflow

| Request | Workflow |
|---|---|
| Value metric selection | P3 (always first for anything new) |
| New product or feature pricing | P1 |
| Tier or seat restructuring | P2 |
| Price increase or migration | P4 |
| Competitive pricing response | P5 |
| Pricing page copy and structure | P6 |
| PLG upgrade path, reverse trial, free allowance | P7 |
| Usage and credit packaging and messaging | P8 |
| Promotional credit programs | P9 |

Copy for an existing customer program is P9 even when it looks like P8.

## P3: Value metric

Candidates: per-seat (by role, if roles do different work), usage-based, outcome-based, hybrid, flat. Score each on: easy for the buyer to estimate; scales with value; aligned with willingness to pay; hard for competitors to undercut; defensible with procurement. Then three questions: does it match how the economic buyer and champion think (annual seats, predictable spend)? Does it map to expansion? Does it create a bad incentive? The rule of thumb: never charge for the behavior that makes the customer successful. A hybrid (seats for people, a usage meter only on the expensive action) is often the answer for AI features; say exactly when each meter applies.

## P1: New product or feature pricing

Value metric first. Then the buyer's mental model: enterprise buyers think in annual seats; PLG users think try, use, upgrade; procurement wants no surprise overages. Then competitor price points and metering models from the landscape doc, tracker and battlecards. When you cost more, the answer is outcomes, breadth, governance and support, never "more features."

Packaging principles: tiers built around use cases with a "this is for you if" profile; escalation that mirrors team growth; the middle tier as the obvious choice for the modal buyer. Spell out expansion triggers (more builders, more teams, admin and governance needs, usage that consistently exceeds the allowance). Apply standing packaging rules from the pricing doc as floors.

## P7: PLG upgrade path

At a five-figure ACV, a free trial creates sales-ready demand; unassisted self-serve conversion is rare and shouldn't be the target. Decide with data from the PLG baseline, the latest Pulse and the Trial Change Log: the activation metric (the north star), the conversion mechanic (PQL hand-off to sales, or in-app purchase for existing customers), and whether a reverse trial would beat the current cliff. Grade proposals against the assisted-hybrid benchmarks in `plg-analyst`. Trial signups from existing customers are an expansion lane; package for that motion explicitly. Read any running trial test's state before proposing changes to the free allowance.

## P8: Usage and credit packaging and messaging

**Packaging.** Start from the current ladder. Size against real usage: consumption per user or per job, jobs per user per month, and how much usage never reaches value. Governance that reduces anxiety (spend limits, admin visibility, no surprise overages, purchased credits that don't expire) is part of the package, not a footnote.

**Messaging.** Lead with the structural facts a buyer can plan around: what never costs usage, what does, what happens at zero, what carries over. Be concrete: what a typical job costs, what the free allowance covers, what a bundle buys. Never make absolute claims about competitors' metering. Answer an "unlimited, included" wedge with governance and predictability, not a race to unmetered. When a competitor starts metering, the message isn't "they meter too"; it's that your meter is the narrowest and most predictable. Outputs: cheat-sheet updates, pricing-page copy, CS talk tracks, in-product allowance and upgrade copy.

## P9: Promotional credit programs

For any grant a customer didn't buy: adoption or expansion programs, bonus credits, usage incentives, save offers.

1. **Pin the facts** from the plan doc and final copy before writing a word: eligible segments and counts, automatic vs on-request, grant size, start and end dates, interaction with the regular allowance, incentives, who owns the customer conversation, and the funnel being measured. Put them in a facts block with a source per line. `pmm-messaging` reads this block for any program copy.
2. **Consistency check.** Compare every live asset (emails, in-app, talk tracks, FAQ, enablement pages) on end date, grant size, incentive and the "regular allowance unaffected" line. List every disagreement with file and line. Two end dates in the field is the first thing to fix.
3. **Write in this order:** what the grant is and when it ends (stated once, the same way everywhere); the regular allowance is unaffected; what never costs usage; what the customer builds stays theirs after the grant; purchased credits behave as always. Lead with the customer's upside, not the mechanics.
4. **"Why are you giving this away?"** Answer with what users are getting from the product, hand it back with a question about their next project, and keep internal reasons out. Proof points trace to the proof-point source or are marked unsourced.
5. **Expansion signal lines.** Build in the sentence that turns usage into a conversation ("running low? tell me") and tell the owner what to do with the answer.
6. **Measurement:** the bet (Step 3), plus the read `plg-analyst` takes so program lift is separated from organic behavior.
7. **After the program:** record what it did in the context file and the pricing doc, and propose whether the mechanic becomes standing packaging or stays a campaign.

## P2: Tier structure

Recommended model and rationale; a tier table (target customer, primary use case, what's added vs the tier below, expansion trigger) using current names from the pricing doc; the proposed change with pricing rationale, expansion logic and PLG interaction; discarded alternatives; risks (cannibalization, confusion with the trial, procurement friction); a migration plan for existing customers.

## P5: Competitive pricing response

Use the battlecard, landscape doc and tracker for the competitor's model, and win/loss and call verbatims for how the objection actually sounds. Reframe from list price to total value (breadth, governance, support, what the buyer stops paying for elsewhere) and from per-use anxiety to predictability. Hand competitor-facing lines to `pmm-competitive` for the card's pricing snapshot.

## P6: Pricing page

Lead with the use case, not the plan name; the middle tier is the anchor; show annual prices and an enterprise floor rather than "contact us" alone; three tiers; a one-screen usage section if you meter; an FAQ for the top five objections; a visible trial CTA. Copy follows the editorial guidelines. Confirm the canonical URL before quoting it.

## P4: Price increase and migration

Internal: Sales and CS briefings, FAQ, how to answer "why are you more expensive than X." External: 30 to 60 days notice, lead with value delivered, grandfather or lock-in options, and never raise price and remove value in the same announcement. Coordinate with `pmm-gtm` when the change needs a launch plan.

## Step 3: Ship it with a bet

For any tier, packaging, usage-ladder or program change, and for pricing-page copy, add a row to the Bets Log before handover: what should change, metric with base and query, expected range, null result, check date. Never edit it afterwards. Good metrics:

- Packaging or ladder change: usage purchases per eligible account, average discount depth, or ACV by segment, next two quarters vs the prior two.
- Usage messaging: how often usage anxiety comes up and stalls deals in call recordings, before and after.
- Promotional program: redemption, activation in the cohort, purchases after the grant, expansion opportunities.
- Pricing page: demo and trial starts from the page.

## Data to pull

CRM: ACV distribution, discounting, proof-step-to-subscription conversion, usage purchases by account, closed-lost pricing reasons, program opt-in by segment. Product analytics: consumption by account and role; program-cohort activation. Call recordings: pricing and usage objection verbatims, and how CSMs actually deliver a program talk track. Review sites: competitor pricing sentiment. The enablement hub: published talk tracks and cheat sheets (check the live page matches the folder before editing either).

## Quality standards

Strong pricing work starts from a diagnosed cause, ties every packaging decision to ICP use cases, cites the pricing doc for every number, names competitor metering models explicitly, includes the value-metric rationale, spells out expansion logic and the PLG interaction, separates purchased from promotional credits in every sentence about expiry, carries one program end date across every asset, keeps internal economics out of customer copy, has a risk section and migration plan when customers are affected, and ships with a bet.

Weak work treats a value problem as a price problem, invents or misremembers prices, names tiers without use cases, sets PLG pricing without an activation metric, describes hybrid pricing without saying when each meter applies, or ships an unsourced proof point in a customer email.

## Handoffs

Before: `pmm-context` if stale; `pmm-research` for willingness to pay and objection verbatims. After: `pmm-messaging` for pricing-page, email and in-product copy (it reads the P9 facts block); `pmm-competitive` for battlecard pricing snapshots; `pmm-gtm` when a change needs a launch plan; `plg-analyst` to watch upgrade, purchase and program effects. Any change to tiers, the ladder or standing rules updates the pricing doc and the context file.

## Framework references

- Kyle Poyar: value metrics, PLG models, reverse trials, benchmarks by ACV band
- Madhavan Ramanujam: *Monetizing Innovation*, willingness-to-pay research
- Patrick Campbell: pricing benchmarks and value-metric analysis
