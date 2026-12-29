---
name: task-time-study
description: Measures how long a task really takes by timing a sample of real runs, split into elements, with waiting kept apart from working time, then reports the typical time, the spread and the causes of slow runs, openly and with the consent of the people timed. Use when someone asks "how long does this task take", "time study", "standard time", "measure handling time", "how many orders can one person pack per hour", or needs real task times for a capacity plan, a bottleneck analysis or an automation case.
license: MIT
---

# Task Time Study for Standard Times

Capacity plans, bottleneck work and automation cases all depend on task times, and most of those times are guesses. People remember the smooth runs and forget the interruptions. A short, open time study replaces the guess with a measured typical time and a measured spread. This skill keeps the study fair to the people being timed and useful to the person planning.

## Agree the purpose and tell people

Before timing anyone:

- Write down why the times are needed (for example, to plan staffing for the peak) and what they will not be used for. If times will be used for individual performance targets or pay, that is a different and sensitive exercise; the agent stops and tells the user to involve HR and, where they exist, staff representatives, and to check local employment rules.
- Tell the people involved what is being timed, why, how, and who sees the results. Ask for their help in splitting the task into steps; they know where time goes.
- Time the task, not the person. Report results by task and by condition, not by name.
- If video or screen recording is used, get consent first and follow the user's privacy policy and local law, which differ by country.

## Define the task and its elements

- **Start and end points** that anyone can see: "Picker scans the first item" to "Parcel placed on the courier shelf".
- **Elements:** split the task into 4 to 8 parts, each with a clear start and end. For a packing task: pick, check, pack, label, move. Element times show where the time goes, which the total cannot.
- **Waiting:** list the waits separately (waiting for a printer, for stock, for an answer). Waiting is a process problem, not part of the work content, and mixing it in makes the task look slower than it is and hides the fix.
- **Variants:** if the task differs by type (small vs large order, new vs returning customer), time each type separately or record the type with each run.

## Collect the sample

- Time real work at the normal pace, across the normal conditions: different times of day, different people, busy and quiet periods.
- Record each run on a sheet:

```text
Run | Date/time | Variant | Pick | Check | Pack | Label | Move | Wait (and cause) | Total work | Notes
1   |           | small   | 0:42 | 0:10  | 1:05 | 0:20  | 0:15 | 0:30 printer     | 2:32       |
2   |           | large   | 1:30 | 0:18  | 2:40 | 0:22  | 0:20 | 0:00             | 5:10       | two boxes
```

- Collect enough runs that the typical time stops moving much as you add more. Twenty to thirty runs per variant is a reasonable start for most office and warehouse tasks; take more if the times vary a lot.
- Note unusual runs and why (a damaged item, a system freeze). Do not delete them; they are part of the real work. Mark them so you can see their effect.
- System timestamps can replace a stopwatch for screen-based tasks, but check what the timestamps really mark. "Ticket opened" may be when it was assigned, not when work started.

## Analyse

For each variant and each element:

- **Median** (the middle value) as the typical time. It is less pulled by a few very slow runs than the average.
- **Average**, because capacity sums need it: total hours equal count times average, not count times median.
- **Spread:** the fastest and slowest normal runs, and a high percentile such as the 85th or 90th.
- **Element share:** which element takes the most time and which varies most. That is where to look for improvement.
- **Wait share:** total waiting as a share of elapsed time, with the main causes.

Hypothetical example: 25 small-order runs, median work time 2 minutes 30 seconds, average 2 minutes 50 seconds, 90th percentile 4 minutes 10 seconds. Packing takes about 40% of the time and varies the most. Waits average 25 seconds per order, most at the label printer. For a capacity plan, use the average work time plus an allowance for waits until the printer is fixed.

## Allowances

A standard time used for planning usually adds an allowance for rest, personal needs and small unavoidable delays. How much to add is a policy decision and, in some places, a matter of agreement or law. The agent shows the measured time and the allowance separately and lets the user set the allowance; it never builds a hidden allowance into the figure.

## Traps

- Timing only the fastest worker, or only on a quiet day.
- People speeding up or slowing down because they are watched. Time over several days so the effect fades, and say openly why you are timing.
- Using one number for a task that has very different variants.
- Counting waiting as work.
- Treating the measured time as a target for every person. It is a planning input.

## Approval

The agent designs the study, builds the sheet and analyses the data. It does not start recordings, install tracking tools, or share individual results. Starting the study, informing staff and deciding how results are used are the user's decisions.

## Deliver

The study plan with purpose and consent note, the element list, the recording sheet, and the results table by variant with median, average, spread, element shares and waits, plus what to fix first.
