---
name: bottleneck-finder
description: Finds the bottleneck in a process, the one step that limits how much the whole chain can deliver, using queues, capacity per step, utilisation and Little's Law, then plans how to get more from that step before spending on anything else, in the spirit of the theory of constraints. Use when someone says "work keeps piling up", "we're always behind", "bottleneck analysis", "where is our bottleneck", "orders take too long", "should we hire more people", "throughput is too low", or wants to know which step to fix first.
license: MIT
---

# Process Bottleneck Finder

In any chain of steps, one step limits how much the whole chain can finish. Making any other step faster only grows the pile in front of the slow one. Finding that step, and getting the most from it, usually does more than a broad push to make everyone work harder. This skill finds the constraint with evidence, not opinion, and keeps the user from spending on the wrong step.

## Get the facts

Ask for the process steps in order (a map from the process-map-builder skill is ideal), and for each step:

- How many people or machines work on it, and for how many hours a day.
- How long one unit takes there, as typical working time. A range is fine; ask whether it was measured or estimated.
- How much work is waiting in front of it right now, and whether that pile is growing, shrinking or steady.
- How often it is idle because it is waiting for input, and how often it is blocked because the next step cannot take its output.
- Demand: how many units arrive per day or week.
- Rework: what share of units come back to this step.

If the user has system data, such as ticket timestamps, order status times or machine logs, ask for an export. Timestamps beat memory.

## Four signs of the constraint

Look for a step that shows several of these at once:

1. **The largest and growing queue** in front of it.
2. **Busy all the time** while the steps after it are sometimes idle waiting for work.
3. **Lowest capacity** compared with demand, once you do the arithmetic below.
4. **Everyone already talks about it:** "we're waiting on approvals", "the oven is full".

A step that looks busy is not always the constraint. A step can be busy because it does a lot of rework, or because people stay busy whatever the load. Check the numbers.

## Capacity arithmetic

```text
capacity per step  = (units of resource) x (available hours) / (hours per unit)
utilisation        = demand / capacity
constraint         = step with the highest utilisation (lowest capacity vs demand)

Little's Law (in a steady state):
  average work in progress = throughput x average time in the process
  so: average time in the process = WIP / throughput
```

Worked example with hypothetical numbers. A small print shop gets 40 jobs a day.

| Step | People | Hours/day each | Hours per job | Capacity/day | Utilisation |
| --- | --- | --- | --- | --- | --- |
| Quote | 1 | 7 | 0.10 | 70 | 57% |
| Design check | 1 | 7 | 0.20 | 35 | 114% |
| Print | 2 machines | 8 | 0.25 | 64 | 63% |
| Pack | 1 | 7 | 0.15 | 47 | 86% |

Design check can do 35 a day against 40 arriving, so its queue grows by about 5 a day and it is the constraint. If 60 jobs are in the shop today and 35 finish per day, dividing gives about 60 / 35, or 1.7 days in the shop. Treat that as a snapshot, not a settled figure: Little's Law only holds when work in progress is stable, and here it grows by about 5 jobs a day, so the time in the shop keeps rising until design check catches up. Hiring another printer would change nothing.

At or above 100% utilisation, the queue keeps growing for as long as demand stays the same. Even well below 100%, queues and waits grow sharply as utilisation climbs when arrivals and work times vary, so a step running in the high 80s or 90s percent will often show long waits too.

## Raise the output of the constraint

Work through these in order. The early ones are cheap.

1. **Stop wasting its time.** Never let the constraint sit idle: cover breaks, keep a small buffer of ready work in front of it, and move non-essential tasks off it.
2. **Feed it only good work.** Check inputs before they reach the constraint, so it does not spend time on jobs that will be rejected. Rework at the constraint is the most costly kind.
3. **Offload.** Move any part of its work that another, less busy step or role can do.
4. **Pace the rest to it.** Releasing work faster than the constraint can take it only builds piles and hides problems. Release work at its pace.
5. **Add capacity.** Only now: extra hours, another person, another machine, a tool. This is the expensive step; show the user the cost and the expected gain.
6. **Look again.** Once the step is fixed, the constraint moves somewhere else. Recheck the numbers.

## Traps

- Improving every step at once. It spreads effort and mostly helps steps that were not limiting.
- Judging by how busy people look. A team can look very busy at a step that is not the constraint.
- Ignoring variation. A step that averages enough capacity but has big swings still creates queues.
- Treating a policy as a fact. Sometimes the constraint is a rule ("all orders over a set value need director approval") rather than a resource. Ask who set it and whether it still makes sense.
- Counting machine hours without operator hours. A machine that can run 8 hours but has someone to load and unload it for only 6 has about 6 hours of capacity, unless it really runs unattended.
- Hiring before fixing. Adding people to a constraint that wastes half its time on rework doubles the waste.

## Ask before acting

The agent analyses and proposes. Changing schedules, staffing, release rules or approval rules affects people and money, so the agent presents each option with its cost and expected effect and waits for the user to decide. It does not message staff or change systems by itself.

## Deliver

The step table with capacity and utilisation, the constraint named with the evidence for it, the estimated time in process today, a ranked list of actions with cost and expected effect, and what to measure to see if it worked.
