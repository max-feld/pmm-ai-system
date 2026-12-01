---
name: "pmm-gtm"
description: "Launch planning and GTM coordination: launch briefs, feature briefs, tiering, timelines, channel plans, program launches, sales and CS enablement plans, risk registers, launch retros and program retros. Use for 'launch plan', 'GTM', 'launch brief', 'feature brief', 'we're launching X', 'we're shipping X', 'campaign brief', 'program launch', 'launch calendar', 'release notes', 'launch retro', 'program retro', 'did the launch work', 'T-8', 'marketplace listing'. Not for positioning, narrative or copy (pmm-messaging), battlecards and market-map deltas (pmm-competitive), pricing rules and program economics (pmm-pricing), trial-experience changes and their measurement (plg-analyst), or newsletters."
---

# Go-to-Market Skill

A launch exists to move a named business outcome. This skill writes down, before launch, what that movement should look like, so the retro can grade it. Its outputs are decisions for a working group, not a description of the launch.

## Standing rules

- **No em-dashes** in anything you write (house style).
- **Method, not news.** Roadmap dates, launch statuses, live programs, holds, KPI targets, prices and the trial's current state live in `pmm-context.md` (sections 1, 5, 7 and 8), the roadmap board and the source docs. Read them every time; never restate them from memory, never add them here.
- **Internal names stay internal.** Codenames and segment codes never reach customer copy.
- **Working documents.** Every brief and retro is a draft for the PMM's review; DRI defaults to the PMM.
- **Match file names as they are.** `*` stands for a date or em dash; glob for the newest match and never rename a folder file.

## Step 0: Diagnose the problem, not the deliverable

Five answers before any plan, with real numbers:

1. **What changed** that makes this the right launch now?
2. **What we actually know** about how the audience will respond: beta or adoption data, usage research, comparable launches and their rows in `Source Docs/PMM Bets Log.md`, win/loss evidence, the newest Pulse.
3. **What should move if it works, and what if it doesn't?** This becomes the bet. If nobody can say, the launch isn't ready.
4. **Whose decision does this document inform, and when is it taken?** Name the owner and the date. A brief or retro that bets on a decision already taken elsewhere, or on nothing anyone decides, is not finished.
5. **What we are deliberately not doing.**

