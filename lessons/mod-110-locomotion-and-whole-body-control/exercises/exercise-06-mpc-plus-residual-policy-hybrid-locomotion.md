# exercise-06: MPC Plus Residual-Policy Hybrid Locomotion

**Estimated effort:** 3 hours

## Objective

Build and defend the **residual-policy over classical whole-body QP / MPC** composition (chapter 05, pattern 2) on a bipedal or quadruped platform. The exercise is explicitly cross-cutting: it exercises a mod-102 classical controller, a chapter-05 composition contract, a chapter-07 four-axis report, and a mock design-review defence against a controls audience.

By the end you have:

1. A classical whole-body QP (or OCS2 / Crocoddyl MPC) running on a reference platform in simulation.
2. A learned residual policy trained to augment the classical controller.
3. A measured comparison between {classical alone, residual alone, classical + residual} on the chapter-07 four-axis report.
4. A **design-review defence document** that would stand up in front of a controls team.

## Prerequisites

- Chapter 05 (MPC + learned hybrids).
- Chapter 07 (reporting standard).
- Mod-102 (whole-body QP / dynamics background).
- Mod-107 (RL training).
- Linux + GPU as per earlier exercises.
- One of:
  - **OCS2** installed (for the MPC-based variant), or
  - A local whole-body QP implementation (hand-written or borrowed from a published controller), or
  - **Crocoddyl** installed (biped-friendly MPC).
- Isaac Lab or MuJoCo + a quadruped or biped URDF.
- Wandb project `robotics-ml-mod-110-ex06`.

## Problem statement

### Part A — Classical baseline

Stand up the classical whole-body controller on your platform:

- Choose one of: whole-body QP (joint-impedance task stack, as chapter 05 describes); OCS2 for quadruped; Crocoddyl for biped.
- Implement at least four tasks in the stack:
  1. CoM / pelvis tracking.
  2. Swing-foot tracking (driven by a simple gait generator — alternating feet, fixed period).
  3. Base-orientation tracking (keep the torso upright).
  4. Joint-centering regularisation.
- Add contact-wrench constraints with a linearised friction cone.
- Verify the controller walks in simulation at ≥ 1 m/s.

Produce `classical-baseline.md` describing the task stack and the controller configuration.

### Part B — Learned residual

Train a residual policy that augments the classical controller:

1. **Observation:** joint pos / vel, base orientation + velocity, velocity command, the classical controller's commanded joint torque `τ_qp`.
2. **Action:** a residual torque `τ_res` bounded `‖τ_res‖ ≤ Δ_max` (chapter 05 safety constraint). Pick `Δ_max` as 20–30% of the actuator torque range.
3. **Reward:** standard velocity-tracking + stability penalties; identical to a pure-RL baseline.
4. **Training:** PPO in Isaac Lab, with the classical controller in the loop (so the residual is trained to augment, not replace, the classical).

Train for ≥ 500M env steps. Save the residual checkpoint.

### Part C — Three-policy comparison

On the chapter-07 four-axis report, compare:

- **Classical alone:** the controller from Part A, no residual.
- **Residual alone:** a pure-RL baseline from chapter 02 / 03 (reuse from exercise 01 or 03).
- **Classical + residual:** the composed stack.

For each policy, report:

| Axis | Metric |
|---|---|
| Energy | CoT at 1 m/s |
| Stability | 5th-percentile ZMP + CP margin |
| Disturbance | Max impulse @ 90% recovery |
| Terrain | Success in-envelope + one-step-outside |

Run at ≥ 3 seeds; report with IQM + 95% CI (chapter 07 discipline).

Produce `three-policy-report.md`.

### Part D — Oscillation and cancellation diagnostics

Chapter 05 names two specific failure modes of the composition — **rate-mismatch oscillation** and **residual cancellation**. Measure both:

1. **Rate-mismatch oscillation:** Run with the classical controller at 500 Hz and the residual at 50 Hz. FFT the final torque command; look for a peak at 50 Hz.
2. **Residual cancellation:** Log `‖τ_res‖ / (‖τ_qp‖ + ε)` over an episode; if the residual grows to dominate, cancellation is happening.

If either failure is present, mitigate (match rates; enforce the Δ_max bound) and re-measure.

Produce `failure-mode-diagnostics.md`.

### Part E — Controls-audience defence

