# The Shared Classical-Robotics Vocabulary

## Motivation

The policies, planners, and controllers this role composes do not float free — they sit on top of a classical-robotics vocabulary that was built decades before VLAs existed and that every robotics team still speaks. If the engineer cannot read an inverse-kinematics proof, parse a manipulator Jacobian, write the twist of a rigid body, or specify a trajectory in task space, they will miss the preconditions the controller layer assumes and the dynamics that the policy is secretly learning.

This chapter is not a replacement for a semester of undergraduate robotics. It is the **shared reading list and conceptual glossary** this track is going to keep referring back to — the slice of Lynch & Park *Modern Robotics* (chapters 1–6) and Siciliano et al. *Robotics: Modelling, Planning and Control* (chapters 1–4) that this role is fluent in across every vertical. Mod-102 takes this to engineering depth; this chapter sets the vocabulary.

## The two canonical texts

Two textbooks are the shared vocabulary almost every robotics team draws on. Either one is sufficient as a reference; the engineer should have read at least the chapters below in at least one of them.

### Lynch & Park, *Modern Robotics: Mechanics, Planning, and Control* (chapters 1–6)

Free online at the Northwestern University course page; the first six chapters build the kinematic + screw-theory vocabulary this role needs daily.

- **Chapter 1 — Preview.** What the book is about and a pass over the modern-robotics taxonomy.
- **Chapter 2 — Configuration space.** Degrees of freedom, Grübler's formula, topology of configuration spaces (torus for revolute joints, SE(3) for a free rigid body), holonomic vs. nonholonomic constraints. This is where the engineer picks up the vocabulary for why a humanoid has ~20–50 DoF, a quadruped has 12–18, a 6-DoF arm has six, and a mobile manipulator has a 3-DoF base on top.
- **Chapter 3 — Rigid-body motions.** `SO(3)` and `SE(3)` as matrix Lie groups, rotation matrices and exponential coordinates (axis-angle, `so(3)` skew-symmetric matrices), homogeneous transformations, screw theory (twists `V ∈ se(3)`, screw axes, exponential map `exp(ξ̂θ)`), wrenches `F ∈ se*(3)`. This is the chapter the rest of the book is built on — every controller, planner, and policy input that names a frame is secretly using this algebra.
- **Chapter 4 — Forward kinematics.** The **product of exponentials (PoE)** formulation, `T(θ) = e^{[S₁]θ₁} e^{[S₂]θ₂} … e^{[Sₙ]θₙ} M`. PoE is the modern alternative to Denavit-Hartenberg parameters; Siciliano's chapter 2 presents DH, Lynch presents PoE, both are in the vocabulary.
- **Chapter 5 — Velocity kinematics and statics.** Geometric vs. analytic Jacobians, body vs. space Jacobians, manipulability ellipsoids, singularities, duality between velocity and force (`τ = J^T F`). The Jacobian is the object the operational-space controller inverts; the engineer has to know when it is singular, what its null-space is, and why `J^+ = (J^T J)^{-1} J^T` is unstable near singularities (SVD-based damped least-squares or weighted pseudo-inverse is the production fix).
- **Chapter 6 — Inverse kinematics.** Analytic IK (for arms with closed-form solutions — Pieper's criterion, kinematic decoupling), numerical IK (Newton-Raphson on the Jacobian), IK with constraints (joint limits, collision), the redundant-manipulator null-space. MoveIt 2 (mod-104) exposes several of these as named solvers (KDL, TRAC-IK, BioIK); the engineer should understand what each is doing.

Chapters 7–13 (planning, dynamics, trajectory generation, motion planning, robot control, task-space control, grasping and manipulation) are mod-102 territory.

### Siciliano, Sciavicco, Villani, Oriolo, *Robotics: Modelling, Planning and Control* (chapters 1–4)

Second canonical text, same vocabulary from a slightly different angle. The engineer should know both notations because papers and codebases are inconsistent about which one they use.

- **Chapter 1 — Introduction.** Robot taxonomy, serial / parallel manipulators, wheeled and legged mobile robots. Sets the morphology vocabulary this track uses when it names humanoid / mobile-manipulation / AV / quadruped platforms.
- **Chapter 2 — Kinematics.** Position and orientation representations (Euler angles, roll-pitch-yaw, axis-angle, quaternions), Denavit-Hartenberg parameters, forward kinematics for industrial manipulator archetypes. DH is the *lingua franca* of industrial-arm URDFs; the engineer should be able to read a DH table on a datasheet.
- **Chapter 3 — Differential Kinematics and Statics.** Geometric Jacobian, analytic Jacobian, kinematic singularities, inverse kinematics via Jacobian inversion and damped least-squares, redundancy and the null-space projection method. Same material as Lynch chapter 5, different notation.
- **Chapter 4 — Trajectory Planning.** Joint-space and operational-space trajectories, cubic / quintic polynomial interpolation, trapezoidal velocity profiles, S-curve profiles. This is the vocabulary a motion planner and a controller use when they talk about "a smooth trajectory" — the engineer needs to know what continuity order (`C^0 / C^1 / C^2`) the controller requires and what jerk limits the hardware imposes.

Chapters 5–11 (dynamics, motion control, interaction control, visual servoing, mobile robots, motion planning) are mod-102 / 103 / 104 / 110 territory.

## The vocabulary the engineer uses daily

Collapsing both texts into the operational vocabulary this role has to have available on tap:

### Frames and transforms

- A **frame** is an SE(3) pose. Common frames: `world`, `odom`, `base_link`, `camera_optical`, `tool0` / `end_effector`, per-link frames in a URDF.
- A **transform** `T_a_b ∈ SE(3)` maps a point expressed in frame `b` to the same point expressed in frame `a`: `p_a = T_a_b p_b`.
- Frame composition is group multiplication: `T_a_c = T_a_b T_b_c`. The URDF plus the joint-state publisher gives the ROS 2 tf2 tree the engineer navigates to go between any two frames on the robot.
- `SE(3)` = `SO(3) ⋉ ℝ³`. Rotation lives on the Lie group `SO(3)`; its tangent space `so(3)` is the 3-dimensional vector space of skew-symmetric matrices parameterised by `ω ∈ ℝ³`.
- Quaternions (`H = {q = w + xi + yj + zk, |q|=1}`) are the practical representation on-wire — compact, singularity-free, cheap to compose. Euler-angle representations have gimbal-lock singularities; axis-angle is useful for interpolation; rotation matrices are useful for computation.

### Twists, wrenches, and the exponential map

- A **twist** `V = (ω, v) ∈ ℝ⁶` packs an angular and a linear velocity; it is an element of `se(3)`, the Lie algebra of `SE(3)`.
- A **wrench** `F = (τ, f) ∈ ℝ⁶` packs a torque and a force; it is dual to a twist. The duality is the basis of force-control: `τ_joint = J^T F_end_effector`.
- The **exponential map** `exp: se(3) → SE(3)` gives the rigid-body displacement from integrating a constant twist for unit time: `T = exp([ξ]θ)`. This is what the product-of-exponentials formula uses.

### Forward and inverse kinematics

- **Forward kinematics (FK):** given joint angles, compute end-effector pose. The URDF + joint state → end-effector pose is a direct FK computation; `pinocchio`, `KDL`, and `tf2_kdl` are the common libraries.
- **Inverse kinematics (IK):** given a desired end-effector pose, compute joint angles. Analytic, numerical, and learned solvers each have a place; MoveIt 2 exposes `KDL`, `TRAC-IK`, and `BioIK` by default.
- Redundancy (`n_joints > 6`) is a resource the controller uses for secondary tasks (obstacle avoidance, posture control, singularity avoidance) via **null-space projection**: the primary task is satisfied, and the extra degrees of freedom project a secondary task through `(I - J^+ J)`.

### Differential kinematics and the Jacobian

- The **geometric Jacobian** `J ∈ ℝ^(6×n)` maps joint velocities to end-effector twist: `V = J(θ) θ̇`.
- The **analytic Jacobian** does the same for a specific pose parameterisation (e.g., Euler-angle rates).
- At a **singularity**, `J` loses rank — the arm can no longer produce an end-effector velocity in some direction with any joint velocity. The damped-least-squares inverse `J^T (JJ^T + λ²I)^{-1}` is the standard numerical remedy.
- **Manipulability** `w(θ) = sqrt(det(JJ^T))` measures how far from singular the current pose is; it is a secondary task candidate.

### Trajectories and continuity

- A **trajectory** is a time-parameterised path. The minimum continuity order the controller needs is set by the actuator and the control law: a velocity controller needs `C^0` in velocity (`C^1` in position); a torque controller tracking a velocity profile needs `C^1` in velocity (`C^2` in position).
- **Jerk** is `d³x/dt³`; limiting jerk is how controllers protect gearboxes and reduce vibration (S-curve profiles).
- Joint-space vs. task-space trajectories trade off which is smooth: a joint-space linear interpolation is smooth in joints but may draw a curved end-effector path; a task-space linear interpolation is smooth in task space but may require large joint accelerations near singularities.

### Dynamics (mod-102 preview)

- The manipulator dynamics `M(θ) θ̈ + C(θ, θ̇) θ̇ + g(θ) = τ + J^T F_ext` (Lagrangian form) is the equation a torque controller inverts and an MPC solves against. Lynch chapter 8 and Siciliano chapter 7 go deep.
- `M` is the mass matrix (positive-definite); `C` captures Coriolis and centrifugal effects; `g` is gravity; `τ` is applied joint torque; `F_ext` is an external wrench on the end-effector (contact).

## Why every vertical needs this

The role is hired into humanoid, mobile-manipulation, AV, surgical, industrial, warehouse, and aerial verticals. The classical vocabulary above is **the same vocabulary** in all of them:

- A humanoid walking controller formulates a whole-body QP over the same `SE(3)` + twist / wrench algebra; the state has more joints (and the contact-constraint set has more faces), but the vocabulary is the same.
- A mobile manipulator decomposes into a base pose in `SE(2)` or `SE(3)` and an arm in joint space; the task-space Jacobian over the full chain is the same construction.
- An AV planner at long horizons works in `SE(2)` plus time, with a bicycle or single-track vehicle model dynamics; the trajectory-continuity constraints and the MPC formulation are recognisable from Siciliano chapter 4 and mod-102.
- A surgical robot's remote-centre-of-motion kinematics is a standard constraint added on top of a serial-manipulator chain; the Jacobian decomposition and the impedance-controller formulation are the same.
- Industrial / warehouse manipulators are the archetypal case — DH parameters, analytic IK, MoveIt 2 motion planning, `ros2_control` controllers.
- Aerial platforms — quadrotor / hexacopter dynamics — are typically treated as a floating-base `SE(3)` rigid body with a minimal-coordinates parameterisation; mod-102 and papers on model-predictive attitude control pick it up.

The engineer who cannot read a Jacobian cannot read half the papers that come out of CoRL or ICRA; the engineer who has not internalised `SE(3)` / twists / the exponential map cannot debug a VIO drift or interpret a residual-policy that is "correcting the MPC." Reading two chapters of either textbook is cheap; not reading them is expensive for the rest of the engineer's career on this track.

## Concrete examples

### Example — the "which notation" question

Many research codebases are inconsistent about rotation conventions. Three questions the engineer should always ask when reading unfamiliar code:

1. **Active or passive rotation?** Does `R` rotate a vector in a fixed frame, or does it rotate a frame?
2. **Intrinsic or extrinsic Euler rotations?** XYZ-intrinsic and ZYX-extrinsic are the same rotation written two different ways.
3. **Quaternion order — `wxyz` or `xyzw`?** ROS, Eigen, and SciPy use `xyzw`; MuJoCo, DART, and several ML libraries use `wxyz`. Silent sign flips in the real part are a classic bug.

Knowing the vocabulary makes the ambiguity visible; not knowing it hides the bug for a week.

### Example — reading a residual-policy paper

A paper might say *"the policy emits a residual twist `δV ∈ se(3)` added to the MPC's nominal twist in the end-effector body frame."* Everything in that sentence is Lynch chapter 3 vocabulary. If the engineer has to stop and look up `se(3)` or "body frame", they cannot engage with the paper's actual contribution.

### Example — a URDF on a datasheet

An industrial-arm datasheet typically ships DH parameters plus mass / inertia for each link. The engineer parses the DH table into a URDF, verifies forward kinematics against the datasheet's reach envelope, and uses `pinocchio` or `drake` to compute the mass matrix and gravity vector for a torque-feedforward controller. This is mod-102 engineering; the vocabulary is the chapter-3 / chapter-2 vocabulary above.

## What this chapter is **not**

This chapter is not a kinematics / dynamics course. It is the glossary the rest of this track assumes. If any of the terms in the "vocabulary" section are unfamiliar, the prerequisite is to read the corresponding Lynch & Park section (free online) or the Siciliano chapter, not to re-read this chapter.

Mod-102 is where the engineering depth lives — PoE forward kinematics on a real URDF, numerical IK, impedance control, MPC on an actual manipulator model. This chapter is only the on-ramp.

## Summary

- The classical vocabulary this role is fluent in is **Lynch & Park chapters 1–6 + Siciliano chapters 1–4** — the configuration-space, rigid-body-motion, kinematics, and trajectory-planning foundations.
- Frames (`SE(3)`), twists (`se(3)`), wrenches (`se*(3)`), Jacobians, singularities, and the duality `τ = J^T F` are the daily objects. Every controller, planner, and policy input is expressed in this algebra.
- **Rotations** have multiple representations (rotation matrix, quaternion, axis-angle, Euler); every one has a convention trap the engineer has to check.
- **IK** is analytic, numerical, or learned; damped least-squares is the production numerical fix at singularities; null-space projection is how redundancy is used.
- **Trajectories** have a continuity order the controller requires; joint-space vs. task-space is a trade-off the engineer specifies.
- The vocabulary is **the same across every vertical** — humanoid, mobile-manipulation, AV, surgical, industrial, warehouse, aerial — which is why one chapter of vocabulary is sufficient at level 101.

Chapter 04 picks up the vertical-breadth / regulatory-shape map and names what changes **from this common vocabulary** per vertical.
