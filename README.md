# PMM AI System

An operating system for B2B product marketing, built on Claude. Eight skills, one shared context layer, a weekly schedule that runs without me, live connections to your CRM, call recordings and product data, and a feedback loop that scores whether the work actually worked.

The first version of this repo was a set of seven framework-driven skills. This version is how I run product marketing today, published as method only so other PMMs can fork it and build their own. The biggest change isn't more skills. It's that the system now diagnoses before it writes, tests claims against buyers instead of grading its own homework, and keeps score.

## Why a system, not a prompt library

A prompt gives you a draft. A system gives you a draft that knows your market, a reason to make it, a way to tell whether it worked, and a memory of what didn't.

Every skill here reads the same context layer, so work compounds instead of starting from zero. Every material output ships with a bet that gets checked later. And the system reviews itself every other week, including blind tests against plain Claude with no skill at all.

## A week in the system

| When | What runs | What it produces |
|---|---|---|
| Monday | PLG Pulse (`plg-analyst`, Pulse mode) | The weekly trial read: how the test looks, where it's projecting, where to focus, how the nurture emails are doing, plus a scored predictions log |
| Every other Monday | Chief-of-staff review (`pmm-chief-of-staff`) | Scores due bets, flags work that shipped without one, checks skills for stale facts, proposes at most three changes |
| Monday, Wednesday, Friday | News digest | Competitor and category moves worth knowing, in one short read |
| Weekly | Competitor pulse | Dated competitor moves for the tracker and battlecards |
| Daily | PLG deal tracker refresh | Signup volume, lead quality and PLG-influenced pipeline on a live dashboard |
| Friday | PLG Deep Dive (`plg-analyst`, Deep Dive mode) | The binding constraint on PLG pipeline, why it exists, the bet to move it, and new predictions |
| On demand | Everything else | Positioning, battlecards, launches, pricing, research |

Scheduled runs happen unattended. They state their assumptions at the top instead of waiting for answers, and they never restructure files or change a schedule on their own: anything structural comes back as a proposal.

## The skills

| Skill | What it does | Frameworks it uses as tools |
|---|---|---|
| `pmm-context` | Owns the shared context file every skill reads. Builds it from dated source docs, not memory, and flags every file that copies it when something changes | Ritson (diagnosis, strategy, tactics), Dunford (positioning components) |
| `pmm-messaging` | Positioning, message houses, value props, narratives, page copy, talk tracks, demo scripts, and copy reviews of other teams' drafts | Dunford, Raskin (strategic narrative), Sharp (category entry points), Laja and Wynter (message testing) |
| `pmm-competitive` | Battlecards, CI briefs, comparison pages, market maps, deal one-pagers, churn-defense playbooks, and the competitor tracker | Dunford (competitive alternatives), Sharp (distinctive assets) |
| `pmm-research` | Win/loss from deal and call data, JTBD, VoC, ICP and personas, usage research, market sizing, a graded third-party stats library, and the measurement behind every other skill's bets | Ritson (research first), Moesta (JTBD, forces of progress) |
| `pmm-gtm` | Launch briefs, tiering, timelines, channel plans, enablement plans, risk registers, launch and program retros | Oakley (launch tiering), Kramer (audiences, goals, strategies, tactics), Raskin |
| `pmm-pricing` | Value metric and packaging logic, usage and credit messaging, promotional programs, PLG upgrade mechanics, competitive pricing response | Poyar (value metrics, packaging, PLG benchmarks) |
| `plg-analyst` | Two modes. Pulse: the weekly trial read. Deep Dive: the pipeline driver tree and binding constraint, activation-moment discovery, PQL scoring and backtests, handoff leaks, experiment design with power math, a growth backlog and a predictions log | Poyar, Sharp (light-buyer reality), Reforge (activation, loops), Verna (product-led sales) |
| `pmm-chief-of-staff` | Reviews the whole pack every other week: are the skills helping me win, and where are they quietly getting in the way? | The feedback loop below |

## How every skill works now

The first version routed each job to a framework and finished with a self-graded stress test. That produced well-made documents that weren't always the right documents. Every skill now follows the same house style:

