# Model-Based Design with Drake and Motion Planning with MoveIt

## Motivation

Chapters 01–05 built the math. This chapter names the two production tools the role uses to *prototype, validate, and ship* that math: **Drake** for model-based design and high-fidelity contact simulation, and **MoveIt 2** for manipulation motion planning on top of ROS 2.

Both are first-class citizens on the role's bench. A humanoid controller pipeline typically:

1. Designs and validates the WBQP (chapter 05) in **Drake** against a physically-accurate contact model before touching hardware.
2. Runs sim-to-real / RL training in **Isaac Lab or MuJoCo MJX** (mod-104, mod-105) once the Drake behaviour is correct.
3. Plans manipulation motions in production against **MoveIt 2**'s OMPL / STOMP planners with the collision model and joint-limit model it ships from URDF.
4. Deploys with the Drake-validated WBQP running underneath the MoveIt-planned reference, inside a ROS 2 real-time node (mod-111).

Drake and MoveIt occupy different slices of the stack and are not substitutes. **Drake is a simulator and a model-based-design environment**; MoveIt is a **motion-planning framework**. You use Drake to decide what your controller *should* do; you use MoveIt to get a robot arm from A to B through a known cluttered scene.

This chapter builds working depth on both. The deeper internals — Drake's hydroelastic contact solver, OMPL's bidirectional sampling-based planners, STOMP's noise-schedule design — are referenced; this chapter is about using them correctly at the engineer-at-staff-altitude level.

## Learning objectives

- Load a URDF / SDF / MuJoCo-MJCF robot model into **Drake's MultibodyPlant** and run forward dynamics, contact simulation, and inverse kinematics on it.
- Understand Drake's contact models — **point contact** vs. **hydroelastic contact** — and pick the right one for the task.
- Author a Drake **Diagram** composing a plant, a controller, a sensor, and a visualiser; run a closed-loop simulation and a Monte-Carlo sweep.
- Set up a **MoveIt 2** planning pipeline on a URDF — SRDF, OMPL planner choice, collision-world building, trajectory execution against `ros2_control`.
- Pick between MoveIt's **OMPL** (RRT-Connect, PRM, LBKPIECE), **STOMP** / **CHOMP** (optimisation-based), **Pilz Industrial Motion Planner** (industrial LIN/PTP/CIRC) and know what each buys.
- Hand off a MoveIt-planned trajectory to the task-space controller (chapter 03) or the WBQP (chapter 05) with the right time-parameterisation.
- Compare Drake's contact fidelity to **Isaac Sim (PhysX)** and **MuJoCo** — the three-way choice this role makes per project.

## Reading pointers

- Drake documentation (`drake.mit.edu`) — especially the **MultibodyPlant**, **Hydroelastic Contact**, and **Simulator** pages; the Python tutorials live on `deepnote.com/@mit-drake-tutorials`.
- R. Tedrake and the Drake Development Team. *Drake: Model-based design and verification for robotics*. 2019-present.
- M. Elandt et al. *A pressure-field model for fast, robust approximation of net contact force and moment between nominally rigid objects*. IROS 2019. The Drake hydroelastic model.
- S. Chitta, I. Sucan, S. Cousins. *MoveIt!*. IEEE Robotics and Automation Magazine, 2012. Original MoveIt paper.
- MoveIt 2 documentation (`moveit.picknik.ai`) — Planning scene, OMPL interface, STOMP interface, Servo for streamed task-space control.
- I. A. Sucan, M. Moll, L. E. Kavraki. *The Open Motion Planning Library (OMPL)*. IEEE Robotics and Automation Magazine, 2012.
- M. Zucker et al. *CHOMP: Covariant Hamiltonian optimization for motion planning*. IJRR, 2013.
- M. Kalakrishnan et al. *STOMP: Stochastic trajectory optimization for motion planning*. ICRA 2011.
- Pilz Industrial Motion Planner — the LIN / PTP / CIRC implementation shipped in MoveIt 2 for industrial motion profiles.

## Core concepts

### Drake — what it is and what it is not

