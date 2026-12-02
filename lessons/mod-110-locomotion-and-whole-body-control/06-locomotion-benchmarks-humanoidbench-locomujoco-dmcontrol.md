# Locomotion Benchmarks — HumanoidBench, LocoMuJoCo, and the dm_control Locomotion Suite

## Motivation

The same single-number-tells-you-nothing problem that chapter 07 of mod-109 solved for manipulation applies to locomotion. A policy that reports "95% success at 1 m/s on flat ground" tells the design-review audience very little; the audience cannot tell from the number whether the policy survives a 20 N·s push, whether it works on a slope, whether the cost of transport is remotely competitive with the model-based baseline, or whether it degrades gracefully as the terrain class shifts outside the training distribution.

The 2024-era locomotion benchmark portfolio exists to turn "walks at 1 m/s" into a **grid**: a set of standardised tasks over a shared platform model, with shared eval protocols and shared reporting conventions. This chapter writes the portfolio — HumanoidBench, LocoMuJoCo, and the dm_control locomotion suite — at the level a staff engineer uses to defend a benchmark-coverage claim at promotion review.

Chapter 07 picks up the companion reporting standard (energy efficiency, stability margins, disturbance rejection, terrain diversity) the organisation adopts on top of these benchmarks.

## Learning objectives

- Reproduce evaluation on **HumanoidBench** — 27-task whole-body humanoid benchmark in MuJoCo.
- Reproduce evaluation on **LocoMuJoCo** — the multi-platform quadruped + biped locomotion benchmark in MuJoCo.
- Reproduce evaluation on **dm_control locomotion suite** — DeepMind's reference humanoid / quadruped / biped environments.
- Pick a **primary benchmark per platform class** and a cross-check benchmark; defend the choice.
- Report on the four-axis **energy / stability / disturbance / terrain** standard chapter 07 writes.

## The three benchmarks

### HumanoidBench

**HumanoidBench** (Sferrazza et al. 2024, UC Berkeley, "HumanoidBench: Simulated Humanoid Benchmark for Whole-Body Locomotion and Manipulation") is a 2024 benchmark built around the **Unitree H1** humanoid in MuJoCo. It defines **27 whole-body tasks** spanning:

- **Locomotion** — walk, run, stand, crawl, sit.
- **Manipulation on the humanoid** — single-arm reach, bimanual pick, cabinet open, drawer, button, shelf place.
- **Composite whole-body** — carry, push, kick-ball, climb-stairs, sit-in-chair, highbar.

Each task has a standardised reward, success criterion, and eval protocol. The intent: compare whole-body policies (chapter 04) and hybrid policies (chapter 05) on a shared substrate so that a new H2O / OmniH2O / EWBC variant can be scored against the baseline authoritatively.

**Pick HumanoidBench when:**

- You are evaluating a **full humanoid** policy (chapter 04 territory).
- You want **task diversity** beyond "walk at 1 m/s".
- You need a reference the broader humanoid-learning community compares against.

**Caveats:**

- HumanoidBench's substrate is **MuJoCo**, not Isaac Lab. Policies trained in Isaac Lab must be evaluated on HumanoidBench's MuJoCo model — the sim-to-sim gap is real.
- Its humanoid is **one specific H1 URDF**. Transfer to your specific humanoid requires re-eval.
- HumanoidBench's manipulation tasks are **not** a substitute for mod-109's ManiSkill / RoboSuite / LIBERO portfolio. HumanoidBench is a whole-body test; it exercises the whole-body policy's ability to carry manipulation, not the manipulation policy itself.

### LocoMuJoCo

**LocoMuJoCo** (Al-Hafez et al., "LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Locomotion") is a multi-platform locomotion-only benchmark in MuJoCo. It ships:

- Multiple platforms — **bipeds** (Humanoid v4, Atlas, Talos), **quadrupeds** (Unitree A1), and the **Mujoco humanoid** reference — under one benchmarking harness.
- Reference motions for **imitation-learning evaluation** — demonstration traces that policies are scored against.
- Standard eval protocols — tracking error, smoothness, energy.

The intent: give the imitation / whole-body-tracking community a shared evaluation substrate across platforms so that a policy claimed to "work on bipeds" can be verified across the published biped catalogue.

