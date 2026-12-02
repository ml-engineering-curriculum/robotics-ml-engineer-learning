# exercise-02: sysID and Residual-Policy Recipe

**Estimated effort:** 3 hours

## Objective

Ship a **sysID + residual-policy** pipeline on your digital twin. Fit the actuator model, mass / inertia, and contact parameters from an excitation trace; write the structured sysID artefact chapter 03 specifies; train a bounded residual policy on top of your sim-trained base from exercise 01; and measure whether the residual closes the gen-gap to the "real" (Gazebo, or a second-sim stand-in). The exercise ships the sysID + residual-policy *recipe*, not a specific technique — the goal is to internalise the pipeline so it applies to the next robot the organisation onboards.

## Prerequisites

- Chapters 01, 02, and 03 of this module.
- Exercise 01 of this module — you need a sim-trained base policy and a working Gazebo eval harness.
- Mod-102 (dynamics library — Pinocchio or Drake is used in the fitting step).
- SciPy for nonlinear least squares; Gazebo and Isaac Lab from mod-104.
- A 6-DoF arm digital twin (Franka, xArm, UR5 — any of the Isaac Lab Menagerie assets will do). If you only have a mobile base or quadruped, adapt the sysID targets accordingly.

## Problem statement

You will run the full chapter-03 pipeline end-to-end: excitation trajectory → actuator-model fit → mass / inertia refinement → contact calibration → sysID artefact → residual-policy training → gen-gap eval.

### Part A — Excitation trajectory and recording

1. In Gazebo (your "real" stand-in), set up the arm with the `joint_trajectory_controller` from mod-104 chapter 03.
2. Design an excitation trajectory: per joint, a sum of 8 sinusoids with randomised phases, amplitudes scaled so no joint limit is touched, frequencies spanning 0.2–6 Hz. Execute each joint individually (others locked), then an all-joints version. 60 s each, controller rate ≥ 100 Hz.
3. Record `(q, q̇, τ_cmd, t)` into a rosbag (if Gazebo) or an equivalent npy per joint.
4. Deliverable: `excitation_run/` with the trajectories, bag files, and a trajectory-design script.

### Part B — Actuator-model fitting

5. Load the recording. Compute `q̇` and `q̈` with a Savitzky-Golay filter (chapter 03 sketch).
6. Use Pinocchio or Drake to compute the inverse-dynamics `τ_id = M(q) q̈ + h(q, q̇)` with CAD-nominal inertial parameters.
7. Fit the per-joint actuator model `τ_act = model(τ_cmd, params) = τ_id + K_v q̇ + τ_coul sign(q̇)`:
   - Parameters: `[T_d, τ_a, K_v, τ_coul, I_joint]`.
   - Use SciPy `least_squares` with bounds.
   - Cross-validate on a held-out window of the recording.
8. Report the 95 % CI for every parameter and every joint.

### Part C — Mass / inertia / contact

9. For a two-link subset of the arm, run a swing-test (release from rest at a known angle, record 3 s). Fit the damped-pendulum model to recover `m · L_c` and effective `I`.
10. Compare swing-test `m · L_c` to CAD; report the ratio per link.
11. For one object the task uses, run a slide test and a drop test to produce `(μ_s, μ_d, e)` for the gripper-pad + object pair.

### Part D — The sysID artefact

12. Author `sysid/panda_v3_<date>.yaml` matching chapter 03's structured-config schema. Fields: generation date, excitation-run S3 path, per-joint `{T_d, τ_a, K_v, τ_coul, I_joint, torque_limit}` with CIs, per-link `{mass, com, inertia_diag}`, per-contact-pair `{mu_s, mu_d, e}`.
13. Commit the file to the digital-twin repo. Compute the SHA256; this is `sysid_file_hash` from chapter 05 — log it on every subsequent training run.

### Part E — Retrain with sysID-narrowed DR

14. Update `dr_full_v1.yaml` from exercise 01: narrow the DR range on every axis sysID now pins. Save as `dr_full_v2.yaml`.
15. Retrain the base policy with the narrowed DR (shorter training horizon is fine). Save as `base_policy_sysid_v2`.
16. Measure regime-1 sim success and regime-2 nominal-Gazebo success; expect the regime-1 number to go up (less DR noise means easier learning) and regime-2 to stay comparable or improve.

### Part F — Residual policy on top of the base

