# exercise-06: MetaWorld and ManiSkill Benchmark Sweep

**Estimated effort:** 2 hours

## Objective

Run **SAC** and **PPO** on a selection of tasks from **MetaWorld MT10** and **ManiSkill3**, apply chapter 08's reporting discipline, and produce the publishable-shape report that defends the chapter-09 standard choice: *MetaWorld for multi-task manipulation breadth; ManiSkill3 for visuomotor manipulation + generalisation*.

Companion exercise to exercise-05 (locomotion side). Both exercises together produce one publishable-shape result per benchmark family.

## Prerequisites

- Chapters 01, 03, 07, and 08 of this module (mandatory).
- A Linux workstation with a CUDA-capable GPU (≥ 16 GB VRAM). Multi-GPU helpful for the ManiSkill3 visuomotor side.
- Python 3.10+; working installs of **MetaWorld** (v2 reward), **ManiSkill3** (pip `mani-skill`).
- Working installs of **Stable-Baselines3**; `rliable`, `statsmodels`, `wandb`.
- A W&B account; project `robotics-ml-mod-107`.

## Problem statement

### Part A — Pick the task set

1. **MetaWorld MT10**: run SAC across all 10 MT10 tasks with a single policy (the MT10 protocol trains one policy; evaluates on each task separately).
2. **ManiSkill3**: pick **3 single-task** tasks: `PickCube-v1`, `StackCube-v1`, one visuomotor task (`PushCube-v1` or `PickSingleYCB-v1` with a conv encoder).

### Part B — MetaWorld MT10 with SAC

3. Use SB3 SAC; configure the multi-task env per MetaWorld MT10 (one shared policy; task index as part of the observation).
4. `total_timesteps = 5M` (MT10's canonical budget; scale down to 2M if compute-bound and document).
5. **5 seeds**. Full provenance tagging per chapter 09 section 7; include `env_version="MetaWorld@v2"` (the v2 reward is important).

### Part C — ManiSkill3 with PPO and SAC

6. Train SB3 PPO on each of the 3 ManiSkill3 tasks (state-based for the first two; visuomotor for the third). `n_envs=16`; `total_timesteps=2M`.
7. Train SB3 SAC on the same 3 tasks for comparison. `total_timesteps=1M` (SAC is more sample-efficient).
8. **3 seeds** per `(algo, task)` combination. For the visuomotor task, use SB3's `CnnPolicy`.

### Part D — Compute the reporting discipline

9. For MT10: compute per-task success rate (Wilson CI on 100 eval episodes per task per seed) and cross-task IQM + 95 % stratified bootstrap CI via `rliable`.
10. For ManiSkill3: compute per-task success rate (Wilson CI) and cross-task IQM + CI via `rliable`.
11. For the ManiSkill3 PPO-vs-SAC comparison: Probability of improvement via `rliable`.

### Part E — Reward-engineering spot-check

12. MetaWorld v2's reward functions are documented in the MetaWorld paper + repo; read one task's reward and apply chapter 07's audit — which terms are potential-based? Any unintended-channel reads?
13. For one ManiSkill3 task that fails to converge, propose a reward-shaping change (not required to implement — proposing is the deliverable).

### Part F — Report

14. Produce `REPORT.md` using chapter 08's one-page template:
    - Setup: algorithms, implementations + versions, benchmarks + versions (pin MetaWorld v2), seeds, hardware, hyperparameters.
    - Headline: cross-task IQM + CI for MetaWorld MT10 under SAC; cross-task IQM + CI for ManiSkill3 under PPO and SAC; per-task Wilson success rates.
    - Comparison: PPO vs SAC on ManiSkill3; PoI matrix; performance profile.
    - Ablation: one row per `batch_size` value (`{64, 256, 1024}`) on one MT10 task.
    - Reward-engineering summary: the MT10 reward audit + the ManiSkill3 shaping-change proposal.
    - Reproducibility: config files, env versions (critical — pin MetaWorld v2), seeds, encoder (visuomotor case).
    - Limitations: discuss the reduced budget relative to published paper numbers.

## Requirements

- 5 MetaWorld MT10 SAC runs + 9 ManiSkill3 PPO runs + 9 ManiSkill3 SAC runs (23 runs total) logged with provenance.
- `REPORT.md` follows chapter 08's one-page template verbatim.
- MetaWorld v2 version pinned explicitly in provenance and report.
- Wilson CI on at least one per-task success rate for each benchmark.
- Cross-task IQM + CI via `rliable` for both benchmarks.

## Starter guidance

- **MetaWorld MT10** canonical protocol: single policy conditioned on task index; separate eval per task. The MetaWorld README documents the exact env wrappers.
- **MetaWorld v1 vs v2 rewards**: different, not comparable. Pin v2 (the modern baseline).
- **ManiSkill3** ships RL baselines; its `ms-maniskill` CLI has a scripted PPO baseline that's a good starting point.
- The ManiSkill3 visuomotor task is the test of CNN encoder + replay-buffer-size interaction; SAC's `buffer_size = 1M` with RGB observations is memory-expensive — use a smaller buffer (`200k`) or scale down the image.
- **Common pitfall:** MetaWorld MT10 success rates vary dramatically across tasks; the mean / median across 10 tasks can hide a single-task failure. Always report per-task Wilson CIs alongside the cross-task IQM.
- Another pitfall: ManiSkill3 is GPU-parallel; using SB3's `SubprocVecEnv` with it is slower than ManiSkill3's native GPU envs. Use the native envs when supported.
- Keep the visuomotor task's observation resolution modest (`64 × 64` or `96 × 96`) to keep memory in check.

## Acceptance criteria

- [ ] 23 runs logged with provenance including `env_version` pinned.
- [ ] `REPORT.md` follows chapter 08's one-page template.
- [ ] Per-task Wilson CI on success rate for both benchmarks.
- [ ] Cross-task IQM + CI via `rliable` for both benchmarks.
- [ ] PPO vs SAC PoI matrix on ManiSkill3.
- [ ] `batch_size` ablation row on one MT10 task.
- [ ] Reward-engineering audit on one MT10 task + shaping-change proposal on one ManiSkill3 task.

## Stretch goals

- **MetaWorld ML45 meta-learning extension.** Rather than MT10, run the ML45 protocol (train on 45 tasks, eval on 5 held-out tasks). Report per-held-out-task Wilson CI.
- **ManiSkill3 cross-object generalisation.** Train on one object set, evaluate on a different one (`PickSingleEGAD` vs `PickClutterYCB`). Report the generalisation gap.
- **CleanRL cross-check.** Re-run one ManiSkill3 task via CleanRL's `ppo_continuous_action.py`; compare final return to SB3.
- **Encoder-grid overlap.** Replace the visuomotor task's CNN encoder with a frozen **R3M** (mod-106 ch 08). Measure the sample-efficiency delta.
- **ManiSkill3 teacher-student distillation.** From a strong state-based policy, distill into a visuomotor policy (image observations). Report the distillation loss curve and final visuomotor success rate.
- **Checkpoint handoff to mod-109.** Document one strong ManiSkill3 checkpoint's provenance; propose the mod-109 handoff shape — the receiving team would consume this for long-horizon manipulation.
