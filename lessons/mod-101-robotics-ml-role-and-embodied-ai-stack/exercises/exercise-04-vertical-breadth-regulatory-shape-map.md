# exercise-04: Vertical Breadth and Regulatory Shape Map

**Estimated effort:** 1 hour

## Objective

Produce a one-page **vertical / regulatory shape map** — a tabular artefact that pins down, for each of the eight vertical families from chapter 04, the engineering shape, the anchor standards, the acceptable failure cost, and the one specific question the engineer wants to answer in mod-111 for that vertical. This is the artefact the engineer walks into a product-strategy meeting with when the organisation is debating which vertical to enter, and the artefact mod-111 opens against for the depth pass.

## Prerequisites

- Chapter 04 (vertical breadth and regulatory shape).
- A browser open to EUR-Lex, the FDA device-regulation page, the ISO standards catalogue, and the ANSI R15 portal.

## Problem statement

Author `vertical-shape-map.md`. Build a table over the eight vertical families from chapter 04 with one row per vertical. For each row, verify the regulatory anchors against the issuing body's current page — chapter 04 is a prior, not a citation.

## Deliverable structure

```
vertical-shape-map.md
├── 1. Preface (1 paragraph)
│    Note the authoring date and the caveat that regulations change.
├── 2. Vertical table
│    Rows: 8 verticals
│    Columns:
│     - vertical family
│     - one archetypal company (chapter 04 names several; pick one)
│     - headline morphology / DoF / typical compute platform
│     - primary regulatory anchor(s) with number AND edition
│     - two secondary anchors (if any) with number AND edition
│     - acceptable cost of a single failure
│       (one of: economic / minor injury / major injury / fatal / regulatory-withdrawal)
│     - the one specific mod-111 question the engineer wants to answer
└── 3. Reflection (1 paragraph)
     Which vertical would the engineer most want to specialise in, and why?
     — or, if the engineer is already in a vertical, what did this exercise reveal
       that they did not know?
```

## Requirements

- **Cite the standard by number and by edition / revision** — "ISO 10218" is not acceptable; "ISO 10218-1:2011" or "ISO 10218-1:2025" is. If the engineer cannot confirm the current edition in the time budget, they must mark the row `<!-- needs-research: confirm current edition of ISO xxxxx -->` and move on.
- **Verify against the primary source** — ISO (iso.org), IEC (iec.ch), EUR-Lex (eur-lex.europa.eu), FDA (fda.gov), FAA (faa.gov), ANSI (ansi.org). Blog summaries and vendor marketing pages are **not** acceptable citations.
- **The "one specific mod-111 question" column must be specific** — "what is the safety case?" is not acceptable; "under ISO/TS 15066 power-and-force-limiting operation, what is the maximum transient contact force for the elbow on a 3-kg payload UR10e cobot at typical cycle speed?" is. The point is to generate the engineer's mod-111 reading list.

## Starter guidance

- The chapter-04 map is your skeleton — do not retype it, extend it.
- Several anchors in chapter 04 are marked as needing verification (version / edition / enforcement date). Those are the first rows to pin down.
- If the engineer cannot access an ISO document (they are paywalled), they can still verify the standard number, title, and current edition from iso.org's publicly-visible catalog entry. The internal document itself is mod-111 reading.
- EU regulations are freely available on EUR-Lex; FDA guidance documents are freely available on fda.gov. These are the easy rows.

## Acceptance criteria

- [ ] `vertical-shape-map.md` exists with a preface noting the authoring date.
- [ ] Table has 8 rows, one per vertical family from chapter 04.
- [ ] Every regulatory anchor is cited with number AND edition / revision, or marked with a `needs-research` HTML comment.
- [ ] Every citation points at a primary source.
- [ ] The "one specific mod-111 question" column is specific — concrete subject, concrete standard, concrete quantity or clause.
- [ ] A one-paragraph reflection is written in the engineer's own voice.

## Stretch goals

- **Expand to a ninth row** for a vertical not covered in chapter 04 that the engineer encounters in their work (e.g., space robotics, underwater robotics, nuclear / hazmat robotics). Chapter 04 is not exhaustive; the engineer should be able to extend it.
- **Walk the map with a regulatory-affairs peer** (even informally, through LinkedIn / a conference contact) and incorporate their call-outs on where the map is stale or wrong. This is the staff-altitude habit of treating regulatory-affairs peers as peers.
- **Set a quarterly calendar reminder** to re-walk the table — regulations change, and the map decays silently if not refreshed.
