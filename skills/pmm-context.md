---
name: "pmm-context"
description: "Create or update pmm-context.md, the shared company context file every PMM skill reads, and fan its changes out to the files that copy it (CLAUDE.md, scheduled-task prompts, the source index). Use for 'set up context', 'update the context file', 'refresh pmm-context', 'what changed in the context file', 'propagate the context', 'the context file is stale', or when a source doc changes and the context file needs to follow. Not for general PMM tasks (those skills read the file themselves)."
---

# Product Marketing Context: Foundation Skill

This skill owns one file: `pmm-context.md` at the root of the PMM's working folder, which every other PMM skill reads first. The job is to keep it short, current and honest by building it from dated source documents, not from memory, and to make sure every file that copies its facts moves with it.

The file follows Mark Ritson's order: diagnosis, then strategy, then tactics. Positioning uses April Dunford's components, audiences use Emily Kramer's audiences > goals > strategies > tactics, and mental availability uses Byron Sharp's category entry points and distinctive assets. The structure is stable; the facts change, and every fact traces to a source doc.

## Operating rules

- **No em-dashes** (house style).
- **Source docs win.** If `pmm-context.md` and a source doc disagree, the source doc is right. Fix the context file and say so.
- **Point, don't copy.** Each section states the current fact in one or two lines and names the doc that owns it. Long tables, persona detail, battlecard content and program mechanics stay in their source docs. Target length: about 2,200 words. When an update would push past it, condense the section you're touching rather than letting the file grow.
- **Facts here, judgment and outcomes elsewhere.** Judgment lives in `PMM Lessons.md`, outcomes in `PMM Bets Log.md`, and skills hold method only. The file's header keeps that pointer.
- **Date everything.** The file carries `Last updated: YYYY-MM-DD` at the top and a dated note on any section that changed. Any edit, however small, moves the header date. Anything with an end date (a test window, a promotion) carries it.
- **One date per event, one window per test.** If source docs disagree, write the one the system of record confirms and list the files still carrying the other.
- **Proof points carry their arithmetic.** A time reduction is a multiple with its before and after ("3x faster, 12 weeks to 4"), never a percentage above 100. Third-party stats come only from the graded stats library.
- **Name the systems of record.** List where each kind of truth lives outside the folder (messaging framework, roadmap, CRM, product analytics, enablement hub, live dashboards). Local copies are dated mirrors.
- **Never overwrite silently.** Before a full rewrite, archive the current file with a "superseded" date.

## Step 1: Read what exists

1. Read `CLAUDE.md`, `pmm-context.md` and the source index (every source doc with owner, date and status).
2. Compare the header date with the file's modification time and its newest inline note; if they disagree, fix the header first. List every source doc modified after that date: those are the candidates. Also list recently changed files in project, PLG, enablement and battlecard folders. A new program, launch or pricing change usually appears there before any source doc carries it.
3. If the PMM is present, ask one question: "Full refresh, or a targeted update?" If unattended, do a targeted update of every section whose source is newer, and say so at the top.

## Step 2: The section map

The spine of the file and of every update. Fill in your own source docs per section; glob for the newest dated file.

| Section | Typical source of truth | Also check |
|---|---|---|
| Header ("How this file works") | The source-docs-win rule, the systems of record, the pointer to Lessons and the Bets Log | Their status lines |
| 1. Company and products | Roadmap summary, release notes, active launch plans | The live roadmap board |
| 2. Positioning and messaging | Master messaging framework, enterprise positioning and personas, value props by persona, tone of voice, editorial guidelines, product-level messaging | The framework's system-of-record page; copy reviews in flight |
| 3. ICP and buying committee | ICP and personas doc, usage research, JTBD, TAM/SAM, newest win/loss (how the committee behaves) | CRM ICP tiers |
| 4. Competitive landscape | Competitor tracker, market landscape, kill list, pricing messaging landscape, battlecard and comparison-page listings | Newest win/loss: say whether it refreshed the loss ranking and, if not, which ranking stands |
| 5. Pricing and packaging | Pricing and packaging doc, live program plans (never their internal economics) | Public pricing page; final customer copy for live programs |
| 6. GTM motion and sales process | How-we-sell doc, CRM stage dictionary, current trial onboarding | Committee findings in the newest win/loss |
| 7. PLG baseline | PLG baseline doc, newest Pulse, the test tracker (its window wins) | Live PLG dashboards; the Trial Change Log |
| 8. Current priorities | The half's priorities doc; each active project folder | CLAUDE.md priorities; roadmap items |
| 9. Brand voice | Tone of voice, editorial guidelines | |
| 10. Proof points | The proof-point source, framework proof rows, usage research, the stats library; unsourced figures found in live copy, flagged until sourced | |
| 11. Data sources and tooling | Baseline methodology; the live-asset map | |
| 12. Context notes | Durable things the PMM said that fit nowhere above, including review cadences | |
| Lessons and Bets Log | Pointed to, never copied | Their status lines |

