# Manipulation Benchmarks — ManiSkill, RoboSuite, LIBERO, COLOSSEUM, and Generalisation-Gap Reporting

## Motivation

Chapters 02–06 trained the engineer on *which recipe to pick* and *how to compose it*. This chapter writes the standard the organisation uses to **gate promotion**: the benchmark portfolio that any manipulation policy must pass before deployment, and the **generalisation-gap reporting discipline** that keeps a single leaderboard number from misleading a deployment decision.

Four benchmarks define the 2024–2026 open manipulation evaluation landscape:

- **ManiSkill** (UCSD, SAPIEN-based) — the generalist-manipulation benchmark covering 20+ task families from pick-and-place through dexterous and mobile manipulation.
- **RoboSuite** (Stanford / UT Austin, MuJoCo-based) — the long-standing manipulation benchmark + MimicGen for scalable demonstration generation.
- **LIBERO** (UT Austin / LF-AI, LIFELONG robot learning benchmark) — the **continual / lifelong** manipulation benchmark, with four task suites specifically designed to test forgetting and transfer.
- **COLOSSEUM** (UC Berkeley / RLBench) — the **perturbation-robustness** benchmark, systematically varying 14 perturbation axes (object pose, colour, lighting, distractor, background, camera noise, etc.) on top of RLBench tasks.

A policy that "scores 85 on ManiSkill" means nothing without the rest: what's the LIBERO continual-task forgetting rate? What's the COLOSSEUM score drop under the lighting-perturbation axis? What's the delta between simulated and real evaluation on the actual deployment? This chapter writes the four-benchmark portfolio, the reporting template, the generalisation-gap discipline the mod-107 RL program established and this chapter extends, and the staff-level gate every manipulation policy passes.

## Learning objectives

- Describe each of the **four benchmarks** — ManiSkill, RoboSuite, LIBERO, COLOSSEUM — at engineer depth: task families covered, evaluation protocol, canonical metrics.
- Pick the **benchmark subset** appropriate to a deployment surface.
- State the **generalisation-gap reporting** convention — in-distribution vs held-out vs perturbed vs real-world, with the gap measured and reported, not hidden.
- Reuse the **mod-107 statistical-reporting discipline** (Wilson / Clopper-Pearson CIs, IQM, stratified bootstrap) for manipulation-specific benchmarks.
- Author the **one-page manipulation evaluation report** every promotion carries.
- State the **promotion-gate thresholds** per deployment surface.

## Reading pointers

### Benchmarks

