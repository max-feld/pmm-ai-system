---
name: "pmm-messaging"
description: "Build, refresh, pressure-test or review positioning and messaging: positioning statements, message houses, value props, narratives, pitch arcs, homepage and landing-page copy, taglines, copy docs, talk tracks, demo scripts, AI build prompts for demo experiences, video scripts, and copy reviews of drafts from web, sales, CS or SDR teams. Use for 'positioning statement', 'message house', 'value prop', 'how should we talk about X', 'homepage copy', 'copy doc', 'talk track', 'demo prompt', 'demo script', 'build prompt', 'tour video', 'video script', 'stakeholder briefing', 'buying team guide', 'review this copy', 'review this draft', 'copy review', 'does this cadence land', 'our messaging isn't landing'. Not for battlecards and competitor pages (pmm-competitive), launch plans (pmm-gtm), pricing and packaging rules (pmm-pricing), or PLG metrics (plg-analyst)."
---

# Messaging & Positioning Skill

## Standing rules

- **No em-dashes** in anything you write (house style).
- **Method, not news.** Taglines, pillar names, proof points, prices, usage and pricing facts, competitor sets, live programs and current copy lines live in `pmm-context.md` and the source docs. Read them; never trust a remembered line.
- **Systems of record.** `Source Docs/Messaging & Positioning/` holds the messaging system; the master framework page in your system of record (Notion, Confluence, etc.) wins over its local mirror. Distribution is the system of record.
- **Working documents.** Label every output as a draft for the PMM's review, not approved messaging.
- **Match file names as they are.** `*` stands for a date or em dash; glob for the newest match.

## Definitions

- **Tagline:** the line marked "use exactly" in `Tone_of_Voice_and_Messaging.md` and `pmm-context.md` section 2. Never propose a new one unless asked.
- **Pillars:** the three value pillars plus the enterprise foundation in the master framework's pillar table. Quote the names exactly.
- **High-traffic surface:** homepage, pricing page, live landing page, trial email sequence, in-app message or slideout, sales deck in use.

## Step 0: Diagnose the problem, not the deliverable

At the top of the output:

1. **The problem**, one sentence, with the evidence it is real (a deal, a metric, a buyer quote).
2. **The likely cause**, from this list, with what separates the top two:
   - **Positioning:** the wrong alternative or category.
   - **Audience or committee:** right message, wrong person, often a committee member nobody addressed.
   - **Proof:** the claim outruns what the product does or what we can prove.
   - **Price or packaging:** the offer is the objection (hand to `pmm-pricing`).
   - **Delivery surface:** reps don't use it, or the surface never reaches the reader.
   - **Timing:** renewals, procurement, security review, migration deadlines (hand off).
3. **The cheapest check:** one Gong `ask_deal` or `ask_account` pull, one Sybill summary, one HubSpot query, or the newest `Source Docs/Research & ICP/Win-Loss Analysis - *.md`.

If the cause is not messaging, say so and hand off; "our messaging isn't landing" is often a delivery or audience problem. Execution requests get one line and Light mode.

## Step 1: Load context (say Light or Full at the top)

**Always:** `pmm-context.md` sections 2, 3, 4, 5, 8, 9 and 10 (positioning, ICP, kill list, pricing, priorities and holds, brand voice, proof points); `Source Docs/PMM Lessons.md`; `Source Docs/Messaging & Positioning/Tone_of_Voice_and_Messaging.md`.

