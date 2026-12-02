# exercise-01: Forward / Inverse Kinematics with Pinocchio

**Estimated effort:** 2 hours

## Objective

Build muscle memory for `pinocchio` on both a **fixed-base 7-DoF arm** (Franka Panda URDF) and a **floating-base legged body** (ANYmal B or MIT Cheetah URDF). Implement forward kinematics against a known target, implement a damped-least-squares CLIK inverse-kinematics solver with a null-space secondary task, and understand what breaks near a singularity. This exercise is the engineering on-ramp for every chapter that follows — the Jacobian you implement here is the Jacobian chapter 03's impedance controller will invert.

## Prerequisites

- Chapter 01 (forward and inverse kinematics).
- A Python environment with `pinocchio` installed (`conda install -c conda-forge pinocchio` or `pip install pin`), `numpy`, and `example-robot-data` (ships the URDFs).
- Familiarity with `SE(3)` from mod-101 chapter 03.

## Problem statement

### Part A — Forward kinematics on the Franka Panda

1. Load `example-robot-data`'s Panda URDF as a **fixed-base** Pinocchio model. Print `model.nq`, `model.nv`, the joint names, and the frame names.
2. For `q_home = pin.neutral(model)`, compute the end-effector pose `T_world_ee` at frame `panda_hand`. Confirm that it matches the documented home-pose of the Panda (within `1e-6`) — if it does not, you have a frame-convention mismatch.
3. Sweep each joint through its limits (`model.lowerPositionLimit`, `model.upperPositionLimit`) with the others held at zero. For each sweep, log the end-effector position and plot `x_world`, `y_world`, `z_world` vs. joint angle. Identify which joints primarily translate the end effector vs. rotate it.
4. Compute the end-effector `pin.LOCAL`, `pin.WORLD`, and `pin.LOCAL_WORLD_ALIGNED` Jacobians at `q_home`. Explain in your own words what each represents by showing a small input-velocity vector in each and reading off the resulting Cartesian twist.

### Part B — Damped-least-squares IK + null-space posture

5. Implement a **CLIK** (closed-loop inverse kinematics) solver with the signature:

   ```python
   def clik(q0, T_target, max_iter=200, eps=1e-4, lam_min=1e-6, lam_max=1e-2):
       ...
       return q_sol, converged, iters
   ```

   Use the body-frame error `e = pin.log6(T_target.actInv(T_current))` and the `pin.LOCAL` Jacobian. Damping should **adapt** — smaller far from singularities, larger near them (a simple schedule: `lam = lam_max · exp(-cond(J)/cond_threshold)`, or a fixed `lam = max(lam_min, something)`). The integrator must be `pin.integrate` (Lie-algebra correct), not Euclidean `q += dq`.

6. Add a **null-space posture task** that pulls joints toward `q_home` using the kinematic null-space projector `N = I - J_pinv @ J` (you may use the dynamically-consistent variant if you got through chapter 03). Demonstrate on a reachable pose that the posture task does not perturb end-effector convergence (end-effector error stays below `eps` while `‖q - q_home‖` decreases).

7. Pick five target poses: (a) in the dexterous workspace, (b) at the arm's reach boundary, (c) near a shoulder singularity (end-effector directly above the shoulder joint), (d) near a wrist singularity (joint-5 near zero), (e) kinematically infeasible (outside the workspace). Characterise your solver's behaviour on each — number of iterations, final error, did it converge, what happened to the damping schedule.

### Part C — Floating-base kinematics

8. Load a quadruped URDF (ANYmal B, MIT Cheetah 3, or `example-robot-data`'s Solo12) as a **floating-base** Pinocchio model with `pin.JointModelFreeFlyer()`. Confirm `model.nq = 7 + n_joints` and `model.nv = 6 + n_joints`.

9. Place the base at `(x=0, y=0, z=0.5)` with identity orientation; set joint angles to the robot's standing pose. Compute each foot's world-frame pose. Verify that all four feet are at `z ≈ 0`; if not, identify whether the URDF nominal configuration is standing or lying.

10. Compute each foot's `LOCAL_WORLD_ALIGNED` Jacobian. Explain which columns correspond to the floating-base DoF, which to each leg's joints, and why the other legs' columns are zero for a given foot's Jacobian.

11. **Lie-algebra integration check.** Produce a random `v` of size `model.nv` (floating-base velocity included) and integrate with `pin.integrate(model, q, v * dt)`. Verify (a) the quaternion in the result is unit-norm to within numerical precision, (b) a Euclidean `q += v * dt` would have broken the quaternion.

## Requirements

- All code committed under a scratch directory of your choice (the curriculum repo is read-only for exercise artefacts; the solutions repo is where authoritative solutions live).
- `clik` must be a single function; no hidden global state.
- Include a `pytest`-compatible test file demonstrating convergence on at least two reachable poses and graceful non-convergence (bounded `q`, convergence flag false, finite iteration count) on the infeasible pose.
- Every file documents its Pinocchio version and the URDF source at the top.
- Plots for Part A step 3 live in a notebook or a `results/` folder.

## Starter guidance

- The `pinocchio` C++ API docs and the `pinocchio/bindings/python/examples/` folder in the Pinocchio repo have working templates for FK, Jacobian, and inverse-kinematics code.
- The *Stack-of-Tasks* `pink` library has a readable CLIK implementation you can reference for the structure — do not copy it wholesale; build your own and compare.
- Three debugging habits worth internalising from this exercise:
  1. When FK looks wrong, print the frame tree (`pin.printModel`) and manually walk the parent chain for the problematic frame.
  2. When IK diverges, log `cond(J J^T)` per iteration — spikes identify the singularity.
  3. When floating-base integration goes wrong, check `np.linalg.norm(q[3:7]) - 1` — any drift indicates a non-Lie-algebra update somewhere.
- For the singularity poses, the Franka datasheet names the singularity surfaces explicitly; use them as truth.

## Acceptance criteria

- [ ] Part A — FK output at `q_home` matches the Panda datasheet pose to `1e-6`; per-joint sweeps are plotted; Jacobian-frame explanation is written and demonstrates the engineer can translate a twist between `LOCAL`, `WORLD`, and `LOCAL_WORLD_ALIGNED`.
- [ ] Part B — `clik` converges on the first two target poses in `<50` iterations; on the singular poses it either converges with bounded iterations or returns `converged=False` with the solve staying bounded; null-space posture term demonstrably reduces `‖q − q_home‖` without perturbing primary-task convergence.
- [ ] Part C — Floating-base model loads correctly; foot-pose check is correct; Jacobian column analysis is written; Lie-algebra integration verified.
- [ ] `pytest` passes cleanly.
- [ ] Code is organised into reusable functions (not a single flat notebook).

## Stretch goals

- **Compare DLS to TRAC-IK.** Install `trac_ik_python` and run both on the same target-pose list. Compare convergence time, success rate, and the effect of joint-limit handling.
- **Add a collision-gradient null-space term.** Use `pinocchio`'s FCL bindings (`pinocchio.collision`) or `hppfcl` to compute signed distance between arm links and a virtual obstacle; add a repulsive null-space torque / velocity and demonstrate the arm avoids the obstacle.
- **Visualise in Meshcat.** Stream `q` into `pinocchio.visualize.MeshcatVisualizer` during CLIK iteration so you can see the Lie-algebra steps as a smooth animation.
- **Port the same CLIK to Drake's `InverseKinematics`** and compare behaviour on the same target poses. Note where Drake's constraint-handling differs.
