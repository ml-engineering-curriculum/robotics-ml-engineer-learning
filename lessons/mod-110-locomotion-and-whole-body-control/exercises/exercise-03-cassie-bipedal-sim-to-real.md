# exercise-03: Cassie Bipedal Sim-to-Real

**Estimated effort:** 3 hours

## Objective

Reproduce the **Cassie sim-to-real RL** recipe (chapter 03) at the structural level on a Cassie-class URDF, in simulation only:

1. Train a Cassie-style bipedal policy with the periodic-clock + reference-motion structure in MuJoCo or Isaac Lab.
2. Measure the published sub-recipes' contributions individually — periodic clock, reference-motion reward, terrain curriculum, impulse-rejection curriculum.
3. Produce the chapter-07 four-axis report on the final policy.
4. Author the sim-to-real readiness checklist for deploying this policy on hardware.

This is a **recipe-ablation exercise**: you train the baseline, then remove each ingredient and measure the degradation. The goal is to internalise which parts of the published recipe are load-bearing.

Hardware deployment is optional and out-of-scope by default — the exercise is completable sim-only. The Cassie URDF and MuJoCo models are publicly available.

## Prerequisites

- Chapter 03 (Cassie recipe section).
- Chapter 07 (reporting standard).
- Mod-105 (sim-to-real).
- Linux + GPU as per exercise 01.
- MuJoCo 3.x and / or Isaac Lab installed.
- Cassie URDF / MuJoCo XML — publicly available from the Agility Robotics / Oregon State references; cite the specific version used.
- Wandb project `robotics-ml-mod-110-ex03`.

## Problem statement

### Part A — Train the baseline

Build a Cassie training environment with:

- Observation: joint positions / velocities, pelvis orientation + angular velocity, pelvis linear-velocity estimate, velocity command `(v_x, v_y, yaw_rate)`, periodic clock `[sin(2πφ), cos(2πφ)]`, gait command (phase offset + swing/stance ratio).
- Action: joint-position targets via PD at residual to nominal stance; PD at 2 kHz, policy at 40 Hz.
- Reward: linear/angular velocity tracking + periodic foot-contact tracking + reference-motion matching (soft) + torque / action-rate / height / orientation penalties.
- Curriculum: terrain (flat → stairs → random); external pushes with increasing magnitude.

Train with PPO for ≥ 1B env steps. Save the checkpoint.

Produce `baseline-training.md`.

### Part B — Ablate each sub-recipe

Train four ablation variants, each removing one ingredient:

| Variant | Removed |
|---|---|
| No-clock | Remove the periodic clock input from observations |
| No-reference | Remove the reference-motion reward term |
| No-terrain | Train on flat only, no terrain curriculum |
| No-push | Remove the external-push curriculum |

For each variant train for the same ~1B env steps, same seed structure. Save each checkpoint.

### Part C — Four-axis report per variant

Run the chapter-07 four-axis report on {baseline, no-clock, no-reference, no-terrain, no-push}:

| Axis | What to measure |
|---|---|
| Energy | CoT at 1.0 m/s, steady-state, 20 trials |
| Stability | 5th-percentile ZMP + CP margin, 50 trials |
| Disturbance | Max impulse survived @ 90% recovery, saggital + lateral |
| Terrain | In-envelope + one-step-outside success |

Produce `ablation-report.md` with a 5-variant × 4-axis table + interpretation.

### Part D — Ranking the ingredients

In `ingredient-ranking.md`:

1. Rank the four removed ingredients by how much the policy degrades without them.
2. The paper's claim is that the periodic clock and the reference-motion reward are the two most load-bearing. Does your data agree?
3. If disagree, defend your ranking with the evidence (plots / CIs).

### Part E — Sim-to-real readiness

Produce `sim-to-real-readiness.md` answering:

- [ ] Which DR axes are covered? List each with its range.
- [ ] What is the actuator model? Is it the published SEA model, or the default PD? If default, what gap do you expect on hardware?
- [ ] What is the observation-latency range in training? Match to hardware if known.
- [ ] Which Cassie hardware version would this policy deploy to? (Cite the URDF / MJCF version.)
- [ ] What transfer-eval protocol would you run on hardware if available? (Pull from chapter 07's disturbance / terrain protocol.)

### Part F — Perceptive hook (stretch)

For the stretch tier (optional): extend the student with an exteroceptive encoder on an elevation map or a depth image, and measure the gain on terrain with sparse footholds (gaps, stairs). Cite the specific perceptive-biped paper you borrow from.

## Requirements

- Baseline Cassie-style policy trained and saved.
- Four ablation variants trained and saved.
- `ablation-report.md` with 5-variant × 4-axis measurements and 95% CI.
- `ingredient-ranking.md` makes the ranking argument.
- `sim-to-real-readiness.md` answers the checklist.

## Starter guidance

- **The reference motion** can be either (a) a mocap walk retargeted to Cassie (Siekmann / OSU shared references) or (b) a hand-designed sinusoidal reference matched to the periodic clock. Either works for the exercise; cite which.
- **MuJoCo is the dominant Cassie sim**; Isaac Lab works too but the published configs lean MuJoCo. Pick one and stay in it.
- **Episode length** matters — short episodes (2 s) will under-sample the push curriculum. 10–20 s episodes are typical.
- **The ZMP computation** requires knowing the support polygon from foot contacts; log contact points per step and compute post-hoc.
- **Terrain curriculum for bipeds starts lower than for quadrupeds** — a 15° slope is a serious biped challenge. Chapter 03 note.
- **Removing the reference-motion reward** often produces an **emergent gait that is thermally unshippable** (over-driving actuators). The exercise point is to measure that.
- **Push curriculum** needs lateral pushes, not only saggital. Chapter 03 note.
- **Two-seed minimum** per variant; three is better. Chapter 07 discipline.

## Acceptance criteria

- [ ] Baseline + 4 ablations trained; checkpoints saved.
- [ ] `ablation-report.md` reports 5 × 4 cells with CI.
- [ ] `ingredient-ranking.md` makes the ranking argument against the paper's claim.
- [ ] `sim-to-real-readiness.md` answers each checklist item.
- [ ] Reports cite chapter 03 / 05 / 07 standards appropriately.

## Stretch goals

- **Berkeley Humanoid variant** — swap the Cassie URDF for the Berkeley Humanoid URDF; re-run the ablation. Compare the SEA (Cassie) vs QDD (Berkeley) delta.
- **Teacher-student layer** — add an RMA-style privileged encoder on top of the baseline; measure whether adaptation improves the one-step-outside terrain envelope.
- **Residual over whole-body QP** — chapter 05's composition 2. Add a classical whole-body QP (from your mod-102 background or a published Cassie controller) and train the policy as a residual. Measure the stability-margin delta.
- **Perceptive variant** — add an elevation-map encoder and measure gap / stair performance.
- **Reproduce the Siekmann et al. blind stair-traversal result** on your URDF; defend the published-vs-measured gap.
- **Reach the published 2 m/s ceiling** — gradually extend the command distribution and the actuator-torque budget. Does the policy hold? At what point does the recipe break?