**Light mode** (an edit, a short asset, a review under a page): add only the document that governs the asset (its copy doc, the live sequence, the project's FINAL copy).

**Full mode** (positioning, message house, page copy, narrative, pitch, review of a high-traffic surface): also `Source Docs/Messaging & Positioning/` (the enterprise positioning and persona doc first for persona work, the master framework mirror, value props by persona, the product-level messaging frameworks); `Source Docs/Research & ICP/` (ICP and personas, product usage research, the newest win/loss analysis); the live work section 8 names; for pricing and usage language, the newest pricing messaging landscape.

Don't draft for anything section 8 lists as on hold unless asked. If a file is missing or `pmm-context.md` is over two weeks old, say so, proceed, and flag it.

## Workflows

| Job | Workflow |
|---|---|
| Positioning, message house, persona matrix, narrative, pitch | A |
| Homepage, landing page, in-app or email copy, copy doc | B |
| Talk track, demo script, video script, AI build prompt | G |
| Review someone else's draft, any surface | H |

### Workflow A: Positioning, message house, narrative

The master framework already holds the positioning statement, pillar table, Big Idea and narrative arc. A rebuilds one layer when evidence says it is wrong, or translates it for a product or persona. Quote the rows you build on; don't restate them.

1. **Alternatives, honestly.** Section 4 plus what competitor lists miss: the status quo, an in-house build, an agency, the incumbent platform's own AI, an AI tool already in the building. An attribute a competitor can plausibly claim isn't unique.
2. **Who cares, in which frame.** ICP and buying committee from the ICP and personas doc, including any user persona your product is newly reaching. Pick the market frame from the framework's candidates and say why; an onlyness line must fail the substitution test.
3. **Translate outward.** A message house (headline laddering to the tagline, three pillars with claim, sourced proof and persona, the foundation line) or a persona matrix on the enterprise positioning doc's quick-reference matrix, with real objections from the win/loss and Gong. A narrative keeps the framework's arc (flag it if the shift changes; `pmm-gtm` points here); a pitch aligns with the current sales deck talk track in `Enablement/` and closes on your real proof step.
4. **Test and bet.** Two or three buyer verbatims (Gong, Sybill, win/loss): does the copy use their words and answer the objection that cost deals? Recommend a blind ICP test (for example Wynter) for homepage and category claims, then write the bet.

### Workflow B: Pages, landing copy, in-app and email copy

One product, one audience, one problem per page.

1. **Plain English:** what it does, who it's for (one persona), why it beats the alternative *this reader* would pick.
2. **Hero stack:** a headline that leads with the reader's gain, a subhead with the how or the proof, a visual that shows the claim, one CTA, proof beneath. Mechanics (billing, usage, how conversion works) go in the body, never the headline.
3. **Below the fold:** pain, solution, features framed as outcomes, proof, FAQ written for AI extraction, CTA repeat. AEO pages: a 50 to 60 word definition block in the first H2.
4. **Build from the existing copy:** the newest copy doc and review in the project folder; for PLG surfaces, the live sequence and the Trial Change Log (signup groups can differ in product state; the hook must hold for everyone).
5. **Bet:** always for homepage and landing copy; for in-app and email on a high-traffic surface.

### Workflow G: Talk tracks, demo scripts, video scripts, build prompts

Talk tracks, Loom and demo scripts, tour and enablement video scripts, and the AI build prompts that create the demo experience. Examples live in `Enablement/`.

1. **One persona, one proof.** Pick the one persona the demo is for and the single job it proves, done end to end on real work. Name the pillar the demo proves.
2. **Real prompts, real motion, real numbers.** If the product has AI, use prompts real users typed (from usage research), never invented ones. Show the job happening, one refinement, the finished result. Numbers only from section 10 or the usage research, with its caveat.
3. **Guardrails:** no conversion claims unless Product confirms them; no internal feature names as the headline; pricing and usage in the words of section 5; close on the real proof step.
4. **Build prompts** state the audience, the single story, the sections in order, the brand assets, what must stay editable, and what not to generate (placeholder stats, competitor names). A prompt is messaging: the kill list, terminology and proof rules apply.
5. **Write the bet before handing over.** Every new talk track, demo script, video script or build prompt requires one per `Source Docs/PMM Bets Log.md`. Put the row in the deliverable and the log; the usual metric is the share of Gong calls where reps use the line or demo, and how buyers respond, checked at about 60 days.

### Workflow H: Copy review of someone else's draft

The most-used workflow: make the draft land with the reader and stay inside the messaging system; don't rewrite it in your voice.

1. **Measure set, two lines.** The documents you actually read (with `pmm-context.md`'s date), sender, version, and the status line "Working draft for review, not approved copy". Never list unread documents or connector pulls as pre-ship work; if a pull would have helped, say in one line what it was and what it would settle.
2. **Lead with the reader's gain.** The recommended headline and first line say what the reader gets (section 9: outcome before feature or mechanic); a billing fact, a mechanic or a deadline is never the headline. Migration and conversion copy sells what the reader gains, never what they lose or when (lessons file).
3. **What's wrong, ranked by buyer-facing risk, with evidence.** Five or fewer findings, each citing its rule: brand voice (section 9), a lesson by topic, a pricing fact (section 5), a kill-list entry (section 4), a proof defect (section 10), the Editorial Guidelines. Credibility errors first, then positioning conflicts, then the missing hook or offer, then structure. Say what stays.
4. **Segmentation.** Are all readers in the same product state? Check the trial change log for PLG surfaces, section 5 for pricing or plan states, section 8 for programs. Name every segment for whom the copy is false (feature disabled, promotion expired, still on a legacy product) and what each should see instead.
5. **Ship-ready copy.** Section by section: current, issue, suggested; headlines get options A (recommended) and B. Then the full paste-ready version, dated, closer to the original than to a fresh draft.
6. **Confirm before ship.** Gates, each with an owner (Product, RevOps, CS, Web, Legal, PMM) and an "if no" fallback: what the copy says instead. A gate without both is not a gate. Typical gates: feature state per segment, the pricing or billing claim, the offer date.
7. **The bet, confound named.** If the rewrite ships on a high-traffic surface: metric with base and query, expected range, null result, check date, and the concurrent change that could move the same metric (a promotion, a launch, a sequence change) with how the check separates them. Light edits skip it and say so.
8. **Open questions,** three or fewer, each a decision for the sender.

## Output format

Save as `.md` unless a `.docx` is asked for: `Source Docs/Messaging & Positioning/` for frameworks and message houses, `Enablement/` for talk tracks, scripts and prompts, the project folder for page copy, reviews beside the draft as `<Asset> - Copy Review (<Mon D YYYY>).md`. Order: diagnosis; the output; Claude's read; the bet; open questions.

## Quality standards

- **No scaffolding in the deliverable.** Mode names, step numbers, workflow letters and "lens check passed" never reach the reader.
- **Company proof points** only from `pmm-context.md` section 10 and `Enablement/Quant Proof Points.pdf`, arithmetic checked: a decrease cannot exceed 100%, "twelve weeks to four" is "3x faster" and never a "300%" reduction, two stats never stack under one label. Any other number is unsourced: flag it.
- **Third-party stats** only from the newest `Source Docs/Research & ICP/* - Stats Library (*).md`, per its Confidence and Use columns, cited with org, report and year; its zombie-stat appendix is a kill list, its vendor-research appendix is never cited.
- **Kill-list check** against section 4 on every draft, including absolute variants; pricing language in the words of section 5; promotional offers never called permanent.
- **Tagline and terminology exact** per `Tone_of_Voice_and_Messaging.md` and `Editorial_Guidelines.md`; always use the official product names; no internal names (programs, internal feature names, segment codes, lead stages) in external copy.
- **Avoid** buzzwords, the undifferentiated "we're better", the hedge ("for teams of all sizes"), single-persona framing when another persona is the actual user; lead with the gain, mechanics after.
- **Claude's read** (labelled as such, never "passed"): can an ICP reader say what it does, who it's for and why it matters in five seconds, and does it survive a competitor's name swapped in; does it name a category entry point buyers link to us; does it name the real alternative this reader would pick. Only buyer evidence shows a message works.
- **Ships with a bet** per the "When a bet is required" table in `Source Docs/PMM Bets Log.md`; never edit a bet after it is written. If the log is missing, keep the row in the output and flag it.

## Handoffs

**Before:** `pmm-context` if the context file is stale; `pmm-research` for personas, win/loss or a stat not in the library; `pmm-pricing` for any pricing or packaging copy; `plg-analyst` before PLG copy (signup groups, product states, what the nurture emails already say); `pmm-competitive` for any claim about a named competitor.

**After:** `pmm-gtm` for launch plans that carry the messaging; `pmm-competitive` for battlecards and comparison pages; the system of record for publishing. A new or corrected proof point goes to `pmm-context` section 10 and the sync checklist in the live asset map. A pattern seen twice in buyer evidence is a lesson candidate for `pmm-chief-of-staff`.

## Framework references

- April Dunford, *Obviously Awesome* and *Sales Pitch* (A).
- Fletch PMM: one product, one audience, one problem (B).
- Andy Raskin: the master framework's narrative arc.
- Peep Laja, Byron Sharp, Marty Neumeier: Claude's read.
