# Rigid-Body Dynamics and the Manipulator Jacobian

## Motivation

Chapter 01 built the kinematic map `θ → T(θ)`. This chapter builds the **dynamic** map — the equation that tells you what torque the controller must apply to track a trajectory, what force the end effector exerts on its environment, and how contact wrenches propagate up the kinematic tree. Every controller in chapter 03 (task-space / impedance), every MPC in chapter 04 (CasADi / Crocoddyl), and every whole-body QP in chapter 05 is solving or inverting some projection of the equation:

```
M(q) q̈  +  C(q, q̇) q̇  +  g(q)  =  S^T τ  +  J_c^T λ
```

If the engineer cannot write that equation from a URDF, read `pinocchio::rnea`'s result and tell a mass-matrix bug from a gravity bug, they cannot debug a divergent impedance controller or a misbehaving MPC.

This chapter stays at engineer depth — enough to derive, implement, and debug — and defers the deeper controls-engineering corners (nonlinear MPC solver internals, custom whole-body QP solver authoring) to the planned `robotics-controls-engineer` track.

## Learning objectives

- Derive the manipulator equation of motion via both **Newton-Euler** (recursive, spatial algebra, what `pinocchio` runs under the hood) and **Lagrangian** (energy-based, closed-form symbolic).
- Compute the manipulator **mass matrix** `M(q)`, **bias term** `C(q, q̇) q̇ + g(q)`, and the **joint-space / task-space / body / space Jacobians** from a URDF with `pinocchio` and know what each represents.
- Understand the three canonical algorithms — `RNEA` (inverse dynamics), `CRBA` (composite rigid-body for `M`), `ABA` (forward dynamics) — and know their complexity and when each is used.
- Project contact wrenches from the end effector back to joint torques (`τ = J^T F`) and the reverse (velocity-to-twist via `V = J q̇`).
- Set up the floating-base contact-constrained equation of motion that chapter 05's whole-body QP solves.

## Reading pointers

- Lynch & Park *Modern Robotics*, chapter 8 (manipulator dynamics, Newton-Euler and Lagrangian), chapter 5.1 (space / body Jacobian), chapter 11 (robot control, including the computed-torque law). Chapter 8.6 covers the floating-base extension.
- Siciliano et al. *Robotics: Modelling, Planning and Control*, chapter 7 (dynamics — Newton-Euler + Lagrangian derivations side by side), chapter 3.6 (manipulator Jacobian).
- Murray-Li-Sastry *A Mathematical Introduction to Robotic Manipulation*, chapter 4 (dynamics via Lie-group formulation, generalised forces, Hamiltonian / Lagrangian).
- Featherstone *Rigid Body Dynamics Algorithms* (Springer, 2008) — the canonical reference for the spatial-algebra RNEA / CRBA / ABA that `pinocchio`, `rbdl`, and Drake all implement.
- `pinocchio` docs: "Algorithms" (`rnea`, `crba`, `aba`, `computeJointJacobians`, `computeFrameJacobian`), "Conventions" page on the Spatial / Body / Local-world-aligned frames.

## Core concepts

### Newton-Euler vs. Lagrangian — same equation, two derivations

**Lagrangian (energy-based, Siciliano §7).** Define the kinetic energy `T(q, q̇) = ½ q̇^T M(q) q̇` and potential energy `U(q)`. The Lagrangian `L = T − U` and the Euler-Lagrange equations:

```
d/dt (∂L/∂q̇) − ∂L/∂q = τ
```

Expanded for a manipulator this produces:

```
M(q) q̈  +  C(q, q̇) q̇  +  g(q)  =  τ
```

where:

- `M(q)` is the symmetric positive-definite **mass matrix** — `nq × nq`.
- `C(q, q̇)` is a **Coriolis / centrifugal matrix** chosen so that `Ṁ − 2C` is skew-symmetric (the Christoffel-symbol choice). This skew-symmetry is a passivity identity that chapter-03 controllers exploit.
- `g(q) = ∂U/∂q` is the **gravity vector**.
- `τ` is the applied joint torque.

