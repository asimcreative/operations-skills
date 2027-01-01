# Operations Skills: 18 agent skills for operations managers and small business owners who want SOPs, checklists, process maps and handovers so the work runs without one person

**Operations Skills is a free, open-source collection of 18 agent skills for operations management: write SOPs and checklists, map processes, run shift and role handovers, find the bottleneck, plan staffing capacity, set operations KPIs and fix recurring problems with root cause analysis. Each skill is a SKILL.md file that teaches an AI agent what to ask first, the order of work, the traps and how to check the result for one operations job. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/operations-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/operations-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/operations-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/operations-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/operations-skills --skill sop-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/operations-skills
/plugin install operations-skills@operations-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [automation-candidate-review](skills/automation-candidate-review/SKILL.md) | Reviews manual tasks to decide which are worth automating, which should be simplified or removed first, and which should stay manual, scoring volume, time per run, error cost, rule stability and upkeep, then writes a short automation brief with exceptions, checks, a failure alert and a manual fallback. |
| [bottleneck-finder](skills/bottleneck-finder/SKILL.md) | Finds the bottleneck in a process, the one step that limits how much the whole chain can deliver, using queues, capacity per step, utilisation and Little's Law, then plans how to get more from that step before spending on anything else, in the spirit of the theory of constraints. |
| [capacity-planner](skills/capacity-planner/SKILL.md) | Works out how many people, hours or machines a process needs to meet expected demand, from workload per unit, available time after breaks, absence and other lost time, and the peaks in the week or season, then compares the need with the current team and lists ways to close the gap. |
| [checklist-designer](skills/checklist-designer/SKILL.md) | Designs short working checklists that trained people actually use, choosing between read-and-do and do-then-confirm styles, picking the few killer items, placing pause points and testing the list on the job. |
| [escalation-matrix-builder](skills/escalation-matrix-builder/SKILL.md) | Builds an escalation matrix that tells staff when a problem must go up, to whom, by what channel and how fast, with clear triggers by severity, time waited and money at stake, named back-ups and a rule for out-of-hours. |
| [operations-manual-builder](skills/operations-manual-builder/SKILL.md) | Plans and assembles an operations manual for a small business or team, so it can run without the owner in every decision, by listing every core process, ranking them by risk and frequency, writing the most important first, and linking procedures, checklists, roles and the calendar into one structure people can navigate. |
| [operations-metrics-setup](skills/operations-metrics-setup/SKILL.md) | Chooses a small set of operations KPIs such as throughput, cycle time, on-time rate, first-time-right rate, backlog and cost per unit, defines each one exactly so it cannot be argued about, pairs them so they cannot be gamed, and sets up a one-page report and a weekly review. |
| [process-change-trial](skills/process-change-trial/SKILL.md) | Runs a process change as a small, time-boxed trial using plan, do, check, act, with a baseline, a prediction, a limited scope, a measure agreed in advance and a clear decision to adopt, adjust or drop, so changes are proven before they are rolled out to everyone. |
| [process-compliance-audit](skills/process-compliance-audit/SKILL.md) | Plans and runs an internal check of whether a procedure is really followed, by sampling records, watching the work and talking to the people doing it, then writes findings that separate a bad procedure from a missed step and agrees corrective actions. |
| [process-map-builder](skills/process-map-builder/SKILL.md) | Maps how work really flows today, from a one-page SIPOC to a swimlane process map with handoffs, waits, decisions and rework loops, written as a step table and as editable flowchart text. |
| [raci-chart-builder](skills/raci-chart-builder/SKILL.md) | Builds a RACI matrix that says, for each task or decision, who is Responsible for the work, who is Accountable for the outcome, who must be Consulted and who must be Informed, then checks it for gaps, overloads and too many cooks. |
| [recurring-problem-root-cause](skills/recurring-problem-root-cause/SKILL.md) | Works out why an operational problem keeps coming back, such as wrong orders, missed deadlines, late deliveries or repeated complaints, using a precise problem statement, data on when it does and does not happen, a fishbone diagram and 5 whys chains checked against evidence, then picks fixes that change the process rather than blame a person. |
| [recurring-task-calendar](skills/recurring-task-calendar/SKILL.md) | Builds an operations calendar of every recurring task, daily to yearly, such as renewals, filings to check, maintenance, stock counts, reports, reviews and licence dates, each with an owner, a lead time, a reminder and a proof of completion. |
| [role-handover-plan](skills/role-handover-plan/SKILL.md) | Plans the handover of a whole role when someone leaves, goes on long leave or changes jobs, covering duties, recurring deadlines, accounts and access, open work, key contacts and the unwritten knowledge, with a timeline and a sign-off. |
| [shift-handover-log](skills/shift-handover-log/SKILL.md) | Sets up and runs a shift-to-shift handover that passes on open issues, risks, half-finished work and what to watch, in a fixed order with a read-back, so nothing is lost when one person or team goes home and the next takes over. |
| [sop-library-control](skills/sop-library-control/SKILL.md) | Sets up control of a library of procedures, checklists and forms so that staff always find the current version, with IDs, owners, approval, version numbers, review dates, a change log and a clean way to retire old copies. |
| [sop-writer](skills/sop-writer/SKILL.md) | Writes a standard operating procedure (SOP) that a new person can follow on their first day, built from watching or interviewing the people who do the work, with purpose, scope, roles, numbered steps, decision points, warnings and a check of the result. |
| [task-time-study](skills/task-time-study/SKILL.md) | Measures how long a task really takes by timing a sample of real runs, split into elements, with waiting kept apart from working time, then reports the typical time, the spread and the causes of slow runs, openly and with the consent of the people timed. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Only I know how this task works. I need it written down so staff can do it without me. | [sop-writer](skills/sop-writer/SKILL.md) |
| Orders keep piling up and we are always behind. Do I need to hire? | [bottleneck-finder](skills/bottleneck-finder/SKILL.md) |
| Problems get lost between the day shift and the night shift. | [shift-handover-log](skills/shift-handover-log/SKILL.md) |
| A key person is leaving next month and nobody else knows their job. | [role-handover-plan](skills/role-handover-plan/SKILL.md) |
| We fixed this mistake last month and it is happening again. | [recurring-problem-root-cause](skills/recurring-problem-root-cause/SKILL.md) |
| I cannot take a holiday because the business cannot run without me. | [operations-manual-builder](skills/operations-manual-builder/SKILL.md) |

