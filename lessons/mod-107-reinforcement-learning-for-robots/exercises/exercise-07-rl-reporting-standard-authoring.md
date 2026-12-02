# exercise-07: RL Reporting-Standard Authoring

**Estimated effort:** 2 hours

## Objective

Author the organisation's **RL reporting standard** — a single living document that every published RL result in the organisation adopts — and defend it at a (simulated) design review. The deliverable is the document itself plus a review-response sheet.

This exercise targets the staff-level output of the module. It is the one piece of work a peer-level engineer can escalate to a staff engineer and receive back as a shareable artefact.

## Prerequisites

- Chapters 01, 03, 05, 06, 07, 08, 09 of this module (mandatory).
- A working knowledge of the benchmark portfolio from exercises 05 and 06 (recommended, not required).
- Access to `rliable`'s documentation and example notebooks.
- A code editor and a Markdown preview. (No GPU required for this exercise.)

## Problem statement

### Part A — Author the standard

Produce `rl-reporting-standard-v1.md` using chapter 09's template as the scaffold. Each section must be filled with **specific values**, not placeholders:

1. **Scope.** Which RL work in the organisation does this govern? Cite the chapter-01 rubric; name the explicit exclusions (mod-106 IL program; mod-108 VLA post-training; mod-110 locomotion-specialised standard; mod-111 safety-case).
2. **Decision rubric.** Reproduce chapter 01's rubric specialised to a *made-up* team with **three task families** you invent (document them): e.g. "mobile base + 7-DoF arm manipulation", "quadruped locomotion in known terrains", "bimanual dexterous (single-rig)". For each, name the first-choice recipe with a rationale.
3. **Required artefacts per run.** The chapter-09 section 3 list, with the make-believe team's specifics.
4. **Hyperparameter defaults per recipe.** One table per recipe (PPO / SAC / TD3 / IQL / DreamerV3), sourced from chapters 03, 05, 06.
5. **Evaluation and reporting.** The chapter-08 reporting template, verbatim.
6. **Peer hand-offs.** Short summaries of the `training-pipeline-engineer` and `model-evaluation-engineer` hand-off contracts; link to the respective contracts (you author one of them in exercise-08).
7. **Provenance keys every run tags.** Chapter 09 section 7's list, specialised to your make-believe team's tooling (W&B vs MLflow; HF Hub vs local model registry).
8. **Thresholds the standard defends by number.** Chapter 09 section 8's thresholds.
9. **Deviation process.**
10. **Change log.** Initial entry.

### Part B — Author the reporting template

Produce `rl-run-report-template.md` — chapter 08's one-page template, extracted as a copy-paste starting point for every new RL result the team produces. The template is referenced from the standard's section 5.

### Part C — Draft a review response

Simulate four design-review pushbacks and write your response (in `review-responses.md`):

1. **Peer:** "The standard mandates 5 seeds. Our benchmark budget only allows 3. Can we deviate?"
2. **Principal engineer:** "Why is IQL the offline-RL default, not CQL? Last quarter's paper shows CQL leading on three D4RL splits."
3. **Safety-focused staff:** "DreamerV3 is a black box. How does the standard support a mod-111-grade safety case?"
4. **Platform engineer** (`training-pipeline-engineer`): "The provenance keys list includes `dr_config_hash`. How is that produced, and what happens to it if the DR config changes mid-run?"

For each: a 3–5 sentence response citing specific standard sections, chapter references, or thresholds. The responses are the test that you actually understand your own document.

### Part D — Author the gap analysis

In `gaps.md`, enumerate **five known gaps** in your version-1 standard. For each, state:

- What is missing.
- Why it is a gap (what breaks if you ship without it).
- Who in the organisation would resolve it (role / peer).
- Target quarter to close the gap.

Examples of possible gaps: multi-agent RL not yet in the catalogue; safety-case integration not explicit; ML-platform contract pending from exercise-08; cross-embodiment transfer protocol absent.

## Requirements

- `rl-reporting-standard-v1.md` follows chapter 09's template exactly; every section has **specific** content, not placeholders.
- `rl-run-report-template.md` is the one-page chapter-08 template, extracted.
- `review-responses.md` has 4 review pushbacks with 3–5 sentence responses each.
- `gaps.md` has 5 gaps, each with the four fields above.
- All four documents link to each other and to the chapter references.
- No invented facts or citations — references must be to the chapters of this module, the standards they cite, or real published papers.

## Starter guidance

- The chapter-09 template is a skeleton; your job is to fill it with **a specific team's plausible details**. Make up the team's task families; do not use the generic "robotics manipulation" that any team could claim.
- The three task families should justify different recipe choices (one locomotion → PPO; one manipulation → SAC or IL + residual-RL; one offline-pretrained + fine-tune → IQL + AWAC).
- Review responses are judged on **specificity**: citing "chapter 05 section 3's conservatism / pessimism / exploration trade-off" is better than "because the chapter says so."
- The gap analysis is **not** a sign of a bad standard; it is a sign of a *maintainable* one. Overclaiming completeness is the failure mode.
- **Common pitfall:** writing the standard as a copy of the chapter 09 template without specialisation. The template is a scaffold; your output is specialised.
- Another pitfall: writing the review responses defensively. The standard is a living document; a good response may be "the peer is right; we will revise in v2 as follows..."

## Acceptance criteria

- [ ] `rl-reporting-standard-v1.md` follows chapter 09's template with specific team-contextualised content.
- [ ] `rl-run-report-template.md` is the one-page chapter-08 template, extracted.
- [ ] `review-responses.md` has 4 responses, each citing specific sections / chapters / thresholds.
- [ ] `gaps.md` has 5 gaps with the four required fields.
- [ ] The documents cross-reference one another.
- [ ] No invented citations — references trace back to module chapters or real published papers.

## Stretch goals

- **CI-integration spec.** Write a short CI job description that, given a new RL training run's W&B URL, verifies the standard's provenance keys are populated and blocks promotion if not.
- **Standard v2 draft.** Pick one of the five gaps; author a v2 section that closes it.
- **Inter-team adoption plan.** Propose how the standard rolls out across two make-believe teams; what the gating is; how deviations are tracked.
- **Reporting-template tooling.** Write a small Python script that, given a W&B run ID, pre-fills the chapter-08 reporting template with the run's metadata.
- **Peer sign-off chain.** Enumerate the specific roles and approval order for a v1 → v2 transition; make it concrete (name the roles, not "a peer").
- **Cross-standard harmonisation.** Identify three overlaps between the mod-106 IL-recipe standard and your RL standard (chapter 09 names "mod-110 shares a section" — specify three other overlaps and how they are reconciled).