The Lagrangian route is the one undergraduates compute symbolically on 2-link toy examples. Scales poorly beyond ~4-6 DoF for by-hand derivation; algebraic packages (Mathematica, SymPy) or auto-generated code (OpenSYMORO) can push further.

**Newton-Euler (recursive, Featherstone).** Each link is treated as a rigid body with its own spatial velocity `V_i` and acceleration `V̇_i`. Two sweeps along the kinematic tree:

1. **Forward (outward) sweep.** Propagate velocities and accelerations from the base out to each leaf link: `V_i = X_{i,i-1} V_{i-1} + S_i q̇_i`, same for `V̇`, accumulating link-local inertia-weighted acceleration.
2. **Backward (inward) sweep.** Starting at the leaves, accumulate each link's inertial force and the forces from its children, project onto the joint axis, and read off the joint torque.

The Newton-Euler recursion is `O(n)` in the number of links; the Lagrangian explicit form costs `O(n³)` for a naive mass-matrix computation. **`pinocchio`'s RNEA (Recursive Newton-Euler Algorithm) is the Newton-Euler recursion**; it computes `τ = M(q) q̈ + C(q, q̇) q̇ + g(q)` given `(q, q̇, q̈)` in `O(n)`.

Both formulations give the same equation. In practice:

- Use Lagrangian for symbolic analysis, for deriving passivity identities, and for small-DoF controller design papers.
- Use Newton-Euler (via `pinocchio` / Drake / `rbdl`) for everything that actually runs on a robot or in a simulator.

### The three canonical algorithms — RNEA, CRBA, ABA

**RNEA — Recursive Newton-Euler Algorithm.** Inverse dynamics: given `(q, q̇, q̈)`, compute `τ`. Complexity `O(n)`. Used for:

- **Gravity compensation** (`q̇ = q̈ = 0` ⇒ `τ = g(q)`).
- **Computed-torque control** (chapter 03): `τ_cmd = M(q) q̈_ref + C(q, q̇) q̇ + g(q)`.
- Computing `C(q, q̇) q̇ + g(q)` as the "bias term" fed to a task-space controller.

```python
tau = pin.rnea(model, data, q, v, a)   # a.k.a. inverse dynamics
```

**CRBA — Composite Rigid-Body Algorithm.** Mass matrix: given `q`, compute `M(q)`. Complexity `O(n²)`. Used when you need the explicit mass matrix:

- **Operational-space inertia matrix** (chapter 03): `Λ(q) = (J M⁻¹ J^T)⁻¹`.
- **Hierarchical QP** (chapter 05) for whole-body control, where the stacked tasks need `M` explicitly.
- **MPC gradients** when the solver linearises against the mass matrix.

```python
M = pin.crba(model, data, q)            # mass matrix
M = (M + M.T) / 2                       # force exact symmetry (numerical)
```

**ABA — Articulated-Body Algorithm.** Forward dynamics: given `(q, q̇, τ)`, compute `q̈`. Complexity `O(n)`. Used for:

- **Simulation integrators** — step the robot forward in time.
- **Differentiable dynamics** for RL in simulation (JAX MJX, Brax, Isaac Lab).
- **Trajectory-optimisation gradients** (chapter 04 — `crocoddyl` uses ABA under the hood).

```python
ddq = pin.aba(model, data, q, v, tau)   # forward dynamics
```

Rule of thumb: **`pinocchio` already implements the dynamics you need**. You almost never rewrite these; you compose them. The engineer who hand-codes RNEA in Python for a 30-DoF humanoid has misread the task.

### Spatial algebra and the Jacobian variants

The Jacobian is the kinematic-dynamic bridge: it maps joint velocities to end-effector twists, and (by duality) end-effector wrenches back to joint torques.

**Geometric / spatial Jacobian `J_s(q)` (space form).** Maps `q̇` to the end-effector spatial twist expressed in the world frame: `V_s = J_s(q) q̇`. Columns are screw axes expressed in world.

**Body Jacobian `J_b(q)`.** Same mapping but expressed in the end-effector body frame: `V_b = J_b(q) q̇`. Columns are screw axes transported into the EE frame.

