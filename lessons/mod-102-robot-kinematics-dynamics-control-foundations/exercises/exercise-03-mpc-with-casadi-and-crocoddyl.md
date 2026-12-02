# exercise-03: MPC with CasADi and Crocoddyl

**Estimated effort:** 3 hours

## Objective

Ship two **nonlinear MPC baselines** for the same manipulator reaching task — one in `casadi` + IPOPT via direct multiple shooting, one in `crocoddyl` + FDDP — and compare them. The exercise builds the mental model of what an OCP actually solves, where the solvers differ on the same OCP, how the receding-horizon loop interacts with the solver's warm-start, and what each tool is good / bad at. It is the implementation companion to chapter 04.

## Prerequisites

- Chapter 04 (MPC with CasADi and Crocoddyl).
- Chapter 02 (dynamics) — the cost structure and dynamics equation come from here.
- A working install of `casadi`, `pinocchio`, and `crocoddyl`. The Pinocchio-CasADi bridge (`pinocchio.casadi`) is the standard way to pass `pinocchio` dynamics into `casadi`; alternatively, write a toy double-integrator or two-link arm dynamics symbolically.
- Exercise 01–02 are useful but not strictly required.

## Problem statement

### Part A — Define the OCP

1. Pick the system. Recommended default: a **planar 2-link arm** so the OCP stays small enough to converge every time. Stretch option: a **Franka Panda** with Pinocchio-CasADi bindings for the symbolic dynamics.
2. Write down the OCP explicitly in your notebook / README:

   - State `x = [q; q̇]`.
   - Control `u = τ`.
   - Dynamics `ẋ = f(x, u)` using `pinocchio::aba` (or your symbolic closed-form for a toy arm). Discretise with explicit RK4 at `Δt = 10 ms`.
   - Running cost: tracking of a desired end-effector position `‖x_ee(q) − x_ee_ref‖²` + control effort `‖u‖²` + joint-velocity regulariser `‖q̇‖²`.
   - Terminal cost: higher-weighted tracking at horizon end.
   - Inequality constraints: `τ_min ≤ u ≤ τ_max`, `q_min ≤ q ≤ q_max`.
   - Initial condition `x(0) = x_meas` and horizon `N = 40` (≈ 400 ms).

### Part B — CasADi implementation

3. Build the direct-multiple-shooting NLP in CasADi. Formulate decision variables as a stacked vector, assemble the cost, append dynamics-defect constraints, inequality constraints, and initial-condition constraint. Call `casadi.nlpsol("solver", "ipopt", ...)`.
4. Solve the OCP once from scratch at `x(0) = x_rest` with a target end-effector position 20 cm from rest. Report: wall-clock solve time, final cost, final joint torques, final end-effector position vs. target. Save the full trajectory for comparison.
5. Build a **receding-horizon loop** that simulates the system forward one step at a time, warm-starts the next solve from the previous solution (shift and append), and plots (a) end-effector tracking error vs. simulated time, (b) joint-torque commands vs. time, (c) per-cycle solve time with and without warm-start. Simulate for 5 s.

### Part C — Crocoddyl implementation

6. Build the equivalent OCP in `crocoddyl` using a `StateMultibody`, an `ActuationModelFull`, and a `CostModelSum` containing a frame-translation residual + a control residual + a state-regularisation residual (`crocoddyl` ships all of these). Compose `IntegratedActionModelEuler` per knot and a `ShootingProblem`.
7. Solve with `SolverFDDP`. Report solve time and final cost; compare to the CasADi solution.
8. Build the same receding-horizon loop for Crocoddyl and reproduce the three plots from Part B. Note where Crocoddyl's native ABA derivatives and DDP structure make the solve faster or slower than IPOPT on CasADi.

### Part D — Comparison and reflection