## Who it is for

For operations managers, team leads, office managers and small business owners who want the work to run the same way whoever is on shift. You get skills that turn what people know into procedures a new starter can follow, keep those procedures current, map how work really flows, pass work between shifts and people without dropping it, measure the few numbers that matter, size the team for the peak, and find the one step that holds everything up. The agent drafts and analyses; it asks before it changes systems, messages staff or publishes anything.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the sop-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is an SOP and how do I write one?

An SOP (standard operating procedure) is the agreed, written way to do one recurring task so the result is the same whoever does it. Write it from watching the people who do the task well, one action per step with the expected result, then have someone new follow it alone and fix every point where they hesitate.

### What is the difference between an SOP and a checklist?

An SOP explains how to do a task step by step, so someone can learn and follow it. A checklist is a short memory aid for people who already know the task, used at a set moment to catch the few steps that are easy to miss and costly when missed.

### What is a RACI matrix?

A RACI matrix is a table of tasks and roles that marks who is Responsible for doing the work, who is Accountable for the outcome, who is Consulted before and who is Informed after. Each task should have exactly one Accountable role.

### How do I find the bottleneck in a process?

Look for the step with the biggest growing queue in front of it, that is busy all the time while later steps wait, and that has the lowest capacity compared with demand. Confirm it with capacity numbers for each step, because the busiest-looking team is not always the constraint.

### What should a shift handover include?

In a fixed order: anything critical right now, open work with its exact state, things to watch, expected events in the next shift and changes from normal. End with the incoming person repeating back the critical and open items so mistakes are caught before the outgoing person leaves.

### What is the 5 whys method?

The 5 whys is a root cause method where you keep asking why a problem happened until you reach a cause the process can control. Five is a habit, not a rule, and each answer should be checked against evidence, or the chain is only a story.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/operations-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
