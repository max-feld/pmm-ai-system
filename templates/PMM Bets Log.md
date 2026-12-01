# PMM Bets Log

> **How this file works.** Every material PMM change ships with a bet: what should change in the market because of it, how we'll know, and when we'll look. This turns "was the output well made?" into "did the output work?".
>
> - A bet is written **when the asset ships**, before any result exists. The Bet, Metric, Expected and Null columns are never edited afterwards; only Actual, Verdict and Lesson are filled in at check time.
> - Verdicts: **Hit** (actual inside the expected range), **Partial** (right direction, outside the range), **Miss** (wrong direction or no change), **Unreadable** (the metric couldn't be pulled or the sample was too small; say why and fix the measurement next time).
> - A wrong bet stays wrong. Its lesson is the valuable part.
> - The `pmm-chief-of-staff` review scores every bet whose check date has passed, and proposes a lesson when two or more bets point the same way.

## When a bet is required

| Skill | Write a bet for | Skip for |
|---|---|---|
| pmm-competitive | New or refreshed battlecard, churn-defense playbook, comparison page, market map update | Tracker rows, competitor updates with no new asset |
| pmm-messaging | Positioning change, new message house, homepage or landing page copy, a rewrite that ships on a high-traffic surface, new talk track or demo script | Light edits, subject lines, internal docs |
| pmm-gtm | Every T1 and T2 launch (pre-registered at brief approval) and every program launch | T3 |
| pmm-pricing | Any tier, packaging, credit or promotional-program change; pricing page copy | Formatting |
| pmm-research | The decision a study informed, and the follow-up check that the decision worked | Studies that informed no decision (which should be rare) |

## How to pick the metric

Pick the closest measure to revenue you can actually pull at the check date, and name the query. In rough order of preference:

1. **Deal outcomes** (CRM): win rate where the competitor or objection appears, stage conversion, cycle length, discount depth.
2. **Buyer language** (call recordings): how often the objection comes up, whether reps use the talk track, whether buyers repeat our phrase back.
3. **Conversion on the surface:** demo request rate, click rate, reply rate.
4. **Adoption of the asset:** views or rep usage. A leading indicator only; never the only metric for a major launch.
5. **Blind ICP test:** for homepage and category claims before they ship.

At B2B volumes most deal-level metrics are small samples. State the base (counts and denominators), set the check date far enough out to read, and say up front if the bet can only show direction. "Unreadable" is an honest verdict; a confident verdict on six deals is not.

## Running score

0 hits, 0 partials, 0 misses, 0 unreadable (0 resolved).

## Bets

| ID | Made on | Skill | Asset | Bet: what should change | Metric, base and query | Expected range | Null result | Check on | Actual | Verdict | Lesson |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PB-000 | YYYY-MM-DD | pmm-competitive | Example battlecard refresh | Reps run the renewal-timing play in deals naming the competitor | Win rate in deals naming the competitor (CRM, counts), next two quarters vs prior two | +5 to +15 points | Flat or down | YYYY-MM-DD | | | |
