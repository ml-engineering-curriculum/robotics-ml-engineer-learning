# exercise-04: Whole-Body-QP Controller Walkthrough

**Estimated effort:** 2 hours

## Objective

Implement the **working-depth whole-body QP** of chapter 05 on a quadruped (ANYmal or Solo) or a simple humanoid lower-body, against `pinocchio` dynamics and an open-source QP solver (`osqp`, `qpOASES`, or `proxQP`). The controller does not need to be production-stable; it needs to *compile correctly* — all the equations are assembled in the right places, with the right signs and dimensions, and produce plausible output on a static balance task. The goal is for the engineer to never again be mystified by what a WBQP controller actually is.

## Prerequisites

- Chapter 05 (whole-body QP).
- Chapter 02 (floating-base dynamics).
- Exercise 01 (Pinocchio floating-base familiarity).
- An install of `pinocchio`, `osqp` (or `qpOASES` or `proxQP`), `numpy`, `scipy`.

## Problem statement

### Part A — Assemble the floating-base model

1. Load a quadruped URDF (ANYmal B, Solo12, or MIT Cheetah) as a floating-base Pinocchio model. Identify by `model.getFrameId` the four foot-contact frames (`LF_FOOT`, `RF_FOOT`, `LH_FOOT`, `RH_FOOT` or whatever the URDF uses).
2. Set the base at a standing pose (base height ≈ nominal `0.5 m`, identity orientation, joint angles at the URDF's standing configuration). Verify forward kinematics places all four feet at `z ≈ 0`.

### Part B — Static-balance WBQP (all four feet in contact)

3. Build the decision vector `z = [v̇ ∈ ℝ^{nv}; τ ∈ ℝ^{n_j}; λ ∈ ℝ^{3·4}]` where `n_j = nv - 6` is the number of actuated joints.
4. Assemble the **dynamics equality**:
   - Full-model equation of motion with contact: `M v̇ + h = S^T τ + J_c^T λ` where `S` selects the actuated DoFs and `J_c` stacks the four 3D contact Jacobians.
   - Write it as `A_dyn z = b_dyn`; verify `A_dyn` has shape `(nv, dim(z))` and that the first 6 rows have zero in the `τ`-block (base is unactuated).
5. Assemble the **contact-kinematic equality**: `J_c v̇ + J̇_c v = 0`. Write as `A_con z = b_con`.
6. Assemble the **cost**:
   - **CoM task**: Jacobian `J_com` from `pin.jacobianCenterOfMass`, task reference `a_com,des = K_p · (x_com,ref − x_com) + K_d · (v_com,ref − v_com)`. Weight `w_com = 100`.
   - **Posture task**: `a_joint,des = K_p · (q_nom − q) + K_d · (0 − v)` on the actuated joint block only. Weight `w_posture = 0.1`.
   - **Regulariser on `τ` and `λ`**: `w_reg = 1e-6`.
   - Assemble into `Q`, `q_lin` so the cost is `½ z^T Q z + q_lin^T z`.
7. Assemble the **inequality constraints**:
   - **Friction cone (pyramidal, 4 facets per contact)**: `λ_x ≤ μ λ_z`, `−λ_x ≤ μ λ_z`, `λ_y ≤ μ λ_z`, `−λ_y ≤ μ λ_z`. Use `μ = 0.6`.
   - **Unilateral normal**: `λ_z ≥ 0`.
   - **Torque limits**: `τ_min ≤ τ ≤ τ_max`. Use the URDF-provided or vendor-provided limits.
8. Solve with OSQP (or another QP solver). Extract `τ` and apply it to the system's dynamics (`pin.aba(model, data, q, v, S^T @ τ + J_c^T @ λ)`); step forward with Euler integration at `1 ms`. The robot should stand in place with small residual motion.

### Part C — Static-balance stress tests

9. Shift the CoM reference `x_com,ref` by `+5 cm` in `x`. Re-run the controller. Verify: (a) the base translates to the new CoM target; (b) the ground-reaction forces redistribute (front feet carry more or less load); (c) no friction-cone constraint is violated.
10. Reduce `μ` from `0.6` to `0.2` (slippery floor). Re-run with the same CoM shift. Verify: the controller finds a new solution that stays inside the tighter friction cone — possibly at the cost of CoM-tracking error (lower-priority task being sacrificed).
11. Remove one foot from contact (lift the LF foot by resetting its position reference to `+0.1 m`). The WBQP should now solve a tripod-support problem — show the ground-reaction forces redistribute across the three remaining feet.

### Part D — Reflection

12. In a `writeup.md`:
    - Report the per-cycle QP solve time (warm-start on; cold-start reported separately).
    - List any infeasibility events and what caused them.
    - Compare the tripod-support result with the quadruped-support result — what changed in the solution structure?
    - Identify two next-steps you would take to turn this static-balance controller into a dynamic-walking controller (preview mod-110: gait scheduler, swing-foot task, contact-schedule-aware constraint changes).

## Requirements

- Code organised as:
  - `wbqp.py` — the QP assembly and solve.
  - `sim.py` — the Pinocchio-based simulation driver.
  - `scripts/` — one script per part (B, C).
  - `writeup.md` — the reflection from Part D.
- QP solver choice documented (OSQP or qpOASES or proxQP); warm-starting enabled.
- The friction-cone pyramid uses an explicit linearisation; no second-order-cone solver is required.
- All symbols in the code match the chapter-05 variable names (`z`, `M`, `h`, `S`, `J_c`, `λ`, `τ`); resist the urge to rename to project-local conventions.

## Starter guidance

- The LAAS-CNRS **`tsid`** library (task-space inverse dynamics) and ETH's **OpenSoT** are reference implementations of exactly this controller. Read their examples **after** writing yours — comparing against reference code before writing it defeats the learning.
- `pin.computeAllTerms(model, data, q, v)` populates `M`, `h`, `J_c`, `J̇_c` in one call; cheaper than four separate calls.
- The solve is fast enough (sub-millisecond for a quadruped) that you can run at 1 kHz on a laptop CPU with warm-starting; try it.
- Debug the dynamics equality first: with `τ = 0`, `λ = 0`, the solution `v̇` under gravity should match `pin.aba(model, data, q, v, zeros)` — if not, the sign of `h` or the selection matrix is wrong.
- If OSQP reports `infeasible`, the usual culprit is too-tight torque limits combined with an impossible CoM target — relax one at a time to localise.

## Acceptance criteria

- [ ] Part A — floating-base model loads; all four feet at `z ≈ 0` in the standing pose.
- [ ] Part B — QP assembles and solves in `< 2 ms` with warm-start; robot stays standing for `≥ 5 s` of simulated time with no drift beyond a few mm.
- [ ] Part C — CoM shift tracked within `5 mm`; ground-reaction forces redistribute correctly; friction cone respected under `μ = 0.2`; tripod-support solves and feet redistribute load.
- [ ] Part D — `writeup.md` written with solve-time numbers, failure-mode discussion, and the two next-step proposals for dynamic walking.

## Stretch goals

- **Gait scheduler.** Add a trot-gait scheduler that switches the contact set every ~200 ms (diagonal pairs alternating stance). Add a swing-foot task to the WBQP for each swing foot. Attempt a static trot in place (base does not translate); you will likely see instability — that is mod-110's territory.
- **Hierarchical QP.** Replace the weighted-sum formulation with a two-level hierarchical QP (`strict: dynamics, contact, friction, torque; soft: CoM, posture`). Compare behaviour at the friction-cone limit.
- **Perceive the ground.** Add a perturbation where the "ground" tilts by `5°` and the normal direction in the contact constraint changes. Demonstrate the controller adapts (this is a chapter-07 note: perception can feed the WBQP a terrain normal).
- **Run on a Humanoid.** Load a bipedal URDF (`example-robot-data`'s TALOS or Digit if available) and repeat Part B as a static double-support balance task.