**Local-world-aligned Jacobian.** The mixed frame most operational-space controllers want: linear velocity in world axes **at the frame origin**, angular velocity in world axes. This is the `pin.LOCAL_WORLD_ALIGNED` convention — the one to use when the task reference is "move the gripper 1 cm in +x_world without changing orientation."

The three are related by an adjoint transform. Once you have one, the others are a frame change. **The bug is almost always a frame-change bug**, not an algebra bug.

**Analytic Jacobian.** The derivative of a specific pose parameterisation (e.g., Euler angles): `[ṗ; ϕ̇] = J_a(q) q̇`. Different from the geometric Jacobian because Euler-angle rates are not angular velocities. Chapter 03's impedance controllers that specify a Cartesian orientation in Euler-angle error need to be careful about which Jacobian they invert; most well-engineered codebases avoid analytic Jacobians by working in `se(3)` directly.

### Force / velocity duality

The algebra works out so that **for the same Jacobian**:

```
V = J q̇                  (velocity map, kinematics)
τ = J^T F                  (torque-wrench map, statics)
```

This duality is the basis of **operational-space control** (chapter 03) and **force control**. A few consequences the engineer uses daily:

- A desired task-space wrench `F_des` becomes a joint torque command `τ = J^T F_des` — no inverse of `J` needed, which means force control does not go singular the way velocity control does.
- An external wrench `F_ext` at the end effector produces a joint torque `τ_ext = J^T F_ext` the controller sees as a disturbance; force / torque-sensor-based impedance control measures `F_ext` (via wrist-mounted sensor or joint-torque estimation) and uses this identity.
- For a redundant arm, the null-space of `J` is exactly the joint-velocity directions that produce no end-effector motion; by the duality, it is also the joint-torque directions that produce no end-effector force. This is the mechanism by which chapter 03 adds a secondary task without perturbing the primary.

### The floating-base, contact-constrained equation

For a humanoid or quadruped, the free-flyer joint contributes 6 unactuated DoF at the root. The equation of motion becomes:

```
M(q) v̇  +  C(q, v) v  +  g(q)  =  S^T τ  +  J_c(q)^T λ
```

- `v ∈ ℝ^{6 + n}` is the generalised velocity (6 for the floating base + n actuated).
- `S ∈ ℝ^{n × (6+n)}` is the **selection matrix** — `S^T τ` injects actuated torques into the equation; the first six rows of `S^T` are zero (base is unactuated).
- `J_c(q) ∈ ℝ^{3m × (6+n)}` stacks the contact Jacobians for `m` contact points; `λ ∈ ℝ^{3m}` stacks the ground-reaction forces.
- The **contact constraint** `J_c(q) v = 0` (no slip) or `J_c(q) v̇ + J̇_c v = 0` (acceleration-level non-penetration) couples `λ` to the motion.

This is the equation the whole-body QP (chapter 05) solves for `(v̇, τ, λ)` subject to friction-cone constraints on `λ`, joint-torque limits on `τ`, and a stack of task accelerations on `v̇`. It is the single equation on which the entire legged-robotics control stack is built.

## Concrete examples

### Example — computing the terms of the manipulator equation with Pinocchio

```python
import numpy as np
import pinocchio as pin

model = pin.buildModelFromUrdf("panda.urdf")
data = model.createData()
q  = pin.neutral(model)
dq = np.zeros(model.nv)

# Mass matrix via CRBA
M = pin.crba(model, data, q)
M = (M + M.T) / 2                              # symmetrise

# Bias term C(q, dq) q + g(q) via RNEA with q̈ = 0
nle = pin.nonLinearEffects(model, data, q, dq)  # a.k.a. 'h(q, v)'

# Gravity alone
g  = pin.computeGeneralizedGravity(model, data, q)

# Coriolis matrix C (if you really want it explicit — costs extra)
C  = pin.computeCoriolisMatrix(model, data, q, dq)

# Frame Jacobian at the end effector in LOCAL_WORLD_ALIGNED frame
ee = model.getFrameId("panda_hand")
pin.computeJointJacobians(model, data, q)     # cache
pin.updateFramePlacements(model, data)
J  = pin.getFrameJacobian(model, data, ee, pin.LOCAL_WORLD_ALIGNED)
```

Sanity check the controller will use:

```
tau_cmd = M @ ddq_ref + nle        # computed-torque, with ddq_ref a chapter-03 PD + feedforward
```

A single-line implementation; the subtlety is `nle` must be computed **at the current `(q, dq)`**, not at the reference — a common bug is to cache `nle` once per control loop at `(q_ref, dq_ref)`.

### Example — mapping an external force to a joint torque disturbance

A force sensor at the wrist measures `F_ext_world ∈ ℝ⁶` expressed in a world-aligned frame at the sensor origin. The joint torque the arm must compensate is:

```python
J_lwa = pin.getFrameJacobian(model, data, sensor_frame_id, pin.LOCAL_WORLD_ALIGNED)
tau_disturbance = J_lwa.T @ F_ext_world       # 7-vector joint torque
```

This is the term an **impedance controller** (chapter 03) feeds back to render the arm compliant against the environment. If you compute `F_ext` in a body frame but use the LOCAL_WORLD_ALIGNED Jacobian, you get a plausible-looking but wrong torque — frame match again.

### Example — floating-base dynamics term sizes

For a 30-DoF humanoid with floating base:

```
model.nq = 7 + 30 = 37      # pos(3) + quat(4) + joints(30)
model.nv = 6 + 30 = 36      # linear(3) + angular(3) + joints(30)
M.shape  = (36, 36)
J_c.shape at one foot contact = (3 or 6, 36)
```

`M` is dense `36 × 36`; CRBA is `O(n²)` ≈ hundreds of microseconds in `pinocchio`. `J_c` stacks over all feet in contact. The whole-body QP (chapter 05) handles a `(v̇, τ, λ)` decision vector of dimension `36 + 30 + 3·m_contacts`; sized this way the problem runs at kHz on a laptop with OSQP / qpOASES / proxQP.

## Why the derivations matter even if Pinocchio runs them

A recurring question from engineers coming from pure ML is "do I actually need to re-derive the dynamics if the library computes it?" Three reasons the derivation matters:

1. **Debugging.** When the torque command disagrees with the robot's response, the bug is almost always in how the library is being called (frame convention, selection matrix, URDF inertia) or in the model itself (link mass wrong by a factor of 10, inertia tensor at the wrong frame). You cannot debug what you cannot write by hand on a 2-link example.
2. **Reading papers.** CoRL and ICRA papers are full of reduced-order models — centroidal dynamics, single-rigid-body-dynamics (SRBD), inverted-pendulum models — that are derivations *out of* the full dynamics. Reading a paper without being able to recognise which approximation it is using is reading noise.
3. **The hand-off to learning (chapter 07).** Residual policies, warm-start MPC, and Dial-MPC-style hybrids all reference the dynamics explicitly. "We learn a residual on top of the inverse-dynamics feedforward" is a sentence you have to be able to parse to the level of knowing which term is being residualised.

## Summary

- Two derivations, one equation: **Newton-Euler (recursive, `O(n)`, what `pinocchio` runs)** and **Lagrangian (energy-based, symbolic, used in derivations and controller papers)** both give `M(q) q̈ + C(q, q̇) q̇ + g(q) = τ + J^T F_ext`.
- Three canonical algorithms: **RNEA** (inverse dynamics, `O(n)`), **CRBA** (mass matrix, `O(n²)`), **ABA** (forward dynamics, `O(n)`). `pinocchio` ships all three; so do Drake, `rbdl`, MuJoCo.
- The **Jacobian** is the bridge: `V = J q̇` and `τ = J^T F`. Variants (space, body, local-world-aligned, analytic) are frame changes of each other; frame-match bugs dominate.
- For **floating-base** robots the equation gets a selection matrix `S` picking out the actuated joints and a contact-Jacobian term `J_c^T λ` injecting ground-reaction forces. Chapter 05's whole-body QP is the controller that solves this.
- `pinocchio` is the reference implementation and composes directly with `crocoddyl` (chapter 04). Deep solver authoring and nonlinear-MPC internals are deferred to the planned `robotics-controls-engineer` track.

Chapter 03 picks up from here and builds the first family of controllers — task-space / operational-space and impedance / admittance — that invert exactly these terms.
