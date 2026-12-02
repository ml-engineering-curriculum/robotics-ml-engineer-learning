# A Working-Depth Whole-Body-QP Controller

## Motivation

A humanoid stand-up, a quadruped trot, a bimanual humanoid folding a towel — none of these can be controlled by a single task-space controller or a single MPC output. They are **multi-task, contact-constrained, redundantly-actuated** problems: the robot is trying to track a centre-of-mass reference *and* a swing-foot reference *and* a hand pose *and* a posture, while respecting friction cones at every stance foot, torque limits at every joint, and joint-position limits on the whole body.

The workhorse solution — developed by the DLR / LAAS / ETH / IIT line over the last 20 years and shipped in some form on every humanoid in production (Atlas, HRP, TALOS, Cassie, Digit, Optimus, Figure, G1) — is the **whole-body QP**: at every control cycle (0.5–2 kHz), solve a quadratic program for the joint accelerations, torques, and contact forces that best satisfy a *stack of weighted tasks* under the robot's constrained equation of motion and inequality limits.

This chapter walks the engineer through the construction and **working-depth implementation** of such a controller — enough to read a Drake `InverseDynamicsController` or OpenSoT task configuration, to debug an IIT XBotCore stack, to write the inner loop of an Isaac-Lab-trained-policy-wrapping safety layer, and to hand the result off to the Crocoddyl / OCS2 MPC above (chapter 04) or the learned policy (chapter 07). Deep solver authoring — custom null-space-of-active-constraints algorithms, novel warm-starting heuristics, proving recursive feasibility — belongs to the planned `robotics-controls-engineer` track.

## Learning objectives

- Assemble the **floating-base, contact-constrained equation of motion** from chapter 02 and name the decision variables of the whole-body QP.
- Compose a **stack of weighted tasks** (CoM, swing-foot, hand, posture, orientation) and know how task-space error becomes a QP residual.
- Author the **friction-cone constraint** (linearised pyramidal form) and the **unilateral-contact constraint** on normal force.
- Compare the **weighted-sum** (soft-priority) and **hierarchical QP** (hard-priority stack-of-tasks) formulations and know when each is used.
- Implement a minimal whole-body QP for a quadruped or humanoid against `pinocchio` dynamics and a convex QP solver (**OSQP**, **qpOASES**, **proxQP**, **HPIPM**).
- Debug the common failure modes — infeasibility on contact-change transitions, chattering on friction-cone edges, task conflicts, ill-conditioned mass matrices.

## Reading pointers

- Lynch & Park *Modern Robotics*, chapter 12.3 (hybrid motion-force control under constraints), chapter 13 (robots on wheels, as the simplest constrained case).
- L. Sentis, O. Khatib. *Synthesis of whole-body behaviours through hierarchical control of behavioural primitives*. International Journal of Humanoid Robotics, 2005. The stack-of-tasks foundation.
- N. Mansard, F. Chaumette. *Task sequencing for high-level sensor-based control*. IEEE Transactions on Robotics, 2007. Priority stacks.
- A. Escande, N. Mansard, P-B. Wieber. *Hierarchical quadratic programming: fast online humanoid-robot motion generation*. IJRR, 2014. The HQP formulation.
- S. Feng et al. *Optimization-based full-body control for the DARPA Robotics Challenge*. Journal of Field Robotics, 2015. The Atlas whole-body QP writeup.
- S. Kuindersma et al. *Optimization-based locomotion planning, estimation, and control design for the Atlas humanoid robot*. Autonomous Robots, 2016. The Atlas controller stack.
- IIT **OpenSoT** and ETH **TOWR / ControlToolbox / OCS2** and LAAS **TSID** — reference implementations.
- `proxQP` (INRIA), `OSQP`, `qpOASES`, `HPIPM` — QP solver documentation.

## Core concepts

### The decision vector and the dynamics constraint

Pick decision variables **`z = [v̇ ; τ ; λ]`** where:

- `v̇ ∈ ℝ^{6+n}` — generalised acceleration (6 for floating base + `n` actuated joints).
- `τ ∈ ℝ^n` — actuated joint torques.
- `λ ∈ ℝ^{3m}` — contact wrench stacked over `m` contact points (point-contact 3D force; patch-contact 6D wrench).

The dynamics enters as a **linear equality constraint** (because at a frozen `(q, v)` the equation is linear in `z`):

```
M(q) v̇  +  h(q, v)  =  S^T τ  +  J_c(q)^T λ
```

In standard-form `A_eq z = b_eq`:

```
A_eq = [ M | −S^T | −J_c^T ]       (one block row per equation, 6+n rows)
b_eq = −h(q, v)
```

The first six rows (base DoF) are the **unactuated** rows — `S^T τ` has zero contribution there, so this row is `M_base v̇ + h_base = J_c,base^T λ` and *entirely determines the physical consistency* of the chosen contact forces and base acceleration.

### Tasks as quadratic costs

A **task** is an acceleration residual: a desired task-space acceleration `a_des` that the task Jacobian maps onto `v̇`. For a task with Jacobian `J_t`:

```
a_task = J_t v̇ + J̇_t v              # from kinematics
r_t    = J_t v̇ + J̇_t v − a_des       # residual
```

The task cost contribution is `w_t ‖r_t‖²`. Common tasks:

- **CoM task** — Jacobian of the centre-of-mass position; `a_des = ẍ_com,ref + K_d (ẋ_com,ref − ẋ_com) + K_p (x_com,ref − x_com)`.
- **Swing-foot task** — Jacobian of the swing-foot frame; `a_des` a smooth polynomial over the step.
- **End-effector / hand task** — Jacobian of the gripper frame; `a_des` from a Cartesian impedance law (chapter 03).
- **Base-orientation task** — regulates the base pitch / roll / yaw to a nominal.
- **Posture task** — regulates joints to a nominal configuration, `a_des = K_p (q_nom − q) + K_d (0 − v_joints)`.

Expand `r_t` and the QP cost becomes `½ z^T Q z + q^T z` with `Q`, `q` assembled by stacking the tasks. In matrix form: `Q = Σ_t w_t J_t^T J_t`, `q = Σ_t w_t J_t^T (J̇_t v − a_des)` (only the acceleration block of `z` contributes; the `τ, λ` blocks get a small regulariser).

### Contact constraints — the three ingredients

**Contact kinematic constraint (stance foot).** A foot in stance has no acceleration; projecting `v̇` through the contact Jacobian:

```
J_c(q) v̇  +  J̇_c(q) v  =  0           (3 or 6 equations per contact)
```

This is a **linear equality** on `z`. Append to `A_eq`, `b_eq`.

**Unilateral normal force.** The contact can push but not pull: `λ_normal ≥ 0`. Linear inequality in `z`.

**Friction-cone constraint.** The tangential force is bounded by Coulomb friction: `‖λ_tangent‖ ≤ μ λ_normal`. This is a second-order-cone constraint. Most whole-body QPs **linearise** it as a pyramid (4 or 8 facets):

```
−μ λ_normal ≤ λ_tangent,i ≤ μ λ_normal,       i ∈ {x, y}
```

with 4 facets, or an 8-facet pyramid for tighter approximation. The linearised version turns the problem into a linear-inequality QP that OSQP / qpOASES / HPIPM solve in sub-millisecond on 30+ DoF humanoids.

### Inequality constraints

- **Joint-torque limits.** `τ_min ≤ τ ≤ τ_max`. Linear in `z`.
- **Joint-acceleration limits** (optional, prevents jerk). `v̇_min ≤ v̇ ≤ v̇_max`.
- **Joint-position limits via braking distance.** Predict the time to joint limit using `v`, `v̇`; constrain `v̇` to allow stopping before the limit. A common construction: `v̇_joint_i ≤ 2 (q_max − q_i − v_i Δt) / Δt²` for a horizon `Δt` ahead; symmetric for lower limit.
- **Centre-of-pressure (CoP) inside support polygon.** For patch-contact feet, decomposes into bounds on the contact wrench.
- **Self-collision avoidance.** For each pair of close links, a linearised signed-distance-field inequality on `v̇`.

Stacking everything, the QP has `6 + n + 3m + (friction facets) + (joint-torque limits) + (joint-acceleration limits)` constraints — typically a few hundred rows on a 30-DoF humanoid, well within what OSQP / HPIPM handle at kHz.

### Weighted-sum vs. hierarchical QP

**Weighted-sum QP (what most production stacks ship).** All tasks live in the same `Q`, scaled by weights `w_t` that encode priority:

```
w_CoM        >> w_swing-foot   >> w_hand   >> w_posture
```

Simple, fast, well-understood. The downside: a low-weight task can steal a tiny fraction of the solve direction, so priorities are not *strict*. In practice this is acceptable for walking / manipulation because the weights are separated by several orders of magnitude.