**Drake is a model-based design and simulation library for robotics**, developed since ~2013 by Russ Tedrake's group (MIT → TRI). Three things set it apart from Gazebo / Isaac / MuJoCo:

- **A unified symbolic-numeric API** — the same `MultibodyPlant` runs forward dynamics, computes gradients (via `autodiff`), and solves optimisation problems (via `MathematicalProgram`). Trajectory optimisation, IK, system identification, and simulation are *one* framework.
- **A physically rigorous contact model** — the **hydroelastic** contact (Elandt et al. 2019) replaces the usual rigid-body point-contact with a continuous pressure field, producing smooth, differentiable, physically consistent contact forces. Critical for stiff-contact manipulation (insertion, assembly) and for whole-body contact on humanoids.
- **A diagram-based system architecture** — components (plant, controller, planner, sensor, perception stub) are connected as a `Diagram` of `System`s with explicit ports. Makes component swapping (sim-to-real, controller-A vs. controller-B) a graph edit.

Drake is **not** a game-engine simulator optimised for perception sensor realism (Isaac Sim wins there) and it is **not** optimised for massive-GPU-parallel RL (MuJoCo MJX / Isaac Lab win there). It is the tool of choice for **physically-accurate controller design and validation** on manipulation and humanoid contact-rich problems.

### Drake MultibodyPlant — the core object

```python
from pydrake.multibody.plant import MultibodyPlant, AddMultibodyPlantSceneGraph
from pydrake.multibody.parsing import Parser
from pydrake.systems.framework import DiagramBuilder
from pydrake.systems.analysis import Simulator

builder = DiagramBuilder()
plant, scene_graph = AddMultibodyPlantSceneGraph(builder, time_step=1e-3)
parser = Parser(plant)
parser.AddModelsFromUrl("package://drake_models/panda/urdf/panda_arm.urdf")
plant.WeldFrames(plant.world_frame(), plant.GetFrameByName("panda_link0"))
plant.Finalize()

diagram = builder.Build()
context = diagram.CreateDefaultContext()
plant_context = plant.GetMyContextFromRoot(context)

# Run a simulation
simulator = Simulator(diagram, context)
simulator.Initialize()
simulator.AdvanceTo(2.0)
```

Three useful idioms:

- **`time_step = 0.0`** gives a continuous-time plant (ODE solver inside), **`> 0`** gives a discrete-time plant (symplectic integrator at that step). Discrete-time is faster and usually what you want for closed-loop controller testing.
- **`plant.CalcMassMatrix(...)`, `plant.CalcBiasTerm(...)`, `plant.CalcGravityGeneralizedForces(...)`** mirror the `pinocchio::crba`, `pinocchio::nonLinearEffects`, `pinocchio::computeGeneralizedGravity` APIs. You can port a chapter-02 controller between the two libraries with a small translation layer.
- **`plant.GetJacobianForFrame(...)`** mirrors `pin.getFrameJacobian`. The frame-convention trap exists in Drake too — Drake uses a `JacobianWrtVariable` enum and explicit "frame F w.r.t. frame A expressed in frame E" that you must specify.

### Contact models — point vs. hydroelastic

Drake ships two contact models; the choice matters:

**Point contact.** The classical rigid-body contact — contact is a finite set of points, each with a normal force and a tangential friction force. Fast, familiar from Gazebo / Isaac / MuJoCo. The downsides: contact force is a Dirac at touchdown (not differentiable), two bodies penetrate slightly to generate the restoring force (the "compliance" of the contact solver), and large flat contact patches are poorly approximated by a small number of points.

**Hydroelastic contact.** Each body carries a **pressure field** ϕ(r) defined over its volume (hydroelastic modulus `E`, stiffness per unit depth). Where two bodies' fields intersect, Drake computes the continuous contact pressure, integrates to get a net force and torque, and produces a smooth, differentiable contact wrench. Properties:

- Smooth across touchdown and lift-off → no simulator "jitter" at the moment of contact.
- Patch-contact is physically correct (a flat foot on the ground produces a distributed pressure, not four point forces).
- **Significantly slower** than point contact — not for RL training; perfect for controller validation.

