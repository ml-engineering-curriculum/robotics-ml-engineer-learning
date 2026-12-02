# Forward and Inverse Kinematics at Engineering Depth

## Motivation

Mod-101 named `SE(3)`, twists, Jacobians, and the product of exponentials as the shared vocabulary of the field. This chapter picks up where that glossary ended: *how, concretely, do you compute forward and inverse kinematics on a real robot* — a six-axis industrial arm, a bimanual ALOHA cell, a 12-DoF quadruped, a 30+ DoF humanoid with free-floating base — using the library the rest of this track treats as canonical, `pinocchio`.

Every downstream module consumes this layer. Mod-103's VIO publishes a floating-base pose that the controller composes with the arm's forward kinematics. Mod-107's policy emits task-space deltas that an operational-space controller (chapter 03) converts to joint torques using the Jacobian we construct here. Mod-110's locomotion stack formulates a whole-body-QP (chapter 05) whose first block of equations is exactly the forward-dynamics equation this chapter's FK makes computable. If the engineer cannot write a stable damped-least-squares IK on a redundant arm, half of mod-109 is inaccessible.

This is the first chapter in the module where engineering depth matters: you will leave it able to parse a URDF, run `pinocchio` on a floating-base model, implement a CLIK (closed-loop inverse kinematics) solver, and know why your IK blows up near a wrist singularity.

## Learning objectives

