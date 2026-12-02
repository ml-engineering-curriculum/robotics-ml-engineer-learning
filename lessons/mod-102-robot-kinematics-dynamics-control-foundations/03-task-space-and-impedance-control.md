# Task-Space and Impedance Control

## Motivation

A policy (mod-106, mod-107, mod-108) emits a task-space goal — a desired end-effector pose, a desired contact force, or a velocity command in world coordinates. A low-level controller must convert that goal into joint torques the actuators can execute at kHz under real-time constraints, and must do so stably when the end effector *touches something*. That last clause is the hard one: a pure position controller slammed into a stiff wall destroys gearboxes; a pure force controller in free space goes unstable.

The classical answer — predating neural policies by three decades — is the **task-space / operational-space / impedance** family of controllers. Khatib's 1987 operational-space formulation and Hogan's 1985 impedance-control paper are the two conceptual anchors. Every robot the role touches runs some variant: Franka's Cartesian impedance mode, UR's force-mode, KUKA LBR's impedance stack, Boston Dynamics' Spot's leg controller, every humanoid's manipulation head.

This chapter is where the engineer *implements* those controllers against the equations chapter 02 built. It is also the place where the engineering taste of "when to use position control vs. velocity vs. impedance vs. force" is laid down — a taste that then informs the hand-off contract to learned policies (chapter 07).

## Learning objectives

- Author **task-space (operational-space) control** using the operational-space inertia `Λ = (J M⁻¹ J^T)⁻¹` and the Khatib feedforward structure.
- Author **Cartesian impedance control** — the active rendering of a mass-spring-damper between the end effector and the environment — in both the Hogan form and the reduced "stiffness control" variant that Franka ships.
- Understand **admittance control** as the dual of impedance control, and know when each is appropriate (force-controlled vs. position-controlled robots, stiff vs. soft environments).
- Add a **null-space task** — posture / joint-limit / manipulability — to a redundant-arm controller without perturbing the primary task.
- Diagnose instability modes: environment stiffness exceeding rendered stiffness, sensor-sampling latency, structural compliance in the arm, and the discretisation limits of impedance rendering.
- Know where task-space control ends and MPC / whole-body-QP begins (chapters 04-05).

## Reading pointers

- Lynch & Park *Modern Robotics*, chapter 11 (robot control — set-point PD + gravity compensation, inverse-dynamics control, task-space control), chapter 11.6 (impedance control), chapter 12 (robot motion control with interaction).
- Siciliano et al. *Robotics: Modelling, Planning and Control*, chapter 8 (motion control), chapter 9 (force control — impedance, admittance, hybrid).
- O. Khatib. *A unified approach for motion and force control of robot manipulators: The operational space formulation*. IEEE J. Robotics and Automation, 1987. The source.
- N. Hogan. *Impedance control: An approach to manipulation (Parts I–III)*. ASME J. Dynamic Systems, Measurement, and Control, 1985. The source.
- A. Albu-Schäffer et al. *Cartesian impedance control of redundant robots: Recent results with the DLR-light-weight-arms*. ICRA 2003, and the DLR follow-up papers. The engineering writeups behind Franka's and KUKA LBR's impedance stacks.
- `pink` (Stack-of-Tasks) — inverse-kinematics / task-space QP solver library on top of `pinocchio`; mirrors several of the formulations in this chapter.

## Core concepts

### The control-law layer-cake

Before any task-space controller, there are two foundation layers you should always be able to name:

1. **Gravity compensation + friction compensation.** `τ_g(q)` from `pin.computeGeneralizedGravity`. On a well-identified arm this is a single line of code and buys you a robot that holds position under its own weight with only tiny PD corrections.
2. **Joint-space PD + inverse-dynamics (computed-torque).** `τ = M(q) (q̈_ref + K_d (q̇_ref − q̇) + K_p (q_ref − q)) + h(q, q̇)` where `h = C q̇ + g`. In theory this linearises the closed-loop dynamics to `ë + K_d ė + K_p e = 0` per joint. In practice `M` and `h` are imperfect, so the gains stay moderate.

Everything in this chapter sits on top of those two layers. If your gravity compensation is wrong, no task-space controller will save you.

### Operational-space control (Khatib)

The operational-space formulation projects the joint-space equation of motion into **task space** at the end effector. Starting from:

```
M(q) q̈ + h(q, q̇) = τ + J^T F_ext
```

