---
name: process-map-builder
description: Maps how work really flows today, from a one-page SIPOC to a swimlane process map with handoffs, waits, decisions and rework loops, written as a step table and as editable flowchart text. Use when someone asks to "map our process", "process mapping", "draw a swimlane diagram", "make a flowchart of how orders work", "SIPOC", "current state map", or cannot see why a process is slow, who owns which step, or where work gets lost between teams.
license: MIT
---

# Process Map Builder with SIPOC and Swimlanes

A process map shows the path one unit of work takes from the moment it starts to the moment the customer has what they need. The value is rarely the drawing. It is the moment a team sees, on one page, that an invoice waits three days in an inbox nobody owns, or that work goes back to the start twice. This skill maps the current state honestly first, and only then talks about the future state.

## Set the frame

Agree these with the user before drawing a single box. Most bad maps come from a fuzzy frame.

- **One unit of work.** "One customer order", "one new employee", "one support ticket". Not "sales".
- **Start and end.** The first and last event, stated as things that happen: "Customer submits the order form" to "Customer receives the parcel".
- **Level of detail.** A map for leaders fits on one page with 5 to 10 boxes. A map to fix a problem goes down to each handoff. Pick one per map.
- **Current or future.** Map the current state first, as it really runs on a normal day, including the workarounds. A map of how it is supposed to work hides the problems you came to find.
- **Who knows the truth.** The people who do each step, not only their manager.

## Start with a SIPOC

A SIPOC is a five-column table that fixes the edges of the process before the detail. Fill it right to left: customers and outputs first, because the process exists for them.

```text
Suppliers        Inputs              Process (5-7 steps)     Outputs              Customers
Customer         Order form          1 Receive order         Packed parcel        Customer
Payment gateway  Payment status      2 Check payment         Tracking email       Customer
Warehouse        Stock record        3 Pick items            Updated stock count  Finance
Courier          Pickup schedule     4 Pack and label        Courier manifest     Courier
                                     5 Hand to courier
                                     6 Send tracking
```

## Build the swimlane map

1. **List the lanes.** One lane per role, team or system that touches the work. Include the customer and important systems as lanes if they act or wait.
2. **Walk one real case.** Pick a recent real example and trace it. Ask at each step: what arrives, what do you do, what decision do you make, where does it go next, how long does it usually wait before you pick it up?
3. **Draw steps as boxes, decisions as diamonds** with labelled exits (Yes / No, or the actual conditions).
4. **Mark every handoff** where work crosses a lane. Handoffs are where work waits, gets lost or loses information.
5. **Mark waits.** Note the typical waiting time before each step, separately from the time spent working on it. Waiting usually dwarfs working time, and that is where the improvement usually is.
6. **Mark rework loops.** Any arrow that goes backwards: corrections, approvals rejected, missing information chased.
7. **Mark pain points** with a short note from the people who do the work, in their words.
8. **Check with a second real case**, ideally an awkward one, to find the branches the first case missed.

## Write it as text the user can edit

A map in a diagram language is easy to change and to keep in version control. A flowchart text format such as Mermaid works in many wikis and code hosts. Keep labels short.

```text
flowchart LR
  subgraph Customer
    A[Submit order]
  end
  subgraph Sales
    B{Payment cleared?}
    C[Chase payment]
  end
  subgraph Warehouse
    D[Pick items]
    E[Pack and label]
  end
  A --> B
  B -- No --> C --> B
  B -- Yes --> D --> E
```

If the user prefers a drawing tool, give the same content as a step table: step number, lane, action, input, output, typical wait, typical work time, notes.

## Read the map for problems

Go through the finished current-state map and list:

- Handoffs that could be removed, or done by the same role.
- Steps that only check or approve, and what they have caught recently. An approval that never rejects anything may not need to exist, but ask why it was added first.
- Waits longer than the work itself, and what the work waits for.
- Rework loops, and what causes the work to come back.
- Steps with no clear owner, or with two owners.
- Information that is typed in twice, in two systems.

Measured times beat remembered times. If the team only has estimates, label them as estimates and suggest measuring a sample (see the task-time-study skill).

## Future state

Only after the current state is agreed, draw the future state with the same frame and lanes. Change a small number of things at a time, and write each change as a proposal with its owner and how its effect will be checked. Changing who does what affects people's jobs, so the agent presents options; the user decides and talks to the people affected.

## Deliver

The SIPOC, the swimlane map in text form, the step table, a ranked list of problems with the evidence for each, and the open questions where the people interviewed did not agree.
