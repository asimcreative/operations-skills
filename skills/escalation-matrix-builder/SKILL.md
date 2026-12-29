---
name: escalation-matrix-builder
description: Builds an escalation matrix that tells staff when a problem must go up, to whom, by what channel and how fast, with clear triggers by severity, time waited and money at stake, named back-ups and a rule for out-of-hours. Use when someone asks for an "escalation matrix", "escalation process", "who do I call when", "severity levels", "when should staff escalate", or says problems sit too long before a manager hears, or managers are flooded with things the team could handle.
license: MIT
---

# Escalation Matrix Builder

Escalation fails in two directions. Staff sit on a serious problem because they are not sure it is serious enough, or because they fear bothering a manager. Or everything goes up, and managers spend the day on things the team could fix. An escalation matrix removes the guesswork: it says which situations go up, how fast, to whom, and how. This skill writes one that fits the user's operation and tests it against real cases.

## Learn the operation

- What kinds of problems happen? Ask for ten recent real ones, from small to serious. They are the test cases later.
- Who can decide what? Spending limits, refund limits, authority to stop work or close a site. Get the actual policy.
- Hours of operation, and who is reachable out of hours.
- Channels people already use: phone, chat, ticket system, radio, pager. Which one is reliable at 3 a.m.?
- Any duty to report outside the company, such as to a regulator, insurer or customer under a contract, within a fixed time. These vary by industry and country. The agent asks the user for the source and does not invent deadlines.

## Define severity by impact

Severity should come from what is happening, not from how upset someone is. Write each level with concrete triggers in the user's terms.

```text
Level  Meaning                         Triggers (examples, fit to the business)
S1     Stop and call now               Risk to someone's safety; site or main system down;
                                       large customer or money impact; possible legal duty to report
S2     Same-hour escalation            A key customer affected; work blocked for a whole team;
                                       a cost above the team's limit; a deadline today at risk
S3     Same-day escalation             A single customer issue outside the team's authority;
                                       a repeat of a problem already logged
S4     Handle in team, report weekly   Everything the team can fix within its own authority
```

Safety comes first and is never negotiable: anyone may escalate a safety concern straight to the top level, and anyone may call emergency services. Write that sentence into the matrix.

## Add time triggers

Problems that are small but not solved should rise on their own. Add rules such as: "An S3 not solved by end of day becomes S2", "Any customer promise that will be missed is escalated before it is missed, not after." Pick the times with the user; they depend on the business.

## The matrix

```text
Level | First contact (role) | Back-up (role)  | Channel          | Expected response | Next if no response
S1    | Duty manager         | Ops director    | Phone call       | <agreed time>     | Owner, then on-call list
S2    | Team lead            | Duty manager    | Phone, then chat | <agreed time>     | Duty manager
S3    | Team lead            | Senior on shift | Chat or ticket   | <agreed time>     | Raise to S2 at end of day
S4    | Team (own fix)       | -               | Weekly report    | Weekly            | -
```

Rules that make it work:

- **Roles, not names**, with a current contact list kept next to it and reviewed on every staff change.
- **A back-up for every level**, and a rule for when to move to the back-up: no answer within the expected response time.
- **The right channel for the level.** A serious problem goes by voice, not a chat message that may not be seen.
- **What to say.** Give a short script so the first message has the facts: what happened, when, impact, what has been done, what is needed from the person called.

```text
"This is <name, role>. Level S2. <What happened> at <time>. Impact: <who or what is affected>.
Done so far: <actions>. I need: <decision / help / authority> by <time>."
```

## Make escalation safe

People do not escalate if escalating gets them blamed. Say plainly, in the matrix and in training, that escalating in good faith is the right thing to do even if the problem turns out small. Leaders should thank people who escalate early. Review over-escalations privately and kindly; they show where the triggers need to be clearer.

## Test against real cases

Take the ten real problems gathered earlier. For each, ask: which level does the matrix give? Does that match what the user thinks should have happened? Where it does not, adjust the triggers. Then run a short tabletop exercise: describe a scenario, and have staff say who they would call and what they would say.

## Approval

The agent drafts the levels, triggers, matrix and scripts, and tests them against the cases the user provides. Putting the matrix into use, sharing contact numbers, or setting up alerts in any system waits for the user's OK. Contact details are personal data; share them only with the people who need them.

## Deliver

The severity table, the time triggers, the matrix, the call script, a one-page staff version, the test of the ten cases with the level each one got, and a review date.