In `controls-audience-defence.md`, write the design-review defence of the composition. Address:

1. **What is the certificate of behaviour?** For the composed stack, the certificate is the classical controller's Lyapunov-style argument in the nominal envelope, plus the chapter-07 report for the perturbed envelope.
2. **What is the residual's authority?** Pin the `Δ_max` bound numerically.
3. **What happens if the residual network has a NaN output?** The composition degrades gracefully to the classical controller alone.
4. **What is the ownership boundary?** The classical controller is the controls team's; the residual is the ML team's; the interface spec pins the bound.
5. **Why not just use the classical controller?** The chapter-07 delta (residual wins on which axis?).
6. **Why not just use the pure-RL policy?** The chapter-07 delta on stability margin (classical + residual should dominate pure RL on ZMP margin).

Rehearse the Q&A in `rehearsal.md` with at least 5 question–answer pairs.

### Part F — Chapter-08 standard entry

Produce `standard-entry.md` — the chapter-08 standard entry for this platform's hybrid architecture:

- Per-platform pin (chapter 02/03/04 recipe choice + chapter 05 hybrid choice + chapter 07 thresholds).
- Interface contract: `Δ_max`, loop rates, NaN-handling.
- Ownership boundary: controls team vs ML team.

## Requirements

- Classical whole-body controller working on your chosen platform.
- Learned residual trained with bounded norm and the classical in the loop.
- `three-policy-report.md` reports all three policies on the four axes with CI.
- `failure-mode-diagnostics.md` measures rate-mismatch oscillation and residual cancellation.
- `controls-audience-defence.md` + `rehearsal.md` + `standard-entry.md` all written.

## Starter guidance

- **The classical controller is the hard part**; do not hand-roll it from scratch if an existing implementation is available. OCS2's examples include ANYmal; Crocoddyl's include Talos.
- **The friction-cone linearisation** is a 4-facet pyramid in 2D-tangent space; 8-facet in 3D. 4 is often enough.
- **The learned residual's norm bound is enforced via a `tanh`-scaled output head**; do not rely on PPO's clipping to keep the residual bounded.
- **Train the residual with the classical controller in-the-loop in the Isaac Lab env**, not offline. If you train offline you will miss the oscillation mode.
- **Rate-mismatch mitigation** is simplest with both at the same rate. If you insist on different rates, add a low-pass filter on the residual.
- **A failed residual (NaN / Inf)** should produce a controller that still works (classical alone). Build the NaN-check as an interface contract, not a hope.
- **Match seeds** between the three policy comparisons — same seeds across classical / RL / composed ensure a fair CI.
- **The chapter-05 Dial-MPC path is out of scope for this exercise** — focus on the residual-over-classical composition.

## Acceptance criteria

- [ ] Classical controller walks on the chosen platform in simulation.
- [ ] Residual policy trained with bounded norm and classical-in-the-loop.
- [ ] `three-policy-report.md` reports classical / RL / composed on the four axes + CI.
- [ ] `failure-mode-diagnostics.md` measures both oscillation and cancellation.
- [ ] `controls-audience-defence.md` addresses the six defence questions.
- [ ] `rehearsal.md` has ≥ 5 Q&A pairs.
- [ ] `standard-entry.md` is chapter-08-grade.

## Stretch goals

- **Scale to a full humanoid** — swap the biped / quadruped URDF for Unitree H1; measure whether the hybrid composition scales (chapter 04's whole-body policies are the pure-RL baseline for comparison).
- **OCS2 or Crocoddyl warm-start** — replace the residual with a learned warm-start for the MPC (chapter 05 pattern 3). Compare.
- **Dial-MPC** — attempt the sampling-MPC + RL hybrid (chapter 05 pattern 4) on an agile humanoid task. Report the convergence delta.
- **Terrain adaptation over the composed stack** — add an RMA-style adaptation layer to the residual. Measure the terrain-coverage improvement.
- **Benchmark on HumanoidBench or LocoMuJoCo** — chapter 06's benchmark portfolio. Report as per chapter 07.
- **Hardware deployment plan** — without actually deploying, write a sim-to-real plan including the actuator-identification step (mod-105) and the thermal-envelope check.
- **Author the mod-111 hand-off** — produce the chapter-07 report + chapter-08 standard entry in the mod-111 ingest format (ISO 13482 evidence section, operator-interface spec, deployment envelope).
