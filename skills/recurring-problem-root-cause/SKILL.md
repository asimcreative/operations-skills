---
name: recurring-problem-root-cause
description: Works out why an operational problem keeps coming back, such as wrong orders, missed deadlines, late deliveries or repeated complaints, using a precise problem statement, data on when it does and does not happen, a fishbone diagram and 5 whys chains checked against evidence, then picks fixes that change the process rather than blame a person. Use when someone says "this keeps happening", "why does this keep happening", "root cause analysis", "5 whys", "fishbone diagram", "we fixed it but it came back", or needs a corrective action for an audit or a customer.
license: MIT
---

# Root Cause Analysis for Recurring Problems

A problem that comes back after it was "fixed" was only patched. The real cause, the condition in the process that lets the problem happen, is still there. This skill moves from a vague complaint to a precise problem, collects facts on when it does and does not happen, builds candidate causes, tests them, and only then picks a fix. It treats "human error" as the start of the question, not the answer.

## Pin down the problem

Write a problem statement before anything else. Most failed analyses start from a fuzzy one.

- **What** goes wrong, in observable terms: "Customers receive the wrong size", not "quality issues".
- **Where:** which site, product, line, channel or team. And where it does not happen.
- **When:** since when, what time of day or week, which shift. And when it does not.
- **How much:** how many cases out of how many, and whether it is rising.
- **Impact:** what it costs in money, time, customers or risk.

The "does not happen" side is powerful. If wrong sizes only occur on orders packed in the afternoon, the cause is something that differs in the afternoon.

Example statement: "Since early in the quarter, about 3 in every 100 orders packed at the north warehouse ship with the wrong size. The south warehouse, using the same system, does not show this. Most cases are on the late shift."

(The numbers here are hypothetical; use the user's real counts.)

## Contain first

If the problem is still harming customers, agree a short-term guard before the analysis: an extra check, a hold on a batch, a warning to customers. Label it as temporary. Containment that becomes permanent adds cost and hides the cause. Holding stock, contacting customers or stopping a line are the user's calls, and the agent asks before suggesting anyone act on them.

## Gather evidence

- Pull a sample of failed cases and a sample of good ones, with all the details the system holds: time, person role, product, supplier, batch, version of the form.
- Go and see the process where it happens, or ask for a video or a walkthrough. Look at the actual workplace, the labels, the screens.
- Talk to the people who do the work. Ask what makes the task hard and when it is easiest to get wrong. They usually know.

## Lay out possible causes

A cause and effect (fishbone) diagram sorts ideas so nothing obvious is missed. Use categories that fit the work. For service work, for example:

```text
                         Methods                 Materials / Information
                 unclear size code rule        two size charts in use
                              \                     /
                               \                   /
Problem: wrong size shipped ----+-----------------+------
                               /                   \
                              /                     \
               new staff on late shift          bin labels faded
                         People                  Environment / Equipment
```

Other common category sets include machines, measurement and management. The diagram lists candidates. It proves nothing yet.

## Why-chains, tested

For the strongest candidates, ask "why?" until you reach a cause that the process can control. Five is a habit, not a rule; stop when the next "why" leaves the organisation's control or stops adding meaning.

```text
Wrong size shipped
 why? Picker took item from the wrong bin
  why? Two bins of similar items side by side, labels hard to read
   why? Labels faded and nobody owns replacing them
    why? No label check in any SOP or checklist
```

Run a second chain for detection: why was the error not caught before it reached the customer? The answer often gives the quickest fix while the cause itself is being removed.

Test each link with evidence: do the failed cases cluster at those bins? Do the faded labels match the products shipped wrong? A chain that cannot be checked against data is a story, not a cause. If two causes both fit, test both.

Where the chain stops at a person ("picker was careless"), ask what made the error easy: poor light, look-alike items, pressure, no check, unclear training. A fix aimed at one person does nothing for the next one.

## Choose fixes by strength

Stronger fixes change the process so the error cannot happen or is caught at once. Weaker ones rely on people remembering.

1. **Remove the chance of error:** different bin positions for look-alike items, a scanner that blocks the wrong item.
2. **Make errors visible at once:** a check at packing that compares scanned item with order.
3. **Simplify:** one size chart, not two.
4. **Standardise:** a written step and a checklist item, with an owner.
5. **Train and remind:** needed, but weakest alone.

For each fix: the owner, the date, the cost, and how success will be measured.

## Prove the fix worked

Agree the measure before the change: the failure rate from the problem statement. Watch it for long enough to cover the normal pattern of the work, such as several weeks covering all shifts. If it does not drop, the cause was wrong or the fix did not hold; go back to the evidence. When it does drop, remove the temporary containment and update the SOP.

The agent writes the analysis and proposes fixes. Changing systems, layouts, staff duties or customer communication waits for the user's OK.

## Report

Problem statement, containment in place, evidence summary, the cause diagram, the tested why-chain, the chosen fixes with owners and dates, the measure and the date to review it. Keep the language about the process, not about who to blame.
