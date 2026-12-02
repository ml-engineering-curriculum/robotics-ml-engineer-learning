# mod-110-locomotion-and-whole-body-control: Locomotion and Whole-Body Control — Quadrupeds, Bipeds, Humanoids

**Estimated effort:** 14 hours

## What this module does

Mod-106 trains imitation policies; mod-107 trains reinforcement-learning policies; mod-108 trains vision-language-action models; mod-109 composes those into a manipulation stack on a stationary base. This module drops the stationary-base assumption. Locomotion and whole-body control is where the robot has to *not fall over* at every timestep while simultaneously doing whatever it was commanded to do.

The staff deliverable is the **per-platform program**: a decision rubric that picks a locomotion family per platform and terrain envelope, the hybrid composition with classical MPC that defends the stack to a controls audience, the benchmark portfolio that gates promotion, the reporting standard the organisation adopts, and the vertical boundaries to mod-111 (humanoid-in-public safety, ISO 13482) and the future `robotics-hardware-engineer` track (actuator / SEA / torque-control bringup).

The module ships six deliverables the organisation adopts:

1. The **locomotion decision rubric** — per-platform (quadruped, bipedal, full humanoid) map to recipe + hybrid-architecture choice.
2. The **quadruped locomotion recipe** — RMA, Walk These Ways, Isaac Gym legged-gym — with sim-to-real anchored to mod-105.
3. The **bipedal locomotion recipe** — Cassie sim-to-real RL, Berkeley Humanoid, blind + perceptive variants.
4. The **humanoid whole-body recipe** — H2O / OmniH2O motion retargeting from AMASS, Expressive Whole-Body Control, HumanoidBench coverage — citing the scaled-parallel Isaac Lab training path.
5. The **classical-MPC + learned-policy composition** — OCS2 / Crocoddyl + whole-body QP, warm-start, residual-policy, sampling-MPC + RL (Dial-MPC) hybrids.
6. The **locomotion benchmark + reporting portfolio** — HumanoidBench, LocoMuJoCo, dm_control locomotion suite, with the four-axis reporting standard (energy, stability, disturbance rejection, terrain diversity).

The staff-level deliverable the module culminates in is **the locomotion / whole-body-control standard**, authored in chapter 08 alongside the vertical-boundary citations, defended at design review, versioned, and reviewed quarterly.

## Learning objectives

- Ship quadruped locomotion — **RMA**, **Walk These Ways**, Isaac Gym **legged-gym** — with sim-to-real anchored to mod-105.
- Ship bipedal locomotion — **Cassie** sim-to-real RL, **Berkeley Humanoid**, blind + perceptive variants — and defend the recipe.
- Ship humanoid whole-body control — **H2O** / **OmniH2O** for human-to-humanoid motion retargeting from AMASS, **Expressive Whole-Body Control**, **HumanoidBench** benchmark coverage — citing the scaled-parallel Isaac Lab training path.
- Compose classical MPC baselines (**OCS2** / **Crocoddyl** + whole-body QP) with learned policies — warm-start, residual-policy, sampling-MPC + RL (**Dial-MPC**) hybrids — and defend the hybrid architecture per platform.
- Benchmark against **HumanoidBench**, **LocoMuJoCo**, and the **dm_control locomotion suite**; author the locomotion / whole-body reporting standard (energy efficiency, stability margins, disturbance rejection, terrain diversity).
- Cite the vertical boundary to **mod-111** for humanoid-in-public safety (**ISO 13482**) and to a future `robotics-hardware-engineer` track for actuator / SEA / torque-control bringup.

## Lecture chapters

1. [01 — The locomotion program and the per-platform decision rubric](01-locomotion-program-and-decision-rubric.md)
2. [02 — Quadruped locomotion — RMA, Walk These Ways, and the Isaac Gym legged-gym recipe](02-quadruped-locomotion-rma-wtw-legged-gym.md)
3. [03 — Bipedal locomotion — Cassie, Berkeley Humanoid, blind and perceptive](03-bipedal-cassie-berkeley-humanoid-blind-perceptive.md)
4. [04 — Humanoid whole-body control — H2O / OmniH2O, Expressive WBC, HumanoidBench](04-humanoid-whole-body-h2o-omnih2o-ewbc.md)
5. [05 — Classical MPC baselines and learned-policy hybrids](05-mpc-plus-learned-policy-hybrids.md)
6. [06 — Locomotion benchmarks — HumanoidBench, LocoMuJoCo, dm_control locomotion](06-locomotion-benchmarks-humanoidbench-locomujoco-dmcontrol.md)
7. [07 — The locomotion / whole-body-control reporting standard](07-locomotion-reporting-standard.md)
8. [08 — Vertical boundaries and the locomotion / whole-body-control standard](08-vertical-boundaries-and-locomotion-standard.md)

## Exercises

1. [exercise-01 — RMA and legged-gym quadruped recipe](exercises/exercise-01-rma-and-legged-gym-quadruped-recipe.md)
2. [exercise-02 — Walk These Ways generalisation drill](exercises/exercise-02-walk-these-ways-generalisation-drill.md)
3. [exercise-03 — Cassie bipedal sim-to-real](exercises/exercise-03-cassie-bipedal-sim-to-real.md)
4. [exercise-04 — H2O / OmniH2O motion retargeting](exercises/exercise-04-h2o-omnih2o-motion-retargeting.md)
5. [exercise-05 — Expressive Whole-Body Control walkthrough](exercises/exercise-05-expressive-whole-body-control-walkthrough.md)
6. [exercise-06 — MPC plus residual policy hybrid locomotion](exercises/exercise-06-mpc-plus-residual-policy-hybrid-locomotion.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary).
- **Mod-102** (kinematics, dynamics, control — whole-body QP and impedance-control background chapters 02 and 05 build on).
- **Mod-103** (perception and state estimation — the perceptive-biped and perceptive-quadruped extensions).
- **Mod-104** (ROS 2, Isaac Sim + Isaac Lab, MuJoCo, URDF / USD — the simulators the exercises run in).
- **Mod-105** (sim-to-real program — the DR + transfer-eval contract every recipe in this module passes through).
- **Mod-107** (reinforcement learning — the massively-parallel training harness and the reporting discipline chapter 07 extends).
- **Mod-108** (VLA) and **Mod-109** (manipulation) — composition partners for whole-body-plus-upper-body deployment.
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 16 GB VRAM) for Isaac Lab; access to a quadruped or humanoid hardware platform **or** to the published platform URDFs for simulation-only completion.
- A Weights & Biases account; create a project `robotics-ml-mod-110`.

## Structure

- `01-…md` … `08-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](../../README.md) repo, generated separately).
- `labs/` — reserved for long-form labs; the deep locomotion integration lands in **project-101** and **project-103**, not here.
- `quizzes/` — knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-111** — Deployment and Safety Engineering. The humanoid-in-public safety case (ISO 13482), the deployment envelope sign-off, and the operator-supervision regime all consume this module's standard; chapter 08 writes the hand-off.
- **Mod-112** — Staff-Scope Program Leadership. Picks up the standard-maintenance and quarterly-review cadence this module's chapter 08 writes.
- **Project-101** — Sim-Trained Robot Learning Stack. The sim-to-real stack this module's quadruped and bipedal recipes flow through end-to-end.
- **Project-103** — End-to-End Vertical Robotics System. The portfolio-scale capstone that composes IL + RL + VLA + manipulation + locomotion + deployment.
- **`robotics-hardware-engineer` peer track** (future). Actuator / SEA / torque-control bringup authority; chapter 08 writes the hand-off this peer consumes.