**Hierarchical QP (HQP, Escande-Mansard-Wieber 2014).** Solves a cascade of QPs: first the top-priority task, with all lower priorities ignored; then the second priority, constrained to not perturb the first's optimum; and so on. Strict priority ordering; more expensive but provably respects a priority stack.

Rule of thumb: **weighted-sum until it hurts, then HQP**. Most production stacks (Atlas, Digit, TALOS) ship weighted-sum with tuned weights and a few strict constraints for safety-critical tasks.

### Solvers

QPs with a few hundred variables and a few hundred constraints, with warm-starting, run in 100 µs – 1 ms on a laptop CPU. Choices:

- **OSQP** — operator-splitting, open-source, Python/C/C++. Robust, good at infeasibility certificates. Default for many research stacks.
- **qpOASES** — active-set SQP, deterministic iteration count. Faster to warm-start on problems with few active-set changes; the one most legged-locomotion stacks reach for.
- **proxQP** (INRIA) — proximal method with hard inequality handling. Newer; the Stack-of-Tasks group's modern default.
- **HPIPM** — interior-point with condensing for OCP/QP structure. Shines on MPC where the QP comes out of an OCP transcription; co-developed with the `acados` NMPC framework.

Picking a solver is less important than **profiling the warm-start pattern** of your stack — the same QP class solved thousands of times per second lives or dies by whether the solver reuses state across calls.

### The two-layer loop

The production pattern is:

- **MPC (chapter 04)** at 20–200 Hz on a reduced-order model emits a `(com_ref, swing_foot_ref, contact_schedule)` reference trajectory.
- **Whole-body QP** at 500 Hz – 1 kHz consumes that reference, solves for `(v̇, τ, λ)` on the full-order model, and emits `τ` to the joint actuators.
- **Joint-level feedback** at 1–10 kHz on the motor-driver side closes a current / torque loop; outside the engineer's scope for this chapter.

The hand-off contract between MPC and WBQP is a small set of reference signals plus a contact schedule. Chapter 07 then names where a learned policy sits in this loop — commonly replacing the MPC's choice of swing-foot reference or residualising the WBQP's output.

## A minimal WBQP in code — sketch

```python
import numpy as np
import pinocchio as pin
import osqp
from scipy import sparse

model = pin.buildModelFromUrdf("anymal.urdf", pin.JointModelFreeFlyer())
data  = model.createData()
n, nv = model.njoints, model.nv  # nv = 6 + 12 = 18 for a quadruped

def build_qp(q, v, com_ref, swing_ref, contact_feet_ids, swing_feet_ids):
    pin.computeAllTerms(model, data, q, v)
    pin.updateFramePlacements(model, data)
    M = data.M
    h = data.nle                                   # C v + g
    S_T = np.vstack([np.zeros((6, 12)), np.eye(12)])

    m = len(contact_feet_ids)
    J_c   = np.vstack([pin.getFrameJacobian(model, data, fid, pin.LOCAL_WORLD_ALIGNED)[:3] for fid in contact_feet_ids])
    dJ_v  = np.hstack([pin.getFrameClassicalAcceleration(model, data, fid, pin.LOCAL_WORLD_ALIGNED).linear for fid in contact_feet_ids])

    # z = [vdot (nv); tau (12); lambda (3m)]
    dim_z = nv + 12 + 3 * m

    # Equality: dynamics + contact kinematic
    A_dyn = np.hstack([M, -S_T, -J_c.T])           # (nv) x dim_z
    b_dyn = -h
    A_con = np.hstack([J_c, np.zeros((3*m, 12)), np.zeros((3*m, 3*m))])
    b_con = -dJ_v
    A_eq = np.vstack([A_dyn, A_con])
    b_eq = np.concatenate([b_dyn, b_con])

    # Costs: CoM task + swing-foot task + posture task + regularisers
    Q = np.zeros((dim_z, dim_z))
    q_lin = np.zeros(dim_z)

    # CoM task  a_com = J_com vdot + Jdot_com v,  weight w_com
    J_com = pin.jacobianCenterOfMass(model, data, q)
    a_des_com = compute_com_desired_accel(com_ref, data.com[0], data.vcom[0])
    Q[:nv, :nv]       += 1e2 * (J_com.T @ J_com)
    q_lin[:nv]        += 1e2 * J_com.T @ (-a_des_com)

    # Swing-foot task (similar construction) ...

    # Posture task on joints only
    joint_idx = slice(6, nv)
    Q[joint_idx, joint_idx] += 1e-1 * np.eye(12)
    q_lin[joint_idx]        -= 1e-1 * compute_joint_accel_desired(q, v, q_nom)

    # Regularisers on tau and lambda
    Q[nv:nv+12, nv:nv+12] += 1e-6 * np.eye(12)
    Q[nv+12:,    nv+12:]   += 1e-6 * np.eye(3*m)

    # Inequalities: friction pyramid + torque limits + unilateral normal
    A_ineq, l_ineq, u_ineq = build_contact_and_torque_inequalities(m)

    return Q, q_lin, A_eq, b_eq, A_ineq, l_ineq, u_ineq

# Then feed Q, q_lin, A_eq, b_eq, A_ineq, l, u into OSQP (sparse), warm-start across cycles.
```