**Pick LocoMuJoCo when:**

- You are evaluating a **quadruped or biped** (chapter 02 / 03 territory) and want multi-platform coverage.
- You are evaluating an **imitation-learning locomotion policy** that tracks a reference motion (H2O / OmniH2O / EWBC-style, chapter 04).
- You need a cross-platform coverage story for the module standard.

**Caveats:**

- The actuator models in LocoMuJoCo's MuJoCo are published-URDF defaults; they are not the real hardware's actuator model. Hardware transfer gap remains.
- LocoMuJoCo is less widely reported than HumanoidBench as of 2026; defend the pick against a reviewer who may not recognise the benchmark.

### dm_control locomotion suite

**dm_control** (Tunyasuvunakool et al., Tassa et al.) is DeepMind's MuJoCo wrapper and the publisher of the locomotion tasks the RL research community has compared against for years. The **locomotion suite** specifically includes:

- `humanoid-walk`, `humanoid-run`, `humanoid-stand`, `humanoid-bringup`.
- `quadruped-walk`, `quadruped-run`, `quadruped-escape`, `quadruped-fetch`.
- A **humanoid** with a sport-style URDF (the "CMU humanoid").

The intent: provide a stable baseline every RL paper compares to. dm_control predates HumanoidBench and LocoMuJoCo by years and is the baseline the longer-standing baselines (SAC / PPO / TD-MPC) are tuned against.

**Pick dm_control when:**

- You need a baseline that **every research reviewer will recognise**.
- You want **years-stable** environments whose scores can be compared to historical published numbers.
- You are doing **method research** (an RL algorithm, an architecture improvement) rather than platform-specific deployment research.

**Caveats:**

- dm_control's humanoid is an abstract one, not a real robot. The sim-to-real gap is not a dm_control concern.
- dm_control's rewards are reward-shaped; comparing "my score" vs "their score" requires matching the exact reward function (usually trivial via the suite's API, but check).

## Which benchmark per platform?

A pragmatic portfolio choice:

| Platform class | Primary benchmark | Cross-check |
|---|---|---|
| **Quadruped (any)** | **LocoMuJoCo (A1)** or your own Isaac Lab eval | dm_control `quadruped-*` |
| **Bipedal (Cassie / Berkeley Humanoid class)** | **LocoMuJoCo (Atlas / Talos / Humanoid v4)** or your own eval | dm_control `humanoid-*` |
| **Full humanoid** | **HumanoidBench** | **LocoMuJoCo humanoid** + dm_control's `humanoid-*` |

"Your own Isaac Lab eval" above is non-negotiable in parallel with the benchmark — the benchmark gives shared-ground comparison, your own eval gives platform-specific truth. Chapter 07 writes the eval's four-axis contract.

## The eval protocol per benchmark

### Standardised evaluation protocol (benchmark-agnostic skeleton)

```
1. Fix the random seed grid: at least 5 seeds (mod-107 ch 08 discipline applies).
2. Per task, run 20–50 trials per seed with a sampled initial state from
   the task's reset distribution.
3. Record:
     - Task-specific success / return.
     - Cost of transport (CoT = P_mech / (m g v)) over the trial.
     - Per-trial trajectory (for the stability / disturbance axes).
     - Wall-clock per step (for the latency contract).
4. Report an IQM (interquartile mean) and a bootstrap 95% confidence
   interval across (seed × trial) — the mod-107 reporting discipline.
5. Add a perturbation sweep (chapter 07 writes the protocol):
     - Impulse push at random body sites, N·s levels [5, 10, 20, 40].
     - Terrain-class sweep across the training envelope and 1 step beyond.
```

### HumanoidBench specifics

HumanoidBench ships a standard eval API — use it directly; do not hand-roll a different protocol unless you are comparing to a result that was itself hand-rolled.

```python
import humanoid_bench
env = humanoid_bench.make("h1-walk-v0")
obs, info = env.reset(seed=seed)
for t in range(1000):
    action = policy(obs)
    obs, reward, terminated, truncated, info = env.step(action)
    if terminated or truncated:
        break
```

### LocoMuJoCo specifics

LocoMuJoCo is designed as an imitation-learning benchmark; the reference motion is part of the task definition. Report **tracking error against the reference** in addition to task return — a policy that walks far but does not track the reference is scoring the wrong metric.

