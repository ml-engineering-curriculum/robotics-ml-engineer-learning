# exercise-01: Role Scope and Deferral Contract

**Estimated effort:** 2 hours

## Objective

Produce the *deferral contract* — a single-page, maintainable artefact that names, for every component of the embodied-AI stack this role owns, which peer track is the primary owner of each adjacent capability and what the contract at the boundary is. This is the operational tool the engineer will carry through the rest of the curriculum and into real projects — the artefact that gets re-opened at every quarterly planning meeting, every design review, and every mentoring conversation.

Chapter 01 spells out the ownership rule; this exercise asks the engineer to internalise it into an artefact of their own.

## Prerequisites

- Chapter 01 (role positioning).
- A quick pass over [`CURRICULUM.md`](../../../CURRICULUM.md) and [`PREREQUISITES.md`](../../../PREREQUISITES.md).

## Problem statement

Author `deferral-contract.md` in a scratch directory (not in this repo — this is your artefact, not curriculum content). The artefact must, for the Robotics ML Engineer at level 40:

1. **Name the primary scope** — a one-paragraph statement of what this role owns that no peer owns, written in the engineer's own words.
2. **List the peer / up / down deferrals** as a table with the columns below. Every row must be grounded in `CURRICULUM.md` or `PREREQUISITES.md`; invented ownership is a fail.
3. **Attach a boundary contract** to every deferral — what the role **produces** that the peer consumes, and what the role **consumes** that the peer produces, at the level of a one-sentence API-shape description.
4. **Call out the three explicit out-of-scope bodies of work** (classical controls beyond MPC baseline, robotics-hardware engineering, functional-safety-practitioner + regulatory-affairs leadership) and explain in one sentence each where the role still contributes.

## Deliverable structure

```
deferral-contract.md
├── 1. Primary scope (1 paragraph)
├── 2. Deferrals (table)
│    columns: peer_role | direction (up / down / sideways) | level |
│             what the peer owns primarily |
│             what this role produces for them |
│             what this role consumes from them
├── 3. Out-of-scope areas (3 one-paragraph entries)
└── 4. How this contract will be used (1 paragraph)
     — a note to the author's future self: when to re-open this contract,
       what to watch for, what triggers a revision.
```

## Requirements

- **Minimum 12 rows in the deferrals table** — at least one row for each peer named in chapter 01. If a peer appears in both lower-level and sideways-at-same-level scope, combine onto one row with the direction annotated.
- **Every boundary contract must be grounded** — if the engineer cannot name a concrete artefact at the boundary (a message schema, a dataset format, an API shape, a review hand-off, a specific document), they should write `??? — needs to be established` and plan to close it by the end of mod-102. Blanks are not acceptable; honest unknowns are.
- **Flag any peer that is missing from the curriculum map** — if during authorship the engineer identifies a capability they will need but no peer owns, add a "Capability gaps" subsection listing it. These become the input to the engineer's hiring / staffing conversation with their manager.

## Starter guidance

- The **deferral tree in `CURRICULUM.md`** (`Ownership Rule` section) is your skeleton. Do not copy it verbatim — rewrite it in your own words, with the boundary contracts added.
- Think of each row as a **mental rehearsal** — if tomorrow a product manager asked "who should own task X?", could you point at your deferral contract and give an answer in under 30 seconds? If not, the row is not tight enough.
- Cross-link to [`PREREQUISITES.md`](../../../PREREQUISITES.md) for the lower-level tracks; cross-link to the chapter-02 hand-off-contract table for the stack-boundary artefacts.
- Keep the artefact under **two pages printed**. If it is longer than that, the engineer is not forcing themselves to make trade-offs.

## Acceptance criteria

- [ ] `deferral-contract.md` exists as a single file in a scratch location (the curriculum repo is read-only for this artefact).
- [ ] Primary-scope paragraph is written in the engineer's own voice and names the embodied-AI stack by its nine layers (chapter 02 vocabulary), not by generic ML-engineering vocabulary.
- [ ] Deferrals table has ≥ 12 rows, every row is grounded in `CURRICULUM.md` / `PREREQUISITES.md`, and every row has a concrete (even if "needs-to-be-established") boundary contract on both the produce and consume sides.
- [ ] All three explicit out-of-scope areas are listed with one-sentence contributions.
- [ ] A "how this contract will be used" note explains when the engineer will re-open the document.
- [ ] If any "Capability gaps" are identified, they are called out separately — they are a feature of the deliverable, not a defect.

## Stretch goals

- **Map the contract to one specific team the engineer works on today** — replace the generic peer-role names with the names of the specific teams / people at their current organisation. (If the engineer is between jobs or still in training: pick one named company from chapter 04 and do the mapping for that company's public org structure.)
- **Walk the contract with a peer at a different level** (a level-30 senior ML engineer or a level-50 principal) and incorporate their feedback. This is mod-112-style mentorship rehearsal; do it early.
- **Track the contract in version control** so the engineer can diff it a year from now and see which deferrals had to change — a signal of where the field moved.
