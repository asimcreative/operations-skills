---
name: sop-library-control
description: Sets up control of a library of procedures, checklists and forms so that staff always find the current version, with IDs, owners, approval, version numbers, review dates, a change log and a clean way to retire old copies. Use when someone says "we have SOPs everywhere and nobody knows which is current", "document control", "version control for procedures", "SOP review schedule", "prepare procedures for an audit", or wants a single register of all their process documents.
license: MIT
---

# SOP Document Control and Version Library

Writing procedures is half the job. The other half is making sure that when someone opens one, it is the right version, someone owns it, and the old ones are gone. Without control, a team ends up with three copies of the refund process, a printed one on the wall from two years ago, and nobody sure which to follow. This skill builds a simple register and a few rules that keep the library honest, sized for a small team rather than a large quality department.

## Find out the current state

- Where procedures live now: shared drives, a wiki, email attachments, printed binders, chat pins. Ask for a rough count.
- Who writes them and who approves them, if anyone.
- Whether a standard or regulator sets rules for document control in this business (for example a quality management standard, food safety, or health rules). If so, the user's requirements come from that standard or rule, which the agent asks to see; it does not quote clause numbers from memory.
- How staff find procedures today, and what device they use on the job.

## The register

One table is the source of truth for what exists. Keep it in a shared spreadsheet or the document system the team already uses.

```text
ID       Title                         Type       Owner (role)    Version  Effective   Next review  Status    Location
OPS-001  Open the store                SOP        Store manager   3        <date>      <date>       Current   <link>
OPS-002  Process a customer refund     SOP        Support lead    2        <date>      <date>       Current   <link>
OPS-003  Store close checklist         Checklist  Store manager   4        <date>      <date>       Current   <link>
FIN-004  Supplier invoice approval     SOP        Finance lead    1        <date>      <date>       Draft     <link>
OPS-000  Old opening procedure         SOP        Store manager   2        <date>      -            Retired   <archive link>
```

Rules for the register:

- **IDs never change** and are never reused. A prefix by area helps people browse.
- **Owner is a role**, so the document does not become orphaned when a person leaves.
- **Status** is one of Draft, Current, Under review, Retired.
- **One current version** per ID at any time.

## Version rules

- Whole numbers for approved versions (1, 2, 3). Drafts can be "2 draft" until approved.
- Every document shows its ID, version, effective date and owner in the header or footer, on every page if printed.
- Each document keeps a change history: version, date, what changed in a line, who approved.
- Decide what counts as a change that needs approval (anything that changes what someone does) versus a fix that does not (a typo). Write that rule down.

## Approval flow

1. Owner or a contributor drafts the change.
2. A person who does the work reviews it for accuracy; a walkthrough helps for big changes.
3. Approver (named in the RACI or the register) approves.
4. Register is updated: new version, effective date, status Current.
5. Old version is moved to an archive folder people cannot pick by accident, and marked Retired.
6. People affected are told what changed, in one or two lines, and trained if the change is large.

Steps 5 and 6 are where most systems fail. An old version left in the shared folder will be used.

## Review cycle

Every document gets a next review date. Pick an interval by risk: safety and money-handling procedures more often, low-risk ones less often. The user sets the intervals; if a regulator sets one, use that. Also review early when:

- The system, form or tool the SOP describes changes.
- A problem or audit finding traces back to the procedure.
- Staff report the SOP no longer matches the work.

A review that finds nothing to change still updates the review date and records "reviewed, no change".

## Printed and offline copies

Printed copies go out of date silently. If paper is needed on the floor, mark each print with the version and date, keep a list of where printed copies are, and replace them in the same step as the approval. Some teams print "Uncontrolled when printed" on paper copies; that warns the reader but does not remove the old copy, so the list still matters.

## Clean up an existing mess

1. Collect every copy you can find into one list, including duplicates.
2. Group duplicates by task. For each task, ask the owner which copy matches the real practice.
3. Give that copy an ID and an owner, mark it Current, and set a near review date because it has probably drifted.
4. Archive the rest and record where they went.
5. Tell staff where the library now lives and that the old locations are no longer used.

The agent builds the register, finds duplicates in the files the user shares, drafts change notes and review reminders. Moving, archiving, deleting or publishing documents, and messaging staff, all wait for the user's OK. Keep retired documents for as long as the business's record rules require; those rules vary by industry and country, so ask the user.

## Deliver

The register filled with what was found, the version and approval rules written as a one-page policy, a review calendar, and a clean-up list showing which files to archive and why.