- Minghua Liu, Jiayuan Gu, et al. *ManiSkill: Learning from Diverse Manipulation Skills*. NeurIPS Datasets and Benchmarks 2022. [maniskill2.github.io](https://maniskill2.github.io/). ManiSkill 2 is the dominant version through 2024; [ManiSkill 3](https://maniskill.ai/) rolled out in 2024–2025.
- Yuke Zhu, Josiah Wong, Ajay Mandlekar, et al. *robosuite: A Modular Simulation Framework and Benchmark for Robot Learning*. 2020. [robosuite.ai](https://robosuite.ai/). [github.com/ARISE-Initiative/robosuite](https://github.com/ARISE-Initiative/robosuite).
- Ajay Mandlekar, Soroush Nasiriany, et al. *MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations*. CoRL 2023. [arXiv:2310.17596](https://arxiv.org/abs/2310.17596). [mimicgen.github.io](https://mimicgen.github.io/).
- Bo Liu, Yifeng Zhu, Chongkai Gao, Yihao Feng, Qiang Liu, Yuke Zhu, Peter Stone. *LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning*. NeurIPS 2023. [libero-project.github.io](https://libero-project.github.io/). [arXiv:2306.03310](https://arxiv.org/abs/2306.03310).
- Wilbert Pumacay, Ishika Singh, et al. *THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation*. RSS 2024. [robot-colosseum.github.io](https://robot-colosseum.github.io/). [arXiv:2402.08191](https://arxiv.org/abs/2402.08191).

### Evaluation methodology upstream

- Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville, Marc G. Bellemare. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). IQM, stratified bootstrap, performance profiles — the rliable toolkit.
- The mod-107 ch 08 evaluation-reporting chapter.
- The mod-108 ch 09 VLA-evaluation-reporting chapter (the hallucination / grounding / constraint-violation extension).

### Simulators the benchmarks run on

- SAPIEN (ManiSkill substrate): [sapien.ucsd.edu](https://sapien.ucsd.edu/).
- MuJoCo + MJX (RoboSuite substrate): [mujoco.org](https://mujoco.org/).
- RLBench + PyRep (COLOSSEUM substrate): [github.com/stepjam/RLBench](https://github.com/stepjam/RLBench).

## The four benchmarks at engineer depth

### ManiSkill

- **Simulator**: SAPIEN.
- **Task families**: 20+ tasks in ManiSkill 2 spanning pick-and-place, assembly, articulated-object manipulation (opening cabinets, drawers), tool use, and mobile manipulation.
- **Embodiments**: single-arm Franka, dual-arm (ManiSkill 2 added bimanual), mobile manipulators.
- **Protocol**: 2000 pre-generated trajectories per task for behavior-cloning baselines; no pre-generated demos for RL (train from scratch).
- **Metrics**: success rate (0/1) per task; averaged across task families.
- **What it is good for**: a broad first-pass evaluation across manipulation types. If a policy fails on ManiSkill's pick-and-place tasks, it will fail on deployment pick-and-place.
- **What it is not good for**: continual-learning assessment (LIBERO owns that); perturbation-robustness (COLOSSEUM owns that).

ManiSkill 3 (2024–2025) added GPU-accelerated parallel simulation, fixing the main complaint about ManiSkill 2's speed.

### RoboSuite + MimicGen

- **Simulator**: MuJoCo (classic) or MJX (GPU-accelerated).
- **Task families**: single-arm pick-and-place (Lift, Stack, NutAssembly), two-arm (ToolHang), long-horizon assembly, manipulation primitives.
- **Protocol**: relatively small benchmark footprint but **MimicGen** is the key: given ~10 demonstrations per task, MimicGen procedurally generates thousands of additional demonstrations by replaying the original with varied object poses. This enables data-scaling studies that ManiSkill does not.
- **Metrics**: success rate; sample efficiency (demos needed to reach target success).
- **What it is good for**: IL recipe benchmarking at varying demo budgets; the sample-efficiency curves are the field's standard.
- **What it is not good for**: as broad a task coverage as ManiSkill.

### LIBERO

- **Simulator**: RoboSuite-based.
- **Task families**: Four task **suites** — LIBERO-Spatial (spatial generalization), LIBERO-Object (object generalization), LIBERO-Goal (goal generalization), LIBERO-10 and LIBERO-100 (long-horizon, multi-task). Each suite has 10 tasks.
- **Protocol**: **continual learning** — the policy is trained on tasks sequentially, one at a time, and evaluated on all previously seen tasks (measuring forgetting) and on held-out tasks (measuring transfer).
- **Metrics**:
  - **FWT (forward transfer)** — performance on a new task after training on prior tasks.
  - **NBT (negative backward transfer)** — forgetting of earlier tasks after training on later ones.
  - **AUC (area under learning curve)** — sample efficiency.
  - Single-task success rate (baseline).
- **What it is good for**: the **only published open benchmark** that explicitly tests manipulation continual / lifelong learning. If a deployment adds new tasks over time, LIBERO scores are the critical signal.
- **What it is not good for**: single-task benchmarking; robustness testing.

### COLOSSEUM

- **Simulator**: RLBench.
- **Tasks**: 20 RLBench tasks.
- **Perturbations**: **14 perturbation axes**:
  1. Object pose.
  2. Object colour.
  3. Object texture.
  4. Object size.
  5. Camera viewpoint.
  6. Camera FOV.
  7. Lighting intensity.
  8. Lighting colour.
  9. Background texture.
  10. Distractor objects.
  11. Table texture.
  12. Occlusion.
  13. Robot's own appearance.
  14. Compositional (multiple axes at once).
- **Protocol**: train on the standard RLBench distribution; evaluate under each perturbation axis individually and compositionally. Report the per-axis success rate and the compositional rate.
- **Metrics**: success rate per axis; **generalisation gap** = (standard success - perturbed success).
- **What it is good for**: the **only published open benchmark** with systematic perturbation-axis evaluation. The compositional axis is the closest proxy for deployment conditions.
- **What it is not good for**: training-from-scratch benchmarking (ManiSkill is the broader option); continual learning (LIBERO).

## Picking the benchmark subset per deployment surface

| Deployment surface | Mandatory benchmarks | Why |
|---|---|---|
| **Warehouse bin picking (unknown objects)** | ManiSkill (pick-and-place subset) + COLOSSEUM (texture, object, lighting axes) | Warehouse scenes vary in lighting and object appearance; COLOSSEUM measures the robustness to that; ManiSkill establishes the baseline |
| **Home-robot pick-and-place (language-conditioned)** | ManiSkill + LIBERO (goal and object suites) + COLOSSEUM (compositional) | Home deployments see continual-novelty + language variation; LIBERO + COLOSSEUM cover both |
| **Dexterous in-hand reorientation** | ManiSkill (in-hand subset, if available) + custom sim-benchmark | ManiSkill coverage is limited; a custom in-hand benchmark + real-robot eval is required |
| **Bimanual ALOHA-style (single-task)** | RoboSuite (bimanual tasks) + MimicGen (sample efficiency) | Benchmarks aren't the primary gate; real-world task-specific eval dominates |
| **Bimanual VLA (multi-task)** | LIBERO + COLOSSEUM + OXE-held-out eval | VLA generalisation is the whole point; LIBERO + COLOSSEUM + mod-108 ch 09 eval together cover the dimensions |
| **Mobile manipulation (clear-the-table)** | ManiSkill (mobile subset) + LIBERO + real deployment-mirror eval | Mobile is sim-weak; real-world eval dominates |

## The generalisation-gap reporting convention

A single success-rate number hides the three gaps that matter:

1. **In-distribution → held-out gap**: the drop when evaluated on tasks / objects / scenes the policy has not seen.
2. **In-distribution → perturbed gap**: the drop when each of the 14 COLOSSEUM axes is perturbed.
3. **Simulation → real gap**: the drop when transferred to the deployment hardware.

The convention this chapter writes:

### Reporting template (manipulation, one-page)

```
  Deployment: <surface, e.g. warehouse bin picking>
  Policy: <family + checkpoint, e.g. AnyGrasp 2024-11 + Transporter CLIPort fine-tune>

  Benchmark portfolio:

  1. In-distribution: <ManiSkill subset, 50 trials/task, 10 tasks>
     Success rate: XX% [Wilson 95% CI: a% - b%]

  2. Held-out (seen tasks, unseen objects): <LIBERO-Object subset, 50 trials/task, 10 tasks>
     Success rate: YY%
     Gap vs in-distribution: ZZ pp [report as a number; do not hide]

  3. Perturbed (COLOSSEUM, compositional axis): 50 trials/task × 5 compositional perturbations
     Success rate: WW%
     Gap vs in-distribution: VV pp per axis + compositional

  4. Deployment-mirror (real robot, deployment-relevant scenes): 20 trials/scene × 5 scenes
     Success rate: UU% [Wilson 95% CI: c% - d%]
     Gap vs in-distribution: TT pp
     Documented deployment pose, lighting, object set.

  5. Statistical substrate:
     - CI method: Wilson (or Clopper-Pearson for small-n).
     - IQM + stratified bootstrap for cross-task aggregation (rliable v1.x).
     - Seed count ≥ 5 for simulation; trial count ≥ 50 for real-world.

  6. Promotion gate (per surface):
     - In-distribution: ≥ <threshold>
     - Held-out: ≥ <threshold>; gap ≤ <threshold>
     - Compositional perturbation: ≥ <threshold>
     - Deployment-mirror: ≥ <threshold>; gap ≤ <threshold>
```

### Three rules the template enforces

- **Report every number including the gaps.** If in-distribution is 90 and held-out is 50, report both; the 90 alone is misleading.
- **Compute CIs with Wilson or Clopper-Pearson; never with "rate ± standard error" alone.** Binomial CIs with small n are not symmetric.
- **IQM over mean for cross-task aggregation.** IQM is the rliable-recommended summary; it is robust to outlier tasks.

### Promotion-gate thresholds (indicative, deployment-specific)

| Surface | In-dist | Held-out | Comp. perturb. | Deploy-mirror | Max gap |
|---|---|---|---|---|---|
| Warehouse bin picking | 90% | 80% | 70% | 85% | 20pp |
| Home-robot pick-place (research) | 80% | 60% | 50% | 60% | 30pp |
| Home-robot (production) | 95% | 85% | 75% | 90% | 20pp |
| Dexterous research | 70% | 50% | 40% | 50% | 30pp |
| Bimanual ALOHA-style single-task | 95% | — | — | 90% | 10pp |
| VLA multi-task | 75% | 60% | 50% | 60% | 25pp |

Deployment-specific tuning of thresholds is the staff-engineer's responsibility; these are starting points for a design review.

## Reusing the mod-107 statistical substrate

Mod-107 ch 08 established the RL reporting discipline — IQM, stratified bootstrap, Wilson / Clopper-Pearson, rliable tooling. Manipulation inherits all of it.

### Wilson vs Clopper-Pearson

- **Wilson** — asymmetric CI that works well for n ≥ 30. The default for manipulation benchmarks.
- **Clopper-Pearson** — more conservative; use when n < 30 (small deployment-mirror trial counts) or when the regulator requires a conservative interval.

### IQM + stratified bootstrap

- Use `rliable` to compute **inter-quartile mean (IQM)** and **stratified bootstrap CIs** for cross-task summaries.
- Reject the mean + 95% CI shortcut; it misleads when task difficulties are uneven.

### Seed and trial counts

- Simulation: **seeds ≥ 5** for the training run; **trials per seed ≥ 50**; report both.
- Real robot: **trials ≥ 50 per condition** when physically feasible; **≥ 20 per condition** as the lower acceptable bound; report the number explicitly.

## Common failure modes

- **"LIBERO-10 score is 70%; deployment fails every third task."** LIBERO-10 is a 10-task continual benchmark; the forgetting metric matters as much as the headline. Report FWT + NBT alongside; the deployment failure is likely a forgetting issue, not a per-task issue.
- **"COLOSSEUM compositional perturbation drops 40pp."** That is a large gap, typical for 2024-era policies. The fix is either (a) wider domain randomisation during training (mod-105), or (b) explicit perturbation-augmentation in the training set. Hiding the gap is the wrong fix.
- **"We skipped the real-robot eval because sim scores are high."** Do not. The sim-to-real gap for manipulation is 10–40pp consistently; sim-only promotion is not production-ready.
- **"We ran 10 trials and got 90%; we're good."** 10 trials, 9/10 success, Wilson 95% CI is [55%, 98%]. That is not a defensible promotion number. The Wilson CI width at n=10 is ±~20pp; you need n ≥ 50 for ±10pp.
- **"ManiSkill is our primary number; the others are secondary."** No benchmark is primary; each measures a different dimension. The four-benchmark portfolio is the point.
- **"We used COLOSSEUM for training and evaluation."** You cannot. COLOSSEUM's training distribution is standard RLBench; perturbed evaluation measures generalisation from that. Mixing destroys the benchmark.

## The hand-off to mod-111 and the ai-eval peer

The one-page manipulation evaluation report flows into:

- **Mod-111 (deployment and safety)** — the eval-contract gate that promotion depends on; mod-111 writes the deployment-mirror eval for each production surface.
- **mod-108 ch 09 VLA evaluation** — the VLA evaluation standard composes with this one when the manipulation policy is a VLA; the hallucination / grounding / constraint-violation signals from mod-108 are additional dimensions to this chapter's generalisation-gap reporting.
- **`ai-eval-engineer` peer (level 30)** — the app-layer agent-loop evaluator; this report is the robotics-side contract they consume; the mod-108 ch 10 hand-off writes the full contract.

## Summary

- **Four open manipulation benchmarks** define 2024–2026 evaluation: **ManiSkill** (breadth), **RoboSuite + MimicGen** (IL sample efficiency), **LIBERO** (continual / lifelong), **COLOSSEUM** (perturbation robustness).
- The **per-deployment-surface portfolio**: ManiSkill + COLOSSEUM for warehouse; ManiSkill + LIBERO + COLOSSEUM for home / mobile; RoboSuite + MimicGen for bimanual IL; LIBERO + mod-108 ch 09 for VLA.
- The **generalisation-gap reporting convention**: report in-distribution AND held-out AND perturbed AND deployment-mirror success rates; report the gaps as first-class numbers.
- **Statistical substrate**: Wilson / Clopper-Pearson for binomial CIs; IQM + stratified bootstrap for cross-task aggregation; rliable tooling; seed and trial counts documented.
- **Promotion thresholds** are deployment-specific; the table above is a starting point. Tuning is the staff-engineer's responsibility.
- The **one-page report** is the artefact every promotion carries; chapter 08 writes the standard that references it.

Chapter 08 writes the **manipulation standard** that references chapters 02–07, the vertical boundaries (surgical + warehouse integration), and the peer hand-offs.