1. **Diagnose the problem, not the deliverable.** "We need a battlecard" is a deliverable. Step 0 names the problem with its evidence, picks the likely cause from a stated list (positioning, buying committee, reach, delivery, proof, price, timing), runs the cheapest check, and hands off when the cause belongs to another skill. Sometimes the answer is "the card isn't the problem."
2. **Light or Full context.** Quick edits load the context file and the lessons. Foundational work loads the full source library. Same rigor, less drag.
3. **Method, not news.** Skills hold method, judgment and pointers. Prices, dates, live programs and competitor facts live in the context file and source docs, so a skill never ships a stale fact.
4. **Frameworks are tools, not the outline.** They stay where they do work. Outputs are organized around the reader's question, and framework names never appear in the deliverable.
5. **Test against buyers.** Call recordings, win/loss and deal data come first. Lens checks (would a buyer get this in five seconds? does it survive a competitor's name swapped in?) are labelled as Claude's opinion, never reported as "passed."
6. **Ship it with a bet.** Material outputs write a falsifiable prediction to the Bets Log before they ship.

## The context layer

```
CLAUDE.md                     How I work: standing rules, folder map, who's who
  └── pmm-context.md          The shared context file (owned by pmm-context)
        ├── Source Docs/      Dated source documents, each with owner and status in a source index
        ├── PMM Lessons.md    Judgment learned the hard way, read by every skill
        ├── PMM Bets Log.md   Every material bet, scored later
        └── System of record  Your wiki or docs tool for messaging, roadmap and enablement; the folder mirrors it
                │
   ┌────────────┼──────────────┬──────────────┬──────────────┬──────────────┐
messaging   competitive     research         gtm           pricing      plg-analyst
   └────────────┴──────────────┴──── bets ─────┴──────────────┴──────────────┘
                                      │
                             pmm-chief-of-staff
                    scores bets, proposes lessons and skill changes
```

Skills don't rewrite the context on their own. Findings flow back through one owner: `pmm-context` updates the context file, and the chief-of-staff review proposes lesson changes that I approve.

## The feedback loop

- **Bets Log.** Every material asset ships with a bet: what should change, the metric and its base, the expected range, the null result, and a check date. Bets are never edited after the fact. A wrong bet stays wrong, and its lesson is the valuable part.
- **Predictions Log.** `plg-analyst` writes dated, falsifiable predictions every Deep Dive and scores them when they resolve, with a running hit rate. If the analyst is wrong more often than right, the report says what that implies about the model.
- **Lessons.** When two or more bets, retros or studies point the same way, the review proposes a lesson. Lessons are judgment ("most competitor losses are buying-committee losses with a competitor's name attached"), never news.
- **Blind ablation, every quarter.** Each skill runs against a clean arm: the same model, inputs and context, but no skill method. A third agent judges both outputs blind against the reader's actual question, and my own blind pick overrides it.
- **A queue limit.** The review proposes at most three changes, and nothing new while three or more earlier proposals are still waiting. A system that improves itself also needs to stop rewriting itself.

## Connected data

The skills pull data instead of asking you to paste it. Connect whatever you run: a CRM (deals, contacts, email analytics), a call recorder, product analytics (events, funnels, replays), a data warehouse, review sites, your docs or wiki, a shared drive, team chat, and your in-app guidance tool. When a connector fails, the output says which query failed instead of filling the gap from memory.

## How I think about AI in PMM

AI doesn't replace the strategic judgment in product marketing. It replaces the manual labor between a strategic question and a useful answer.

AI compresses research, synthesis and first drafts, so more of my time goes to the work that matters: positioning decisions, narrative architecture, launch sequencing, and getting a room of stakeholders to agree on a story. The judgment layer never gets automated. The grunt work does.

Generic prompts produce generic output. AI grounded in your context, your buyers' own words and a diagnosis of the real problem produces a senior practitioner's first draft. And because it keeps score, I find out which of those drafts actually moved a deal.

## Repo layout

```
README.md
skills/
  pmm-context.md
  pmm-messaging.md
  pmm-competitive.md
  pmm-research.md
  pmm-gtm.md
  pmm-pricing.md
  plg-analyst.md
  pmm-chief-of-staff.md
templates/
  PMM Bets Log.md
  PMM Lessons.md
```

The skills are published as method only. Company facts, numbers, people and deals live in the context file, which isn't in this repo.

## Using it yourself

1. Write your own `pmm-context.md`: positioning, ICP and buying committee, competitive landscape, pricing, sales motion, PLG baseline, priorities, proof points. Every skill reads it first.
2. Start a `Source Docs/` folder for the documents the context file is built from, and an empty Bets Log and Lessons file from `templates/`.
3. Install the skills and adjust the file paths to your folder.
4. Schedule the PLG Pulse and the chief-of-staff review once there's enough data to read.
5. Ship your first asset with a bet. That's where the system starts paying for itself.
