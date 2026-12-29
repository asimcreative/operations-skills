---
name: capacity-planner
description: Works out how many people, hours or machines a process needs to meet expected demand, from workload per unit, available time after breaks, absence and other lost time, and the peaks in the week or season, then compares the need with the current team and lists ways to close the gap. Use when someone asks "how many staff do I need", "staffing calculation", "capacity plan", "workload calculation", "can we handle the holiday peak", "takt time", "Erlang C", "are we understaffed", or is planning hiring, overtime or a rota.
license: MIT
---

# Staffing Capacity Planner

Capacity planning turns a demand forecast into the people and hours needed to meet it, and shows the gap before it hurts. The arithmetic is simple. The traps are in the inputs: optimistic task times, forgetting time lost to breaks, leave and meetings, and planning for the average day when the problem is the peak hour. This skill builds the plan step by step and shows every assumption so the user can change it.

## Gather inputs

- **Demand** per period: units per day or week, and its pattern. Busy days, busy hours, seasonal peaks. Ask for history if it exists; a forecast with no history behind it should be labelled as a guess.
- **Workload per unit:** hands-on time for one unit at each step, measured if possible (see the task-time-study skill). Include rework at its real rate.
- **Non-unit work:** meetings, training, admin, cleaning, handovers. This often takes a large share of a week and is left out.
- **Available time per person:** contracted hours, then the time lost to breaks, holidays, sick leave and training. Ask for the team's own figures. Rules on hours, breaks and leave differ by country and contract; the agent does not assume them.
- **Service target:** must every order ship the same day? Must every call be answered within a set time? The target decides whether you plan for the average or the peak.
- **Current team:** people per role, skills, who can cover which steps.

## The core calculation

```text
workload hours      = demand units x hours per unit  (+ rework)  + non-unit hours
productive hours    = contracted hours x (1 - lost time share)
people needed       = workload hours / productive hours per person
gap                 = people needed - people available (by role and by period)

takt time           = available production time / units demanded in that time
                      (the pace at which one unit must finish to keep up with demand)
```

Worked example, hypothetical numbers. A support team gets 1,200 emails a week. Each takes 0.15 hours on average, plus about 10% that need a second reply. Non-ticket work is 4 hours per person per week.

```text
ticket hours        = 1,200 x 0.15 x 1.10 = 198 hours
contracted          = 40 hours per person
lost time share     = 0.20 (the team's own figure for leave, sickness, training, breaks)
productive          = 40 x 0.80 = 32 hours, minus 4 non-ticket = 28 hours for tickets
people needed       = 198 / 28 = 7.1, so about 8 people to cover the average week
```

Here the non-ticket hours come off each person's available time instead of being added to the workload. Either way is fine; do it once, not both. The 1.10 assumes a second reply takes as long as a first one; if it is quicker, give it its own time. The result, 7.1, rounds up to 8 people for the average week, and that is a floor: now check the peak.

## Plan for the peak, not the average

A team sized for the average week will fall behind every busy period. Split the demand by the period that matters for the service target:

- If the target is "same day", work out the need for the busiest day of the week.
- If the target is "answered within minutes", work by the hour. For live queues such as phone lines, there are queueing models (Erlang C is the common one) that turn calls per interval, handle time and a target answer time into the number of agents. Use a proper calculator for it and note that the basic model assumes calls arrive at random around a steady average rate and that nobody hangs up while waiting, so it can be off in real queues.
- For seasonal peaks, plan the peak weeks separately and decide early how to cover them: temporary staff, overtime, cross-trained people from other teams, or a longer promised time for customers.

Running a team close to full utilisation all the time makes queues grow when anything varies (see the bottleneck-finder skill). Leave headroom and say how much.

## Options to close a gap

Present choices with their trade-offs; the user decides.

- Reduce workload per unit: fix the top causes of rework, templates, better tools.
- Shift demand: book slots, move non-urgent work to quiet periods, set customer expectations.
- Shift supply: change shift start times to match the peak, part-time staff for peak hours.
- Cross-train so people can move to the busy step.
- Overtime: quick, but costly and tiring if it becomes normal.
- Hire: slowest to take effect because of recruiting and training time; add that lead time to the plan.

## Sense checks

- Does the result match reality? If the model says the current team is enough but the backlog is growing, an input is wrong, often task time or lost time.
- Run the plan with demand 10% lower and 10% higher, and with task time a little worse. Show how sensitive the answer is.
- Check skills, not just heads: eight people are not enough if only two can do a step.

## Approval and limits

Staffing, overtime and hiring cost money and affect people's lives. The agent builds the plan and the options with the numbers shown. It does not change rotas, offer shifts, post jobs or tell staff anything until the user has decided. Labour law on hours and rest periods is local; tell the user to check it for their country and contract types.

## Deliver

The input table with the source of every figure, the calculation, the peak analysis, the gap by role and period, the sensitivity range, and the options with cost and lead time.
