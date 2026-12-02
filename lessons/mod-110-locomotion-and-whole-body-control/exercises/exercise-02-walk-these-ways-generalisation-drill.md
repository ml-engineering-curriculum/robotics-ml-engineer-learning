# exercise-02: Walk These Ways Generalisation Drill

**Estimated effort:** 2.5 hours

## Objective

Reproduce the **Walk These Ways** command-conditioned quadruped locomotion recipe (chapter 02) on a reference quadruped in Isaac Lab, then **drill the generalisation** the paper claims:

1. Train a single Walk These Ways policy that accepts (v_x, v_y, yaw_rate, gait_freq, phase_offsets).
2. Grid-evaluate the policy across the command space.
3. Measure which commands the policy supports well and which it does not — the generalisation surface.
4. Compare the generalisation surface to the training command distribution; identify where the policy is extrapolating vs interpolating.
5. Defend a **deployment envelope** for the WTW policy on your platform.

The exercise is about **command-space generalisation**, which is the 2026 production question WTW raises: "I trained on a command distribution; which commands can I actually hand the deployed policy?"

## Prerequisites

- Chapter 02 (Walk These Ways section).
- Chapter 07 (reporting standard — the four-axis report you will produce per command).
- Exercise 01 recommended (familiarity with the Isaac Lab quadruped environment).
- Linux + GPU as per exercise 01.
- Wandb project `robotics-ml-mod-110-ex02`.

## Problem statement

### Part A — Train the Walk These Ways baseline

1. Start from the exercise-01 baseline environment or a fresh Isaac Lab quadruped config.
2. Add the WTW command space:
   - `v_x ∈ [-1.0, 3.0]` m/s
   - `v_y ∈ [-0.6, 0.6]` m/s
   - `yaw_rate ∈ [-1.0, 1.0]` rad/s
   - `gait_frequency ∈ [1.5, 4.0]` Hz
   - `phase_offsets` ∈ {trot, pace, bound, pronk, stand}
3. Add the gait-tracking reward (chapter 02 — penalise deviation from the commanded contact schedule).
4. Train with PPO for ~2B env steps or until the velocity-tracking + gait-tracking reward both plateau.
5. Save the checkpoint.

Produce `wtw-training.md` describing the config, the reward components, and the training curve.

### Part B — Grid-evaluate the command space

Build a **command grid** that samples densely across the training range and sparsely into the extrapolation region:

```
v_x:          [-1.0, -0.5, 0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0]  # last two are extrap
yaw_rate:     [-1.0, -0.5, 0, 0.5, 1.0, 1.5]                            # last is extrap
gait:         {trot, pace, bound, pronk, stand}                         # all in-training
gait_freq:    [1.5, 2.5, 3.5, 4.5]                                      # last is extrap
```

For each command cell in this grid:

1. Run **5 trials per cell** at 10 s each on flat terrain.
2. Record velocity-tracking error, gait-tracking error, CoT, fall-rate.

Produce `command-grid.csv` with columns `v_x, yaw_rate, gait, gait_freq, trial, success, vel_err, gait_err, cot, fell`.

### Part C — Identify the generalisation surface

In `generalisation-surface.md`:

1. For each command axis, plot the mean metric vs the command value. Mark the training-distribution boundary.
2. Identify **three in-training commands that work well**, **three in-training commands that work poorly** (if any), and **three extrapolation commands that still work**.
3. Characterise the failure mode where the policy breaks — is it velocity-tracking, gait-tracking, or outright falls?

### Part D — Interaction between command axes

The command space is multi-dimensional; single-axis sweeps miss interactions. In `command-interactions.md`:

1. Pick two axes (e.g. `v_x × gait_freq`) and sweep them together on a 5×5 grid.
2. Heatmap the success rate.
3. Identify any "interaction cliff" — a cell where the policy fails even though neither axis alone would predict failure.

### Part E — Propose a deployment envelope

In `deployment-envelope.md`, propose the **deployment envelope** for this WTW policy on your platform:

- The region of command-space the policy supports at ≥ 90% success and acceptable CoT.
- The region where it degrades gracefully (reduce command, still succeeds) vs catastrophically (fall).
- A plain-English specification an operator (or a higher-level planner) can consume: "this policy accepts forward velocities up to 2.5 m/s at trot and pace; above 2.5 m/s only bound; lateral velocities up to 0.4 m/s; …".

### Part F — Defend the WTW choice over RMA

In `wtw-vs-rma.md`, defend (or challenge) chapter 02's rubric:

- When does WTW win over RMA on your platform?
- When would you choose RMA instead?
- Compose: is there a sensible WTW + RMA architecture (the 2024 "WTW + adaptation" extensions)?

## Requirements

- WTW policy trained and saved.
- `command-grid.csv` covers at least the grid above (~1000 trials; parallelise across Isaac Lab envs).
- `generalisation-surface.md` and `command-interactions.md` contain the analysis.
- `deployment-envelope.md` is a plain-language envelope document an operator could consume.
- `wtw-vs-rma.md` makes the rubric-defence argument.

## Starter guidance

- **The gait-tracking reward is load-bearing**; without it, WTW degenerates to a velocity-only policy (chapter 02 point). Verify the gait reward is on-weight.
- **The periodic clock** (φ ∈ [0, 1), as `sin`/`cos`) is the policy's phase input; include it in the observation.
- **Phase-offset commands** are typically encoded as 4D values (the phase of each foot in [0, 1)) or as a discrete gait identifier with a lookup table.
- **CoT per cell** is cheap to compute from the trajectory; include it.
- **Extrapolation commands should fail gracefully** — if they fail catastrophically, the training distribution is too narrow or the reward shaping is wrong.
- **Interaction effects** are common — gait-freq × velocity interactions in particular. Do not expect a monotone success-surface.
- **Deployment envelope** is a **region**, not a product of intervals. If success depends on (v_x, gait) jointly, the envelope says so.
- **Plot the training distribution overlay** on your single-axis plots so the reader sees where training ends and extrapolation begins.

## Acceptance criteria

- [ ] WTW policy trained with the published command distribution + gait-tracking reward.
- [ ] Command grid evaluated at ≥ 1000 trials with CoT, velocity-error, gait-error logged per cell.
- [ ] `generalisation-surface.md` names three in-training-good, three in-training-bad (if any), three extrapolation-good commands.
- [ ] `command-interactions.md` includes at least one 2D heatmap with an identified interaction effect.
- [ ] `deployment-envelope.md` is written as a plain-English envelope suitable for an operator or a higher-level planner.
- [ ] `wtw-vs-rma.md` makes the rubric-defence argument with evidence.

## Stretch goals

- **Compose WTW with RMA** — add an RMA-style privileged encoder on top of the WTW policy. Measure whether adaptation improves the envelope on unstructured terrain.
- **Add payload randomisation** — train with a 0 – 6 kg payload and measure the envelope with and without payload.
- **Generate the envelope as a fitted boundary** — fit an isotonic regression / SVM to the (command → success) data to produce a machine-readable envelope.
- **Compare three gaits (trot / bound / pronk) at the same velocity on CoT** — the CoT-vs-gait curve is the energy-efficiency story WTW enables.
- **Author a one-page envelope card** for the chapter-08 standard — format the envelope as the standard would consume it.
- **Run the WTW policy through the chapter-07 four-axis report** at the operator-chosen "typical command" and at the envelope-edge "worst-case command"; compare the two reports.
