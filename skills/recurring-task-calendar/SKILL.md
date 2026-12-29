---
name: recurring-task-calendar
description: Builds an operations calendar of every recurring task, daily to yearly, such as renewals, filings to check, maintenance, stock counts, reports, reviews and licence dates, each with an owner, a lead time, a reminder and a proof of completion. Use when someone says "we keep missing renewals", "build an operations calendar", "list of recurring tasks", "annual compliance calendar", "maintenance schedule", "month-end checklist", or wants nothing to depend on one person remembering.
license: MIT
---

# Recurring Task and Renewals Calendar

The tasks that hurt most when missed are often the ones that come round only once a year: a domain or insurance renewal, a licence, a safety inspection, a contract notice period. They are easy to forget because nobody does them often enough to remember. A recurring task calendar lists every repeating duty in one place, gives each an owner and a lead time, and makes completion visible. This skill builds it from the scattered memory of a team.

## Collect the tasks

Work through sources one at a time. Each finds tasks the others miss.

- **People:** ask each role to list what they do every day, week, month, quarter and year. Then ask, "What would break if you were away for a month?"
- **Past calendars, sent mail and bank statements** from the last full year: renewals, subscriptions and annual payments show up here.
- **Contracts:** renewal dates, notice periods for cancelling or changing, review dates, price change dates.
- **Licences, permits, registrations, insurance, certifications:** expiry dates and renewal steps.
- **Equipment and premises:** servicing, inspections, filter changes, fire safety checks, backups and restore tests.
- **Finance and admin:** month-end steps, payroll dates, filings. Filing and tax deadlines differ by country and change over time; the agent lists them only from the official source the user provides, or marks them "check with your accountant or the official site".
- **People processes:** reviews, training refreshers, probation end dates, certificate expiries.

## Fields for each task

```text
Task:            <verb + object, e.g. "Renew public liability insurance">
Rhythm:          daily / weekly / monthly / quarterly / yearly / every N years / on a set date
Next due:        <date>
Lead time:       <how long before the due date work must start>
Reminder:        <when the reminder fires: due date minus lead time, plus a second one>
Owner (role):    <one role>
Back-up (role):  <who covers when the owner is away>
How:             <link to the SOP or a one-line note>
Proof:           <what shows it was done: receipt, certificate, signed log, report filed>
Cost / risk:     <what it costs, and what happens if missed>
Source:          <where the date came from: contract clause, certificate, official notice>
```

**Lead time** is the field people skip. A renewal due on the 30th that needs three quotes and a manager's approval must start weeks before. A contract with a notice period must be acted on before the notice deadline, not the end date. Ask the owner how long each task really takes from start to finish, including waiting for others.

## Lay out the calendar

- One master list (spreadsheet or task tool) with all fields. This is the source of truth.
- A calendar view, so the busy months stand out. Spread the load where tasks can move: if every annual task falls in one month, shift those with flexible dates.
- A short monthly view for each owner: "your tasks this month", sent at the start of the month.
- A yearly one-page view for the manager, showing the high-risk dates.

Put reminders in the tool the team already uses daily. A reminder in a system nobody opens is not a reminder.

## Make completion visible

- Owners mark a task done only with its proof attached or linked.
- Once done, the next due date is set at once. Many tools do this for recurring items; check it worked.
- A short monthly check by the manager: which tasks were due, which are done, which are late, which are coming up in the next two months with a long lead time.
- Anything overdue goes through the escalation rules (see the escalation-matrix-builder skill).

## Traps

- Dates kept in one person's personal calendar or email. Move them to a shared one.
- Renewals set to auto-renew that nobody reviews. Auto-renewal is fine, but put a review task before the renewal date to decide whether to keep it.
- Wrong dates copied from memory. Every date needs a source in the Source field.
- Owner is a person who has left. Use roles and check owners on every staff change.
- Too many trivial items. Daily routine tasks belong on a checklist, not in a calendar that should highlight what is rare and risky.

## What the agent does

It gathers the list from the sources the user shares, fills the fields, flags missing owners, lead times and sources, spots clashes, and drafts the calendar file. Creating events in shared calendars, setting up reminders in team tools, cancelling or renewing any service, or paying anything waits for the user's OK. For legal, tax and licence dates, it tells the user to confirm each date with the official source or an adviser.

## Deliver

The master list with every field filled or marked missing, a calendar view by month, the top ten highest-risk dates with their lead times, and a list of tasks with no owner or no source.
