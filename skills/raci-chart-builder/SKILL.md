---
name: raci-chart-builder
description: Builds a RACI matrix that says, for each task or decision, who is Responsible for the work, who is Accountable for the outcome, who must be Consulted and who must be Informed, then checks it for gaps, overloads and too many cooks. Use when someone asks for a "RACI matrix", "RACI chart template", "responsibility chart", "who owns what", "roles and responsibilities table", or says tasks fall through the cracks, two teams both think they own something, or nobody knows who can approve.
license: MIT
---

# RACI Matrix Builder

Many operational failures are not about skill. They are about ownership: two people each thought the other would send the renewal notice, or five people had to agree before anything moved. A RACI chart lists the tasks and decisions down one side and the roles across the top, and puts one letter in each cell. Its real use is the arguments it settles while being built.

## The four letters

- **R, Responsible:** does the work. There can be more than one, though one lead is clearer.
- **A, Accountable:** owns the outcome, signs it off, and answers for it if it goes wrong. Exactly one per row.
- **C, Consulted:** must be asked before the work is done or the decision made. Two-way.
- **I, Informed:** must be told after. One-way.

A cell can be empty. The same role can be both A and R on a row, written "A/R", which is common in small teams.

Some teams use variants that add letters for support or sign-off. Keep to the four unless the user's organisation already uses another set.

## Gather the inputs

- The area the chart covers: one process (customer onboarding), one function (month-end), or one project. A chart for "the whole company" becomes too big to use.
- The roles, as job titles or teams, not people's names. A chart by name breaks the day someone leaves.
- The tasks and decisions. Pull them from the process map or SOPs if they exist. Write each as a verb and an object: "Approve supplier invoice", "Publish weekly rota".
- Any authority limits that already exist, such as spending approval levels. Ask for the actual policy; do not invent levels.

## Build it

1. List 10 to 30 rows. More than that and the chart stops being read; split it by sub-process.
2. Put roles across the top. Include outside parties (customer, supplier, auditor) only if they act on a row.
3. For each row, first decide the single A. If the group cannot agree, that disagreement is the finding; write it down and take it to whoever can decide.
4. Then the R. Then C and I.
5. Keep C small. Every C is a wait. Ask for each one: "What goes wrong if this role is not asked first?" If nobody can say, make it I or remove it.

## Example

```text
Task / decision              Ops lead  Store mgr  Finance  Staff  Owner
Open store each morning        I        A          -        R      -
Order stock under limit        C        A/R        I        -      -
Order stock over limit         C        R          C        -      A
Approve staff rota             C        A/R        -        I      -
Process customer refund        I        A          C        R      -
Month-end stock count          A        R          C        R      I
Choose new supplier            A/R      C          C        -      I
```

The "over limit" row shows a split many teams miss: the same task can have a different A above a threshold. The threshold itself comes from the user's policy.

## Check the chart

Go down each row and across each column:

- **No A, or more than one A** on a row: fix it. This is the most important check.
- **No R:** nobody does it.
- **Many Cs on one row:** expect delays. Cut to the ones that change the outcome.
- **A role with A on most rows:** a single point of failure and a likely bottleneck (see the bottleneck-finder skill). Can some be delegated?
- **A role with no R anywhere:** is this role needed in this process?
- **A on a role that lacks the authority or information** to make the call: either give them the authority or move the A.
- **Rows that are really two tasks** because the letters keep conflicting: split them.

## Make it real

A chart nobody agreed to is a wish list. Walk each role holder through their column, not the whole grid, and ask "is this what you do and what you are willing to own?" Then put the chart next to the SOPs and the process map, and mention the A role in each SOP header. Revisit it when the team or the process changes.

The agent drafts the chart and lists the conflicts it found. Changing who is accountable for what is a management decision. The agent does not send the chart to staff, publish it, or announce new owners until the user has approved it.

## Deliver

The chart as a table, a list of the conflicts and gaps with a suggested fix for each, the rows where the user must make an ownership decision, and a short note for each role summarising its column.