and the task-space acceleration kinematics:

```
ẍ = J q̈ + J̇ q̇
```

the derivation (Khatib 1987) gives the **task-space equation of motion**:

```
Λ(q) ẍ + μ(q, q̇) + p(q) = F + F_ext
```

where:

- `Λ(q) = (J M(q)⁻¹ J^T)⁻¹` is the **operational-space inertia matrix** — how much task-space inertia the end effector "feels" in each direction.
- `μ(q, q̇) = J̄^T C q̇ − Λ J̇ q̇` is the task-space Coriolis / centrifugal term (where `J̄ = M⁻¹ J^T Λ` is the dynamically-consistent pseudoinverse).
- `p(q) = J̄^T g` is the task-space gravity term.
- `F` is the commanded task-space wrench.

The control law becomes:

```
F_cmd = Λ(q) · [ ẍ_ref + K_d(ẋ_ref − ẋ) + K_p(x_ref − x) ]  +  μ + p
τ_cmd = J^T F_cmd  +  (I − J^T J̄^T) τ_null                  # redundancy
```

The first line is Khatib's **inertia-weighted PD + feedforward**; the second maps the task wrench back to joint torques via the duality `τ = J^T F`, with a null-space term adding a secondary task through the dynamically-consistent null-space projector `(I − J^T J̄^T)`.

Why "dynamically consistent" rather than the kinematic `(I − J^+ J)`? Because the dynamically-consistent projector guarantees the null-space task **does not perturb the end-effector acceleration**. The kinematic one guarantees it does not perturb the end-effector velocity — not enough on a stiff arm with a force-level controller.

### Impedance control (Hogan)

The Hogan reframe: *the arm is a port exchanging energy with its environment*. Rather than regulating position or force against a stiff reference, the arm is made to render a desired **mechanical impedance** — the relationship `F = Z(s) · V` between force and velocity at the end effector:

```
M_d (ẍ − ẍ_ref) + D_d (ẋ − ẋ_ref) + K_d (x − x_ref) = F_ext
```

That is: the arm behaves like a virtual mass `M_d` with damping `D_d` and stiffness `K_d` attached to a reference trajectory. When the environment is stiff, the arm absorbs the contact by deflecting; when the environment is soft, the arm follows the reference closely.

Solving for the torque command:

```
F_cmd = M_d ẍ_ref + D_d (ẋ_ref − ẋ) + K_d (x_ref − x)        # desired force
τ_cmd = J^T F_cmd + J^T (I − M_d Λ⁻¹) F_ext + h(q, q̇)        # torque form
```