9. Overlay the end-effector tracking plots from the two implementations. Discuss any divergence — which is converging to a different local optimum, which is solving faster, how the hard-vs-soft-constraint handling differs (CasADi has hard torque limits; Crocoddyl FDDP would treat them as costs unless you upgrade to BoxFDDP / Constrained FDDP).
10. Perturb the system: at `t = 2 s`, apply an impulse torque disturbance on one joint. Re-run both MPCs. Which rejects the disturbance faster? Which stays stable with no re-tuning?
11. Write a **one-page decision memo** — "which MPC would you pick for a production manipulation application like a pick-and-place running at 100 Hz with hard torque limits, and why?" — grounded in the data you just produced.

## Requirements

- One repository under a scratch directory containing:
  - `ocp_definition.md` — the OCP written out explicitly.
  - `casadi_mpc.py` / `crocoddyl_mpc.py` — the two implementations.
  - `sim.py` — a shared simulator (RK4 on `pinocchio::aba` or your toy dynamics).
  - `run_part_b.py`, `run_part_c.py`, `run_part_d.py` — scripts producing the plots.
  - `decision_memo.md` — the one-page reflection from step 11.
- All solve-time numbers are reported with the hardware they were measured on (CPU, RAM) — MPC numbers without a hardware tag are not reusable.
- Cold-start and warm-start solve times are reported separately.

## Starter guidance

- The CasADi documentation has a clean direct-multiple-shooting OCP template (`docs/examples/python/vdp_multiple_shooting.py`). Start from that; replace the dynamics and costs.
- Crocoddyl's `examples/` folder ships `ur_reaching.py` — a close analogue to this exercise's Part C. Read it before writing yours.
- Warm-starting matters a lot for receding horizon. The pattern:

  ```python
  sol_prev = ...                 # previous full solution
  sol_warm = shift(sol_prev)     # drop the first step, append the last duplicated
  sol = solver(x0=sol_warm, ...)
  ```

- Horizon length `N` is the key tunable. Too short → MPC does not plan beyond the near future and can accept a locally-cheap but far-wrong policy. Too long → solve time explodes. Try `N ∈ {20, 40, 80, 120}` and record where solve time crosses your 10 ms budget.
- If IPOPT is slow on Pinocchio-CasADi dynamics, try SQP (`qpsol = "qpoases"` on CasADi's SQP wrapper) or HPIPM (`casadi.nlpsol("solver", "sqpmethod", nlp, {"qpsol": "qpoases"})`).
- Crocoddyl's FDDP sometimes "converges" to a state-trajectory that violates torque limits because it treats them as a cost. If this bothers you, switch to `crocoddyl.SolverBoxFDDP`, which handles box constraints on controls.

## Acceptance criteria

- [ ] OCP written out explicitly (state, control, dynamics, costs, constraints, horizon).
- [ ] CasADi MPC runs one-shot and receding-horizon; reports solve time, cold vs. warm.
- [ ] Crocoddyl MPC runs one-shot and receding-horizon; reports solve time.
- [ ] Both MPCs track the end-effector target with steady-state error < 5 mm.
- [ ] Comparison plot (CasADi vs. Crocoddyl) overlaid; divergence discussed.
- [ ] Disturbance-rejection experiment run, results reported.
- [ ] `decision_memo.md` names which tool you would ship and why, grounded in the data.

## Stretch goals

- **HPIPM / acados comparison.** Install `acados` (uses HPIPM underneath) and build the same OCP there. Compare receding-horizon solve time; HPIPM typically wins on well-conditioned manipulator OCPs.
- **Contact-aware OCP.** Add a point contact at the end effector (chapter 04, contact-aware MPC). Set the task as "push a block" — CasADi handles the contact constraint via equality; Crocoddyl uses its `ContactModel3D`.
- **Sampling MPC comparison.** Build an MPPI controller in `jax` or `pytorch` for the same OCP (chapter 04). Compare rollout-based quality vs. gradient-based MPC.
- **Chapter-07 preview — MPC warm-start to a learned policy.** Use your CasADi MPC to generate `N_demo = 500` successful trajectories under random initial conditions; train a small MLP policy (behavior cloning) that maps `x` to `u_mpc`; run the policy alone in the receding-horizon loop and measure the performance gap. This is the "distillation of MPC into a policy" preview that mod-107 / 108 pick up.
