---
name: process-change-trial
description: Runs a process change as a small, time-boxed trial using plan, do, check, act, with a baseline, a prediction, a limited scope, a measure agreed in advance and a clear decision to adopt, adjust or drop, so changes are proven before they are rolled out to everyone. Use when someone says "we want to try a new way of doing this", "pilot a process change", "PDCA", "continuous improvement", "kaizen", "how do we test an idea before rolling it out", or a past change was rolled out and nobody knows if it helped.
license: MIT
---

# Process Change Trial with PDCA

Most process changes are rolled out on a hunch, and a few months later nobody can say whether they helped. A trial fixes this cheaply. Change one thing, for a small group, for a set time, measure against what happened before, and decide. The cycle is often called plan, do, check, act (PDCA). This skill keeps the cycle honest: the prediction and the measure are written down before the trial starts, so the result cannot be reinterpreted afterwards.

## Plan

Write a one-page trial card before changing anything.

```text
TRIAL CARD
Problem:        <the measured problem, with its current value>
Change:         <exactly what will be done differently, one change>
Why we think it will help: <the cause it addresses>
Prediction:     <the measure will move from X to about Y>
Scope:          <which team, site, product, shift; how many units>
Duration:       <start date to end date, long enough to cover the normal weekly pattern>
Measure:        <primary measure, defined exactly>
Guard measures: <what must not get worse: errors, cost, staff time, complaints>
Baseline:       <value of each measure over a recent normal period>
Owner:          <role>
Stop rule:      <what result or event ends the trial early>
Decision date:  <when adopt / adjust / drop is decided, and by whom>
```

Notes on each field:

- **One change.** If three things change at once and the result improves, you will not know which one helped, or whether one of them hurt.
- **Prediction.** A specific prediction turns the trial into a test. "Faster" is not a prediction; "median cycle time from about 3 days to about 2" is.
- **Baseline.** Use the same definition and the same kind of period as the trial. A baseline from the quiet season and a trial in the busy season are not comparable.
- **Guard measures.** Speed gained by doubling errors is not a gain.
- **Stop rule.** Decide in advance what would make you stop early, for example a guard measure crossing a set level or a safety concern.

## Do

- Brief the people in the trial: what changes, why, for how long, and how to report problems.
- Keep everything else as stable as you can. Note any outside event (a system outage, a holiday, a new client) in a trial log on the day it happens.
- Collect the measures as you go, not from memory afterwards.
- Do not quietly fix the trial halfway. If the change needs adjusting, note the date and what changed; that starts a new trial.

## Check

Compare the trial period with the baseline on the primary and guard measures.

- Plot both periods on a run chart. A clear step that holds is more convincing than one good week.
- Ask whether the difference is bigger than the normal week to week variation in the baseline. If the baseline already jumps around by as much as the change, the trial has not shown anything yet; extend it or widen the scope. The run chart rules in the operations-metrics-setup skill give a simple test for a real shift.
- Read the trial log. Could an outside event explain the result?
- Ask the people who worked the trial. They will know about side effects the numbers do not show, such as more effort or a customer confused by the new step.
- Compare the result with the prediction. A miss in either direction is information: the cause may be different from what you thought.

## Act

Make one of three decisions and write it on the card:

- **Adopt.** Update the SOP, checklist and training (see sop-writer and sop-library-control), roll out in stages, and keep measuring for a while after rollout.
- **Adjust.** Change the idea and run a new short trial.
- **Drop.** Return to the old way and record what was learned, so the idea is not tried again blindly next year.

## Common mistakes

- No baseline, so there is nothing to compare with.
- Picking the best team for the trial, then being surprised when rollout is weaker.
- Trial too short to cover a full weekly cycle, or the month-end, if those matter.
- Changing the measure after seeing the data.
- Declaring success because people like the change, without the numbers. Or dropping it because people dislike change, without the numbers.

## Approval

A trial changes how people work and may affect customers. The agent writes the trial card, the briefing and the analysis. Starting the trial, briefing staff, changing systems or telling customers is the user's call and waits for their OK. If the change touches safety, pay, legal duties or customer contracts, the agent says so and suggests the user check with the right person before starting.

## Deliver

The trial card, a briefing note for the people involved, a simple log sheet, and after the trial an analysis with the run chart, the comparison against the prediction, and a recommended decision with the reasons.
