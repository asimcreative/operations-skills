---
name: operations-metrics-setup
description: Chooses a small set of operations KPIs such as throughput, cycle time, on-time rate, first-time-right rate, backlog and cost per unit, defines each one exactly so it cannot be argued about, pairs them so they cannot be gamed, and sets up a one-page report and a weekly review. Use when someone asks "what KPIs should operations track", "operations metrics", "build an ops dashboard", "how do I measure process performance", "define cycle time", "weekly ops report", or has numbers that nobody trusts or acts on.
license: MIT
---

# Operations KPI and Metrics Setup

Operations measures answer three plain questions: are we delivering enough, fast enough, and right the first time, at a cost we can afford? A team needs a handful of measures with exact definitions and a short regular review where someone acts on them. This skill builds that, and avoids the common trap of a large dashboard that everyone sees and nobody uses.

## Ask about the work first

- What is the unit of work? (Orders shipped, tickets resolved, patients booked, jobs completed.)
- What does the customer of this process care about? Speed, accuracy, reliability, cost?
- What data exists today, in which system, and who can export it? Which timestamps does it record?
- Who will look at the numbers, how often, and what decisions can they make?
- Are there targets in contracts or service agreements? Ask for the actual document; do not assume figures.

## A starting set

Pick four to six. Each must have an owner and a reason.

| Question | Measure | Plain definition |
| --- | --- | --- |
| Enough? | Throughput | Units finished in the period |
| Fast? | Cycle time | Time from start to finish of one unit; report the median and a high percentile, not only the average |
| Reliable? | On-time rate | Units due in the period that finished by their promised date / units due in the period |
| Right? | First-time-right rate | Units that needed no rework, correction or return / units finished |
| Piling up? | Backlog or WIP | Units started but not finished, at a fixed time each week |
| Cost? | Cost per unit | Cost of the process in the period / units finished (agree which costs are in) |

Averages hide pain. If most orders ship in one day but some take ten, the average looks fine while some customers are furious. A high percentile (for example the 85th or 90th) shows how long the slow ones take.

## Define each measure exactly

Write a definition card per measure. Disputes about the number are almost always disputes about the definition.

```text
Measure:        Cycle time (orders)
Question:       How long does a customer wait from paying to the parcel leaving?
Start event:    Payment status changes to "paid" (order system timestamp)
End event:      Courier scan "collected" (courier export)
Includes:       All paid orders, all channels
Excludes:       Pre-orders (they wait for stock by design); report them separately
Unit:           Working hours, or calendar hours (pick one and say which)
Reported as:    Median and 90th percentile, weekly
Source / owner: Order system export + courier report; owner: Ops lead
Known gaps:     Orders split into two parcels count at the last parcel
```

Without a written start and end event, two people will compute different cycle times from the same data.

## Pair measures so they cannot be gamed

Any single measure invites gaming. Speed alone rewards rushing; accuracy alone rewards slowness; throughput alone rewards picking the easy jobs. Put a balancing measure next to each:

- Cycle time with first-time-right rate.
- Throughput with backlog age (how long the oldest open items have waited).
- Cost per unit with on-time rate and complaints.

Watch for changes that improve the number without improving the work: tickets closed and reopened as new ones, orders marked "shipped" before they leave, hard cases pushed to next month.

## Show it so it gets read

- One page. A small table of current week, last week, and the trend over recent weeks.
- A run chart (value over time) for each measure. A single number without its history cannot show whether a change is real or normal noise.
- Mark changes to the process on the chart, so later movement can be linked to them.
- Do not react to every wiggle. Week to week, numbers move by chance. One widely used set of run chart rules calls six or more points in a row all above or all below the median a shift, and five or more points in a row all going up or all going down a trend. Points that sit exactly on the median are skipped when counting a shift, and repeated equal values count as one point in a trend. Short of that, or a clear step change, treat the movement as noise.

## The weekly review

Fifteen to thirty minutes, same time each week, same order:

1. Each measure: is it within the normal range? If not, what happened?
2. The biggest problem this week, with one owner and one action.
3. Last week's actions: done, not done, effect seen?

Write the actions down with owners and dates. A review that produces no actions is a reading session.

## What the agent does and does not do

The agent proposes the measures, writes the definition cards, computes values from exports the user provides, and drafts the one-page report. It states assumptions and data gaps beside each number. It does not connect to company systems, change data, or send the report to others without the user's OK. If the data cannot support a measure yet, it says so and suggests what to start recording.

## Deliver

The chosen measures with a reason for each, a definition card per measure, the pairing that guards each one, a one-page report layout, and the agenda for the weekly review.