17. Freeze `base_policy_sysid_v2`. Add a small residual head `π_δ` (2-layer MLP, 128-unit hidden, `tanh`-bounded output scaled to ± 10 % of the action range).
18. Combine as `a = clip(π_base(o) + α · π_δ(o, π_base(o)))` with `α` schedule: 0 for the first 10 Gazebo rollouts, then 0.1, 0.5, 1.0.
19. Train `π_δ` with PPO on real-robot (= Gazebo-proxy) rollouts for 50–200 episodes. Reward is the task reward.
20. Log the residual's output magnitude `||π_δ||` per step to `safety/*`. Add a monitor that falls back to the base if `||π_δ|| > ε_max`.

### Part G — Gen-gap eval

21. Evaluate three policies on perturbed Gazebo from exercise 01's `gazebo_perturbed` condition:
    - `base_policy_dr_full_v1` (exercise 01 output).
    - `base_policy_sysid_v2` (narrowed DR, no residual).
    - `base_policy_sysid_v2 + π_δ` (full stack).
22. Produce `REPORT.md`: regime-1 / regime-2 / regime-3 success per policy, gen-gap per policy, residual-magnitude histogram, failure-mode cases.

## Requirements

- Excitation trajectory respects joint limits; cross-validation residual RMS ≤ 2 × training-set RMS per joint.
- The sysID YAML is committed, hashed, and the hash is on every subsequent W&B run as `sysid_file_hash`.
- `dr_full_v2.yaml` is strictly narrower than `dr_full_v1.yaml` on the sysID-pinned axes.
- The residual head's output is bounded by construction (not by hope); a unit test asserts this.
- The residual-magnitude monitor fires on at least one `gazebo_perturbed` episode (prove the safety path works).
- `REPORT.md` contains the three success rates per policy, the two gen-gap deltas (sysID vs DR-only, residual vs sysID), and a paragraph on how much of the gen-gap each stage closed.

## Starter guidance

- The hardest axis to fit is **actuator delay**. Make sure your excitation includes high-frequency components (5–6 Hz); low-frequency sinusoids do not identify delay.
- When fitting `τ_coul`, use the smooth-coulomb approximation `τ_coul · tanh(k · q̇)` with `k ≈ 50`; the discontinuous `sign` kills the nonlinear-least-squares solver.
- If swing-test `m · L_c` disagrees with CAD by more than 20 %, the test is wrong — either the swing axis is not clean or the damping term dominates. Reduce damping by moving to a lower-friction configuration if possible.
- The residual PPO training uses tiny batches (~50 episodes). Clip the gradient aggressively; a residual exploding means the policy saturates the clip, which is worse than not having a residual.
- The gen-gap should narrow in the order DR-only → sysID+DR → sysID+DR+residual. If the residual *hurts* the gen-gap, the training data is too thin (collect more Gazebo rollouts) or the `α` schedule ramps too fast.

## Acceptance criteria

- [ ] Excitation data recorded; cross-validated actuator fit for every joint.
- [ ] Swing-test ratio to CAD within 15 % per tested link.
- [ ] Contact parameters recorded for one gripper-pad / object pair.
- [ ] `sysid/panda_v3_<date>.yaml` committed; SHA256 matches W&B `sysid_file_hash`.
- [ ] `dr_full_v2.yaml` is narrower than `dr_full_v1.yaml` on sysID-pinned axes (unit test asserts this).
- [ ] Residual training completes; `||π_δ||` monitor fires at least once on perturbed Gazebo.
- [ ] `REPORT.md` includes three policies, three regimes, per-stage gen-gap deltas, and a reflection paragraph on the sysID / DR / residual budget for this task.

## Stretch goals

- **RMA student + privileged teacher** instead of a residual. Train a privileged policy in sim with true `ξ` in the observation, distil into a history-conditioned student, compare against the residual stack. Chapter 03's RMA section covers the pattern.
- **Backlash identification.** Add a direction-reversing component to the excitation; fit a backlash term in the actuator model.
- **Per-unit sysID.** Run the excitation on two "unit instances" (two Gazebo worlds with different friction / delay parameters) and show that per-unit sysID beats a shared fit.
- **Controlled-dimensionality sysID.** Use a Bayesian fit (Stan / NumPyro) to get posterior distributions; use those directly as the DR distribution in the next training run.
- **sysID file CI.** Write a GitHub Action that, when `sysid/*.yaml` changes, runs a smoke test that loads the file into Isaac Sim and verifies the updated parameters do not break the digital-twin round-trip.
