---
name: automation-candidate-review
description: Reviews manual tasks to decide which are worth automating, which should be simplified or removed first, and which should stay manual, scoring volume, time per run, error cost, rule stability and upkeep, then writes a short automation brief with exceptions, checks, a failure alert and a manual fallback. Use when someone asks "what should we automate", "is this worth automating", "automation opportunities", "workflow automation ROI", "reduce manual work", "we copy and paste between systems", or wants to buy an automation tool and needs to pick the first targets.
license: MIT
---

# Process Automation Candidate Review

Automating a bad process gives you a fast bad process. Many tasks that look like automation candidates should first be simplified, merged or dropped, and some should stay manual because the rules change too often or the judgement involved is real. This skill scores tasks honestly, puts "remove" and "simplify" ahead of "automate", and writes a brief for the few that are worth it, including what happens when the automation fails.

## List the candidates

Ask the team which tasks are repetitive, boring or error-prone. For each, collect:

- **What it is:** the steps, inputs and outputs. A short process map helps (see process-map-builder).
- **Volume:** how many times per day, week or month.
- **Time per run:** measured if possible; ask whether the figure is measured or a guess.
- **Errors:** how often it goes wrong, and what one error costs (rework time, money, an unhappy customer, a compliance risk).
- **Rule stability:** are the rules fixed, or do they change often? How many exceptions?
- **Judgement:** does a person decide something that needs context, or just copy and check?
- **Systems involved,** and whether they offer an export, an import, a built-in feature or an API.

## First ask: remove, simplify, then automate

For each task, ask in this order:

1. **Can we stop doing it?** Who uses the output? Ask them. Reports nobody reads, approvals nobody rejects and copies nobody opens are common.
2. **Can we simplify it?** Fewer fields, one system instead of two, a template, a better form that collects the right data the first time.
3. **Does the existing system already do it?** Many tools have built-in rules, imports or scheduled exports that nobody has switched on.
4. **Only then:** should we automate what is left?

## Score what is left

Use a rough score to compare, not a precise business case.

```text
hours saved per year   = runs per year x hours per run x share of the work the automation takes over
error value per year   = errors avoided per year x cost per error (the user's estimate)
build cost             = hours to build and test x hourly cost, plus any tool fees
upkeep per year        = hours to maintain and fix x hourly cost, plus tool fees
rough payback (years)  = build cost / (value of hours saved + error value - upkeep)
```

Hypothetical example: a weekly report takes 2 hours, 50 weeks a year, and automation would take over about 80% of it. That is 2 x 50 x 0.8 = 80 hours a year. If building it takes 30 hours and upkeep takes 10 hours a year, the hours alone pay back in about 30 / (80 - 10) = 0.43 years, roughly five months. That shortcut only works if the build hours and the saved hours cost about the same per hour; if the builder costs more per hour than the staff whose time is saved, convert both to money first. If the report rules change every month, the upkeep figure will be much larger; ask.

Also score qualitatively:

| Good candidate | Poor candidate |
| --- | --- |
| High volume, same steps each time | Rare, or each case different |
| Clear rules, few exceptions | Rules change often or are unwritten |
| Structured inputs (forms, exports) | Free text, scans, phone calls |
| Error is costly and easy to define | Real judgement involved |
| Systems have exports, imports or APIs | Only possible by imitating clicks on screens |

Tasks that score high on both are the first targets. Start with one, prove it, then do the next.

## Write the automation brief

```text
Task:           <name>
Trigger:        <what starts it: schedule, new record, form submitted>
Steps:          <what it does, in order>
Inputs/outputs: <systems, fields, files>
Exceptions:     <cases it must not handle; where those go instead, and to whom>
Checks:         <how it confirms each run worked: counts match, totals match>
Failure alert:  <who is told when it fails, how, and within what time>
Fallback:       <the manual SOP to use when it is down; keep it current>
Owner:          <role that owns it after launch>
Access:         <the least access it needs; a service account, not a person's login>
Data:           <any personal or sensitive data it touches, and the rules that apply>
Success:        <measure and target, compared with the manual baseline>
```

The exceptions, failure alert and fallback fields are what separate a safe automation from one that silently fails for weeks.

## Traps

- Automating before the process is stable. Fix and standardise first.
- No owner after launch, so it breaks when a system changes and nobody notices.
- Built on one person's account. When they leave, it stops.
- Removing the manual skill completely. Keep the fallback SOP and test it now and then.
- Automating messages to customers or payments without a review step. Start with the automation preparing the work and a person approving it, then remove the review only once it has proved reliable.

## Approval

The agent reviews, scores and writes briefs. It does not build or switch on automations in live systems, connect accounts, grant access, or send messages or payments through any tool without the user's explicit OK for each step. Anything that handles personal data needs the user to check the privacy rules that apply in their country and their own policy.

## Deliver

The candidate list with the remove / simplify / automate / keep manual decision for each, the scores, the top two or three automation briefs, and the measure to check each one after launch.
