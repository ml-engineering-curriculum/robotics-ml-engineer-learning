# exercise-03: Cross-Audience Briefing Pack

**Estimated effort:** 2 hours

## Objective

Author the **five-brief pack** from chapter 04 — product, infra, safety / risk, regulator, executive — for one plausible, consistent scenario. All five briefs cover the same quarter, the same fleet, the same release(s). The pack must be internally consistent: every numeric claim in the executive brief traces to the product brief; every mitigation in the safety brief traces to a risk-register row; every capacity ask in the infra brief traces to the roadmap.

The deliverable is the proof that the reader can walk into any of the five rooms with the right brief in hand, on the same day, without contradicting themselves.

## Prerequisites

- Chapter 04 (the five templates) — this exercise applies them.
- Chapter 02's roadmap structure (the infra and executive briefs lean on it).
- Chapter 05's portfolio risk register (the safety and regulator briefs cite rows from it).
- Mod-111 chapters 06-11 at recognition depth (the per-vertical standards vocabulary the regulator brief uses).

Working through exercise-01 first is useful but not required — if you have not, you can invent a plausible organisation + fleet + release scenario for this exercise, so long as you document the scenario explicitly up front.

## Problem statement

Pick a scenario (invent or reuse from exercise-01):

- **An organisation** (humanoid, warehouse, surgical, low-speed AV, mobile manipulation — any vertical).
- **A fleet** operating under at least one specific standard (ISO 10218 + ISO/TS 15066, ISO 13482, ISO 22737 + ISO 21448 + ISO 26262, FDA RASD, EU AI Act Annex III + EU MR 2023/1230).
- **A specific release** of a specific policy / VLA that shipped this quarter (or is about to ship).
- **One or two events this quarter** — a capability move, an incident or near-miss, a frontier paper that triggered a chapter-03 conversation — that give the briefs something concrete to cover.

Document the scenario in a scratch `scenario.md` file at the top of your deliverable.

Then author the **five briefs** as separate files in a scratch directory:

```
brief-pack-<org>-<yyyy-qN>/
├── scenario.md
├── product-brief.md         (chapter 04 template 1; 1-2 pages)
├── infra-brief.md           (chapter 04 template 2; 1-3 pages)
├── safety-brief.md          (chapter 04 template 3; 2-4 pages per release;
│                             only one release in scope for this exercise)
├── regulator-brief.md       (chapter 04 template 4; 2-6 pages program-level
│                             framing, with pointers to the mod-111 per-release
│                             packet — you can stub the mod-111 packet)
└── exec-brief.md            (chapter 04 template 5; strict 1-page limit)
```

## Requirements

### Internal consistency

- **Every numeric claim in the executive brief traces to the product brief.** If exec says "94% ± 1% first-pick success", product must contain the same number with the citation to the evaluation.
- **Every mitigation in the safety brief has an evidence citation.** Not "we did adversarial training"; a mitigation ID with a path / link to the artefact, even if the link is a stub to an imagined file.
- **Every capacity ask in the infra brief traces to the roadmap.** If infra asks for 2× GPU-weeks, the executive brief's "ask" and the roadmap's capability projection must support the ask.
- **Every standards citation in the regulator brief is specific.** Not "ISO 10218", but "ISO 10218-2:2011 clause 5.10.5". `<!-- needs-research -->` is acceptable where you do not know the specific clause; invention is not.

### Template fidelity

- The **product brief** must contain CAN bullets AND CANNOT bullets in roughly equal number (chapter 04 is explicit — CANNOTs protect the business).
- The **infra brief** must use latency distributions (p50 / p99 / p99.9), not single-number latencies.
- The **safety brief** must contain a non-empty, signed (by named placeholder names) residual-risk section.
- The **regulator brief** must sit on top of the mod-111 per-release packet (it is program-level framing, not a duplicate of the per-release packet). Stub the mod-111 packet; focus the regulator brief on the continuous-management story.
- The **executive brief** must be one page. One. Not a page and a half; one.

### Scenario realism

- The organisation + vertical + standard combination is realistic (e.g. "surgical robot under ISO 10218" is wrong; FDA RASD is the surgical path).
- The capability claims are plausible for the vertical.
- The residual-risk statement is specific and signable, not a handwave.

## Deliverable structure

See the file layout above. Each brief follows chapter 04's template structure exactly — the exercise is not asking for template innovation, it is asking for template application with internal consistency across audiences.

## Starter guidance

- **Start with the scenario file.** A one-page scenario description that fixes the organisation, fleet, release, standards, and the quarter's events. The briefs are much easier to write once this is pinned down.
- **Draft the product brief first.** The capability numbers are the anchor; everything downstream (executive, safety, infra, regulator) cites them. Writing product first forces you to pick numbers you can defend.
- **Write the executive brief last.** The one-page limit forces compression; compression is easier when the four other briefs already exist as the substance to compress from.
- **Use placeholders for missing specifics.** Named-person sign-offs can be `<<program-lead>>`, `<<FS-peer>>`, `<<AI-risk-engineer>>` — the point is that the slot exists and is marked as requiring a real name, not that you invent names.
- **Check cross-references as the last pass.** Open all five briefs; verify that every number cited in exec appears in product; every mitigation cited in safety appears in the register row; every ask in infra is consistent with the roadmap claims in exec.

## Acceptance criteria

- [ ] The five briefs exist as separate markdown files in a scratch directory.
- [ ] The `scenario.md` fixes the organisation, fleet, release, standards, and the quarter's events in one page.
- [ ] The **product brief** has roughly equal CAN and CANNOT bullets, every CAN cites an evaluation, and is in plain English a product team could quote.
- [ ] The **infra brief** uses latency distributions (not single-number latency), has a named capacity ask with a deadline, and names the peer-boundary hand-offs to at least three infra peers (ML-platform, performance, mlops, security).
- [ ] The **safety brief** has a non-empty, signed residual-risk section; every mitigation has an evidence citation (even if the path is a stub); the peer sign-offs section names the FS peer, `ai-risk-engineer`, and `ai-infra-security`.
- [ ] The **regulator brief** cites the correct per-vertical standards for the scenario (specific clauses or `<!-- needs-research -->`), frames the program-level NIST AI RMF structure on top of the per-release mod-111 packet (even if stubbed), and does not duplicate the per-release packet content.
- [ ] The **executive brief** is one page and only one page; every numeric claim traces to the product brief; the "ask" is specific and has a deadline.
- [ ] All five briefs are **internally consistent** — a reader going from exec → product → infra → safety → regulator finds the same numbers, the same release ID, the same residual-risk framing, the same standards in scope.

## Stretch goals

- **Do a *redline* pass as if a peer reviewer sent each brief back once.** Pick a plausible reviewer comment for each (chapter 04 names common failure modes), revise the brief, and keep the before / after in the deliverable. This rehearses the review loop chapter 06 teaches.
- **Author the diff from a hypothetical prior-quarter version** for the product + exec briefs (even if invented). A brief that lives on a cadence is diffable; the discipline of imagining the diff rehearses the cadence.
- **Compose with exercise-01** — use the exercise-01 roadmap as the source for the infra and executive briefs' projection claims. The briefs are much stronger when the roadmap already exists as the backing artefact.
- **Compose with exercise-04** — use an exercise-04 risk-register row as the source for the safety brief's mitigation / residual-risk citations. The two exercises interlock by design.
- **Walk the pack with a mock audience.** Find a product-adjacent friend and read them the product brief; a technical friend and read them the infra brief; and so on. Capture the questions that come back. Those questions are the next revision input.