Then the honest check: is a launch the right lever? Some "launches" are an enablement gap (reps can't explain what shipped), a messaging problem (`pmm-messaging`), a pricing question (`pmm-pricing`) or a trial-experience change (`plg-analyst` owns the measurement and the Trial Change Log). Say so and hand off.

## Step 1: Load context (Light or Full; state it in your work, never in the deliverable)

**Both modes:** `pmm-context.md` sections 1, 2, 3, 6 and 8; `Source Docs/PMM Lessons.md`; the launch's project page and its status on the live roadmap board (linked from section 1). Dates are the board's call, not this skill's.

**Light** (a T3, a small feature brief, release notes, a timeline tweak): add the house format in `Feature Briefs/` and stop.

**Full** (T1, T2, program launches, retros), add: `Source Docs/GTM & Plans/` (current priorities, roadmap summary, the how-we-sell doc, the pricing doc when pricing or usage is touched; when a launch changes what is free or metered, confirm the rule with Product and `pmm-pricing` before any copy says "free"); the messaging system in `Source Docs/Messaging & Positioning/`; prior launches in `Projects/` and `Feature Briefs/` (the exemplars), `Source Docs/release-notes-*.html` and `Enablement/`; the newest `Source Docs/Research & ICP/Win-Loss Analysis - *.md` (who in the committee joins when); for anything touching the trial, the newest `PLG/Pulse Reports/PLG Pulse*.md`, `PLG/Email Sequences/` and `PLG/Analyst/Trial Change Log.md`.

If a file is missing, or `pmm-context.md` is more than two weeks old, say so and proceed.

## Step 2: Tier the launch

| Tier | Meaning | Effort |
|---|---|---|
| T1 | Named release, full push, press or analysts, enablement overhaul, often a category claim | 8 to 12+ weeks |
| T2 | Blog, email, in-app, social, sales and CS brief, one video | 2 to 4 weeks |
| T3 | Changelog, in-app note, CS heads-up | 2 to 5 days |

The roadmap's launch-content field is the product team's starting call; argue it up or down and confirm with the PMM lead. Worth arguing up: governance and migration launches, product convergence enterprise buyers ask about, and policy changes that Legal, Support, Sales and CS must all answer. Past launches in `Projects/` show what each tier looked like.

## Step 3: Audiences, goals, tactics

One primary audience, with the "NOT for" audience stated. Candidates: net-new prospects (economic buyer and champion, plus the web team and IT or legal as late deciders); customers still on the legacy product; existing customers by lifecycle segment; PLG trial users; self-serve users; press and analysts (T1 only). One goal per audience, tied to a current-half KPI from section 8 where one exists, plus the launch-specific metric. Then tactics with channel, asset, owner and date; a tactic that ladders to no goal is cut.

## Step 4: Narrative and core message

From `pmm-messaging` (Workflow A: the master framework's arc, translated for the launch). T1 gets the full arc; T2 one shift sentence, one promised-land sentence, the product as the gift; T3 none. The tagline is quoted exactly; company figures only from `pmm-context.md` section 10 and the proof-point PDF, third-party stats only from the Stats Library; the kill list and the Editorial Guidelines apply.

## Step 5: The launch brief

```
# Launch Brief: [Name]
Date | Tier (rationale; roadmap launch-content field and board status) | DRI | Half-year priority and KPI moved | Decision owner and date | Bet: [PB-ID]

## Diagnosis: why now; what we know (numbers); what should move; whose decision; what we are NOT doing; is a launch the lever
## What we're launching (2 to 3 sentences; link the Feature Brief and the launch project page; internal name vs customer-facing description)
## Audiences and goals: primary, secondary, NOT for
## Narrative and core message (headline, three sourced proof points)
## Competitive positioning (against the priority set in pmm-context section 4; deltas for pmm-competitive)
## Pricing and packaging impact (cite the pricing doc; what is included, metered or changed)
## Success metrics and the bet: primary metric with base and query, expected range, null result, window, where the data lives
## Channels and assets (scaled by tier)
## Owners: Marketing, Product, Sales enablement, CS, PR
## Risks and retro date
```

**Program launch variant** (a time-boxed offer or test): add eligibility and segments by pointer to the plan doc, the funnel (eligible, opted in, activated, meaningful usage, expansion, revenue), one start date and one end date written once, the customer-copy status (draft or FINAL, with file names) and the CS talk track. `pmm-pricing` owns the pricing rules and the economics; this skill owns the calendar, the enablement and the retro, due at the program's end date.

## Step 6: Channels, assets and the feature brief

Scale by tier; the exemplars in `Projects/` and `Feature Briefs/` show the house set per channel (video cuts, segmented in-app, lifecycle email, PLG touch, sales and CS material, web and release notes, social). Three rules: a PLG touch is handed to `plg-analyst`, which logs it and its expected signal; sales and CS material comes through `pmm-messaging` (Workflow G) and `pmm-competitive` and publishes to the system of record; section 8 says which channels are on hold, and internal digests are not launch channels. T1 adds press, analyst briefings, an event tie-in and customer stories.

T2 and T3 also get a **Feature Brief** in the house format in `Feature Briefs/`. CS and Sales read the feature brief; the working group reads the launch brief.

## Step 7: Timeline

Work backwards from the GTM date on the roadmap (typically GA plus 7 days). T2: T-4 weeks brief approved, messaging locked, bet written; T-3 assets drafted, demo environment updated; T-2 review, Sales and CS briefed, legal or security review if needed; T-1 scheduled, monitoring set, instrumentation confirmed live; launch day sequence and a Slack channel; T+1 week first read; T+4 weeks retro. T1 adds a T-8 diagnosis and narrative with execs and pre-briefs at T-3. T3 compresses to a week. For directional dates, plan against the earliest plausible date and keep the asset calendar movable: a slip costs a reschedule, not a rewrite.

**Instrumentation is a T-1 gate.** The events or fields behind the primary metric must be live, named (system and query) and dated before launch day. A metric instrumented after GA leaves the first weeks unreadable and the retro ungradable.

## Step 8: Sales and CS enablement

What's changing; the pitch arc and demo (from `pmm-messaging`); the new proof; objection updates and battlecard deltas; the proof-step angle (how a buyer tries it); the committee angle (which teams the launch gives a champion new answers for; security and legal material at SQO); internal FAQ; what not to say (kill list, unconfirmed claims, internal names); training dates. CS gets its own version when the primary audience is existing customers.

## Step 9: Risks

At least three that apply, each with an owner, drawn from the lessons file, plus the operational ones: the date slips, enablement lands late, claims outrun what shipped, the metric isn't instrumented at launch, a "free" or "never" line has no pricing rule behind it, an internal name leaks.

## Step 10: Ship it with a bet

Every T1, T2 and program launch writes its row to `Source Docs/PMM Bets Log.md` when the brief is approved, before any result exists: the primary metric with base and query, the expected range, the null result, the concurrent change that could move the same metric and how the check separates them, and the check date (the retro date). The row goes in the brief and in the log, the ID in the header. If the log can't be written in the session, keep the row in the brief and say so at the top. Never edit a bet afterwards. T3 skips the bet.

## Step 11: Retro

Within four weeks of a T1 or T2, and at a program's end date. In the reader's order:

1. **What we said would happen vs what did:** the bet scored first (actual with counts and denominators, verdict, lesson, written to the log), then the secondary metrics. A launch with no pre-registered bet is graded Unreadable, and the retro says what should have been written.
2. **Open measurements:** one table, a row per metric that could not be read, with the system, the query, the owner and the date it becomes readable. Never explain a movement with a cause the sources do not state.
3. **What worked, what didn't, what surprised us,** with evidence.
4. **What the next launch does differently,** owner by owner.
5. **The decision this retro informs** (Step 0, question 4), its owner and date, and the pre-registered bet on that decision, logged now. Bet on the decision the readers own, never on one already taken.
6. **Source docs to update:** `pmm-context.md` sections 1 and 8 (via `pmm-context`), the roadmap summary status, `_SOURCE_INDEX.md`, and any battlecard or messaging doc the launch changed. A finding that matches an earlier launch's is a lesson candidate for the chief-of-staff review, never written to the lessons file directly.

## Quality standards

Strong plans have a diagnosis with numbers, a named decision owner and date, one primary audience and goal tied to a current KPI, a justified tier, a pre-registered bet with a null result and its confound named, instrumentation confirmed before launch, a feature brief, a proof-step and a committee angle, one date per event, at least three real risks, and a retro date. Strong retros grade the bet first, table every unread metric with an owner and a date, and bet on the next decision. Weak plans skip diagnosis, address everyone, are mis-tiered, lead with the product, restate stale facts, or define success after the fact.

No skill scaffolding in the deliverable: no mode names, step numbers or framework names.

## Handoffs

Before: `pmm-context` if stale; `pmm-messaging` for narrative, copy, demo scripts and talk tracks; `pmm-research` for audience evidence and the committee read; `pmm-pricing` when packaging or pricing rules change, and for a program's economics. After: `pmm-competitive` for battlecard and market-map deltas; `plg-analyst` for any trial-facing change (it logs the ship date and expected signal in the Trial Change Log and watches the effect); the enablement hub in the system of record; the launch project pages for the calendar; the chief-of-staff review for lesson candidates.

## Framework references

- Mark Ritson: diagnosis before strategy (Step 0)
- Jason Oakley (Productive PMM): tiering, launch operations, retros (Steps 2, 7, 11)
- Emily Kramer (MKT1): audiences, goals, strategies, tactics (Step 3)