If you fix `M_d = Λ(q)` (render the robot's own task-space inertia), the second term vanishes and you do not need a force sensor — the arm "lets its natural inertia show through". This is the **Franka Cartesian impedance** mode: you pick stiffness `K_d` and damping `D_d`; the robot renders `M_d = Λ(q)`.

The design knobs are **task-space stiffness `K_d`** (N/m translation, Nm/rad rotation) and **damping `D_d`**. Typical values a Franka engineer reaches for first:

| Axis | Stiffness `K_d` | Damping ratio |
|---|---|---|
| Translation (x, y, z) | 100–1000 N/m | 0.7–1.0 |
| Orientation (roll, pitch, yaw) | 10–100 Nm/rad | 0.7–1.0 |

Low stiffness → compliant, safe-against-contact; high stiffness → tight position tracking. Damping ratio is almost always underdamped-ish (0.7) because critical damping with imperfect model identification is a rough ride.

### Admittance control — the dual

Where **impedance** control takes `x_ref → τ_cmd` and lets force emerge, **admittance** control takes `F_measured → x_ref_new` and lets the position emerge:

```
M_d (ẍ_ref − ẍ_ref,0) + D_d (ẋ_ref − ẋ_ref,0) + K_d (x_ref − x_ref,0) = F_measured
```

The admittance law integrates the measured force to produce a *modified reference* that is then fed to a high-gain inner position controller. Appropriate when:

- The robot exposes a **position / velocity interface**, not torque (most industrial arms outside Franka / KUKA LBR / UR e-series: ABB, FANUC, YASKAWA in their stock configurations). You cannot send `τ`; you can only send `x_ref`.
- The environment is **stiff** and the robot is **soft** structurally — admittance handles this well; pure impedance struggles when the virtual stiffness `K_d` must exceed the robot's own structural stiffness.

**Inappropriate** when the robot is stiffer than the environment and you want contact compliance: pure impedance is the right tool. **Hybrid force-position control** (Siciliano §9) splits the task axes — stiff position control along the constrained axes, force control along the free axes — using a selection matrix derived from a task geometry.

### Null-space tasks for redundant arms

A 7-DoF arm has one redundant DoF versus a 6-DoF task; a humanoid arm plus torso has three or more. The dynamically-consistent null-space projector `N = (I − J^T J̄^T)` lets a secondary joint-space task ride under the primary task-space controller:

```
τ_cmd = J^T F_cmd + N τ_null
τ_null = −K_null (q − q_posture) − D_null q̇      # posture-regulation as an example
```

Common secondary torque fields:

- **Posture attraction** to a neutral configuration.
- **Joint-limit avoidance** — gradient of a potential increasing near limits.
- **Manipulability maximisation** — gradient of `w(q)`.
- **Collision avoidance** — gradient of a signed-distance field between links and obstacles.

A hierarchy of more than two tasks → a **stack of tasks** (SoT) or **hierarchical QP** (Mansard, Escande). Chapter 05 picks this up for whole-body control.

### Discretisation and the impedance rendering limit

A naive impedance controller rendered at frequency `f` cannot stably render a stiffness much above `f² · m / (4 π²)` worth of equivalent mechanical spring — there is a hard discrete-time upper bound. In practice: a 1 kHz torque controller can render ~5000 N/m stiffness with margin; 10 kHz is needed to render ~50,000 N/m. This is why high-stiffness tasks (rigid-contact insertion, high-precision polishing) require either:

- **High-frequency controllers** (Franka at 1 kHz is often the limit for stiffness-only; industrial systems at 4–8 kHz for precision polishing).
- **Passive mechanical compliance** (series-elastic actuators, remote-centre compliance fixtures) — adds real mass-spring-damper in series so the controller only has to render a correction.
- **Dropping to impedance + bounded-force** control (never render the full stiffness; cap the commanded force).

The engineer should always ask, when a controller "needs higher stiffness": is the environment actually that stiff? Or is the task being specified wrong (e.g., a position tolerance that an impedance task would handle at much lower stiffness)?

## Concrete examples

### Example — a minimal Cartesian impedance controller in Python

```python
import numpy as np
import pinocchio as pin

model = pin.buildModelFromUrdf("panda.urdf")
data = model.createData()
ee = model.getFrameId("panda_hand")

# Design gains (translation first 3, orientation last 3)
K_d = np.diag([400, 400, 400, 40, 40, 40])
D_d = 2.0 * np.sqrt(K_d) * 0.7   # ~0.7 damping ratio against unit mass

def impedance_tau(q, dq, T_ref, V_ref):
    # 1. Kinematics
    pin.forwardKinematics(model, data, q, dq)
    pin.updateFramePlacements(model, data)
    pin.computeJointJacobians(model, data, q)
    T_cur = data.oMf[ee]
    V_cur = pin.getFrameVelocity(model, data, ee, pin.LOCAL_WORLD_ALIGNED).vector
    J     = pin.getFrameJacobian(model, data, ee, pin.LOCAL_WORLD_ALIGNED)

    # 2. Pose error in local-world-aligned se(3)
    #    err twist = log( T_ref · T_cur^-1 ) transported to LWA frame
    err = pin.log6(T_ref.act(T_cur.inverse())).vector

    # 3. Desired task-space wrench (impedance law)
    F_des = K_d @ err + D_d @ (V_ref - V_cur)

    # 4. Dynamics terms for gravity + Coriolis compensation
    h = pin.nonLinearEffects(model, data, q, dq)

    # 5. Project task wrench to joint torques, add compensation
    tau = J.T @ F_des + h
    return tau
```

In exercise 02 you will add (a) a null-space posture term using the dynamically-consistent projector, (b) a saturation on `F_des` to cap applied force on contact, and (c) a stiffness-schedule that lowers `K_d` on contact detection.

### Example — selection-matrix hybrid for a polishing task

Polishing a flat workpiece: along the surface normal, force control at a prescribed `f_n` (say 20 N); in the tangent plane, position / velocity control (follow the polishing pattern). Define the task-frame selection:

```
S_f = diag(0, 0, 1, 0, 0, 0)       # force-controlled axes (z)
S_p = I − S_f                      # position-controlled axes (x, y, rot)
```

The hybrid controller renders:

```
F_cmd = S_p · F_impedance(x_ref, x) + S_f · F_force(f_ref_normal)
τ_cmd = J^T F_cmd + h
```

Choosing between S_f and S_p is a **task-geometry decision**, not a control-gain decision. Papers that "learn the impedance schedule" are often learning this selection implicitly — note for chapter 07 on hand-offs.

### Example — admittance on a position-controlled industrial arm

An industrial arm that only exposes a position interface at 125 Hz can still do contact tasks with **admittance control** if a 6-axis force-torque sensor is wrist-mounted:

```
# at every 8 ms cycle:
F_meas = read_wrist_ft_sensor()                  # world-aligned 6D wrench
# admittance integrator (discretised mass-spring-damper)
a = M_d_inv @ (F_meas - D_d @ v_cmd - K_d @ (x_cmd - x_nominal))
v_cmd += a * dt
x_cmd += v_cmd * dt
send_position_command(x_cmd)
```

Admittance is a **low-pass filter from force to position** — tune `M_d` for bandwidth, `D_d` for damping, `K_d` for return-to-nominal behaviour.

## Where task-space control ends and MPC / whole-body-QP begin

Task-space / impedance control is a **one-shot local law** — a feedback around the current instant. It does not plan over a horizon, it does not reason about joint-torque limits as inequality constraints at the next 50 ms, and it does not coordinate many tasks under contact constraints.

- When you need to **plan multiple steps ahead under inequality constraints** (joint-torque limits, obstacle distances, final-time pose targets), move to MPC (chapter 04).
- When you need to **satisfy a stack of tasks under contact constraints with friction-cone and torque limits** — whole-body humanoid and quadruped control — move to the whole-body QP (chapter 05).

A production stack typically layers all three: an MPC at 20–100 Hz plans the task trajectory; a task-space controller at 1 kHz tracks it with impedance behaviour at contact; a null-space posture term runs continuously. Chapter 07 then names the hand-off to a learned policy that can replace or *residualise* any of these layers.

## Common bugs and failure modes

- **Frame-convention bug.** Pose error in body frame, Jacobian in LOCAL_WORLD_ALIGNED frame. Controller looks stable but drifts sideways. Always match.
- **Damping too low on a stiff arm.** Underdamped impedance rings at a resonance determined by the operational-space inertia and the virtual stiffness; symptoms are chattering on contact. Fix: damping ratio ≥ 0.7, consider passivity-preserving damping design (Albu-Schäffer DLR line).
- **Discretisation-limit violation.** Virtual stiffness too high for controller frequency → unstable even in free space. Fix: lower `K_d`, raise `f`, or add real passive compliance.
- **`M_d ≠ Λ`.** If you render a different virtual mass than the arm's actual operational-space inertia *without* a force sensor to measure `F_ext`, you get the wrong inertial response. Either use `M_d = Λ` (default Franka mode) or wire in the force sensor.
- **`F_ext` sign flip.** Force sensors return the force the environment applies to the robot, or the robot applies to the environment, depending on mounting convention. Half of robots-in-the-wild bug reports on wrench signs trace back here.
- **URDF mass wrong.** The gravity-compensation term wanders; your controller is subtly off by a constant torque at every configuration. Fix: measure static gravity torque against the URDF's prediction, identify `(m, r_com)` per link.

## Summary

- Task-space / operational-space control (Khatib 1987) projects the joint-space dynamics into task coordinates and gives a PD + inertia-weighted feedforward law with a dynamically-consistent null-space projector for redundancy.
- Impedance control (Hogan 1985) renders a virtual mass-spring-damper at the end effector; the Franka / KUKA-LBR / UR-e-series pattern ships this at 1 kHz. Design knobs: `K_d`, `D_d`, and (optionally) `M_d`.
- Admittance control is the dual, used on position-controlled robots with external force sensing.
- Redundancy enters as a null-space torque field; stacks of more than two tasks become hierarchical QP (chapter 05).
- Rendered stiffness is bounded by controller frequency; high-precision stiff-contact tasks need high-rate controllers, passive compliance, or both.
- Task-space control is **local**; chapters 04-05 add horizon-based planning (MPC) and contact-constrained multi-task coordination (whole-body QP). Chapter 07 then describes how learned policies interface with this stack.
