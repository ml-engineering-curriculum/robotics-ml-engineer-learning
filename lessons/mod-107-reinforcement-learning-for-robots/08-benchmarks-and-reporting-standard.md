# Benchmarks and the RL Reporting Standard

## Motivation

Chapters 03–07 shipped the algorithms and the reward-engineering discipline. The staff engineer is left with the last mile: *when I claim this policy works, how do you know?*

Deep RL has a replication problem, and the field is explicit about it. Henderson et al.'s 2018 *Deep Reinforcement Learning That Matters* catalogued the common failures — too few seeds, no confidence intervals, metric cherry-picking, hyperparameter overfitting. Agarwal et al.'s 2021 NeurIPS paper *Deep Reinforcement Learning at the Edge of the Statistical Precipice* wrote the modern reporting recipe: interquartile mean (IQM), stratified bootstrap CIs, performance profiles, and the `rliable` library. Mod-105 ch 07 wrote the sim-to-real transfer-eval contract that consumes these standards. This chapter adds the robotics-benchmark portfolio and pins the reporting discipline every RL result in the organisation adopts.

## Learning objectives

- Name the five benchmarks the organisation uses — **MetaWorld**, **ManiSkill**, **HumanoidBench**, **LocoMuJoCo**, **dm_control** — and the task shape each one covers.
- Use **`rliable`** to compute the reporting standard: IQM + stratified bootstrap CI, performance profiles, probability-of-improvement.
- Compute **Wilson** (or Clopper-Pearson) confidence intervals on success-rate metrics; use binomial / bootstrap depending on metric shape.
- Author the **ablation discipline** — one knob at a time, same seed set across ablation rows, same metric.
- Author the **sweep discipline** — budget, search space, aggregation. Know why "HP-tuning on test tasks" is the easiest way to fool yourself.
- Write the **RL reporting standard** every result in the organisation's shared reporting-template adopts; defer deep statistical machinery to the `model-evaluation-engineer` peer per chapter 09.

## Reading pointers

