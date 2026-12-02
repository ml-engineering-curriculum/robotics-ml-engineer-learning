# The IL-Recipe Standard and the Staff-Level Hand-Off

## Motivation

Chapters 01–08 delivered the pieces: a decision rubric (ch 01), the recipes themselves (ch 02–05), the demonstration-collection program (ch 06), the dataset-versioning convention (ch 07), the visual-encoder decision grid (ch 08). At staff altitude, an engineer does not ship any single one of these in isolation. They ship **the standard** — the one-document version of all of this that every team in the organisation reads, cites, and deviates from only after design review. And they ship **the hand-off** — the one-page contract that pins where the robotics-ML engineer's IL work stops and the `fine-tuning-engineer` peer's deep post-training work begins.

This chapter writes both artefacts.

## Learning objectives

- Author the **IL-recipe standard** as a single living document that composes chapters 02–08 into a per-task-family decision the organisation adopts.
- Defend the standard's **ACT vs Diffusion Policy vs hybrid vs scaled-IL** choice per task family in front of peer-level and principal-level reviewers.
- Author the **hand-off contract to `fine-tuning-engineer`** (peer, level 30) — what the IL head looks like at hand-off, what the peer consumes, what the version-pin convention is, and which post-training recipes they own.
- Pin **mod-108's VLA hand-off** — when the recipe shifts from "scale ALOHA-family IL" to "fine-tune a VLA", and what the two documents share.
- Describe the **evolution cadence** — how the standard is updated, who signs off, and how deviations are tracked.

## The IL-recipe standard, as a template

