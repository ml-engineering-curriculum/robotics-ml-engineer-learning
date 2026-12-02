# exercise-01: EKF / UKF / Particle Filter Localisation Drill

**Estimated effort:** 2 hours

## Objective

Build muscle memory for the three canonical recursive Bayes filters on a shared, controlled problem — **2-D differential-drive base localisation against known range-bearing landmarks** — and develop the engineering discipline to tell whether your filter is actually tracking or lying about its covariance. The EKF, UKF, and particle filter you write here are literally the inner loops of `robot_localization`, `nav2_amcl`, and PX4's EKF2 at a conceptual level; after this exercise you can read those codebases and know what each block is doing.

## Prerequisites

- Chapters 01 and 02.
- Thrun, Burgard, Fox *Probabilistic Robotics* chapters 1–5 and 7.
- Python + NumPy; `matplotlib` for diagnostic plots. No ROS required for this drill (we will introduce ROS integration in exercise 03).

## Problem statement

### Part A — The world + the robot

1. Simulate a 20 × 20 m planar world with **5 known landmarks** at positions of your choice (name the positions explicitly; a diamond pattern plus one centre landmark is a convenient layout). The robot's true state is `(x, y, θ)`.
2. The robot executes a **lemniscate** (figure-8) trajectory over 60 s with linear velocity `v = 0.5 m/s` and angular velocity `ω` sampled from a sinusoid — enough to make at least two full loops. Integrate the true trajectory with dt = 0.05 s using the velocity motion model from chapter 01.
3. Generate **odometry readings** every step from the true motion with noise: `σ_trans = 0.02 m` added to `δ_trans`, `σ_rot = 0.01 rad` to each of `δ_rot1, δ_rot2`.
4. Generate **range-bearing measurements** every 5th step: for each landmark within `max_range = 6 m` and inside a `(-π/2, π/2)` field of view, produce `(r, bearing)` with noise `σ_r = 0.1 m`, `σ_bearing = 0.05 rad`. Not every landmark is visible at every step.
5. Log the raw sensor streams to disk (`odometry.csv`, `measurements.csv`, `ground_truth.csv`) so the three filters consume the *exact same* data.

### Part B — EKF

6. Implement a **2-D EKF** with state `x = (px, py, θ)`:
   - Motion model = Thrun odometry motion model (ch. 5.4).
   - Measurement model = range-bearing to a known landmark.
   - Use the **Joseph form** of the covariance update.
   - Wrap heading on every update.
   - Log `Σ` eigenvalues, `NIS` per update, and the trace of `Σ` over time.
7. Initialise with a reasonable prior (`μ₀` = known true pose, `Σ₀ = diag(0.1, 0.1, 0.05)`). Run and verify (a) mean error against ground truth stays below 10 cm / 3° over the trajectory, (b) NIS sits inside the χ²(2) 95 % confidence band.

### Part C — UKF

8. Implement the **UKF** on the same model using the symmetric sigma-point scheme (Julier-Uhlmann). Use `α = 1e-3, β = 2, κ = 0`. Propagate sigma points through `f` and `h` directly — no analytical Jacobians.
9. Re-run on the same logged data. Compare: trajectory error vs. the EKF, NIS vs. the EKF, wall-clock cost per update.

### Part D — Particle filter (AMCL-style)

10. Implement a **particle filter** with `N = 500` particles, systematic resampling triggered when `N_eff < N/2`, and the measurement likelihood accumulated in **log-space**. Initialise particles by sampling from a Gaussian around the true pose (for Part D-i) **and** by sampling uniformly over the world (for Part D-ii, global-localisation test).
11. For the global-localisation run, verify that the filter converges to a single cluster within 20 s. Plot particle count effective sample size `N_eff` over time.

### Part E — The kidnapped-robot test

12. In a second simulation pass, after 30 s of the trajectory, **teleport** the robot by 3 m in a random direction without informing the filters. Report each filter's behaviour:
   - EKF / UKF: expected to diverge (no multi-hypothesis state).
   - Particle filter: should recover if you enable **random-pose injection** at a low rate (1–5 % of particles per update when `recovery_alpha_slow` detects persistent low likelihood). Implement and demonstrate recovery.

### Part F — Diagnostic plots

13. Produce a small report with:
    - XY trajectory plot overlaying ground truth, EKF, UKF, PF.
    - Error-norm time series per filter.
    - NIS / NEES time series (NIS where measurements are present; NEES against logged ground truth).
    - Σ-eigenvalue time series for EKF / UKF.
    - Particle-effective-sample-size time series for PF.
    - Kidnapped-robot recovery plot showing PF convergence post-teleport.

## Requirements

- `pytest`-compatible test file demonstrating:
  - EKF stays inside χ² NIS band on at least 95 % of updates.
  - UKF stays inside χ² NIS band.
  - PF converges (final belief-cluster variance < 0.5 m²) within 20 s under uniform initialisation.
  - PF recovers from kidnap within 15 s with random-pose injection enabled.
- Shared sensor-data loader so the three filters consume identical inputs (reproducibility).
- All random seeds fixed and documented at the top of each file.
- No hidden global state; filters packaged as classes with `predict(u)`, `update(z, landmarks)`, `nis`, and `estimate()` methods.

## Starter guidance

- The chapter-02 skeleton has the EKF scaffolding; port it, and factor out `F_jacobian`, `H_jacobian`, and the `wrap` utility into a shared module.
- Start the UKF with a toy state (`n=1`, scalar case) to get the sigma-point weights right, then generalise to `n=3`.
- For the PF, work in log-space for all likelihoods: log-sum-exp trick on weight normalisation, `-inf` as the "zero weight" sentinel. Verify no underflow by running with 10 landmarks and the full likelihood product.
- NIS debugging: when a filter's NIS runs persistently high, inflate `Q` and watch it come back into band — this is the NIS-based covariance tuner loop.
- Keep the simulation and the filter in separate processes / modules; the filter should never see ground truth.

## Acceptance criteria

- [ ] All three filters implemented and runnable from a single `python run_filters.py` entry point.
- [ ] Shared logged data; identical inputs across filters.
- [ ] NIS inside χ²(2) 95 % band for ≥ 95 % of EKF and UKF updates.
- [ ] PF converges from global (uniform) initialisation within 20 s.
- [ ] PF recovers from the kidnapped-robot teleport within 15 s.
- [ ] Report plots match the list in Part F and demonstrate the engineer can interpret each.
- [ ] `pytest` passes cleanly.
- [ ] Code is organised, type-hinted, and has no silent broadcasting bugs (`numpy` warnings on at the top of each file).

## Stretch goals

- **Replace the odometry motion model with a velocity motion model** and tune `α₁..α₆` from scratch; demonstrate the filter is sensitive to tuning and quantify how far off you can get before NIS leaves the band.
- **Rao-Blackwellised PF (FastSLAM-lite).** Add a per-particle EKF over the *landmark positions*, bootstrapped from the initial measurement. Localise and map simultaneously; evaluate landmark-position RMSE against ground truth.
- **Invariant EKF on `SE(2)`.** Port the EKF to a right-invariant formulation on the `SE(2)` group and demonstrate improved consistency on aggressive-motion segments.
- **ROS 2 wrapper.** Wrap your EKF as a ROS 2 node reading `/odom` and a synthetic `/landmarks` topic, publishing `/pose_with_covariance`. Round-trip through `rosbag2` on a replay.
- **Compare against `robot_localization`.** Feed the same logged data through `robot_localization`'s EKF node and plot the two outputs side by side. Identify three concrete configuration differences that drive any residual gap.