Rule of thumb:

| Task | Contact model |
|---|---|
| RL / IL training throughput → Isaac Lab or MuJoCo MJX | point (whatever those sims use) |
| Controller validation, stiff insertion, dexterous manipulation | hydroelastic (Drake) |
| Legged whole-body sim-to-real → Drake / Isaac / MuJoCo trio | point for training + hydroelastic for validation sweep |

### Composing a Diagram

The Drake pattern is to build a `Diagram` whose nodes are `System`s connected through ports. A minimal closed-loop simulation:

```
┌────────────┐   ┌──────────────────┐   ┌────────────┐
│ Controller │ → │ MultibodyPlant   │ → │ SceneGraph │
│ (torque)   │   │ (dynamics +      │   │ (viz)      │
└────────────┘   │  contact)        │   └────────────┘
       ↑         └──────────────────┘
       └───── state feedback
```

Each component is a Python class subclassing `LeafSystem`; ports are declared in the constructor. Running a hyperparameter sweep or a Monte-Carlo trial means swapping in a different Controller system and re-building the Diagram. This diagram-first architecture is the pattern mod-104 (ROS 2 + sim) maps onto its own node graph and mod-111 (deployment) maps onto the real-time control loop.

### Drake InverseDynamicsController and ID-Controller gotchas

For the simplest closed-loop sim, Drake ships `InverseDynamicsController`:

```python
from pydrake.systems.controllers import InverseDynamicsController

Kp = [100.] * nq; Kd = [10.] * nq
idc = builder.AddSystem(InverseDynamicsController(plant, Kp, Kd, Ki=[0.]*nq, has_reference_acceleration=True))
```

This is the computed-torque law of chapter 03. Two gotchas:

- `InverseDynamicsController` expects the **same plant** used in simulation — if you want a sim-to-real-style controller that uses a *different* plant for its model (mass-matrix error, systematic model mismatch), you have to pass a second plant object and understand the port layout.
- For contact-rich simulations, feedforward inverse dynamics may *fight* the contact — your commanded `v̇` includes non-contact gravity compensation, but the contact is also pushing. The controller must include the contact wrench estimate; the WBQP of chapter 05 handles this correctly.

### MoveIt 2 — the manipulation motion planner

MoveIt 2 is the ROS 2 (`humble` / `jazzy` / `rolling` on current releases) manipulation stack. It consumes a URDF + SRDF, builds a `PlanningScene` from TF + an attached collision world, and plans trajectories using one of several back-ends.

**SRDF** (Semantic Robot Description Format) sits alongside the URDF and specifies: planning groups (which joints move together), virtual joints, end effectors, default self-collision pairs, named states. Generate it with the **MoveIt Setup Assistant** against a new URDF; version-control it alongside the URDF.

**Planning pipeline.** A planning request specifies a start state and a goal (joint-space, pose, or named target), plus path constraints. MoveIt runs a planner → a time-parameterisation → a trajectory-smoothing stage.

Default planners:

- **OMPL** (Open Motion Planning Library) — sampling-based. RRT-Connect, PRM, LBKPIECE, KPIECE. Good for cluttered cells, free-space motions where feasibility is hard.
- **STOMP** — stochastic trajectory optimisation. Noise schedule in joint-space, cost-weighted update; good for smoothing OMPL-found paths and for problems where the cost has a smooth structure.
- **CHOMP** — gradient-based trajectory optimisation using a smoothness + obstacle-distance cost. Older; STOMP has largely superseded it for noisy environments.
- **Pilz Industrial Motion Planner** — deterministic LIN (linear end-effector motion), PTP (point-to-point joint motion), CIRC (circular blend). What you want for the industrial-arm production pattern where paths must be deterministic, low-jerk, and inside a time-optimised scanner-gate envelope.

Rule of thumb:

- **New cell / cluttered grasp / unknown feasibility** → OMPL (RRT-Connect default).
- **Smooth the OMPL output / improve path cost** → STOMP on top.
- **Industrial production — deterministic blends, defined velocity / acceleration profile** → Pilz.
- **Real-time task-space servoing from a VLA / MPC** → MoveIt **Servo** (not a planner; a reactive Jacobian-based controller exposed via a Twist topic). This is what you reach for when a learned policy emits task-space deltas at 100+ Hz.

**Time-parameterisation.** OMPL / STOMP / CHOMP produce a geometric path. A time-parameterisation stage (`IterativeParabolicTimeParameterization`, `TOTG` — time-optimal trajectory generation) puts timestamps on it respecting joint velocity / acceleration limits. The Pilz planner produces a time-parameterised trajectory directly.

### The MoveIt → controller hand-off

MoveIt writes the trajectory to a `FollowJointTrajectory` action served by a `ros2_control` controller. The controller-side responsibilities:

- **Position-controlled robot (most industrial arms)** — `JointTrajectoryController` interpolates between waypoints at the arm's control rate.
- **Impedance-controlled robot (Franka, KUKA LBR)** — a Cartesian or joint-impedance controller consumes the trajectory as a feedforward reference and adds the chapter-03 impedance behaviour.
- **Torque-controlled robot** — a computed-torque or operational-space controller tracks the trajectory with the chapter-03 formulation.

Match the time-parameterisation to the controller: a 100 Hz trajectory is too coarse for a 1 kHz impedance controller to interpolate smoothly between waypoints; up-sample before executing.

### Drake vs. Isaac vs. MuJoCo — the three-way choice

The role picks a simulator per project. The default stack:

| Property | Drake | Isaac Sim / Lab | MuJoCo / MJX |
|---|---|---|---|
| Multibody dynamics | Rigid-body + hydroelastic | PhysX (GPU) | Convex-primitive rigid |
| Contact fidelity | Highest (hydroelastic) | Fast / stable at scale | Fast / stable at scale |
| GPU parallelism for RL | No | Yes (thousands of envs) | Yes (MJX on JAX) |
| Sensor realism (RGB, depth, LiDAR) | Minimal | Full ray-traced | Minimal |
| Differentiable through contact | Yes (via autodiff) | No | Yes (MJX) |
| ROS 2 integration | Native | Native (Isaac ROS) | Via bridges |
| Primary use case | Controller design / validation | Sensor-perception sim-to-real, RL at scale | RL at scale, differentiable sim |

- Most teams use **MuJoCo MJX / Isaac Lab** for RL training at scale (mod-105, mod-107).
- Most teams use **Isaac Sim** for sensor-rich perception training and sim-to-real with photorealistic rendering (mod-105).
- Most teams use **Drake** for controller design, trajectory optimisation, and contact-rich manipulation validation.
- Many teams use **all three** at different points in the pipeline. The decision is "which tool for which purpose on which project", not "which tool to adopt once and forever".

Mod-104 picks up the ROS 2 integration side; mod-105 picks up the sim-to-real program; this chapter makes sure the engineer knows what Drake and MoveIt uniquely contribute.

## Concrete examples

### Example — Drake contact-sim of a peg-in-hole insertion

A canonical validation task: a 7-DoF arm inserts a 10 mm peg into a 10.5 mm hole with a Cartesian impedance controller. The engineer:

1. Builds a Drake Diagram with `MultibodyPlant` (hydroelastic contact), the arm URDF, the peg and hole SDFs.
2. Adds a Cartesian impedance controller system that consumes end-effector reference and emits joint torque.
3. Runs a Monte-Carlo sweep over initial pose offset (±5 mm, ±5°), stiffness (300–1000 N/m), damping ratio (0.5–1.2), peg-hole friction coefficient (0.1–0.5).
4. Logs insertion success rate, contact force profile, settling time.

This is exactly the exercise 05 pattern. Hydroelastic matters here because point-contact would produce artefact chatter at the peg edge.

### Example — MoveIt pipeline for a pick-and-place

A packaged pick-and-place pipeline against a URDF + SRDF:

```python
from moveit_py import MoveItPy
from geometry_msgs.msg import Pose

moveit = MoveItPy(node_name="pick_place")
arm = moveit.get_planning_component("panda_arm")
arm.set_start_state_to_current_state()
goal = Pose()
goal.position.x = 0.5; goal.position.y = 0.0; goal.position.z = 0.4
goal.orientation.w = 1.0
arm.set_goal_state(pose_stamped_msg=to_pose_stamped(goal, "panda_link0"), pose_link="panda_hand")
plan_result = arm.plan()
if plan_result:
    moveit.execute(plan_result.trajectory, controllers=[])
```

In exercise 06 you will set this up end-to-end with a scene-building step, a planner comparison (OMPL RRT-Connect vs. OMPL BIT* vs. Pilz PTP), and a trajectory-execution step against a `ros2_control` `JointTrajectoryController`.

### Example — Drake trajectory optimisation that MoveIt cannot do

A trajectory that *specifies a contact schedule* — e.g., a tight-tolerance assembly where the arm must deliberately slide its fingertip along a surface — is not solvable by MoveIt's sampling-based or smoothing planners because they treat contact as a hard constraint to avoid. Drake's `MathematicalProgram` + direct-collocation (the transcription chapter 04 described) handles this because it lets the optimiser *schedule the contact* as part of the plan.

Drake's `TrajectoryOptimizer` is the same tool the Crocoddyl / CasADi MPC of chapter 04 is, specialised to Drake's plant. Many manipulation-contact papers you will read (Posa, Toussaint, Marchese et al. on whole-body assembly) sit in this niche.

## Common bugs and gotchas

- **URDF parses differently between MoveIt and Drake and Isaac.** `<xacro>` extensions, `<drake:*>` or `<physics>` child elements, mesh file-path resolution — all can disagree. Validate with each tool's parser before claiming a URDF is portable.
- **Collision mesh vs. visual mesh.** MoveIt uses the collision mesh for planning and the visual for display; many URDFs ship a detailed visual and a coarse collision box. Collisions near the boundary of the coarse geometry produce false collisions; swap to a tighter collision mesh (reduced vertex count of the visual, convex decomposition via `v-hacd`).
- **MoveIt's planning_time budget.** `planning_time = 1.0` (default) is often not enough for cluttered scenes; `plan()` returns failure silently. Always log the result; increase to 5–10 s for complex grasps.
- **STOMP needs a good initial guess.** On tight passages it can get stuck; pipe OMPL first.
- **MoveIt Servo joint-limit margin.** Servo stops abruptly when it hits a limit; configure a soft margin.
- **Drake vs. real robot gear ratio.** Drake runs joint-level torques. If the real robot has a gearbox, the actuator-side torque and the joint-side torque differ. Make sure your URDF (`<transmission>`) or your controller adaptation layer handles this.
- **Visualizer frame rate hides issues.** Drake's `MeshcatVisualizer` at 30 Hz can hide a 500 Hz-level instability that shows up only in the full log. Always cross-check numerical output, not just the viz.

## Summary

- **Drake** is the model-based-design and high-fidelity-contact simulator the role uses for controller design, trajectory optimisation, and manipulation / humanoid contact validation. Its hydroelastic contact model is physically rigorous and differentiable; its Diagram architecture makes component swaps a graph edit.
- **MoveIt 2** is the ROS 2 manipulation motion planner. SRDF + OMPL / STOMP / Pilz / Servo are the four planning modes to know. Trajectories hand off to `ros2_control` controllers that execute against either a position-controlled or torque-controlled arm.
- **Drake vs. Isaac vs. MuJoCo** is a three-way per-project choice: controller design and validation → Drake; sensor-rich sim-to-real and GPU-parallel RL → Isaac Sim / Isaac Lab; differentiable fast sim for RL → MuJoCo MJX. Many teams use all three.
- The engineer at staff altitude reaches for the right tool for the purpose; the deeper tool internals (hydroelastic solver, OMPL algorithm choice, STOMP noise-schedule design) link out.

Chapter 07 picks up the last objective — the control-stack hand-off to learned policies — and names exactly where the classical control you now understand hands off to mod-106, mod-107, and mod-108.