The standard is a single document (`docs/il-recipe-standard-vX.md` in the organisation's shared docs repo). It is version-controlled; every change is a reviewed commit; every policy promotion (dev → staging → prod) cites the standard version it was trained under.

### Template

```markdown
# Robotics IL Recipe Standard — v<n>

**Authored by:** <staff robotics-ML engineer>
**Last review:** <date>
**Next review:** <date>
**Approval chain:** <peer robotics-ML engineers> + <CV-peer> + <fine-tuning-engineer peer>

---

## 1. Scope

This standard governs the imitation-learning recipe applied to every real-robot
deployment in <org>. It does not cover RL (mod-107), VLA fine-tune (mod-108),
or long-horizon manipulation program (mod-109); those are governed by their
own standards and cite this one as upstream.

## 2. Decision rubric

<Reproduce the chapter-01 rubric, specialised to the team's task families.>

| Task family | First-choice recipe | Chapter |
|---|---|---|
| Single-arm visuomotor, <demo-budget regime> | Diffusion Policy | ch 04 |
| Bimanual fixed-base | ACT + ALOHA | ch 03 |
| Mobile bimanual | Mobile ALOHA | ch 05 |
| Bimanual dexterous, 10 000+ demos | ALOHA Unleashed | ch 05 |
| Contact-rich (insertion, screwing) | ACT or Diffusion-Policy base + residual RL | ch 09 |
| Multi-task cross-embodiment, 100 000+ demos | VLA fine-tune (mod-108) | — |

<One paragraph of rationale per row explaining the team-specific trade-off.>

## 3. Required artefacts per recipe

- **Dataset release** conforming to the LeRobot schema (chapter 07), with:
  - Datasheet filled in (Gebru et al. + robotics-ML extensions).
  - SLO-pass report.
  - IOA report (threshold defined in section 7).
- **Visual encoder choice** from the robotics-IL encoder grid (chapter 08),
  co-signed with the CV peer.
- **Training config hash** committed; CI blocks branch-pointer dataset revisions.
- **W&B / MLflow run** tagging all provenance keys (chapter 07).

## 4. Hyperparameter defaults per recipe

<One table per recipe (ACT, Diffusion Policy, Mobile ALOHA, ALOHA Unleashed).>

<Values reproduced from chapters 03–05 as the team's starting point.>

## 5. Evaluation

Every policy passes the sim-to-real eval contract from mod-105 chapter 07.
The IL-specific additions this standard requires:

- Report success rate on the **operator-stratified** eval set: 3+ initial conditions
  that *each operator* contributed demos for, compared against 3+ initial conditions
  that *only one operator* contributed. Drop > 10 pp between the two → the IOA
  stratification caught an overfit to a specific operator; iterate the collection.
- Report success rate on the **failure-mode-catalogue** eval set: one episode per
  active catalogue entry (chapter 06). Catalogue-entry regressions block promotion.

## 6. Hand-off to the `fine-tuning-engineer` peer

<Chapter 09 section 3 below, verbatim.>

## 7. Thresholds the standard defends by number

- **IOA**: ≥ 0.75 replicated-trajectory DTW-IOA on the standardised initial-condition
  set; ≥ 0.6 Fleiss' κ on categorical decision labels.
- **Rig-SLO**: observation latency ≤ 50 ms, timestamp alignment ≤ 20 ms, inter-clock
  skew ≤ 1 ms.
- **Gen-gap** (cites mod-105 ch 07): regime-2 − regime-3 ≤ 15 pp on a healthy policy.
- **Perturbation acceptable drop** (cites mod-105 ch 07): ≤ 10 pp per axis for axes
  the DR + encoder cover.

## 8. Deviation process

- Any deviation from the standard requires a design-review document
  committed alongside the training config.
- Deviations persistently applied → the standard is updated; a deviation is not
  a shortcut around a review.

## 9. Change log

<Date-sorted list of what entered / left the standard.>
```

The template is the staff-level deliverable the engineer defends at reviews, hands to new hires, and cites when onboarding a new peer team.

## Defending the recipe choice per task family

The "ACT vs Diffusion Policy vs hybrid vs scaled-IL" choice is not an abstract debate; reviewers will push on it. The arguments the staff engineer should be ready with:

### "Why ACT, not Diffusion Policy, for bimanual?"

- At the 50–500 demo regime, Diffusion Policy is **not** strictly better than ACT (Chi et al. IJRR 2024 Push-T is single-arm; ALOHA paper is not reliably beaten by diffusion heads at the bimanual demo scale).
- ACT's inference is simpler and faster at a 50 Hz control loop.
- ACT's CVAE head is enough multimodality for ALOHA tasks under 500 demos.
- *Caveat:* at the 10 000+ demo regime (ALOHA Unleashed), the diffusion head replaces the CVAE. The recipe transitions explicitly.

### "Why Diffusion Policy, not ACT, for single-arm dexterous?"

- Strongly multi-modal action distributions (Push-T, Franka Kitchen) favour the diffusion head.
- Receding-horizon control at `T_a = 8` fits a 10–20 Hz control loop with DDIM-10 inference.
- ACT's 100-step chunk is too long for single-arm dexterous tasks where observation state changes fast.

### "Why hybrid BC + residual RL, not pure IL, for contact-rich?"

- Contact-rich (insertion, screwing) tasks have force-level feedback the camera cannot see.
- Pure IL (even with F/T observations) tends to miss the final precision needed for the contact phase.
- The Johannink et al. (ICRA 2019) recipe — BC base + small residual network trained with on-robot RL — is the production pattern.
- The residual is bounded in magnitude (safety requirement from mod-111) so the base policy is the floor behaviour.

### "Why not go straight to a VLA fine-tune?"

- VLAs (mod-108) are expensive to fine-tune and shift the engineering weight from IL-recipe to prompt / instruction engineering.
- At < 100 k demos per task, a well-trained single-task IL head beats a fine-tuned VLA on that task (OpenVLA, RT-2, π0 papers' per-task ablations).
- The crossover is around 100 k demos + multi-task or cross-embodiment coverage — exactly when the IL head's data budget outgrows a single policy.
- The VLA is the right tool for the **multi-task, cross-embodiment, language-conditioned generalist** case; per-task deployments still favour IL.

### "Why is the encoder grid co-authored with the CV peer?"

- The CV peer owns the organisation's backbone portfolio (chapter 08). They have the eval infra that keeps the portfolio current.
- The robotics-ML engineer owns the robotics-specific decision grid. They have the robotics eval harness that keeps the grid current.
- Splitting the work prevents two teams from maintaining two subtly-different portfolios. Joint sign-off is cheaper than divergence.

## The hand-off to `fine-tuning-engineer` (peer, level 30)

This is the single most-under-written artefact in most organisations' robotics stacks. Writing it explicitly is the staff-level deliverable.

### Who owns what

```
                     +--------------------------------+
                     | Robotics-ML engineer (level 40)|
                     | (this module)                  |
                     |                                |
                     | - decision rubric               |
                     | - recipes (ACT, DP, Mobile,    |
                     |   Unleashed, hybrid)           |
                     | - teleop + demo program         |
                     | - dataset versioning            |
                     | - encoder grid (co-auth CV)     |
                     | - IL-recipe standard            |
                     +---------------+----------------+
                                     |
                                     v
                     +--------------------------------+
                     | Pre-trained IL policy head      |
                     | + dataset identity              |
                     | + provenance keys               |
                     | + Datasheet                     |
                     +---------------+----------------+
                                     |
                                     v
                     +--------------------------------+
                     | Fine-tuning engineer (level 30) |
                     | (peer track)                   |
                     |                                |
                     | - RLHF on preference pairs      |
                     | - DPO                           |
                     | - large-scale PEFT (LoRA /      |
                     |   QLoRA / IA3) of IL heads      |
                     | - alignment eval (not perf eval)|
                     +--------------------------------+
```

The hand-off is **the pre-trained IL policy head and the dataset identity**. The `fine-tuning-engineer` takes it from there — their deliverable is an aligned, efficiently-adapted, post-trained version of the head.

### The hand-off contract

A one-page document that pins:

1. **Scope.** "IL-head pre-training ends at <hash>; `fine-tuning-engineer` owns post-training."
2. **Interface.** The pre-trained head is published as a HuggingFace Hub model with a pinned revision; its signature is `obs → action-chunk`.
3. **Shared provenance.** Both roles tag the same eight+seven provenance keys on their runs; the post-training run cites the pre-training run.
4. **Dataset reuse.** The preference-pair dataset used for RLHF / DPO is constructed by the `fine-tuning-engineer` from the same adjudicated demonstration corpus the IL head was trained on, plus failure-mode-catalogue-driven targeted collections. The adjudication conventions from chapter 06 apply.
5. **Evaluation.** The post-trained head is evaluated against the mod-105 ch 07 transfer-eval contract. Chapter 09's operator-stratified eval and failure-mode-catalogue eval still apply.
6. **Rollback.** If a post-trained head regresses on an IL-regime task, the deployment rolls back to the pre-trained head. Rollback is one command.

### What the `fine-tuning-engineer` peer actually ships

Named recipes they own; the IL engineer does **not** re-author these:

- **RLHF on preference pairs** — pairwise preferences between policy rollouts, a reward-model, PPO-style fine-tune. Reference: Christiano et al., NeurIPS 2017; the text-RLHF pipeline adapted to robotics action chunks.
- **DPO (Direct Preference Optimisation)** — skip the reward-model; fine-tune directly on preferences. Reference: Rafailov et al., NeurIPS 2023.
- **Large-scale PEFT** — LoRA / QLoRA / IA3 adapters on the IL head and the visual encoder. Reference: Hu et al., ICLR 2022 (LoRA); Dettmers et al., NeurIPS 2023 (QLoRA).
- **Preference-data collection** — the preference-pair annotation program; orthogonal to the demonstration-collection program but shares the operator pool.

The IL engineer's responsibility is to make the **pre-trained head portable** (chapter 07's provenance) and to **not do their peer's job** — not to train DPO heads themselves, not to run RLHF on robot rollouts; the recipe for that is the peer's deliverable.

### What crosses the boundary

- **Failure-mode-catalogue entries** inform both demonstration collection (chapter 06) and preference-data collection (peer's work).
- **The visual encoder** is used by both roles; the encoder grid (chapter 08) is co-authored and governs both.
- **The eval contract** (mod-105 ch 07) is shared.
- **The sign-off chain** (chapter 05) adds the fine-tuning engineer as a required signer when their post-training is in the critical path.

## The mod-108 hand-off — scaling to VLA

Chapter 05's demo-budget × recipe matrix identified the 100 000+ regime as the transition from "scale ALOHA-family IL" to "fine-tune a VLA." Mod-108 picks up the VLA fine-tune; this module hands off the following inputs:

1. **The decision rubric from chapter 01**, adapted for the "which backbone and which IL head?" sub-question.
2. **The LeRobot-compatible dataset** (chapter 07) — VLAs consume the same schema.
3. **The failure-mode catalogue** (chapter 06) — informs targeted VLA fine-tune data collection.
4. **The encoder grid** (chapter 08) — the encoder choice feeds the VLA backbone choice.
5. **The IL-recipe standard** (this chapter) — mod-108 adds a VLA section instead of re-authoring the whole standard.

Mod-108 and this module share versioning: the IL-recipe standard and the VLA standard are **two sections of the same document**, not two documents.

## Evolution cadence

The standard is a living document. Its cadence matters:

- **Per-promotion.** Every policy promotion (dev → staging → prod) cites the standard version it was trained under. A pending standard update does not retroactively apply.
- **Quarterly.** The standard is reviewed quarterly by the authoring engineer and the approval chain. Deviations accumulated during the quarter are either promoted to the standard or marked as justified exceptions.
- **On deviation.** A deviation that occurs more than three times → promoted to the standard or corrected at source.
- **On external change.** A new published recipe that supersedes a current choice (e.g. a new scaled-IL paper with a materially better head) is reviewed within one quarter and either enters the standard or is marked as "evaluated; not adopted because X."

Mod-112's program-leadership chapter picks up the organisational-cadence side of this; chapter 09 writes the per-standard mechanics.

## Common failure modes of the standard itself

- **"The standard says ACT but the team uses Diffusion Policy everywhere anyway."** The standard was written in 2023 and has not been reviewed. Fix: quarterly review; the deviation count should have promoted the choice to the default.
- **"The standard is too specific; teams on new task families cannot find themselves in it."** Overfitting to the task families existing at authoring time. Fix: section 2's rubric must be *general*, with examples pointing to the concrete recipe per common task family.
- **"The hand-off contract is a dead letter; the `fine-tuning-engineer` peer never sees the pre-trained head."** Social failure, not technical. Fix: the standard's approval chain requires the peer's sign-off; the peer attends the quarterly review.
- **"The standard is a 100-page PDF nobody reads."** Keep it to one page per section and under 20 pages total. Link out to the chapters for depth.

## Summary

- The **IL-recipe standard** is a single, versioned, co-signed document that composes chapters 02–08 into a per-task-family decision the organisation adopts. It is the staff-level deliverable.
- The standard defends **ACT, Diffusion Policy, Mobile ALOHA, ALOHA Unleashed, and hybrid BC + residual RL** per task family; the rationales are specific enough to survive a peer review.
- The **hand-off to the `fine-tuning-engineer` peer** (level 30) is a one-page contract that pins who owns what. The IL engineer stops at a pre-trained IL head with full provenance; the peer owns **RLHF, DPO, and large-scale PEFT**. The IL engineer does not run those recipes themselves.
- The **mod-108 hand-off** adds a VLA section to the same standard, consuming the same decision rubric, dataset schema, failure-mode catalogue, and encoder grid.
- The standard's **evolution cadence** — per-promotion, quarterly, on-deviation, on-external-change — keeps the document current without letting it drift silently.

This chapter closes mod-106. The remaining module artefacts — exercises, labs, quizzes, resources — give the reader the hands-on practice to internalise what the standard asks for.
