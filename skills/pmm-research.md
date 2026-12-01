---
name: "pmm-research"
description: "Customer and market research for B2B SaaS: ICP and persona work, JTBD, win/loss from CRM and call-recording data, VoC synthesis, message testing, PLG user research, product-usage research, TAM/SAM, third-party evidence libraries with stat hygiene, and the measurement behind PMM bets. Use for 'win/loss', 'persona', 'ICP', 'JTBD', 'VoC', 'interview transcripts', 'who buys us', 'usage research', 'buying committee', 'state of the market', 'TAM', 'stats for the ebook', 'is this stat real', 'where does this number come from', 'evidence library', 'did it work', 'check the bet'. Not for positioning copy (pmm-messaging) or the weekly PLG numbers (plg-analyst)."
---

# Customer & Market Research Skill

This skill turns raw customer, deal and usage data into insight that changes a company decision: ICP and personas, jobs-to-be-done, win/loss, VoC, message testing, PLG and product-usage research, market sizing, third-party evidence, and the measurement that tells the other PMM skills whether their work did what it was meant to.

Ritson's rule leads: research starts with the decision it will inform. The other tools (Christensen and Moesta's JTBD and forces of progress, Dunford's positioning components as the win/loss spine, Laja and Wynter for message testing) are used where they fit the question. Organize findings around the decision, not around the frameworks.

## Operating rules

- **No em-dashes** in anything you write (house style).
- **This skill holds method, not news.** What the newest win/loss found, the current PLG product states, live programs and current figures live in the research docs, `pmm-context.md` and `PLG/Analyst/Trial Change Log.md`. Read them; don't copy them here.
- **Existing research first.** New work extends what the folder holds; it doesn't duplicate it.
- **Data over memory.** Pull deals, calls and usage from the connectors (HubSpot, Gong, Sybill, Mixpanel, G2) rather than asking the PMM to paste them.
- **Aggregate customer data.** Never paste individual contact emails or personal details into a doc; company names and roles are fine.
- **Every finding names its evidence** (deal, call, cohort, n) and carries its caveats. At B2B volumes, say when a sample can only show direction.
- **Independent before vendor, recent before classic.** A third-party stat is cited with org, report and year, and only from a source not selling in our category. Vendor surveys, pre-2023 studies and untraceable numbers are color at best, however often older pages repeat them.
- **Match file names as they are.** Folder files may carry an em dash or a date in their names. Paths here write `...` or `*` for those parts; glob for the newest match.

## Step 0: Diagnose the research question (Ritson)

Write down the decision this will inform, the two or three answers that are plausible, and what we would do differently under each. If every answer leads to the same action, don't run the study; say so. Then route:

| Decision | Deliverable | Workflow |
|---|---|---|
| Who do we sell to; which segment to prioritize | ICP refinement | R2 |
| What does the buyer care about | Personas + JTBD map | R2 |
| Why we win or lose | Win/loss analysis | R1 |
| How buyers decide | Buying journey map | R2 |
| Is this messaging landing | Message testing | R4 |
| What are we hearing in these calls or transcripts | VoC synthesis | R3 |
| Who signs up for the trial and why | PLG user research | R5 |
| How people actually use the product | Product-usage research | R6 |
| How big is the market and what does AI change | TAM / SAM | R7 |
| What existing customers do or don't do | Expansion research | R3 + R6 |
| What independent evidence supports a story; is this stat real | Evidence library and stat hygiene | R8 |
| Did a PMM asset or launch do what its bet said | Bet check | R9 |

A question about a company result (a customer number, an adoption rate) is not R8: internal proof points live in `Enablement/Quant Proof Points.pdf` and `pmm-context.md` section 10, and `pmm-messaging` owns how they're written.

## Step 1: Load context (state Light or Full at the top)

**Always, in both modes:** `pmm-context.md` sections 3 (ICP), 4 (competitive and loss ranking), 6 (sales motion) and 7 (PLG); `Source Docs/PMM Lessons.md`.

**Light mode** (a quick VoC pull, a stat check, a bet check): add the one doc the question needs and stop.

**Full mode** (a study):
- The research library in `Source Docs/Research & ICP/`: `ICP_and_Buyer_Personas.md`, the newest product usage research, `JTBD_and_Buyer_Needs.md`, the trends and state-of-the-market docs, the newest TAM-SAM pass, the buying journey research, the newest `* - Stats Library (*).md` (the canonical third-party evidence library; it supersedes older docs that cite retired figures), and the newest `Win-Loss Analysis - *.md` (read its scope note: say whether it refreshed the competitor loss ranking).
- `Source Docs/Messaging & Positioning/`: the enterprise positioning doc and `Value_Props_by_Persona.md`, so research validates rather than restates them.
- The evidence sections of any category positioning briefs, and their handle-with-care lists.
- For PLG questions: `PLG/PLG Baseline....md`, the newest Pulse with live data, the newest Deep Dive, any expansion-signal analyses, the current trial test folder, and `PLG/Analyst/Trial Change Log.md` (the dated product states for each signup group: never compare cohorts across a product-state change without saying so, and separate promotional-program lift from organic behavior).
- Saved dashboards and past analyses as prior work, not current data.

