# mod-102-robot-kinematics-dynamics-control-foundations: Robot Kinematics, Dynamics, and Control at Engineering Depth

**Estimated effort:** 14 hours

## What this module does

Opens implementation depth on the classical-control substrate the embodied-AI stack sits on. The engineer leaves this module able to parse a URDF, run `pinocchio` on a floating-base model, derive and implement the manipulator equations of motion, author task-space / impedance controllers, ship a working-depth MPC against `CasADi` + `Crocoddyl`, implement a whole-body-QP controller for a legged or humanoid platform, validate it in Drake, plan manipulation motions in MoveIt, and write the interface contract that hands this stack off to the learned policies of mod-106 / 107 / 108.

Deeper classical-controls engineering — novel nonlinear MPC formulations, custom hierarchical-QP priority algorithms, formal passivity / stability proofs, control-barrier-function synthesis — is the scope of the planned `robotics-controls-engineer` track and is explicitly deferred.

## Learning objectives

- Author forward / inverse kinematics for manipulator chains (Denavit-Hartenberg + product-of-exponentials / screw-theory formulations) and for floating-base humanoid / quadruped bodies; use `pinocchio` as the reference rigid-body-dynamics library.
- Compose rigid-body dynamics (Newton-Euler + Lagrangian formulations); derive manipulator Jacobians; author task-space / operational-space control and impedance / admittance control.
- Ship MPC baselines with CasADi + IPOPT and Crocoddyl / OCS2; author a working-depth whole-body-QP controller for a legged / humanoid platform.
- Use Drake for model-based design and simulation with hydroelastic contact; use MoveIt 2 for manipulation motion planning; read Lynch & Park chapters 6–13 and Murray-Li-Sastry chapters 2–4 at engineer depth.
- Author the control-stack hand-off contract: where classical control hands off to learned policies (residual policy, warm-start, hybrid sampling-MPC + RL (Dial-MPC family), policy-generated MPC reference) — and where deep robotics-controls engineering is linked out to a future `robotics-controls-engineer` track.

## Lecture chapters

1. [01 — Forward and inverse kinematics at engineering depth](01-forward-and-inverse-kinematics.md)
2. [02 — Rigid-body dynamics and the manipulator Jacobian](02-rigid-body-dynamics-and-jacobians.md)
3. [03 — Task-space and impedance control](03-task-space-and-impedance-control.md)
4. [04 — Model predictive control with CasADi and Crocoddyl](04-model-predictive-control-with-casadi-and-crocoddyl.md)
5. [05 — A working-depth whole-body-QP controller](05-whole-body-qp-controller.md)
6. [06 — Model-based design with Drake and motion planning with MoveIt](06-simulation-and-planning-with-drake-and-moveit.md)
7. [07 — The control-stack hand-off contract to learned policies](07-control-handoff-to-learned-policies.md)

## Exercises

1. [exercise-01 — Forward / inverse kinematics with Pinocchio](exercises/exercise-01-forward-inverse-kinematics-with-pinocchio.md)
2. [exercise-02 — Jacobian, impedance, and task-space control](exercises/exercise-02-jacobian-impedance-and-task-space-control.md)
3. [exercise-03 — MPC with CasADi and Crocoddyl](exercises/exercise-03-mpc-with-casadi-and-crocoddyl.md)
4. [exercise-04 — Whole-body QP controller walkthrough](exercises/exercise-04-whole-body-qp-controller-walkthrough.md)
5. [exercise-05 — Drake contact simulation drill](exercises/exercise-05-drake-contact-simulation-drill.md)
6. [exercise-06 — MoveIt manipulation planning recipe](exercises/exercise-06-moveit-manipulation-planning-recipe.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- Mod-101 (role positioning, stack architecture, classical-robotics vocabulary).
- Lynch & Park *Modern Robotics* chapters 1–6 (vocabulary; refreshed in mod-101 ch. 03). Chapters 6–13 are the primary reading for this module.
- Siciliano et al. *Robotics: Modelling, Planning and Control* chapters 1–4 (same vocabulary, DH notation); chapters 5–9 for depth on dynamics and interaction control.
- Murray, Li, Sastry *A Mathematical Introduction to Robotic Manipulation* chapters 2–4 (screw-theoretic kinematics and Lie-group dynamics) — the deeper derivation this module cites.
- Working Python + NumPy + ability to install `pinocchio`, `casadi`, `crocoddyl`, `drake`, `osqp`, `moveit2`. The exercises assume a Ubuntu-22.04 / 24.04-ish environment or a devcontainer the engineer can set up (mod-104 ships the reference devcontainer).

## Structure

- `01-…md` … `07-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired `robotics-ml-engineer-solutions` repo).
- `labs/` — long-form hands-on labs (none in this module; mod-104 opens labs).
- `quizzes/` — knowledge checks (opens in subsequent modules; keep this module's self-assessment inside the exercises).
- [`resources.md`](resources.md) — primary references for every chapter.

## What's next

- **Mod-103** — Robotics perception, state estimation, and sensor fusion. Authors the contract the controllers you just learned consume as input.
- **Mod-104** — ROS 2 and the robotics simulation / developer stack. Wraps the Drake / Isaac / MoveIt tools in production middleware.
- The composition with learned policies the final chapter previews is picked up in **mod-106** (imitation), **mod-107** (RL), and **mod-108** (VLA). The deployment / safety wrapping lives in **mod-111**.
