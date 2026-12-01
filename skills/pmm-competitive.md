---
name: "pmm-competitive"
description: "Competitive intelligence: battlecards, competitor updates and CI briefs, comparison pages and the category-level market map, deal-specific one-pagers and deal stories, churn-defense playbooks, and the competitor tracker. Use for 'battlecard', 'competitive analysis', 'how do we compare to X', 'we keep losing to Y', 'what's [competitor] doing', 'competitor update', 'tracker', 'one-pager', 'deal story', 'churn defense', 'kill list', 'rebuttal', 'vs page', 'where we fit', 'market map', 'the web team says', 'competitor signed up for the trial'. Not for positioning, talk tracks or demo prompts (pmm-messaging), launch plans (pmm-gtm), the win/loss study itself and the competitor loss ranking (pmm-research), or competitor pricing rules (pmm-pricing)."
---

# Competitive Intelligence Skill

This skill helps the company win specific deals against the buyer's real alternatives; its output is what a rep, CSM or champion can use on the next call, not a competitor profile.

## Standing rules

- **Method, not news.** The competitor set, priority order, loss ranking and standing argument per competitor live in `pmm-context.md` section 4 and the "Standing argument by competitor" section of `Source Docs/Competitive & Market/Market_Landscape.md`. Read them there; propose changes there.
- **Every competitor claim carries a dated source or is cut.** A source is their docs, changelog or pricing page (URL and date), a dated call, deal record or review, or a dated house doc. No descriptors from memory, however plausible.
- **Two layers.** Structural claims (architecture, audience, what the product is built to do) are what reps lead with; perishable claims (features, pricing, limits, AI capabilities) carry a verified-as-of date and age visibly (the lessons file on stale AI claims).
- **The kill list is binding.** The kill list (in the newest competitive positioning brief) lists claims we no longer make and what to say instead; the landscape doc carries per-competitor dead claims. Never reintroduce one.
- **Stats only from the Stats Library.** Third-party numbers come from the newest `Source Docs/Research & ICP/* - Stats Library (*).md` with their grades; its retired-stats appendix is a kill list. Never answer a competitor's zombie stat with one of ours (the lessons file): coach the rep to ask how it was measured. Our proof points come from `Enablement/Quant Proof Points.pdf` and `pmm-context.md` section 10, as written there.

## Step 0: Diagnose the problem, not the deliverable

