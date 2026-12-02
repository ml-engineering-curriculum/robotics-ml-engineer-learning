# The Simulator-Choice Matrix

## Motivation

Mod-104 chapter 06 stood up **Gazebo** for ROS-2-native validation and **Isaac Sim + Isaac Lab** for GPU-parallel training. That is the default stack, and most projects will use it. But the robotics-ML engineer at staff altitude is asked, several times a year, "should we use MuJoCo MJX for this?", "is PyBullet enough for the CI gate?", "does Habitat give us the embodied-navigation evaluation we need?" The correct answer is not a religious affiliation to one simulator — it is a **documented matrix** that defends which simulator earns which task, with the trade-offs explicit.

This chapter writes that matrix. Every working simulator in the robotics-ML catalogue is named, its sweet spot and failure modes are described, and a decision procedure is given so that any engineer on the team can defend the choice for a new project without re-litigating the taxonomy.

## Learning objectives

- Name the nine simulators in scope — **MuJoCo, MuJoCo MJX, Isaac Sim, Isaac Lab, Gazebo, PyBullet, RoboSuite, OmniGibson, Habitat** — and state each one's physics back-end, rendering back-end, parallelism model, and principal use case.
- State the **three decision axes** — physics fidelity vs throughput vs ecosystem — and a decision procedure that collapses them into a choice for a given task.
- Produce a one-page **simulator-choice matrix** per task class (contact-rich manipulation, legged locomotion, mobile navigation, scene-level embodied AI, perception-in-the-loop validation).
- Pin the **boundary between simulators**: when a project needs *two* simulators, not one, and how the digital-twin travels between them.
- Pin the **boundary to mod-104**: what mod-104 owns (the base stack — Gazebo, Isaac Sim, Isaac Lab) and what this chapter adds (the other six simulators and the decision procedure).

## Reading pointers

### The simulator papers

