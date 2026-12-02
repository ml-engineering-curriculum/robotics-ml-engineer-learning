# exercise-08: IL-Recipe Standard Authoring

**Estimated effort:** 3 hours

## Objective

Produce the **staff-level IL-recipe standard** for a fictional (or real) organisation — the one-document version of chapters 01–08 — and the **hand-off contract** to the `fine-tuning-engineer` peer (level 30). Conduct a *mock design review* with yourself (or a teammate) as the skeptical reviewer and iterate the standard until it survives three pointed critiques.

The exercise is the capstone artefact of the module. Every earlier exercise produced a piece of evidence; this one composes them into the standard the organisation defends.

## Prerequisites

- Chapters 01 through 09 of this module (mandatory).
- Completed exercises 01–07; you will cite your own numbers and your own datasets.
- A git repo you can commit the standard and the hand-off contract to.
- One peer (teammate, mentor, or an LLM-simulated reviewer) willing to run the mock design review.
- No specific compute required.

## Problem statement

### Part A — Author the IL-recipe standard

1. Produce `docs/il-recipe-standard-v1.md` following the chapter-09 template:
   - **Section 1 — Scope.** What this standard governs; what it does not.
   - **Section 2 — Decision rubric.** The task-family-to-recipe table, specialised to the three to five task families the organisation ships.
   - **Section 3 — Required artefacts per recipe.** Datasheet, SLO/IOA reports, visual-encoder co-signature, provenance-key list.
   - **Section 4 — Hyperparameter defaults per recipe.** One table per recipe (ACT, Diffusion Policy, Mobile ALOHA, ALOHA Unleashed, hybrid BC + residual RL). Cite your exercise-02/03/04 defaults where you have numbers.
   - **Section 5 — Evaluation.** Operator-stratified eval + failure-mode-catalogue eval on top of the mod-105 ch 07 contract.
   - **Section 6 — Hand-off to `fine-tuning-engineer`.** (Section 6 of this exercise fills this in.)
   - **Section 7 — Thresholds defended by number.** IOA, rig-SLO, gen-gap, perturbation.
   - **Section 8 — Deviation process.** How a team deviates; how deviations become standard changes.
   - **Section 9 — Change log.**
2. Every per-recipe hyperparameter table must carry a one-sentence *rationale* for the choice. "Because the paper said so" is not enough; the rationale should reference the task families in section 2.

### Part B — Author the hand-off contract

3. Produce `docs/fine-tuning-engineer-handoff-v1.md` following the chapter-09 contract template:
   - Scope boundary.
   - Interface (pre-trained head's signature, provenance).
   - Shared provenance keys.
   - Dataset reuse rules.
   - Evaluation (which eval contract applies).
   - Rollback (one-command rollback is required).
4. Explicitly name the recipes the peer owns: **RLHF on preferences, DPO, LoRA / QLoRA / IA3 PEFT.** The standard author does not run those recipes themselves.

### Part C — Co-signature with the CV peer

5. Produce `docs/robotics-il-visual-encoder-standard-v1.md` (the chapter-08 co-authored artefact):
   - Portfolio list (DINOv2 / SigLIP / R3M / VIP / Voltron / MVP).
   - Decision grid specialised to the organisation's task families.
   - Entry-into-grid criteria.
   - Change log.
6. Identify a CV peer (teammate, mentor, or sim-peer); obtain a sign-off commit (or document that you have taken the CV-peer role for the exercise).

### Part D — The mock design review

7. Recruit a reviewer — a teammate, mentor, or an LLM playing a "senior staff robotics-ML engineer at a peer org" role.
8. Walk the reviewer through the standard. Capture at least **three pointed critiques**:
   - One on the decision rubric (e.g. "your Diffusion Policy threshold is too aggressive for a 500-demo regime").
   - One on the hyperparameter defaults (e.g. "why `kl_weight = 10` and not `β-schedule`?").
   - One on the hand-off contract (e.g. "how is a regression on an IL-regime task detected before deployment?").
9. For each critique, decide: adopt, defer, or reject. Document the decision in the standard's change log.
10. Produce `review_notes.md` with the three critiques, decisions, and the reasoning.

### Part E — Report

11. Produce `REPORT.md`:
    - Links to the three standard documents (IL recipe, hand-off, visual-encoder co-signature).
    - The reviewer's identity (or acknowledgement that it was LLM-simulated).
    - The three critiques and the decisions.
    - Evidence from your earlier exercises that supports the standard's per-recipe defaults (one citation per recipe to one of your W&B runs).
    - One-paragraph discussion of the single biggest trade-off the standard forces (e.g. "the standard picks ACT for 50–500-demo bimanual and Diffusion Policy for single-arm — but a bimanual single-arm team that wants multimodality is caught in the middle. How does the standard handle that?").

## Requirements

- `docs/il-recipe-standard-v1.md` filled in (all 9 sections).
- `docs/fine-tuning-engineer-handoff-v1.md` committed; the `fine-tuning-engineer` scope is explicit and distinct from the IL engineer's scope.
- `docs/robotics-il-visual-encoder-standard-v1.md` co-signed (or the author acknowledges taking both roles).
- `review_notes.md` with three critiques and the decision + reasoning for each.
- `REPORT.md` with every element above.

## Starter guidance

- The point of this exercise is *not* to produce a paper-length document — it is to produce a document a real peer-level engineer can read in 20 minutes and defend against. Keep each section tight.
- Where you do not have real numbers, cite your own exercises (exercise-02 for ACT, exercise-03 for Diffusion Policy, exercise-04 for scaled-IL, exercise-05/06/07 for data / Datasheets). The standard gains defensibility by citing experiments you have run.
- The reviewer's job is to push back; the author's job is to decide. Documenting a *rejected* critique with reasoning is as valuable as adopting one.
- A common pitfall: writing the standard as if the organisation already ships every recipe. Be honest about the task families you *do not* ship; mark them as "future" rather than papering over.
- The hand-off contract is the hardest section. If the `fine-tuning-engineer` peer's scope is vague, future deployments will have blame gaps. Be specific.

## Acceptance criteria

- [ ] Three standard documents committed and cross-linked.
- [ ] Each per-recipe hyperparameter table carries a rationale.
- [ ] `review_notes.md` with three critiques + decisions.
- [ ] `REPORT.md` with evidence citations back to exercises 02–07.
- [ ] Hand-off contract explicitly names the `fine-tuning-engineer` peer's recipes (RLHF, DPO, PEFT) as *out of IL-recipe-standard scope*.

## Stretch goals

- **Multi-team roll-out plan.** The standard exists; who reads it, when, and how? Produce a one-page roll-out plan: training material, quarterly review cadence (mod-112 preview), onboarding checklist for new engineers.
- **Standard-change CI.** Write a GitHub Action that lints every PR against the standard (e.g. training configs must pin a dataset revision; they must reference a policy class in the decision rubric; they must cite the encoder from the portfolio). Enforce at least two gates.
- **Mock mod-108 VLA extension.** Write a supplementary section to the standard covering the VLA regime (when to switch from "scale IL" to "fine-tune a VLA"; consumed by mod-108). Keep it to one page; mod-108 fills it out in depth.
- **Deviation-log audit.** Simulate a quarter's worth of deviations (write 5 fictional deviations); apply the chapter-09 deviation process to each; decide which become standard changes, which are documented exceptions.
- **Peer-standard comparison.** Pick a public robotics-ML recipe document (e.g. the LeRobot defaults, or an open lab's internal standard if available); compare against your standard; document the three biggest differences and defend yours.
