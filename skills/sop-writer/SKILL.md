---
name: sop-writer
description: Writes a standard operating procedure (SOP) that a new person can follow on their first day, built from watching or interviewing the people who do the work, with purpose, scope, roles, numbered steps, decision points, warnings and a check of the result. Use when someone asks to "write an SOP", "SOP template", "how to write a standard operating procedure", "document this process", "turn my notes into a procedure", "make a step-by-step guide for staff", or needs a procedure before training, an audit or a handover.
license: MIT
---

# SOP Writer for Standard Operating Procedures

A standard operating procedure (SOP) records the agreed way to do one recurring task so that the result is the same no matter who does it. The test of a good SOP is simple: a competent person who has never done the task follows it alone and gets the right result, and an experienced person reads it and finds nothing missing or wrong. This skill gets the real process out of people's heads, writes it so it can be followed under pressure, and gets it checked before anyone is told to use it.

## Before writing anything

Find these out. Writing from a guess produces a document that the team ignores within a week.

- **The one task.** Name it as a verb and an object: "Process a customer refund", not "Refunds". If the user describes three tasks, write three SOPs and link them.
- **Trigger and end point.** What starts the task (an email arrives, the clock hits 09:00, stock falls below a level) and what "done" looks like (the refund shows in the payment system and the customer has the confirmation).
- **Who does it, and who it is for.** Job titles, not names. Is the reader new to the company, new to the role, or a trained person who needs a reference?
- **Source of truth.** Who does this today and does it well? The agent should ask to talk to them, read their notes, or watch a recording of the task. The manager's description of the process is often what the process was meant to be, not what happens.
- **Systems and materials.** Every tool, form, login role, template and physical item the task touches.
- **Rules that bind it.** Legal, safety, contract or quality rules. These differ by country and industry. The agent asks the user which apply and does not invent them; where a rule matters, the SOP names the source document so it can be checked.
- **Known failure points.** Ask: "Where does this usually go wrong?" and "What do new people get wrong?" Those answers become the warnings.

## Pick the right shape

Not every procedure is a list of numbered steps. Match the format to the work.

| Work looks like | Use |
| --- | --- |
| Same steps every time, in a fixed order | Numbered steps |
| Steps branch on a condition | Numbered steps with clear "If X, go to step N" lines, or a flowchart plus steps |
| Many people hand work to each other | A swimlane map first, then one short SOP per role |
| Trained people who just must not skip anything | A checklist, not an SOP (see the checklist-designer skill) |
| Mostly judgement, few fixed steps | A guideline with principles and examples, not a fake step list |

## Template

```text
Title:            <Verb + object>
SOP ID / version: <ID>, v<N>, effective <date>
Owner:            <role responsible for keeping it correct>
Approved by:      <role>
Purpose:          <one sentence: why this task exists and what goes wrong without it>
Scope:            <what is covered, and what is not>
Trigger:          <what starts it>
Roles:            <role: what they do in this SOP>
Before you start: <access, materials, information needed>

Steps
1. <Action verb first. One action per step.>
   Expected result: <what the person should see>
2. ...
   WARNING: <what can go wrong here and how to avoid it>
3. If <condition>, go to step 7. Otherwise continue.

Done when:        <checkable end state>
If something goes wrong: <who to contact, how, and what to tell them>
Records:          <what is saved, where, for how long (check retention rules)>
Related:          <linked SOPs, forms, policies>
Change history:   <version, date, what changed, who approved>
```

## Writing the steps

- Start each step with a verb: "Open", "Check", "Enter", "Send". Put the condition before the action: "If the amount is over the approval limit, send it to the finance lead."
- One action per step. "Log in and export the report and email it" is three steps.
- Write what the person will see. "Click Export. A file named orders-YYYY-MM-DD.csv downloads." The expected result is how a new person knows they are still on track.
- Use the exact words on the screen, form or label, in the same capitals, so the reader can match them.
- Put a warning before the step it protects, not after. A warning after the step is read once the damage is done.
- Numbers need units and limits: "Set the oven to 180 C", "Wait at least 10 minutes", "Approval needed above <the limit in the finance policy>". Take every limit from the user's own policy; if none is set, ask, and do not make one up.
- Cut background that does not change an action. Put the "why" in one sentence in the purpose or next to a step whose reason is not obvious, because people skip steps they think are pointless.
- Screenshots and photos help for physical tasks and unfamiliar screens. Mark the part to look at. Note that screenshots age when the system changes.

## Check it before it goes live

1. **Expert read.** The best current performer reads it and marks anything wrong, missing or out of order.
2. **Cold walkthrough.** Someone who has not done the task follows the SOP while the author watches and says nothing. Every hesitation, question or wrong turn is a defect in the document, not in the person.
3. **Fix and repeat** until a cold walkthrough runs without help.
4. **Approval** by the owner named in the header. Record the version and effective date.
5. **Remove the old version** from wherever people find it, or it will keep being used.

The agent prepares the draft and the walkthrough notes. Publishing the SOP to a shared drive, wiki or training system, or telling staff it is now mandatory, waits for the user's OK.

## Common faults

- Written for the author, full of internal shorthand a new person cannot decode. Spell out every abbreviation once.
- Describes the ideal process nobody follows. If people work around a step, find out why before writing it in.
- No owner, so nobody updates it when the system changes. Every SOP needs a named role and a review date.
- So long nobody reads it. If it passes about two pages of steps, check whether it is really two or three tasks.
- Mixes policy with procedure. "We refund within 14 days" is a policy; the SOP says how to process the refund and links to the policy.

## What to hand back

The draft SOP in the template, a list of open questions the agent could not answer from the sources, the warnings it found with where each came from, and a suggested review date. Mark any rule, limit or legal requirement that the user still needs to confirm.