- Emanuel Todorov, Tom Erez, Yuval Tassa. *MuJoCo: A physics engine for model-based control*. IROS 2012. — The original MuJoCo paper.
- Google DeepMind. *MuJoCo documentation* and the [*MJX user guide*](https://mujoco.readthedocs.io/en/stable/mjx.html). MJX is the JAX re-implementation of the MuJoCo step function, GPU/TPU-batched.
- NVIDIA. [*Isaac Sim documentation*](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html) and the [*Isaac Lab documentation*](https://isaac-sim.github.io/IsaacLab/).
- Viktor Makoviychuk et al. *Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning*. NeurIPS 2021 D&B. [arXiv:2108.10470](https://arxiv.org/abs/2108.10470).
- Mayank Mittal et al. *Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments* (precursor of Isaac Lab). IEEE RA-L 8(6), 2023.
- Erwin Coumans, Yunfei Bai. *PyBullet, a Python module for physics simulation for games, robotics and machine learning*. 2016–present. [pybullet.org](https://pybullet.org/).
- Yuke Zhu, Josiah Wong, Ajay Mandlekar, Roberto Martín-Martín, Abhishek Joshi, Soroush Nasiriany, Yifeng Zhu. *robosuite: A Modular Simulation Framework and Benchmark for Robot Learning*. 2020 / 2023. [arXiv:2009.12293](https://arxiv.org/abs/2009.12293). [robosuite.ai](https://robosuite.ai/).
- Chengshu Li, Ruohan Zhang, et al. *iGibson*, *OmniGibson*, *BEHAVIOR-1K*. [behavior.stanford.edu](https://behavior.stanford.edu/) and the OmniGibson documentation.
- Manolis Savva, Abhishek Kadian, Oleksandr Maksymets, et al. *Habitat: A Platform for Embodied AI Research*. ICCV 2019. Xavi Puig, Eric Undersander, Andrew Szot, et al. *Habitat 3.0: A Co-Habitat for Humans, Avatars and Robots*. ICLR 2024.
- Gazebo project. [*Gazebo documentation*](https://gazebosim.org/docs/).

### Comparative surveys

- Jad Abou-Chakra, Krishan Rana, Feras Dayoub, Niko Suenderhauf. *Physics-based simulation of robots for research — a review*. 2023. (Representative modern survey.)
- Vinicius Macedo, Bruno Brandão, Carolina Rocha. *A Survey of Robotics Simulators for Research*. 2022.

## The decision axes

Every simulator picks a point on three axes. The engineer's job is to know which axis the project is actually constrained by.

### Axis 1 — Physics fidelity

What problem class does the physics back-end actually model well?

- **Articulated rigid-body dynamics with contact.** Every simulator in scope does this. Quality differs in solver choice (direct vs iterative), contact model (hard vs soft, Signorini vs complementarity), and numerical damping behaviour.
- **Dexterous contact-rich manipulation.** Mu*Jo*Co's convex-contact solver is the historical frontier; PhysX 5 (Isaac Sim) has caught up on many tasks; Bullet is competitive but less used in recent research.
- **Deformable bodies (FEM, mass-spring).** PhysX 5 supports FEM. MuJoCo has flex and soft contacts but not production-grade FEM. Bullet has soft-body; Gazebo via DART / Bullet backends.
- **Fluids (particle-based, PBD / SPH).** PhysX 5. MuJoCo does not do fluids. Niche but relevant for pouring / soft-object manipulation.
- **Cloth, ropes, cables.** PhysX 5 does these well; MuJoCo supports with tendons / composites.
- **Terrain and uneven ground.** Every simulator supports heightfields; procedural terrain quality differs.

### Axis 2 — Throughput

Measured in **environment-steps per wall-clock second per compute dollar**. Separates "one simulator instance on CPU" from "thousands of instances on one GPU."

- **CPU single-instance.** Gazebo, MuJoCo (C), PyBullet. 1–5 kHz real-time rate per env; good for validation, not for RL training at scale.
- **CPU multi-instance via Python multi-process.** MuJoCo, PyBullet. Linear scaling to the core count; the pre-2021 RL default.
- **GPU-batched.** Isaac Sim / Isaac Lab (PhysX on GPU) and MuJoCo MJX (JAX / XLA on GPU or TPU). Throughput measured in 100k–1M env-steps/s on a single H100 for small envs.
- **Distributed over a GPU cluster.** Isaac Lab and MJX both support multi-GPU and multi-node with the appropriate wrappers. The ML-platform contract from mod-104 is what makes this scale operational.

### Axis 3 — Ecosystem

The adjacent capabilities that matter for shipping, not just training:

- **ROS 2 integration.** Gazebo (native), Isaac Sim (`omni.isaac.ros2_bridge`), MuJoCo (`mujoco_ros2_control`), PyBullet (community wrappers).
- **Photorealistic rendering for pixel policies.** Isaac Sim RTX is the frontier. Habitat 3.0 is comparable for indoor scenes. MuJoCo's native renderer is schematic; MuJoCo + an external renderer (Blender / pyrender) is used in research. Gazebo is adequate but not photoreal.
- **Scene assets and object catalogues.** OmniGibson / BEHAVIOR-1K ships 1k+ household scenes + 5k+ object categories. Habitat ships HM3D / MP3D / ReplicaCAD. MuJoCo Menagerie provides curated robots; RoboSuite ships a small object + arena catalogue.
- **RL harness / benchmarks.** Isaac Lab ships tasks; RoboSuite ships tasks; ManiSkill / RoboCasa / LIBERO are harnesses on top of simulators; Habitat ships navigation / rearrangement tasks.
- **Synthetic-data generation (SDG).** Isaac Replicator is the most complete; Habitat and OmniGibson both support SDG; MuJoCo relies on external renderers.

## The simulators, each in turn

### MuJoCo

- **Back-end.** CPU, C. Convex-contact solver; soft contacts; tendons; composite bodies for cloth / rope approximations.
- **Rendering.** Native OpenGL (schematic); `mujoco.Renderer` returns `np.uint8` images.
- **Parallelism.** Python multi-process for parallel envs (`gymnasium.vector.AsyncVectorEnv`); no native GPU batching.
- **ROS 2.** `mujoco_ros2_control` provides a `ros2_control` hardware plugin. Not a first-class citizen of the ROS 2 world — Gazebo and Isaac Sim are.
- **Sweet spot.** Contact-rich manipulation research, dexterous hand research, where the convex-contact solver's behaviour is more important than photorealism. MuJoCo Menagerie provides curated robot assets.
- **Weaknesses.** Single-thread throughput caps RL scale-out. Visual fidelity is unsuitable for pixel policies.

### MuJoCo MJX

- **Back-end.** JAX re-implementation of the MuJoCo step function. Runs on CPU, GPU, or TPU via XLA. Not bit-identical to MuJoCo C but functionally equivalent for most models.
- **Rendering.** Via MuJoCo's `mujoco.Renderer` *outside* the JAX pipeline, or via `mujoco_viewer` for visualisation; images are not JIT-compiled.
- **Parallelism.** `jax.vmap` / `pmap` — thousands of parallel envs on a single GPU, composed with JAX's XLA backend.
- **Sweet spot.** GPU-batched RL training with MuJoCo's contact model. The right choice when your research code is already JAX and your task is contact-rich.
- **Weaknesses.** Per-env model variation is constrained (shared topology; see chapter 02 on dynamics DR patterns in MJX). Not photoreal.
- **Boundary with Isaac Lab.** When a team is JAX-first, MJX is the fast path; when a team is PyTorch-first with Isaac Sim already deployed, Isaac Lab is the fast path. Both train policies that transfer; the choice is ecosystem, not physics.

### Isaac Sim

- **Back-end.** PhysX 5 (NVIDIA, GPU-accelerated). Articulations, contacts, deformables (FEM), fluids (PBD), cloth, cables.
- **Rendering.** RTX path-tracing (Ampere / Ada / Blackwell). MDL materials; synthetic-data generation via Isaac Replicator.
- **Scene format.** Pixar USD — composable, referenceable; handled in detail in mod-104 chapter 05.
- **ROS 2.** Native `omni.isaac.ros2_bridge`.
- **Sweet spot.** Photoreal perception policies; synthetic-data generation; whole-scene embodied-AI tasks.
- **Weaknesses.** GPU-only. Non-trivial installation (Omniverse). Not all research is PyTorch-compatible out of the box (though Isaac Lab bridges this).

### Isaac Lab

- **Back-end.** Isaac Sim (above) wrapped as a vectorised Gymnasium-compatible RL env. See mod-104 chapter 06 for the full exposition.
- **Parallelism.** `num_envs=4096+` on a single GPU; multi-GPU via `torchrun`; multi-node through the ML platform.
- **RL backends.** `rsl_rl`, `skrl`, `RL Games`, Stable-Baselines3 (through a vectorisation wrapper).
- **Sweet spot.** Production RL training with photoreal rendering, PhysX dynamics, and PyTorch-native tooling.
- **Weaknesses.** PyTorch-only (not JAX). Isaac Sim installation overhead.

### Gazebo (Sim)

- **Back-end.** DART / ODE / Bullet / TPE (choose per world). CPU.
- **Rendering.** OpenGL (Ogre). Adequate but not photoreal.
- **ROS 2.** Native via `ros_gz`. The reference ROS 2 simulator.
- **Sweet spot.** ROS 2 controller / Nav2 / MoveIt validation; CI-friendly (CPU + headless); rosbag replay.
- **Weaknesses.** Single-env throughput; limited photorealism; not where frontier manipulation research runs.

### PyBullet

- **Back-end.** Bullet 3 (open-source, CPU). Articulations, contacts, soft bodies, deformables.
- **Rendering.** Tiny-renderer (OpenGL) — functional but not photoreal.
- **Parallelism.** Python multi-process.
- **Sweet spot.** Fast prototyping, educational use, OpenAI Gym legacy envs (`bullet3/examples/pybullet/gym`), CPU-only unit tests.
- **Weaknesses.** Contact-rich manipulation is behind MuJoCo and PhysX on quality. Visual fidelity is low. Development cadence has slowed as research has migrated to MuJoCo MJX and Isaac Lab.

### RoboSuite

- **Back-end.** MuJoCo. A *harness* on top of MuJoCo rather than a separate physics engine.
- **Content.** Curated manipulation tasks (Lift, Stack, NutAssembly, PickPlace, …), arenas, robots, controllers.
- **Sweet spot.** Standardised manipulation benchmarks; the bake-off venue for IL / RL algorithm research. Picked up in chapter 06.

### OmniGibson / BEHAVIOR-1K

- **Back-end.** Isaac Sim (PhysX 5 + RTX).
- **Content.** 1k+ interactive household scenes from the iGibson lineage, 5k+ object categories, a task catalogue tied to BEHAVIOR-1K (1000 household activities).
- **Sweet spot.** Scene-level embodied AI, long-horizon household tasks, mobile-manipulation benchmarks at scale. Picked up in chapter 06.
- **Weaknesses.** Depends on Isaac Sim. Scene-asset licensing is academic; commercial redistribution has terms.

### Habitat (AI Habitat)

- **Back-end.** Habitat-Sim (custom; Bullet or Habitat-physics). Fast photoreal rendering of 3D-scanned indoor scenes (HM3D, MP3D).
- **Content.** Habitat 3.0 adds articulated humans and robots for human-robot interaction scenarios; ReplicaCAD; HSSD.
- **Sweet spot.** Embodied navigation (PointNav, ObjectNav), visual SLAM, embodied question-answering, human-robot co-habitation research.
- **Weaknesses.** Contact-rich manipulation is secondary. Not a PhysX substitute; use Habitat for navigation, Isaac Sim / Omni*Gibson* for full-house manipulation.

## The matrix

The headline table. **Use as a starting point and tune to your hardware and research culture; do not cargo-cult.**

| Task class | Primary simulator | Validation simulator | Why |
|---|---|---|---|
| Legged locomotion (quadruped / biped) | Isaac Lab **or** MuJoCo MJX | Gazebo | Both primaries ship massively-parallel RL; MJX if JAX-first, Isaac Lab if PyTorch-first. Gazebo for `ros2_control` validation. |
| Dexterous in-hand manipulation | MuJoCo (+ MJX for scale) | Isaac Lab | MuJoCo's convex contact is the research frontier; MJX for GPU throughput. |
| 6-DoF arm pick-and-place | Isaac Lab | Gazebo | PhysX handles the task well; Gazebo for ROS 2 controller validation. |
| Mobile base navigation | Gazebo | Habitat for photoreal | Gazebo is the Nav2 reference target; Habitat for perception-in-the-loop. |
| Mobile manipulation in a house | OmniGibson | Gazebo | OmniGibson for the scene catalogue; Gazebo for `ros2_control`. |
| Embodied question answering / NavViz | Habitat | n/a | Habitat 3.0 is purpose-built. |
| Perception-contract validation (fuse real rosbags) | Gazebo (replay) | — | Only Gazebo integrates cleanly with the rosbag path. |
| Research prototype with no ROS dependence | PyBullet or MuJoCo | — | Fast local iteration before committing to a production stack. |
| Manipulation benchmark bake-off | RoboSuite / ManiSkill | — | Covered in chapter 06. |
| Household task-variety at scale | BEHAVIOR-1K (OmniGibson) | — | Covered in chapter 06. |

## The decision procedure

When a new project opens, run the engineer through this checklist:

1. **Does it ship on a real robot via ROS 2?** If yes, Gazebo is mandatory as the validation path. Then pick a training sim.
2. **Does the policy take pixels?** If yes, you need photoreal rendering — Isaac Sim / OmniGibson / Habitat. Rule out MuJoCo + Gazebo + PyBullet for the training distribution.
3. **Is the task contact-rich manipulation?** Prefer MuJoCo / MJX (research frontier) or Isaac Sim (PhysX 5). Avoid PyBullet.
4. **Does RL scale matter?** If yes, MJX or Isaac Lab. Everything else caps throughput.
5. **Is the research code already pinned to a framework?** JAX → MJX. PyTorch → Isaac Lab or RoboSuite. Pick the framework the team already ships in.
6. **Do you need a large scene catalogue?** OmniGibson / BEHAVIOR-1K for household; Habitat for navigation; ReplicaCAD for human-robot co-habitation.
7. **Is the project pre-production research?** PyBullet or MuJoCo (standalone) for the prototype; graduate to the production stack once the recipe stabilises.

## The digital twin travels between simulators

A common gotcha: the project trains in Isaac Lab, validates in Gazebo, and the two digital twins slowly diverge. The prevention:

- **One source of truth.** URDF or USD; the other side is a build artefact, not hand-edited. Mod-104 chapter 05's CI round-trip is the gate.
- **A sysID file (chapter 03) that both simulators consume.** Keeping dynamics parameters in one file prevents "Isaac Lab says friction 0.3, Gazebo says 0.6" drift.
- **Observation / action schemas pinned in a shared library.** The policy does not know which simulator produced its observations; the schema library enforces that.

When a project needs three simulators (e.g. Isaac Lab for RL, Gazebo for ROS 2, Habitat for navigation) the cost of the glue goes up roughly linearly. Think twice before adding the third.

## Common bugs the engineer debugs quarterly

- **"MJX throughput is a third of what the docs claim."** Per-env variable topology creeping in; compile cache missing; renderer in the JIT path. MJX wants topology-invariant batched models; see chapter 05.
- **"Isaac Sim takes six minutes to start."** Omniverse extension cold-start. Pre-warm in the container image; cache on the ML platform.
- **"PyBullet contact behaviour is inconsistent episode-to-episode."** Default solver iterations are low; set `setPhysicsEngineParameter(numSolverIterations=...)`.
- **"Gazebo plugin missing on the CI runner."** Legacy Gazebo Classic plugin referenced by an SDF that now runs under Gazebo Sim (Harmonic). Replace with `gz-sim-*-system` plugins (mod-104 chapter 06).
- **"OmniGibson scene loads OK in dev, OOMs on the cluster."** Scene prefetching is on; disable or lower it in the headless config.
- **"Habitat navigation agent transfers to the real robot and keeps hitting walls."** Habitat's rendering is photoreal but its *physics* for mobile bases is simpler than Isaac Sim's; the policy is overfit to idealised kinematics. Validate in Gazebo (or Isaac Sim) before the real robot.

## Summary

- Nine simulators are in scope. The three the module *defaults* to are **Gazebo** (ROS 2 validation), **Isaac Lab** (PhysX RL training, PyTorch-native), and **MuJoCo MJX** (JAX-native RL training). The other six solve specific niches.
- The decision axes are **physics fidelity, throughput, ecosystem**. The decision procedure collapses them into a per-task choice the team can defend.
- The **simulator-choice matrix** (shown above) is an artefact of the program, documented per task class, reviewed on each hardware generation, and attached to the DR / sysID recipes.
- The digital twin and the sysID file must be **single-source** and travel between the chosen simulators without hand-edits. The CI round-trip in mod-104 chapter 05 is the gate.
- **Out of scope here**: the detailed Isaac Lab / Gazebo engineering is in mod-104; the massively-parallel RL on MJX and Isaac Lab opens in chapter 05.

Chapter 05 picks up the throughput side — **massively-parallel RL training with MuJoCo MJX and Isaac Lab** at production scale, with the W&B telemetry convention the organisation adopts.