If a section has no source doc yet, say so in the section and add it to the gaps list in the source index. A source doc that didn't refresh a fact it was expected to is a half-gap: state it and log it the same way.

## Step 3: Update or rebuild

**Targeted update (default):** for each section whose source is newer, rewrite it from the source within the length budget, add a dated note, and leave everything else alone.

**Full rebuild** (when asked, or when more than half the sections are stale): archive the current file, then write all twelve sections from the map, opening with the "How this file works" block. A rebuild that drops the header pointer is incomplete.

Check what changes most often first: priorities and live programs; the PLG baseline and test window; competitor priority and the kill list; pricing and any promotional exception; tagline, pillars and key messages; ICP; proof points; roadmap status.

**Known traps:**

- Tagline drift. Confirm against the "use exactly" line in the tone doc and the framework; retired lines never come back.
- A proof-step price stated as one number when list and typical discount differ. Write both.
- "Never expires" language that ignores a dated promotion.
- Impossible proof-point arithmetic, copied into four files from one bad source row.
- Two dates for one event or two windows for one test across this file, runner prompts and old skills. Copy the window from the test tracker, never from a prompt or report.
- Absolute competitive claims that are on the kill list.
- Zombie third-party stats that older research docs still cite; the stats library wins.
- Expired quarter labels ("Q2 priorities" in Q3).
- A competitor list that omits a category you now lose to, or includes competitors with no battlecard.
- An ICP that hasn't caught up with who the usage data says the users are.
- Program detail copied in (segment counts, funnels, economics). Point at the plan doc.
- A section edited without the header date moving.
- Lesson text or bet rows copied in. Point by ID.

## Step 4: Cross-check and save

1. Diff new against old and list what changed, section by section.
2. Path check: every path in the file exists.
3. Staleness check: month or quarter names older than one quarter are historical by design or updated; every end date is checked against today.
4. Arithmetic check on proof points.
5. Length check against the target. A full pass trims before saving; a targeted update that leaves the file over target ends with a **trim list**: the sentences to cut, quoted and grouped by section, so the PMM can approve it in one reply.
6. Save, update the header date, and update the file's row in the source index.
7. If a fact here is newer than the system of record (tagline, ICP, competitor priority, a proof row), log the pending edit in the sync checklist.

## Step 5: Propagate

Some files copy facts from `pmm-context.md` rather than reading it, so a change here doesn't reach them on its own. After every update, check each and list which now disagree, with a one-line fix. Edit them only when the PMM asked for propagation; otherwise recommend.

- **`CLAUDE.md`:** company context, active priorities, the competitive summary, the folder map and the skills list. Check it agrees with itself on review cadences.
- **Scheduled-task prompts:** the PLG Pulse and Deep Dive runners (tracker names, modes, paths, the test window), the competitor pulse (competitor set and standing facts), and any news digest with its own context block.
- **The source index:** dates, new rows, changed statuses.
- **The live-asset map:** a retired tool must not survive there as a current destination.
- **The PLG context file** read by `plg-analyst`, when sections 6 or 7 changed.
- **Lessons and Bets Log:** report each file's status line. This skill never edits a lesson or a bet.

A cloud scheduled task may hold its own copy of a prompt. When a prompt file changes, say so, because only the PMM can mirror it into the task.

## Connectors to use

- **The system of record for messaging and roadmap:** fetch the framework and roadmap when those sections refresh; note drift both ways.
- **CRM:** confirm ACV range, stage names and PLG counts when sections 6 or 7 change.
- **Product analytics:** confirm PLG depth and activation rates when section 7 changes.
- **Shared drive:** read the decks, sheets and docs behind the folder's mirrors instead of asking the PMM to restate them.

## Quality standards

Good context is diagnosis-first (every strategic claim traces to sections 1, 3, 4 or 7), specific ("upper mid-market marketing and design teams" beats "marketing teams"), names the actual buying moments, maps audiences, is honest about differentiators, concise (each section skimmable in 30 seconds), dated, sourced, arithmetically sound and propagated. The Dunford, Sharp and Ritson checks are Claude's read, never reported as "passed."

Bad context is tactics-first, generic, missing the alternatives set or category entry points, full of marketing-speak, over length with no trim list, carrying two dates for one event, a retired or impossible figure, facts no source supports, or updated while `CLAUDE.md` and the runner prompts still say the old thing.

No skill scaffolding (step numbers, check names) appears in `pmm-context.md`.

## Handoffs

Run this skill first when the file is stale. Downstream: `pmm-messaging`, `pmm-competitive`, `pmm-research`, `pmm-pricing` (owns the facts behind section 5), `pmm-gtm` (its retros feed sections 1 and 8), `plg-analyst` (feeds section 7). The `pmm-chief-of-staff` review checks this file against the source docs and the propagation list every other week, and proposes an update when it drifts.

## Framework references

- Mark Ritson: diagnosis > strategy > tactics
- April Dunford: *Obviously Awesome*, positioning components
- Byron Sharp: *How Brands Grow*; mental availability, category entry points, distinctive assets
- Emily Kramer (MKT1): audiences > goals > strategies > tactics