The exercise 04 fleshes this skeleton into a runnable controller against a quadruped URDF, with the gait scheduler feeding `contact_feet_ids` and `swing_feet_ids`.

## Common bugs and failure modes

- **Contact-mode transitions.** When a foot touches down or lifts off, the active contact set changes. A naive solve-every-cycle can show a velocity jump that the actuators cannot physically track; the cure is either a smoothed contact schedule, an impulse-aware integrator, or a hybrid-MPC that reasons about the mode change.
- **Chattering on friction-cone edges.** The pyramidal approximation has sharp facets; the optimum can jump between facets cycle to cycle. Fix: add a small L2 regulariser on `λ`, or soften the friction-cone constraint with a slack variable.
- **Task conflict.** Two tasks with similar weights that cannot both be satisfied → the solve finds a compromise that is wrong for both. Fix: either re-weight (one should strictly dominate), or move to hierarchical QP with the conflicting tasks on different levels.
- **Mass-matrix conditioning.** On humanoids with very light end-link inertia, `M` can be ill-conditioned; the equality block of the QP becomes numerically shaky. Fix: regularise `M + εI` by a small `ε`, or use the dual decomposition (project first onto the nullspace of the dynamics constraint).
- **URDF inertia bug.** Same as chapter 02 — if `M` is wrong, the WBQP solve is wrong. Sanity-check against a known joint-torque profile during gravity-compensation hold.
- **Base link named differently in different tools.** Drake, Pinocchio, URDF, and MoveIt sometimes disagree on which frame is "the base". Explicit frame IDs in all code paths, no string-matching heuristics.

## Where this ends

The WBQP described here is the **working-depth baseline** — enough to track an MPC reference on a quadruped or a humanoid at kHz with the common constraints respected. Deeper work — recursive-feasibility proofs, robust WBQP against estimation noise, novel priority-switching heuristics, provably stable contact-mode transitions — is the content of the planned `robotics-controls-engineer` track and the research frontier of locomotion.

In this track:

- **Mod-110** uses this WBQP as the inner loop for legged / humanoid locomotion, with a Crocoddyl / OCS2 MPC above it.
- **Mod-109** uses the manipulation variant (single-task Cartesian impedance + posture null-space) for dexterous and bimanual tasks.
- **Chapter 07** names the hand-off to learned policies — the residual-policy that rides on top of the WBQP output, the Dial-MPC hybrid that replaces the MPC with GPU sampling, the warm-start pattern where the learned policy initialises the WBQP's warm-start.

## Summary

- The whole-body QP solves the floating-base, contact-constrained equation of motion for joint accelerations, torques, and contact wrenches at every control cycle, subject to friction cones, unilateral contact, joint-torque limits, joint-position limits, and a stack of weighted (or hierarchical) tasks.
- Decision vector `z = [v̇; τ; λ]`; the dynamics is a linear equality in `z` at frozen `(q, v)`; tasks are quadratic costs built from Jacobian-times-`v̇` residuals.
- Friction cones are typically linearised as 4- or 8-facet pyramids; the problem stays a linear-inequality QP solvable by **OSQP / qpOASES / proxQP / HPIPM** in sub-millisecond on 30-DoF humanoids with warm-starting.
- The two-layer loop — **MPC at 20–200 Hz over reduced-order dynamics**, **WBQP at 500 Hz–1 kHz over full dynamics** — is the production pattern. The QP tracks; the MPC plans.
- Weighted-sum QP is the default; hierarchical QP (Escande-Mansard-Wieber) is the strict-priority variant. Most shipping stacks run weighted-sum.
- Working-depth is sufficient for this role; deep solver authoring is deferred to the planned `robotics-controls-engineer` track.

Chapter 06 picks up the simulation and motion-planning tooling that let you test a controller like this before touching real hardware — **Drake** for model-based design and contact simulation, **MoveIt 2** for manipulation motion planning.
