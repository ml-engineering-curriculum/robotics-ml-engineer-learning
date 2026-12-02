# exercise-05: Robotics-ML-Engineer Promotion Rubric Authoring

**Estimated effort:** 2 hours

## Objective

Author the **robotics-ML-engineer promotion rubric** for an organisation of your choice. The rubric covers levels 20 through 40 across the five chapter-06 dimensions (D1: embodied-AI stack depth; D2: deployment / safety; D3: program leadership; D4: mentoring + technical-bar; D5: boundary-awareness + peer engagement), and is paired with **one worked promotion-case packet** that cites the rubric row-by-row with artefact evidence.

The deliverable is a rubric the organisation adopts and a case packet that demonstrates the staff-altitude craft of writing a promotion case well. The exercise is the capstone of chapter 06.

## Prerequisites

- Chapter 06 (mentoring, design reviews, rubric structure, promotion-case craft).
- Chapter 07 (the boundary to the engineering-manager peer who co-authors promotion cases).
- Mod-101 chapter 01 (the ownership rule the rubric's D5 dimension cites).
- All of mod-102 through mod-111 at recognition depth — the rubric's D1 and D2 dimensions name specific capabilities, and the author needs to know what each module teaches to specify the rubric rows correctly.

## Problem statement

Two artefacts, both authored in a scratch directory:

### Part A — the rubric

`promotion-rubric-robotics-ml-engineer-<org>.md` — the organisation's rubric.

Structure (chapter 06):

- **Front matter** — scope (which family + ladder this rubric covers; this role is in the ML Engineering family), publication date, authors (staff engineer + engineering-manager peer, signed), revision cadence (annual default + off-cycle trigger).
- **Dimension × level table** — chapter 06 gives the structure. One row per dimension (D1-D5), one column per level (L20, L25, L30, L40; some organisations have L35 as a sub-step from L30 to L40 — include if your organisation uses it).
- **Per-dimension narrative** — one short section per dimension that gives the context, the signals the staff engineer looks for in a design review or in daily work, and the anti-signals (what *looks* like the next level but is not).
- **Evidence expectations** — for each level, the kinds of artefacts a promotion case for that level is expected to cite. For L20: a shipped training loop + a reproducible experiment. For L30: a shipped per-release safety case (mod-111 chapter 11), a chapter-04 brief authored, a design review chaired. For L40: a roadmap authored and defended (chapter 02), a mentee developed to the next level (chapter 06 D4-L40), a chapter-05 portfolio-register-level artefact owned.
- **The L40 "has developed at least one engineer to the next level" criterion** — called out explicitly, as chapter 06 is explicit about this being the distinguishing bar.
- **Interaction with the engineering-manager rubric** — one paragraph that names the paired rubric on the manager side (chapter 07 boundary); the technical rubric and the manager-track rubric are additive, not exclusive.
- **Common anti-patterns** — a short section naming the common failure modes chapter 06 describes (lecture-review chairs; low-effort cases; "no L30 grown to L40 in two years") as explicit anti-signals.

### Part B — the worked promotion case

`promotion-case-example-<engineer>.md` — one worked case for a fictional engineer. Pick:

- **An engineer's name** — a fictional name (`<<engineer-A>>`).
- **A level transition** — L30 → L40, or L25 → L30; both are good, L30 → L40 is harder and more useful.
- **A plausible 12-month arc** — what the engineer did this year, which artefacts they produced, who they worked with.

The case follows chapter 06's structure:

1. **One-paragraph recommendation** (explicit; names the level transition and effective date).
2. **Rubric-row-by-rubric-row evidence** — for each of D1-D5, where the engineer is today (cite the engineer's artefacts), where the rubric's next-level threshold is, and the gap if any.
3. **Representative artefacts** — 3-5 links (stubs are fine) to artefacts the engineer authored.
4. **Peer testimonials** — 2-3 quotes from peer-track leads (CV peer, fine-tuning peer, infra peer), each 2-3 sentences.
5. **Growth trajectory** — past 12 months + the next 12 months.
6. **Concerns, explicitly named** — chapter 06 is clear that a case with no concerns is less credible than one that names and addresses concerns.

## Requirements

### For the rubric

- **The rubric covers L20 through L40 inclusive** for all five dimensions. Empty cells are not acceptable — if a dimension does not apply at a level, write `n/a — this dimension is owned by <peer track> at this level` with a specific peer-track citation (the level-25 peer tracks are `training-pipeline-engineer`, `ai-risk-engineer`, `ai-infra-mlops`; the level-30 peer tracks include `fine-tuning-engineer`, `model-evaluation-engineer`, `ai-eval-engineer`, `nlp-engineer`, `ai-infra-performance`, `ai-infra-ml-platform`).
- **Every cell cites a specific capability or artefact.** "Can mentor" is not a cell; "chairs design reviews for L20-L25 engineers inside their project; co-authors promotion cases at the L20 → L25 transition" is.
- **The D4 L40 row explicitly includes "has developed at least one engineer to the next level"** (chapter 06).
- **The D5 rows cite specific peer tracks** (mod-101 chapter 01 names them); the rubric is an application of the deferral contract.
- **Signed at the front** by placeholder names for the staff engineer and the engineering-manager peer; the rubric is a co-authored artefact.

### For the promotion case

- **Every rubric-row claim cites an artefact** (stubs are acceptable; a path to `safety-brief-humanoid-v2.1.md` is fine even if the file is imagined).
- **Peer testimonials name real peer tracks** (`computer-vision-engineer`, `fine-tuning-engineer`, `ai-infra-performance`, etc.), with plausible engineer-level placeholders.
- **At least one concern is named** explicitly, with a specific plan to close it.
- **Length is under four pages.** A longer case is not a better case.

## Deliverable structure

```
exercise-05-promotion-rubric/
├── promotion-rubric-robotics-ml-engineer-<org>.md
└── promotion-case-example-<engineer>.md
```

## Starter guidance

- **Draft the dimension × level table first**, then write the per-dimension narrative that explains it. The table is the artefact the engineer and their manager will re-read; the narrative is what the first-time reader learns from.
- **Pick an organisation whose level ladder you can defend** — even if imagined. "Levels L20, L25, L30, L40 with L35 as a sub-step" is a common shape; "levels Jr / Mid / Sr / Staff" with your own mapping to L20-L40 is also fine, so long as the mapping is explicit.
- **The rubric and the case are tightly coupled.** If the rubric row at D3 L30 says "owns one release's cross-audience brief for the fleet", the case must cite a specific release's brief. If it does not, the rubric row is aspirational and the case is weak.
- **Write at least one anti-signal per dimension.** Chapter 06 is explicit — a staff-altitude signal is *not* "chairs more meetings"; a mentoring-at-L40 signal is *not* "has mentored many engineers" (quantity is not altitude). Anti-signals sharpen the rubric.
- **The engineering-manager side is a paragraph, not a full rubric.** Chapter 07 names the paired rubric on the manager side; you are not authoring it in this exercise, but you are naming the interface.

## Acceptance criteria

- [ ] The rubric covers L20 / L25 / L30 / L40 (plus L35 if your organisation uses it) × D1-D5 inclusive. Every cell has content or an explicit `n/a with peer-track citation`.
- [ ] Every cell cites a specific capability or artefact, not an abstract trait.
- [ ] D4 L40 explicitly names the "has developed at least one engineer to the next level" criterion.
- [ ] D5 rows cite specific peer tracks from mod-101 chapter 01 / CURRICULUM.md.
- [ ] Per-dimension narrative includes at least one anti-signal per dimension.
- [ ] The rubric names the paired engineering-manager rubric (chapter 07 boundary) in one paragraph.
- [ ] The worked promotion case recommends a specific level transition with an effective date.
- [ ] The case covers every rubric dimension D1-D5 with cited artefacts.
- [ ] The case includes 2-3 peer testimonials from named peer tracks.
- [ ] The case names at least one concern with a specific plan to close.
- [ ] Both artefacts are under their chapter-06 length targets (rubric under 10 pages, case under 4 pages).

## Stretch goals

- **Design the promotion-committee interaction.** Chapter 06 names the committee as the audience of the written case; sketch a one-page "committee reading guide" that tells the committee how to read the robotics-ML rubric specifically (what the case should emphasise, what questions to ask).
- **Author the "no-promotion" case for the same engineer** — the written feedback for the engineer who was *not* ready this cycle. Chapter 06 is implicit about this but it matters as much as the positive case: the engineer deserves evidence-cited, rubric-row-by-rubric-row feedback on where they are today and what the next cycle requires.
- **Compose with exercise-01's roadmap, exercise-03's briefing pack, exercise-04's register.** A case for an L30 → L40 promotion is strongest when the mentee's artefacts include a draft of exercise-01 (the roadmap), exercise-03 (the briefing pack), and exercise-04 (the register) — all of them signalling the staff-altitude disciplines this track teaches. Link to those exercise outputs as the case's evidence set.
- **Pair-author the rubric** with a peer (even informally — a friend who is at level 30 or 40 in another organisation). The second voice is the chapter-06 co-authoring pattern. Capture their diff in the deliverable.
- **Walk the rubric with a real engineering manager** if one is available to you. Their perspective on the paired manager-side rubric is the chapter-07 boundary made concrete.