- Author forward kinematics in two notations — Denavit-Hartenberg (DH) and product-of-exponentials (PoE) — and know when each is used in which codebase.
- Build the kinematic tree for a serial manipulator and for a floating-base humanoid / quadruped in `pinocchio`, understanding the difference between `JointModelFreeFlyer` and a fixed-base root.
- Author three kinds of inverse kinematics — analytic (Pieper decoupling), numerical (damped least-squares / CLIK), and sampling / optimisation-based (MoveIt's TRAC-IK / BioIK pattern) — and know when each is appropriate.
- Handle redundancy via null-space projection for a secondary task (joint-limit avoidance, posture control, manipulability maximisation).
- Diagnose singularities, Pieper's criterion, URDF frame-convention bugs, and quaternion-order bugs from first principles.

## Reading pointers

- Lynch & Park *Modern Robotics*, chapter 4 (forward kinematics, PoE), chapter 6 (inverse kinematics), chapter 8.6 (floating-base extension via spatial momentum — relevant to humanoid / quadruped root dynamics).
- Siciliano et al. *Robotics: Modelling, Planning and Control*, chapter 2 (DH, forward kinematics), chapter 3 (inverse kinematics via Jacobian and damped least-squares).
- Murray, Li, Sastry *A Mathematical Introduction to Robotic Manipulation*, chapter 2 (rigid-body motion, PoE), chapter 3 (manipulator kinematics via screws).
- `pinocchio` documentation: the "overview" and "Floating-base" tutorials on the Stack-of-Tasks site.

## Core concepts

### The two notations — DH and PoE

**Denavit-Hartenberg (classical, Siciliano ch. 2).** Each joint `i` is parameterised by four scalars — link length `aᵢ`, link twist `αᵢ`, link offset `dᵢ`, joint angle `θᵢ` — chosen by a canonical frame-attachment rule. The homogeneous transform from frame `i−1` to frame `i` is:

```
T_{i-1,i}(θᵢ) = Rotz(θᵢ) · Transz(dᵢ) · Transx(aᵢ) · Rotx(αᵢ)
```

The forward-kinematics map is `T_{0,n}(θ) = Π T_{i-1,i}(θᵢ) · T_{n,ee}` where `T_{n,ee}` fixes the tool offset.

DH is still the *lingua franca* of industrial-arm data sheets and of codebases older than about 2015 (KDL, OpenRAVE, many ROS 1 drivers). Know it because you will have to parse DH tables.

**Product of exponentials (PoE, Lynch ch. 4 and Murray-Li-Sastry ch. 3).** Each joint is parameterised by a **screw axis** `Sᵢ ∈ se(3)` expressed in a single reference frame (space-form or body-form). The forward kinematics is:

```
T(θ) = exp([S₁]θ₁) · exp([S₂]θ₂) · … · exp([Sₙ]θₙ) · M      (space form)
T(θ) = M · exp([B₁]θ₁) · … · exp([Bₙ]θₙ)                       (body form)
```

where `M` is the home-configuration end-effector pose. PoE is what `pinocchio`, Drake, and modern research code are built on — because:

- The screw axis `Sᵢ = (ωᵢ, vᵢ)` is a geometric object in a fixed frame; you do not have to fight DH's frame-attachment rules.
- The geometric Jacobian comes out of the same formulation — differentiating the PoE product gives the *space* or *body* Jacobian almost for free (chapter 02 will finish the derivation).
- Floating-base extension is natural: the free-flyer joint is just a screw-axis set on `SE(3)`.

Both notations describe the same manifold; the difference is bookkeeping. If a codebase ships a URDF + Pinocchio you use PoE under the hood; if it ships a DH table you parse DH and let a library like `pinocchio` or `rbdl` convert internally.

### Kinematic trees and the floating base

Serial manipulators have a trivial kinematic tree: `root → j₁ → j₂ → … → jₙ → ee`. A humanoid or a quadruped has a **branching tree** rooted at a floating base, with chains for each limb:

```
world → (free-flyer joint, 6 DoF SE(3)) → pelvis / torso
                                           ├── left-arm chain
                                           ├── right-arm chain
                                           ├── left-leg chain
                                           └── right-leg chain
```

The free-flyer (`SE(3)`) joint has no actuator — its "state" is the pose of the base in world, inferred by state estimation (mod-103). This matters:

- **Generalised coordinates `q`** have dimension `6 + n_joints` for a floating-base robot, but the base's 6 DoF are *not* independent degrees of freedom you drive — they are a pose you observe. `pinocchio` represents the base as a 7-vector (position + quaternion `xyzw`) in `q`, and as a 6-vector twist in `v`. **`dim(q) ≠ dim(v)`** for floating-base models — Lie-algebra integration handles the quaternion. Forgetting this is a classic bug.
- **Contact constraints** bind the floating base to the world through each foot / end-effector in contact. The control problem (chapter 05) solves a constrained equation of motion where the Lagrange multipliers for those constraints are the ground-reaction forces.
- **URDFs encode the tree.** A fixed-base URDF has an implicit `world → base_link` fixed joint; adding `JointModelFreeFlyer` in `pinocchio` or using `BuildMultibodyPlantFromFile` with `FixedOffsetFrame=None` in Drake makes it floating.

### Pinocchio as the reference library

`pinocchio` (Stack-of-Tasks) is the reference rigid-body-dynamics library for this track. It is fast (SIMD-optimised spatial algebra), differentiable (CppAD / CasADi autodiff bindings), and composable with the OCP / MPC stacks in chapter 04 (`crocoddyl` builds on `pinocchio`). The engineer should be fluent in these APIs:

```python
import pinocchio as pin
import numpy as np

model = pin.buildModelFromUrdf("panda.urdf")              # fixed base
# or:
model = pin.buildModelFromUrdf("humanoid.urdf",
                               pin.JointModelFreeFlyer()) # floating base
data = model.createData()

q = pin.neutral(model)                   # home configuration, size model.nq
v = np.zeros(model.nv)                   # velocity, size model.nv ≠ model.nq if floating
pin.forwardKinematics(model, data, q)    # populates data.oMi (frame poses in world)
pin.updateFramePlacements(model, data)   # updates named frames (end effectors, sites)

ee_id = model.getFrameId("panda_hand")
T_world_ee = data.oMf[ee_id]             # SE(3) pose of EE in world

# Jacobian at a frame — returns 6×nv
J = pin.computeFrameJacobian(model, data, q, ee_id, pin.LOCAL_WORLD_ALIGNED)
```

Commit three idioms to muscle memory: (1) always call `forwardKinematics` before reading `data.oMi`; (2) always call `updateFramePlacements` before reading `data.oMf`; (3) the Jacobian **reference frame** (`LOCAL`, `WORLD`, `LOCAL_WORLD_ALIGNED`) must match the frame the task is expressed in — mixing them is the source of ~half of the "my controller is unstable" bug reports on `pinocchio`'s issue tracker.

### Inverse kinematics — three families

**Analytic IK.** For arms satisfying **Pieper's criterion** (three consecutive revolute axes intersecting at a point — e.g., a spherical wrist) the IK has a closed-form solution via kinematic decoupling: the wrist centre is a function of the base three joints, which gives a 3-DoF system solvable in closed form; the wrist orientation is then the residual 3-DoF rotation solved against the desired end-effector orientation. Most industrial 6-DoF arms (UR5, Franka, KUKA LBR, ABB IRB) satisfy or nearly satisfy this. `IKFast` (OpenRAVE / MoveIt) generates analytic solutions by symbolic computation.

Analytic IK is **the fastest and most reliable** when you can use it. The failure mode is singular configurations where multiple solution branches collapse — the solver has to pick a branch.

**Numerical IK via damped least-squares (CLIK).** When analytic IK is unavailable (redundant arms, humanoids, novel geometries), the standard numerical approach is Newton-Raphson on the pose error:

```
e = log(T_desired · T_current^{-1}) ∈ se(3)     # 6-vector pose error
Δq = J†(q) · e                                   # pseudoinverse step
q ← q ⊕ α · Δq                                   # Lie-algebra integration step
```

The naive Moore-Penrose pseudoinverse `J† = Jᵀ (J Jᵀ)⁻¹` blows up at singularities. The production fix is the **damped least-squares** inverse (Chiaverini & Siciliano 1994):

```
Δq = Jᵀ (J Jᵀ + λ² I)⁻¹ e
```

where `λ` is an adaptive damping term — small far from singularities (converges fast), large near them (stays bounded). This is the CLIK (closed-loop inverse kinematics) algorithm. `pinocchio` + a hand-rolled iteration is the standard pattern; several wrappers (`pink`, `mink`, legacy `pinocchio_examples`) implement it.

**Sampling / optimisation IK.** MoveIt 2 ships **TRAC-IK** (concurrent SQP + KDL Newton with time-based termination), **BioIK** (genetic-algorithm + local-search hybrid), and **IKFast** (precompiled analytic). Each handles joint limits and collision constraints the local DLS solver cannot see. Rule of thumb:

- `IKFast` for 6-DoF arms satisfying Pieper — fastest, deterministic.
- `TRAC-IK` for arms with joint limits that trip KDL — standard MoveIt default, typically ~1 ms on a 7-DoF arm.
- `BioIK` for heavy constraint sets (seeded IK with posture preferences, collision avoidance, multi-goal) — slower but handles problems the above cannot.
- Local DLS / CLIK for in-loop controllers where you want smooth continuation from the current configuration (operational-space control, chapter 03).

### Redundancy and null-space projection

An arm is **redundant** for a task if `n_joints > task_dim` (a 7-DoF arm doing a 6-DoF task has one redundant DoF; a humanoid doing a 3-DoF reaching task has dozens). The redundancy is a resource — it lets the controller satisfy a *secondary* task in the primary task's null-space:

```
Δq = J† · e_primary + (I − J† · J) · Δq_secondary
```

Common secondary tasks:

- **Joint-limit avoidance** — gradient of `Σ ((qᵢ − qᵢ_mid) / (qᵢ_max − qᵢ_min))²`.
- **Manipulability maximisation** — gradient of `w(q) = √det(J Jᵀ)`.
- **Posture / home-pose attraction** — gradient of `½ ‖q − q_home‖²`.
- **Collision gradient** — gradient of a signed-distance field between robot links and obstacles.

For a floating-base humanoid or quadruped the null-space story generalises to a **task hierarchy** — stacking priorities so each task is satisfied in the null-space of all higher-priority tasks (Hierarchical QP, Mansard et al.). Chapter 05 picks this up.

### The singularity map

Every arm has a **singularity locus** — configurations where `J` loses rank. The engineer should know the three archetypes:

- **Shoulder (base) singularity.** The end-effector is directly above or below the shoulder joint — the first two joints cannot produce horizontal motion.
- **Elbow singularity.** The arm is fully stretched (elbow angle 0 or π) — the arm cannot extend further.
- **Wrist singularity.** Two wrist axes align (classic on spherical wrists, e.g., Franka's joint-5 near zero) — one rotational DoF is lost.

Operational-space controllers near a singularity see `J Jᵀ` become ill-conditioned; the DLS damping keeps the solve bounded, but the controller *will not produce motion* in the lost direction. The right fix depends on the context: allow the task to deviate (lower priority), reroute through a different configuration (IK branch switch), or hand off to a joint-space motion.

## Concrete example — FK/IK on a 7-DoF arm with Pinocchio

Below is a minimal skeleton you will re-use in exercise 01. It computes forward kinematics for a `panda.urdf`, then runs a CLIK solve to reach a target pose. (The exercise fleshes out convergence testing and the null-space secondary task.)

```python
import numpy as np
import pinocchio as pin

model = pin.buildModelFromUrdf("panda.urdf")
data = model.createData()
ee_id = model.getFrameId("panda_hand")

def fk(q):
    pin.forwardKinematics(model, data, q)
    pin.updateFramePlacements(model, data)
    return data.oMf[ee_id].copy()  # SE(3)

def clik(q0, T_target, max_iter=200, eps=1e-4, lam=1e-6):
    q = q0.copy()
    for _ in range(max_iter):
        T = fk(q)
        err = pin.log6(T_target.actInv(T)).vector  # 6-vector in se(3), body frame
        if np.linalg.norm(err) < eps:
            return q, True
        J = pin.computeFrameJacobian(model, data, q, ee_id, pin.LOCAL)
        # damped least-squares step
        JJt = J @ J.T + (lam ** 2) * np.eye(6)
        dq = -J.T @ np.linalg.solve(JJt, err)
        q = pin.integrate(model, q, dq * 1e-1)  # Lie-algebra step
    return q, False
```

Three things are worth staring at:

1. **`pin.log6(T_target.actInv(T))`** computes the body-frame twist that takes the current EE pose to the target in unit time — this is the pose error in `se(3)`, not a naive `pos - target_pos` concatenation that would mix rotation and translation units.
2. **`pin.integrate(model, q, dq)`** is the Lie-algebra integrator: `dq` has dimension `model.nv`, `q` has dimension `model.nq`, and for a floating-base model the quaternion piece integrates correctly. Never do `q += dq` for a floating-base model.
3. **`pin.LOCAL`** matches the body-frame error — `pin.LOCAL_WORLD_ALIGNED` or `pin.WORLD` would require a frame-changed error. This match is the top source of silent IK bugs.

## Floating-base extension — quadruped and humanoid

The same `pinocchio` code works for a quadruped or humanoid with two additions:

```python
model = pin.buildModelFromUrdf("humanoid.urdf", pin.JointModelFreeFlyer())
# model.nq = 7 + n_joints (free-flyer quaternion xyzw + n_joints)
# model.nv = 6 + n_joints

q = pin.neutral(model)
# q[0:3] = base position, q[3:7] = base quaternion (xyzw), q[7:] = joint angles
```

Forward kinematics now expresses every frame in world coordinates assuming a given floating-base pose. **In practice the floating-base pose is estimated, not controlled** (mod-103), so the FK input is `(q_base_from_estimator, q_joints_from_encoders)`. Inverse kinematics on a humanoid is usually not a single-end-effector IK; it is a **hierarchical QP** (chapter 05) that solves for the joint configuration satisfying a stack of tasks (centre-of-mass, swing-foot pose, hand pose) under constraints (stance-foot contact, joint limits, friction cones).

The vocabulary — twists, screws, Jacobians, FK — does not change. The algebra does: you now have a 6-dimensional unactuated DoF at the root and a constraint set that depends on which feet are in contact.

## Common bugs the engineer debugs quarterly

- **URDF frame conventions.** URDF's `rpy` is fixed-axis roll-pitch-yaw (Euler extrinsic XYZ). Other tools' `rpy` may be intrinsic ZYX. Round-tripping a URDF through a converter is how you lose 180° orientations.
- **Quaternion order.** ROS, Eigen, and `pinocchio` use **`xyzw`**. MuJoCo, DART, and some ML libraries use **`wxyz`**. A silent sign flip of the scalar part gives the same rotation (double-cover) but breaks interpolation.
- **Jacobian reference frame mismatch.** The task error must be expressed in the same frame the Jacobian returns. `pin.LOCAL` ↔ body-frame error, `pin.WORLD` ↔ space-frame error, `pin.LOCAL_WORLD_ALIGNED` ↔ orientation-of-world-at-frame-origin — the last is what you usually want for an operational-space controller that cares about linear velocity in world axes but at the frame location. See chapter 03.
- **`q` vs. `v` dimension on a floating-base model.** `model.nq ≠ model.nv`. Integrating `v` into `q` requires `pin.integrate`; printing `q.shape` next to `dq.shape` and seeing a mismatch is the first diagnostic.
- **URDF inertia-at-origin bug.** A URDF's `<inertia>` is expressed at the link's own frame. If you compute dynamics against a different frame (because your tool wrote the inertia at the CoM and your URDF locates the frame at the joint) you get a plausible-looking but wrong mass matrix. Verify against a known trajectory.

## Summary

- Two kinematics notations — DH (classical, industrial-arm datasheets) and PoE (modern, `pinocchio` / Drake / research code). Both describe the same manifold; know both.
- `pinocchio` is the reference RBD library — fast spatial-algebra forward / inverse kinematics on fixed-base or floating-base URDFs, differentiable, composable with `crocoddyl`.
- **Three IK families** — analytic (Pieper decoupling / IKFast, fastest), damped-least-squares CLIK (for in-loop control), sampling / optimisation (TRAC-IK, BioIK, MoveIt default). Pick by context.
- **Redundancy** is a resource, exploited via null-space projection of secondary tasks (joint-limit avoidance, manipulability, posture) or via a priority-stacked hierarchical QP for whole-body control.
- **Singularities** — shoulder, elbow, wrist — are configurations where `J` loses rank; DLS damping keeps the solve bounded but cannot produce motion in the lost direction. Either lower the task priority, switch IK branch, or fall back to joint-space motion.
- **Floating-base models** add a 6-DoF unactuated root to `q`; `model.nq ≠ model.nv`; always integrate with `pin.integrate`.

Chapter 02 picks up the dynamics side — Newton-Euler and Lagrangian derivations, the manipulator Jacobian as the kinematics-dynamics bridge, and how `pinocchio`'s `rnea` / `crba` / `aba` compute the terms a chapter-03 operational-space controller inverts.