1. **The problem**, one sentence with its evidence (a lost deal, a churn flag, a competitor move, a rep's question). "We need a battlecard" is a deliverable.
2. **The likely cause**, from this list, with what tells the top two apart:
   - **Committee loss:** a team we never addressed decided; the competitor's name got attached afterwards. Most "competitor losses" are this.
   - **Alternative loss:** we were framed against the wrong thing. The real set: the named competitor, the status quo, an adjacent category, an agency, another team owning the work, an in-house build, the incumbent platform's AI, an AI tool already in the building.
   - **Timing loss:** renewal windows, notice periods, incumbent contracts, procurement.
   - **Delivery loss:** the argument exists but reps do not use it.
   - **Real gap:** they do something the buyer needs that we do not.
   - **Price or metering:** hand to `pmm-pricing`.
3. **The cheapest check:** HubSpot closed-lost fields for those deals plus a Gong `ask_deal` pull.

The cause decides the output. Committee loss: a buying-team module (`pmm-messaging` owns the guide; this skill supplies the committee objections) or a market-map section. Timing: a renewal-timing play inside the card. Delivery: enablement and distribution, not new content. Real gap: deal evidence to Product. Say so when the card is not the problem.

## Step 1: Load context (Light or Full; state it in your work, never in the deliverable)

**Both modes:** `pmm-context.md` sections 4, 5 and 6; `Source Docs/PMM Lessons.md`; `Source Docs/Competitive & Market/Competitor_Tracker_Recent_Moves.md` (newest dated row beats the header); the competitor's card in `Battlecards/` (a newer `.md` draft wins over the PDF on its topic).

**Light** (tracker row, a quick "how do we answer X", a small refresh): stop there plus the one doc the question needs.

**Full** (new or rebuilt battlecard, CI brief, comparison page, market map, deal one-pager, churn playbook), add:
- In `Source Docs/Competitive & Market/`: `Market_Landscape.md`, any category comparison doc, the newest pricing and usage messaging landscape, any `Competitor Update*.md` or CI brief for the competitor.
- The newest `Source Docs/Research & ICP/Win-Loss Analysis - *.md`: committee and timing findings first. The loss ranking comes only from `pmm-context.md` section 4; if stale, ask `pmm-research`.
- `Comparison Pages/`, the market map copy plan and the buying-team guide in `Enablement/`.
- Lead lists, not sources: the scheduled competitor pulse and news digest (`pmm-context.md` section 11); the newest `PLG/Pulse Reports/` for competitor trial signups.

If a file is missing or `pmm-context.md` is stale, say so.

## Step 2: Evidence before lenses

Before writing any argument, pull:

1. **Win/loss:** the newest study's findings for this competitor, with deals and dates.
2. **Gong `ask_deal` / `ask_account`:** who raised the competitor, in which call, what they said, what happened.
3. **Sybill:** corroboration where Gong shows the pattern.
4. **HubSpot closed-lost:** competitor and reason fields, with counts and window.
5. **G2:** `list_market_intelligence_product_reviews`, `browse_competitive_intelligence`, `browse_buyer_intent`.
6. **Their own sources:** docs, changelog, pricing page, dated release notes. The marketing-to-docs gap (beta labels, which models, buried usage limits) is the most actionable intel; the rep asks for a live demo of the gap, never calls anyone a liar.

If a pull is not run, the card says so in one line instead of filling the hole from memory.

Here, name what each side owns, with a source: the moment or workflow buyers associate with them, and with us. It is an input, not a card section. Then give Claude's read (never "a check passed"): do committee, alternatives or timing explain the losses better than features?

## Step 3: Build the battlecard

In the reader's order. Two pages.

```
# [Competitor] Battle Card
Last updated | Structural claims reviewed | Perishable claims verified as of | Maintained by: [owner] | Open bet: [PB-ID]

## Where they win, and why (honest, sourced)
## Where we win (by pillar, pmm-context.md section 2, plus the enterprise foundation)
## The play for the way they actually win
## Talk-track lines (three setups, words the rep says out loud)
## Objections, answered in spoken words (who in the committee raises each, and when)
## Landmines (this competitor's kill list)
## Evidence (dated: deals, calls, reviews, doc URLs)
## Pricing snapshot (verified as of [date]; cite the pricing doc, never hardcode our prices)
## Their recent moves (last 90 days, dated)
## Not in the sources
```

**The play** turns the win/loss finding into steps a rep runs on the call. If they win on contract timing: ask the renewal date and notice period on the first call; if unknown, assume 90 days; decision date equals renewal minus notice; book the proof step 30 days before that date; log both dates in the deal. Every play names the step, the owner and the date math.

**The card's talk-track section and objections** are sentences a rep would say, in quotation marks, not instructions. "Separate the tool price from the production spend" is an instruction; the line is "What are you spending on agency and production around that tool today?" Label each objection by the team that raises it and the stage.

**Not in the sources** names what a reader might expect but no dated source supports.

## Step 4: Other outputs

- **Competitor Update:** verify against their docs and changelog first; follow the folder's `Competitor Update*.md` pattern, with a verified-as-of date and lines for reps, plus a tracker row.
- **Tracker row:** one dated row per finding, including competitor trial signups from the Pulse; update the header's "last refreshed" line.
- **Exec CI brief:** model it on the best existing strategic CI brief in `Source Docs/Competitive & Market/`.
- **Comparison page inputs:** category framing, an honest feature table including what they do better, "choose us if / choose them if", proof; copy via `pmm-messaging`.
- **Market map ("where we fit"):** locked decisions in its copy plan in `Enablement/`; each category gets what it is good at, where it stops, where we sit beside it.
- **Deal one-pager or deal story:** the prospect's actual alternatives, stated requirements, our fit, dated proof, next step (your real proof step). Use the committee's own language from the deal's Gong calls; name the champion's position so they can make the case internally; say which teams still need to see it. Examples in `Battlecards/` and `Projects/`.
- **Churn-defense playbook** for CS and AMs, modeled on the best existing churn-defense playbook in `Enablement/`: renewal and notice dates, the proof step, lines the CSM says.

## Step 5: Ship it with a bet

Per the "When a bet is required" table in `Source Docs/PMM Bets Log.md`: a new or refreshed battlecard, churn-defense playbook, comparison page or market map update gets a row (metric with base and query, expected range, null result, check date) before handover, with the bet ID in the card header; tracker rows and competitor updates skip it. Never edit a bet later. Good metrics: win rate in deals naming the competitor (HubSpot, with counts); a Gong `ask_deal` read of whether reps run the play and whether the objection recurs (90 days); demo requests from a comparison page (60 days). Say up front if only direction is readable. On a refresh, read the open bet first: if it missed, the argument may be the problem, not the dates.

## Step 6: Keep CI current

Every finding goes into the tracker with a date and into the card's perishable layer with a new verified-as-of date. A new or escalated competitor is a one-line change to `pmm-context.md` section 4 via `pmm-context`; section 4 outranks the feeds. Approved cards publish to the system of record, link logged in the live asset map in `Source Docs/`.

## Quality standards

Strong outputs start from the cause (and say when the card is not the problem); give a play with steps and date math; put spoken words in every talk-track line and objection answer; carry a dated source on every competitor claim and a "not in the sources" list; contain zero kill-list claims and zero retired stats; and carry a checkable bet. Weak outputs describe the competitor from memory, treat the named competitor as the only alternative, or answer a committee or delivery problem with a new card.

No skill scaffolding appears in the deliverable: no mode names, step numbers, lens names, "Claude's read" labels or framework headings.

## Handoffs

Before: `pmm-context` if stale; `pmm-research` for win/loss verbatims and the loss ranking; `plg-analyst` for competitor trial signups. After: `pmm-messaging` for positioning language, the buying-team guide, comparison-page and market-map copy; `pmm-pricing` when a competitor changes metering or packaging; `pmm-gtm` when a move changes a launch's competitive section. A pattern in two or more deals is a candidate lesson for the lessons file; name it for `pmm-chief-of-staff`.

## Framework references

- April Dunford, *Obviously Awesome* (2019): competitive alternatives (Step 0)
- Byron Sharp, *How Brands Grow* (2010): distinctive assets (the "what each side owns" question, Step 2)
