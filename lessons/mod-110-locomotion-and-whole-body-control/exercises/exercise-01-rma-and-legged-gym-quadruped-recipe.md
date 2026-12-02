# exercise-01: RMA and legged-gym Quadruped Recipe

**Estimated effort:** 3 hours

## Objective

Reproduce the chapter-02 quadruped locomotion recipe on a reference platform (Unitree Go1 / Go2 / ANYmal-class) in Isaac Lab:

1. Train a baseline locomotion policy with **legged-gym / Isaac Lab**.
2. Add the **RMA** teacher–student layer — teacher with privileged env state, student with proprioceptive history.
3. Measure the chapter-07 four-axis report (energy, stability, disturbance, terrain) on both the baseline and the RMA student in simulation.
4. Defend the delta — does RMA actually help on your terrain envelope, or is the baseline already saturated?

The exercise is a **recipe reproduction + measurement drill**, not a novel-training drill. You are reproducing a published pipeline and reporting on it in the organisation's templated format.

## Prerequisites

- Chapter 01 of this module (decision rubric) and chapter 02 (quadruped recipe).
- Mod-105 (sim-to-real) — the DR axes chapter 02 references.
- Mod-107 (RL training) — the Isaac Lab massively-parallel substrate.
- A Linux workstation with a CUDA-capable GPU (≥ 16 GB VRAM); Isaac Sim + Isaac Lab installed.
- Weights & Biases project `robotics-ml-mod-110-ex01`.
- Choice of reference platform: Unitree Go1, Go2, or ANYmal — URDF available from the vendor or from the legged-gym / Isaac Lab references.

## Problem statement

### Part A — Baseline on legged-gym / Isaac Lab

Reproduce the baseline recipe from chapter 02:

1. Configure an Isaac Lab environment on your reference platform with the published config (joint-impedance PD at ~50 Hz; 4096 parallel envs; terrain curriculum — flat → slope → stairs).
2. Train with PPO for ~1B env steps or until the velocity-tracking reward plateaus.
3. Save the checkpoint. Record training curves in Wandb.

Produce `baseline-training.md` describing the config and training curve.

### Part B — RMA phase 1 (teacher)

Extend the baseline with the **privileged env encoder**:

1. Expose the privileged env state in the Isaac Lab observation — mass, friction coefficients, external force, terrain contact heights at foot sites (chapter 02 lists the specifics).
2. Encode them with an MLP into a `z_t` of dimension ~16.
3. Train the teacher policy that observes `(o_t, z_t)` with PPO for ~2–5B env steps.
4. Save the teacher checkpoint.

### Part C — RMA phase 2 (student)

Distil the teacher into a student that observes only proprioceptive history:

1. Freeze the teacher's action head.
2. Build an encoder `φ(h_t)` that takes 0.5 s of proprioceptive history (joint pos, joint vel, prev action — ~25 timesteps at 50 Hz) and predicts `z_t`.
3. Train φ via behaviour cloning on the teacher's rollouts (~500M env steps).
4. Save the student checkpoint.

### Part D — The chapter 07 four-axis report

For each of {baseline, RMA student}, run the chapter-07 report in simulation:

| Axis | Measurement |
|---|---|
| Energy | CoT at 1 m/s, 1.5 m/s, 2 m/s (steady state, 20 trials each) |
| Stability | 5th-percentile ZMP margin on 50 trials |
| Disturbance | Max impulse survived at ≥ 90% recovery, saggital + lateral |
| Terrain | Success rate on in-envelope + one-step-outside terrain |

Produce `four-axis-report.md` with both policies' numbers side-by-side and an interpretation.

### Part E — Defend the RMA delta

In `rma-delta-defence.md`, answer:

- Did RMA win on any axis? By how much?
- On which terrain class did RMA improve the most?
- Is the improvement bigger than the chapter-07 95% CI? If not, the measured delta is noise.
- If RMA did **not** improve (possible on moderate terrain), what does that tell you about the baseline's fitness?

### Part F — Hardware readiness checklist

Without deploying on hardware, produce a `hardware-readiness.md` that answers the chapter-02 sim-to-real checklist:

- [ ] DR axes covered (list each).
- [ ] Actuator identification step cited (either done, or marked as a mod-105 dependency).
- [ ] Latency randomisation covered.
- [ ] Transfer-eval protocol specified (what you would run if hardware was available).

## Requirements

- Baseline and RMA student checkpoints saved; Wandb runs linked.
- `baseline-training.md` describes the config.
- `four-axis-report.md` reports the chapter-07 metrics for both policies with 95% CI from at least 3 seeds.
- `rma-delta-defence.md` interprets the delta against the CI.
- `hardware-readiness.md` is the sim-to-real checklist for your platform.
- All reports cite the chapter numbers whose standards they follow.

## Starter guidance

- **Use the published Isaac Lab locomotion examples** as a starting point — do not hand-roll the environment. The `legged_robot` task family in Isaac Lab is the right starting point.
- **Match the published hyperparameters first**; do not tune before you have a working baseline.
- **If your GPU is < 16 GB**, drop to 2048 envs. Training will be slower but the recipe still works.
- **The proprioceptive-history window of 0.5 s at 50 Hz = 25 timesteps** is the published default. Shorter windows under-represent terrain context; longer windows add parameters without clear gain.
- **Terrain curriculum matters** — if you turn off the terrain curriculum, both baseline and RMA will look fine, and the RMA delta will disappear. The chapter 02 point is that RMA is for the terrain-variant case.
- **Push-recovery eval** can be done entirely in sim — Isaac Lab supports external-force application through its sensor API. Chapter 07's impulse spectrum is the protocol.
- **Reduced-order models** (LIPM / SLIP) for ZMP / CP margins can be computed from the recorded trajectory in post-processing; you do not need to extend the training loop.

## Acceptance criteria

- [ ] Baseline policy trained and converged on the reference platform.
- [ ] RMA teacher trained with privileged env encoder.
- [ ] RMA student distilled from teacher, proprioception-only.
- [ ] `four-axis-report.md` reports energy, stability, disturbance, and terrain coverage for both policies at 3+ seeds with 95% CI.
- [ ] `rma-delta-defence.md` interprets the delta against the CI and names the terrain classes where RMA helps / does not help.
- [ ] `hardware-readiness.md` enumerates the sim-to-real checklist state for the chosen platform.
- [ ] Reports cite chapter 02 / 05 / 07 standards appropriately.

## Stretch goals

- **Add a perceptive variant** — give the student an exteroceptive encoder (elevation map centred on the robot). Measure whether perception helps on the terrain-curriculum one-step-outside envelope. Cite the extreme-parkour literature for context.
- **Compose a residual over a classical whole-body QP** instead of using the RMA student end-to-end. Chapter 05's composition pattern 2. Measure the stability-margin delta.
- **Reproduce the published RMA success rate** on the specific terrain class the paper evaluates. Compare to your measurement; explain any gap.
- **Add a payload** at deploy-time — randomise a 0 – 6 kg payload at the start of each eval episode and measure the RMA student's adaptation time vs the baseline's.
- **Replace Walk These Ways-style gait commanding** on top of the baseline and measure whether gait flexibility (trot vs bound vs pronk) improves CoT at high speed. Chapter 02's cross-reference.