If a file named here is missing, or `pmm-context.md` is more than two weeks old, say so and proceed with what exists.

## Workflow R1: Win/loss (connector-fed)

**Pull the deals (CRM):** closed-won and closed-lost for the period across every new-business and expansion pipeline: company, amount, stage history, close date, deal source, closed-lost reason and competitor fields, contact titles, trial signup at the company. Compute win rate overall, by source (PLG-touched vs not), by industry and size, and by named competitor. Separate admin clean-up closures from real decisions before computing anything.

**Pull the conversations (call recordings),** prioritizing the last two quarters. Check connector state first: if a source isn't connected, run on what is, say so in the methodology note, and list the deals it leaves uncovered. Extract verbatims on: why they chose or rejected us; alternatives evaluated (named tools, agencies, in-house, an AI tool already in the org); objections (pricing, security, integration, AI); who the champion was; which proof step was used; which committee members joined and when.

**Frame** around the positioning components (alternatives, unique attributes, value themes, who cared, market frame) and the forces of progress (push, pull, anxiety, habit): for wins, which forces overcame inertia; for losses, which won.

**Synthesize:** win rate by segment and source; top win and loss reasons with quotes; losses by competitor with the pattern (price, features, fit, process, brand, committee); stated vs likely real reason; recurring anxieties; outcomes by proof step; evidence for or against the current ICP thesis; churn vs expand profiles; and patterns that confirm or contradict `PMM Lessons.md`.

**Deliver:** `Source Docs/Research & ICP/Win-Loss Analysis - <Month YYYY>.md`, under ten pages, insight first, methodology and n stated, quotes labelled by persona, team and outcome. Then route updates: the loss ranking to `pmm-context.md` section 4 (via `pmm-context`) and `Market_Landscape.md`; the refresh note in the how-we-sell doc; the "known gaps" line in `_SOURCE_INDEX.md`; per-competitor patterns and verbatims to `pmm-competitive`; confirmed or contradicted lessons to the chief-of-staff review.

## Workflow R2: ICP, JTBD and personas

JTBD interviews follow the switch structure (first realized the problem; what they tried; when it failed; who they talked to; what they almost picked; what tipped it; how they justified it; what they worried about). Build the functional, emotional and social job map and validate against `JTBD_and_Buyer_Needs.md` and the messaging framework's stated pains.

Personas live in `Value_Props_by_Persona.md` and `ICP_and_Buyer_Personas.md`. Research validates, sharpens or splits them; it doesn't invent a parallel set. Ground each persona claim in at least five interviews or a usage cohort with stated n, and always keep personas separate rather than blending them into one user.

Buying journey: update the five-stage map in the ICP doc with current evidence (search terms, which tools get evaluated, disqualifiers).

## Workflow R3: VoC synthesis

Process each transcript or survey with the standard frame (who, role, situation before, trigger, alternatives, deciding factor, outcome, what they wish were different). Synthesize recurring themes (3+ sources), outliers, the split by persona, 8-12 verbatims labelled by persona, anxiety themes, and disconfirming evidence. Sources: call recordings, review-site reviews of us and of competitors, NPS and survey exports, CSM notes. Deliver a 4-8 page brief by theme.

## Workflow R4: Message testing

Test with the ICP, not colleagues. Method by stakes: a blind ICP panel such as Wynter (20-50) for homepage, launch hero and category claims; five-second tests (10-20) for campaign headlines; in-market A/B for low-stakes copy; 5-7 informal 1:1s for exploratory checks. Questions: what does this do; who is it for; why choose it; what's confusing; what would make it compelling; what would you call it. Report with the action attached, and coordinate with `pmm-messaging` on what to test and what changes after.

## Workflow R5: PLG user research

Who signs up and why, and whether ICP-fit users behave differently. Pull from the CRM (trial signup date, lead status, product-lead type, company ICP tier), product analytics (depth funnel and the activation event by segment) and call recordings for PLG-sourced deals. Questions worth answering: ICP-fit vs non-fit activation; trial behavior by persona; existing-customer signups as expansion signal; what the started-but-never-finished pool has in common; and whether each trial change in the Trial Change Log moved what it was meant to (age-matched cohorts within the same product state).

For the expansion cut: define the population (internal test signups removed), classify each user by depth (Deep, Active, Light, Opened, Never) from product data, join to lead status, owner and open expansion pipeline, build an account scorecard with a Play column, state any access gap that stops trial users from becoming real users, and put every caveat in one section. Deliver with a companion spreadsheet, aggregates and company names only, and hand the top accounts to AEs and CSMs by owner. Weekly metrics stay with `plg-analyst`; its Deep Dive owns funnel diagnosis and experiments.

## Workflow R6: Product-usage research

Product events joined to CRM titles and companies, cut by role, industry, feature and outcome. Define population and window; classify roles from titles and state the tagged share; compute per-user depth, feature usage and outcome rates; read collaboration patterns; if the product has AI, extract what users actually type as a prompt library; state caveats. Deliver a brief in `Source Docs/Research & ICP/` with aggregates only, plus implications for ICP, messaging, creative and sales. Refresh quarterly and after major releases.