### dm_control specifics

dm_control's suite exposes rewards and task returns per episode; the convention is to report **episode return summed over 1000 steps**. For historical comparability, do not change the reward; report the return directly.

## Pitfalls in cross-benchmark comparisons

A promotion-review audience will push back on cross-benchmark comparisons. The pushbacks and the responses:

- **"HumanoidBench and LocoMuJoCo numbers do not agree."** They should not — different substrates, different URDFs, different reward functions. Report both; defend one as primary.
- **"The published HumanoidBench baseline is X; we got 1.5 X."** Verify you are evaluating with the **same** HumanoidBench version (frozen commit hash); the benchmark's reward or env may have changed. Publish your commit hash.
- **"Isaac Lab training; MuJoCo eval."** Expect a sim-to-sim gap. Report it as a known effect, measure it, and document the delta in the standard.
- **"The dm_control number from 2021 is 800; our 2026 result is 1000; that proves our method is better."** The 2021 baseline used a specific architecture / reward shaping / hyperparameters. The fair comparison re-runs the same baseline implementation on the same compute. Chapter 07 writes the discipline (matching the mod-107 ch 08 reporting standard).
- **"Our policy passes the benchmark but fails on the real robot."** The benchmark certified sim performance, not sim-to-real. The chapter 07 reporting standard includes the transfer-gap axis; always report it.

## Composition with mod-105 and chapter 07

The benchmark coverage of this chapter is **one axis** of the locomotion reporting standard. The three other axes come from chapter 07:

- **Energy efficiency** (CoT, mechanical-work-per-step). Reported per-benchmark where available (HumanoidBench exposes CoT); otherwise computed from the trajectory.
- **Stability margins** (push-recovery envelope, time-to-fall under disturbance, reduced-order-model margins).
- **Disturbance rejection** (impulse spectrum; a standardised impulse sweep applied over the benchmark tasks).
- **Terrain diversity** (coverage of the terrain-class envelope on which the policy is certified).

The chapter 07 standard requires **all four axes reported per policy**, not just the headline benchmark number. The design-review audience is explicitly instructed to reject any policy that reports only the headline.

## Common bugs

- **"HumanoidBench crashes on install."** HumanoidBench depends on specific MuJoCo + mjx versions; verify the pinned versions in the repository before troubleshooting.
- **"LocoMuJoCo's Atlas is slow."** Atlas has ~30 DoF and a stiff integrator; expect ~500 Hz sim per env. Use fewer envs than you would use for a Cassie-class biped.
- **"dm_control humanoid is returning near-zero reward even for a successful-looking walk."** dm_control's reward is tuned for the specific task; compare to the published baseline's return range before assuming your policy is broken.
- **"We report HumanoidBench on Isaac Lab-trained policies; the paper's number is on MuJoCo-trained."** Note the discrepancy in the report; do not pretend the numbers are comparable without the sim-to-sim gap documented.
- **"Our benchmark report has one number per task and nothing else."** Chapter 07 writes a four-axis standard; one number per task is insufficient for promotion.
- **"We ran 1 seed."** Chapter 07's reporting discipline is 5 seeds minimum, with IQM and bootstrap CI. One seed is noise.

## Summary

- **HumanoidBench** is the full-humanoid whole-body benchmark (27 tasks on the Unitree H1 in MuJoCo); primary for chapter 04 policies.
- **LocoMuJoCo** is the multi-platform (biped + quadruped) imitation-learning locomotion benchmark; primary for chapters 02–03 policies with reference-motion tracking, cross-check for chapter 04.
- **dm_control locomotion suite** is the historical-RL-baseline substrate; recognised everywhere, useful for method research, abstract from real robots.
- **Pick a primary per platform; cross-check with one other.** The portfolio is three benchmarks, not a single number.
- **Report in the chapter 07 four-axis standard** — the benchmark is one axis, not the whole report.
- **Isaac Lab training + MuJoCo evaluation** is standard practice in 2026; document the sim-to-sim gap as a known effect.

Chapter 07 picks up the locomotion / whole-body-control reporting standard — the four-axis protocol (energy, stability margins, disturbance rejection, terrain diversity) the organisation adopts on top of these benchmarks.