- Peter Henderson, Riashat Islam, Philip Bachman, Joelle Pineau, Doina Precup, David Meger. *Deep Reinforcement Learning That Matters*. AAAI 2018. [arXiv:1709.06560](https://arxiv.org/abs/1709.06560).
- Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville, Marc G. Bellemare. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). [`rliable` code](https://github.com/google-research/rliable).
- Logan Engstrom et al. *Implementation Matters in Deep RL*. ICLR 2020. [arXiv:2005.12729](https://arxiv.org/abs/2005.12729).
- Marcin Andrychowicz et al. *What Matters In On-Policy Reinforcement Learning?*. ICLR 2021. [arXiv:2006.05990](https://arxiv.org/abs/2006.05990).
- Edwin B. Wilson. *Probable Inference, the Law of Succession, and Statistical Inference*. JASA 1927. Wilson score interval; the finite-sample binomial CI.
- C. J. Clopper, E. S. Pearson. *The use of confidence or fiducial limits illustrated in the case of the binomial*. Biometrika 1934. The exact alternative.
- Tianhe Yu, Deirdre Quillen, Zhanpeng He, Ryan Julian, Karol Hausman, Chelsea Finn, Sergey Levine. *Meta-World: A Benchmark and Evaluation for Multi-Task and Meta Reinforcement Learning*. CoRL 2019. [arXiv:1910.10897](https://arxiv.org/abs/1910.10897). [Project page](https://meta-world.github.io/).
- Jiayuan Gu, Fanbo Xiang, Xuanlin Li, Zhan Ling, Xiqiang Liu, Tongzhou Mu, Yihe Tang, Stone Tao, Xinyue Wei, Yunchao Yao, Xiaodi Yuan, Pengwei Xie, Zhiao Huang, Rui Chen, Hao Su. *ManiSkill2: A Unified Benchmark for Generalizable Manipulation Skills*. ICLR 2023. [arXiv:2302.04659](https://arxiv.org/abs/2302.04659). [Project page](https://maniskill2.github.io/).
- Stone Tao, Fanbo Xiang, Arth Shukla, Yuzhe Qin, Xander Hinrichsen, Xiaodi Yuan, Chen Bao, Xinsong Lin, Yulin Liu, Tse-kai Chan, Yuan Gao, Xuanlin Li, Tongzhou Mu, Nan Xiao, Arnav Gurha, Zhiao Huang, Roberto Calandra, Rui Chen, Shan Luo, Hao Su. *ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI*. 2024. [arXiv:2410.00425](https://arxiv.org/abs/2410.00425). [Project page](https://maniskill.ai/).
- Carmelo Sferrazza, Dun-Ming Huang, Xingyu Lin, Youngwoon Lee, Pieter Abbeel. *HumanoidBench: Simulated Humanoid Benchmark for Whole-Body Locomotion and Manipulation*. RSS 2024. [arXiv:2403.10506](https://arxiv.org/abs/2403.10506). [Project page](https://humanoid-bench.github.io/).
- Firas Al-Hafez, Guoping Zhao, Jan Peters, Davide Tateo. *LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Locomotion*. NeurIPS 2023 Workshop. [arXiv:2311.02496](https://arxiv.org/abs/2311.02496). [Project page](https://locomujoco.readthedocs.io/).
- Yuval Tassa et al. *dm_control: Software and Tasks for Continuous Control*. 2020. [arXiv:2006.12983](https://arxiv.org/abs/2006.12983). [GitHub](https://github.com/google-deepmind/dm_control).
- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978). Representative benchmark pattern for locomotion.

## The five-benchmark portfolio

Chapter 09's standard names these five. Each is picked for a specific task shape; using all of them for every project is overkill, but a staff engineer picks the right one per project and reports consistently across projects.

### 1. **MetaWorld** — multi-task manipulation (CoRL 2019; Yu et al.)

- **50 manipulation tasks** on a shared Sawyer arm in a shared MuJoCo scene. Pick-place, peg-insertion, button-press, drawer-open, hammer, basketball, etc.
- **Three evaluation protocols:**
    - **ML1** — single-task meta-learning.
    - **ML10 / ML45** — multi-task meta-learning (10 or 45 train tasks; 5 held-out test tasks).
    - **MT10 / MT50** — single-task multi-task (all tasks trained together, evaluated separately).
- **The organisation's use:** MT50 for multi-task manipulation breadth; ML45 for cross-task transfer claims; ML1 as the per-task single-algorithm sanity check.
- **Pitfall:** the task reward functions have been revised between MetaWorld v1 and v2. Pin the version in the provenance keys.

### 2. **ManiSkill** — generalizable manipulation (ICLR 2023 / 2024; Mu et al., Tao et al.)

- **SAPIEN**-based simulator; focuses on **visuomotor** manipulation and **generalisation** (object shape, pose, environment).
- **ManiSkill3 (2024)** moves to GPU-parallel simulation and rendering; the throughput matches Isaac Lab for manipulation tasks.
- **Tasks:** PickCube, StackCube, PlugCharger, AssemblingKits, OpenCabinet, PickSingleEGAD / PickClutterYCB, etc.
- **The organisation's use:** ManiSkill3 for GPU-parallel visuomotor RL benchmarks that must transfer across object categories; the only portfolio member that natively exercises visuomotor generalisation at scale.
- **Pitfall:** the object-set is an active moving target; the ManiSkill3 benchmark number is a *distribution* number, not a single-task number. Report per-object-set.

### 3. **HumanoidBench** — humanoid whole-body (RSS 2024; Sferrazza et al.)

- **27 tasks** on a Unitree H1 / Agility Digit / Fourier GR1-class humanoid in MuJoCo: locomotion, manipulation, whole-body (lifting a crate while walking), vehicle operation (sitting, standing from a chair), balance.
- Whole-body means both arms + legs + torso coordinated; locomotion-only tasks are a subset.
- **The organisation's use:** the primary whole-body humanoid benchmark; the 2024 field standardised on it. Mod-110's locomotion recipes evaluate here.
- **Pitfall:** humanoid-benchmark results depend heavily on the controller (torque, position, exo-skel) — report the control stack.

### 4. **LocoMuJoCo** — locomotion with imitation (NeurIPS 2023 workshop; Al-Hafez et al.)

- **Imitation-learning-flavoured locomotion benchmark.** Over 20 embodiments (Atlas, TocaboBot, HalfCheetah, Unitree A1, humanoid models).
- Supports **imitation-from-motion-capture** (AMP-style), **imitation-from-RL-expert**, and pure RL.
- **The organisation's use:** locomotion gaits with motion-capture priors; the mod-106 IL program's locomotion-side companion; hybrid IL+RL benchmark.
- **Pitfall:** the benchmark favours imitation-aware methods; comparing a pure-PPO run to an AMP-style run here is a mismatch.

### 5. **dm_control** suite — classic continuous control (DeepMind 2020; Tassa et al.)

- The **canonical MuJoCo continuous-control** tasks: cheetah, walker, humanoid, cartpole, pendulum, finger, fish, quadruped, manipulator.
- Every RL algorithm's sanity-check baseline; every paper publishes here.
- **The organisation's use:** algorithm-development baseline (chapter 03's PPO / SAC / TD3 recipe runs here first); DreamerV3 standard reference; a necessary floor every new recipe passes.
- **Pitfall:** easy tasks; a recipe that works on dm_control can fail on MetaWorld or HumanoidBench. dm_control is the *floor*, not the ceiling.

### Which benchmark per project

| Project shape | Primary benchmark | Secondary |
|---|---|---|
| New algorithm / implementation | **dm_control** | MetaWorld (for multi-task) |
| Manipulation at breadth | **MetaWorld MT50** | ManiSkill (visuomotor) |
| Visuomotor manipulation + generalisation | **ManiSkill3** | MetaWorld ML45 |
| Humanoid whole-body | **HumanoidBench** | LocoMuJoCo (locomotion subset) |
| Locomotion + motion-capture imitation | **LocoMuJoCo** | HumanoidBench |
| Dexterous hand in-hand | (outside this list — Adroit; or robot-specific) | — |

A project may report on more than one; the chapter-09 standard requires the primary benchmark to be defended at design review.

## Statistical reporting — the `rliable` discipline

Agarwal et al. 2021 made the case: mean / median returns on 3 seeds are insufficient. The modern-RL reporting unit is:

- **5+ seeds per configuration** (10+ preferred; chapter 09 pins 5 as the minimum, 10 as recommended).
- **IQM (interquartile mean)** — mean of the middle 50 % of runs, robust to outliers.
- **Stratified bootstrap CI** around the IQM.
- **Probability-of-improvement (PoI)** between algorithms — the probability a random seed of algorithm A beats a random seed of algorithm B on a random task.
- **Performance profile** — the fraction of (task, run) pairs that reach a threshold `τ` of optimal return, as a function of `τ`.

### Computing them with `rliable`

```python
from rliable import library as rly
from rliable import metrics
from rliable import plot_utils
import numpy as np

# scores: dict[str, np.ndarray]
# shape = (n_runs, n_tasks); each entry is normalised return in [0, 1] or raw return.
scores = {
    "PPO": ppo_scores,   # (10, 50) for MetaWorld MT50 across 10 seeds
    "SAC": sac_scores,
    "TD3": td3_scores,
}

aggregate_func = lambda x: np.array([
    metrics.aggregate_median(x),
    metrics.aggregate_iqm(x),
    metrics.aggregate_mean(x),
    metrics.aggregate_optimality_gap(x),
])
aggregate_scores, aggregate_cis = rly.get_interval_estimates(
    scores, aggregate_func, reps=50_000
)

# Performance profiles
thresholds = np.linspace(0.0, 1.0, 100)
profiles = rly.create_performance_profile(scores, thresholds)

# Probability of improvement (A vs B)
poi_ppo_sac, poi_ppo_sac_cis = rly.get_interval_estimates(
    {"PPO-SAC": (scores["PPO"], scores["SAC"])},
    metrics.probability_of_improvement, reps=2000,
)
```

### What each metric tells the engineer

- **IQM** is the headline number. It is less noisy than the mean on 10 seeds; it is more informative than the median on tasks with wide per-task variance.
- **Stratified bootstrap CI** on IQM is the uncertainty on the headline. If two algorithms' CIs overlap, the paper's "A beats B" claim is weak.
- **Performance profile** diagnoses where an algorithm wins or loses — at the floor (does it solve the easy tasks?) or at the ceiling (does it get the hard ones?).
- **PoI** is the "if I rerun one seed of each, what fraction of the time does A beat B?" number. Honest, hard to game.

## Success-rate CIs — binomial, not bootstrap

Some robotics metrics are binary per trial: **task succeeded (1) or not (0)**. For these the correct CI is:

- **Wilson score interval** for the proportion, computed from `n_trials` and `n_success`. Preferred over the normal-approximation Wald CI, which is badly wrong at small `n` or `p` near 0 / 1.
- **Clopper-Pearson** for the exact (conservative) alternative.

```python
# Wilson score interval, two-sided, 95%.
from statsmodels.stats.proportion import proportion_confint
low, high = proportion_confint(n_success, n_trials, alpha=0.05, method="wilson")
```

For success-rate aggregation across tasks, **compute the per-task CI** first, then aggregate the point estimates (with a bootstrap over tasks if needed). Do not pool trials across tasks naively; tasks with widely different success rates will dominate.

## Ablation discipline

Henderson et al. 2018: the easiest way to mislead a reader is to run a benchmark with your hyperparameters tuned on that benchmark. The ablation discipline exists to make this harder to do accidentally.

### One knob at a time

Every ablation row changes exactly one configuration. If a paper's table changes three things per row, three separate tables are required — one per knob.

### Same seed set across ablation rows

Each ablation row uses the same `n = 5+` seeds. Changing seed sets between rows invalidates the comparison — a row that happens to draw lucky seeds will look better than it is.

### Same aggregation metric across ablation rows

If the headline is IQM, every ablation row reports IQM. Switching to mean or median because it looks better for one row is cherry-picking.

### Chapter 09's ablation template

| Knob | Values tried | IQM (95 % CI) | Performance profile reference |
|---|---|---|---|
| ... | ... | ... | ... |

## Sweep discipline

- **Sweep budget** is declared up front — `N` configurations × `K` seeds each. Published results cannot report a configuration that was outside the declared sweep.
- **Search space** is declared up front — the ranges and the distributions (log-uniform for LR, etc.).
- **Aggregation** uses the IQM-over-seeds then max-over-configs rule; the config that is reported is the one whose `n_seeds` IQM is highest. The max-over-configs is noted as the selection procedure.
- **Held-out evaluation.** The held-out task set is specified before the sweep; final reporting uses the held-out set, not the sweep set. (On MetaWorld ML10, the 5 test tasks are the held-out set; on dm_control, a held-out subset of tasks is reserved.)

The rule is: *if the chart in the paper would move when you changed a decision you made after seeing the chart, the chart is biased*. Chapter 09 pins this.

## The RL reporting standard — template

Every published RL result inside the organisation adopts this template. It is enforced at promotion time (dev → staging → prod) and for every external publication.

### Template

```markdown
# <Algorithm / Recipe Name> on <Benchmark>

## Setup

- **Algorithm:** <PPO / SAC / TD3 / IQL / DreamerV3 / …>
- **Implementation:** <SB3 / CleanRL / Tianshou / d3rlpy / dreamerv3 — pin version>
- **Benchmark:** <MetaWorld MT50 / ManiSkill3 PickSingleEGAD / HumanoidBench / LocoMuJoCo / dm_control>
- **Seeds:** <≥ 5; recommended 10>
- **Env version:** <pinned version + hash>
- **Code SHA:** <sha>
- **Hardware:** <GPU type × count; total train wall-clock>
- **Hyperparameters:** <config hash + table in appendix>

## Headline

- **IQM (95 % stratified bootstrap CI):** <X.XX [X.XX, X.XX]>
- **Success rate (where applicable, Wilson 95 %):** <X % [X %, X %]>
- **Per-task success rate** table or performance profile.

## Comparison

- **Baselines:** <PPO SB3 defaults / SAC CleanRL defaults / IQL d3rlpy defaults / …>
- **Probability of improvement** over each baseline (`rliable`).
- **Performance profile** across all tasks.

## Ablations

- **Table:** one knob at a time; IQM + CI per row.
- **Per-ablation discussion:** one paragraph each.

## Reward-engineering summary

- **Reward:** <sparse / shaped / Eureka>; cite the reward-design-review checklist from chapter 07.
- **Shaping terms:** <list; each marked potential-based or not>.
- **Shaped-vs-sparse comparison:** <result>.

## Reproducibility

- **Config file:** <path>, hash <h>.
- **Dataset(s) used (for offline / demo-aware):** <LeRobot repo_id, revision>.
- **Pretrained encoder:** <if any; cite mod-106 ch 08 encoder grid>.
- **Simulator version:** <pinned>.
- **Random seeds:** <list of N specific values>.

## Limitations

- <Where the result does not generalise.>
- <Where the benchmark is known to be unrepresentative.>
```

The template is intentionally one page (plus appendix). Chapter 09's standard adopts it verbatim.

## The peer boundary with `model-evaluation-engineer`

Deep statistical methodology — significance testing beyond `rliable`, propensity-adjusted off-policy evaluation, pairwise sign tests, randomisation-test design, sensitivity analysis — is the `model-evaluation-engineer` peer's deliverable (chapter 09 writes the hand-off). This module:

- **Picks the benchmarks** (above) from a robotics-task-shape perspective.
- **Picks the top-line metrics** (IQM, Wilson, performance profile) that are cheap, defensible, and widely-accepted.
- **Adopts `rliable` as the reference.**
- **Defers deeper statistical analyses** (e.g. multiple-comparisons correction across 50 MetaWorld tasks with FDR control; off-policy value-estimator variance reduction) to the peer.

The engineer who co-owns this chapter can read the peer's work and apply it; they do not re-author it.

## Common bugs

- **"3 seeds, point estimate, no CI."** Not acceptable. The chapter-08 standard requires ≥ 5 seeds with CI.
- **"5 seeds, mean reported, no IQM."** Mean is dominated by one lucky run on a task-spread benchmark; IQM is the metric.
- **"Wilson CI computed with the normal approximation."** The normal approximation is wrong at small `n` or `p` near 0 / 1. Use `statsmodels`' `proportion_confint(..., method="wilson")` or Clopper-Pearson.
- **"Sweep results reported without declaring the sweep."** The reader cannot tell whether the best-reported config is the single best of five or the best of a thousand. Declare the sweep budget.
- **"Benchmark version drift."** The MetaWorld reward function changed; results pre- and post-v2 are not directly comparable. Pin the version in the provenance keys.
- **"Different eval environments between train and report."** The reported numbers must come from eval environments identical to what the algorithm saw in eval during training — no last-minute env swap.
- **"Baseline is `SAC` as reported in paper X."** Rerun the baseline yourself in your harness with the same seeds / env version; cross-paper comparisons silently drift.

## Summary

- **Five benchmarks** — MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, dm_control — cover the organisation's task-shape portfolio; a staff engineer picks the primary one per project and defends it.
- **`rliable` is the reference library** for RL reporting: IQM, stratified bootstrap CIs, performance profiles, probability of improvement; `statsmodels` for Wilson / Clopper-Pearson on success-rate metrics.
- **Ablation discipline** — one knob at a time, same seed set, same metric — is non-negotiable. Reporting standards without it are cherry-picking in disguise.
- **Sweep discipline** — declare budget + search space; held-out evaluation; IQM-over-seeds then max-over-configs is the aggregation.
- **The reporting template** (one page + appendix) is adopted verbatim by chapter 09's standard; every published result uses it.
- **Deep statistical methodology** is the `model-evaluation-engineer` peer's deliverable — this module picks the benchmarks and headlines; the peer handles everything downstream.

Chapter 09 pulls everything into the **RL algorithm-library standard** — the single-document version of (1)–(8) the organisation reads, cites, and governs the quarterly review of.
