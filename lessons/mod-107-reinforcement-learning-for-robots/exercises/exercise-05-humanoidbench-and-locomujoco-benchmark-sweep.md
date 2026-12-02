# exercise-05: HumanoidBench and LocoMuJoCo Benchmark Sweep

**Estimated effort:** 3 hours

## Objective

Run **PPO** and **SAC** on a selection of tasks from **HumanoidBench** and **LocoMuJoCo**, apply chapter 08's reporting discipline, and produce the publishable-shape report that defends the chapter-09 standard: *the primary benchmark is picked per project; the reporting template is one page + appendix*.

This exercise exercises the whole-body / locomotion side of the benchmark portfolio. It is the companion to exercise-06 (manipulation side) and feeds directly into mod-110's locomotion program.

## Prerequisites

- Chapters 01, 03, 07, and 08 of this module (mandatory).
- A Linux workstation with at least one CUDA-capable GPU (≥ 16 GB VRAM). Multi-GPU is helpful; a shared cluster slot is expected.
- Python 3.10+; working installs of **HumanoidBench** and **LocoMuJoCo**. Both are MuJoCo-based; `mujoco >= 3.1`.
- Working installs of **Stable-Baselines3** and either **`rsl_rl`** or **`rl_games`** for massively-parallel PPO (mod-105 ch 05).
- `rliable`, `statsmodels`, `wandb`.
- A W&B account; project `robotics-ml-mod-107`.

## Problem statement

### Part A — Pick the task set

1. Pick **3 HumanoidBench tasks** spanning task shapes:
    - One **locomotion-only** (e.g. `h1-walk`).
    - One **manipulation-only** (e.g. `h1-push`).
    - One **whole-body coordination** (e.g. `h1-reach` with constraint on torso stance, or the paper's `h1-stair`).
2. Pick **3 LocoMuJoCo tasks** spanning embodiments:
    - One **quadruped** (e.g. `UnitreeA1`).
    - One **bipedal humanoid** (e.g. `TocaboBot` or `Atlas`).
    - One task with a **motion-capture prior** available (LocoMuJoCo ships several).

### Part B — Train PPO on all 6 tasks

3. Use **`rsl_rl`** or **`rl_games`**-flavoured PPO (massively-parallel). On HumanoidBench and LocoMuJoCo, `num_envs = 1024` (scale to GPU memory).
4. Train for **20M env-steps** per task (20M is small for humanoids; it is a reasonable classroom budget — the paper numbers are 100M+).
5. Run **3 seeds** per task. Full provenance tagging per chapter 09 section 7.

### Part C — Train SAC on 2 of the 6 tasks (the locomotion-only HB task and the quadruped LocoMuJoCo task)

6. Use SB3 SAC (single env or small `num_envs`) for comparison.
7. `2M` env-steps (SAC is more sample-efficient; use a smaller budget).
8. 3 seeds per task.

### Part D — Compute the reporting discipline

9. For all 18 PPO runs (6 tasks × 3 seeds), compute:
    - Per-task final return + Wilson CI on the task's success predicate (where one is defined).
    - Cross-task IQM + 95 % stratified bootstrap CI via `rliable`.
    - Performance profile across all 18 `(task, seed)` pairs.
10. For the 2 SAC-vs-PPO comparison tasks (6 PPO runs + 6 SAC runs), compute:
    - **Probability of improvement** of PPO over SAC per task via `rliable`.
    - Sample-efficiency overlay (eval return vs env-steps).

### Part E — Reward-engineering audit

11. For each of the 6 tasks, document the task's reward function (from the HumanoidBench / LocoMuJoCo source). For HumanoidBench tasks with a shaped reward, check chapter 07's shaping discipline:
    - Which terms are potential-based?
    - Is there a known reward-hacking failure mode for the task?
12. For the whole-body-coordination task, pick one failure mode you observe (e.g. "the humanoid falls forward right after standing up"), and attribute it to a specific reward or termination predicate.

### Part F — Report

13. Produce `REPORT.md` using chapter 08's one-page template:
    - Setup section: algorithm, implementation + version, benchmarks + versions, seeds, hardware, hyperparameters.
    - Headline: cross-task IQM + CI; per-task table; success-rate Wilson CIs.
    - Comparison: PPO vs SAC on the 2 shared tasks; PoI.
    - Ablation: one row per `num_envs` value (`{256, 1024, 4096}`) on one task, same seed set, same metric.
    - Reward-engineering summary: per-task reward discussion + one attributed failure mode.
    - Reproducibility: config files, dataset (none; sim-only here), simulator version, seeds, encoder (if visuomotor).
    - Limitations: 20M env-steps is below the published-benchmark budget; discuss.

## Requirements

- 18 PPO runs + 6 SAC runs logged to W&B with provenance.
- `REPORT.md` follows chapter 08's one-page template verbatim.
- Cross-task IQM + CI reported via `rliable`.
- Wilson CI on at least one per-task success-rate metric.
- One ablation row on `num_envs` on at least one task.

## Starter guidance

- **HumanoidBench** has example scripts for PPO and SAC in its repo; adapt those as the starting point.
- **LocoMuJoCo** ships RL baselines; use them as the starting point.
- `rsl_rl` and `rl_games` both plug into Isaac Lab (mod-105 ch 05) and into the standalone MuJoCo / HumanoidBench stacks; use the stack your lab cluster is standardised on.
- **Common pitfall:** `num_envs` is capped by GPU memory. At `num_envs = 4096` on HumanoidBench, a humanoid with contacts can OOM an 80 GB H100 — profile first.
- Another pitfall: HumanoidBench and LocoMuJoCo's reward scales differ; direct cross-benchmark aggregation requires per-benchmark normalisation. Document the normalisation choice.
- The 20M env-step budget is a classroom simplification; name it in the limitations section.
- Save each run's **final checkpoint** to the model registry; mod-110's recipes may consume them.

## Acceptance criteria

- [ ] 18 PPO runs + 6 SAC runs logged with provenance.
- [ ] `REPORT.md` follows chapter 08's one-page template.
- [ ] Cross-task IQM + CI reported via `rliable`.
- [ ] Wilson CI on a success-rate metric for at least one task.
- [ ] One `num_envs` ablation row.
- [ ] Reward-engineering audit per task is included.
- [ ] One attributed failure mode on the whole-body-coordination task is reported.

## Stretch goals

- **DreamerV3 cross-check.** Train DreamerV3 on one LocoMuJoCo quadruped task. Compare sample-efficiency and final return to PPO. Report imagination-vs-real return gap.
- **AMP / motion-capture prior ablation.** On the LocoMuJoCo motion-cap task, train PPO *with* and *without* the motion-cap-prior reward term. Report the IQM delta. This is the IL↔RL boundary chapter-07 flagged.
- **DR + sim-to-real-style ablation.** Add DR to one HB task (per mod-105 ch 02); re-evaluate on the baseline distribution and the DR distribution. Report the gen-gap (regime-2 − regime-3 from mod-105 ch 07).
- **Humanoid vs quadruped scaling.** Run the same PPO config on one HB humanoid task and one LocoMuJoCo quadruped. Compare wall-clock-to-threshold at matched `num_envs`.
- **Massively-parallel RLlib.** Re-run one PPO task via RLlib's APPO with 4 rollout workers; compare throughput against `rsl_rl`.
- **Checkpoint handoff to mod-110.** Document one checkpoint's full provenance; propose the mod-110 handoff shape — the receiving team would consume this checkpoint for the gait-specific scaffolding layer.