## Workflow R7: TAM / SAM

Start from the newest TAM-SAM pass (top-down firm counts by ICP size, geography and industry; ICP must-have filter; blended ACV; bottom-up seat expansion from usage). Upgrade it by replacing flagged inputs: Census SUSB, Eurostat SBS and ONS BPE firm counts; CRM ICP tier shares; Finance's ACV distribution and attach rates; seats per account before and after key feature adoption. Label every assumption with confidence; say plainly when a number is a working estimate.

## Workflow R8: Evidence library and stat hygiene

Run before an ebook, deck, webinar or website section leans on third-party numbers, when a draft uses a stat that isn't in the library, and as a quarterly refresh. The newest Stats Library is the house model.

**R8.1 Decision first.** Write the story arc the evidence has to carry and the decision it informs. Stats that don't serve a beat don't go in.

**R8.2 Source rules.** Independent sources only in the main library: analyst firms, consultancies, academic papers, research institutes, trade-media research (sponsor noted). State the publication window. Vendor research goes to an appendix with a one-line reason; a competitor's report is never cited in our own content. Gartner and Forrester figures come from their press releases and blogs and say so.

**R8.3 Grade every stat:** stat, source (org, report, year, link), sample and method, confidence (High: primary page opened, solid sample, clear method; Med: smaller sample, self-reported or summary-only; Low: color only), use (External, Context, Internal). Re-open the primary page for every headline stat before marking it High.

**R8.4 Trace the classics.** For every stat already circulating in our own content, find the true origin. Anything that traces to a vendor survey, a pre-2023 study or nothing goes into the zombie table with its origin and a replacement (or "retire"). Treat numbers attributed to a big firm with no locatable source as fabricated.

**R8.5 The honest read:** what the evidence does and does not prove, then the hero stat per story beat.

**R8.6 Gaps and the company-owned benchmark:** what no independent source proves and what would close it. Internal proof points stay out of the library.

**Deliver:** `Source Docs/Research & ICP/<Topic> - Stats Library (<Month YYYY>).md`, with a system-of-record line when it mirrors a doc elsewhere. Then add the `_SOURCE_INDEX.md` row; add a one-line superseded note under any retired stat in older folder docs (never a silent edit); have `pmm-context` add the library to its source map; hand the retired list to `pmm-messaging` and `pmm-competitive`; route any website clean-up to the web team.

## Workflow R9: Bet checks

When a bet in `Source Docs/PMM Bets Log.md` (or a launch retro) needs its metric pulled, this skill supplies the method:

1. Read the bet as written. Use its metric, base and query exactly; if the query can't be run as written, say why, run the closest honest version, and mark the verdict accordingly.
2. Pull the data: CRM deal outcomes and win rate where a competitor or objection appears; call recordings for objection frequency and talk-track use; content and email analytics for surface conversion; enablement-hub page views where available.
3. Report actual (with counts and denominators), verdict (Hit, Partial, Miss, Unreadable), and a one-line lesson. Fill only those columns in the log; never edit the bet.
4. If the sample is too small to read, say so, and propose a check date or a better metric for the next bet of the same kind.

## Step 2: Ship it with a bet

A study's bet is the decision it informed. When a study lands, add a row to the Bets Log naming the decision taken because of it, the observable consequence that should follow (for example "a persona-split homepage lifts demo requests from the target persona"), and the check date. If no decision was taken, say so in the study's opening section; that is a finding about the study.

## Quality standards

Strong deliverables lead with the decision-relevant insight, quote customers verbatim, keep personas separate, include disconfirming evidence, state sample size and source, connect every finding to the decision, grade third-party stats by confidence and use, say which lessons the evidence confirms or contradicts, and update the source docs they supersede. Weak deliverables are assumption-based personas, generic insights ("buyers care about ROI"), missing trigger events, a single blended "user", no economic buyer, no decision behind the study, messaging tested only internally, a vendor or pre-2023 stat presented as recent independent proof, or a confident verdict on a sample too small to read.

## Handoffs

Before: `pmm-context` if stale. After: `pmm-messaging` (persona messaging, CEPs, message tests, retired-stat lists), `pmm-competitive` (win/loss by competitor, verbatim objections, competitor vendor stats to stop quoting), `pmm-pricing` (willingness to pay, pricing objections), `pmm-gtm` (audience evidence; the ebook or deck an evidence library feeds), `plg-analyst` (segment definitions). When a finding changes the ICP, update `ICP_and_Buyer_Personas.md` and `pmm-context.md` section 3, and log the pending edit to the ICP page in the system of record. Bet verdicts go to the chief-of-staff review, which proposes lesson changes.

## Framework references

- Mark Ritson: diagnosis before research design
- Clayton Christensen and Bob Moesta: *Competing Against Luck* (2016); JTBD; forces of progress; switch interviews
- April Dunford: *Obviously Awesome* (2019); positioning components as the win/loss spine
- Peep Laja: Wynter, CXL; blind ICP-matched message testing