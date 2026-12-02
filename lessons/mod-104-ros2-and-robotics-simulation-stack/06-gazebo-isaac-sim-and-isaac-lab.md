# Gazebo Sim, Isaac Sim, and Isaac Lab — the Dual-Simulator Stack

## Motivation

The robotics-ML engineer actually uses **two simulators** for two complementary jobs. **Gazebo Sim** is the ROS-2-native, CPU-friendly, controller-and-planner validation environment — the one that runs your `ros2_control` stack with the same `cmd_vel` and `joint_trajectory_controller` the real robot uses, plays rosbags, and is cheap enough to run in CI. **NVIDIA Isaac Sim** (plus **Isaac Lab** on top of it) is the GPU-native, physics-accurate, massively-parallel training environment — the one that steps thousands of robot copies on a single GPU for sim-to-real reinforcement learning, synthetic-data generation, and policy pre-training.

Picking one instead of both leaves money on the table. Only Gazebo is on the ROS 2 path cleanly. Only Isaac Lab scales to the throughput RL needs. This chapter opens the engineering of the dual-simulator stack and the contract with the `ai-infra-ml-platform` peer (level 30) who owns the GPU clusters the Isaac Lab runs on.

## Learning objectives

- Install and run **Gazebo Sim** (formerly Ignition Gazebo; current LTS Gazebo Harmonic, 2023) plus the **ROS 2 bridges** — `ros_gz_bridge`, `ros_gz_sim`, `gz_ros2_control`.
- Install and run **NVIDIA Isaac Sim** (4.x) and **Isaac Lab** (2.x) on a CUDA-capable host; understand the PhysX back-end, the RTX sensor path, and the Replicator synthetic-data generator.
- Describe the architecture of an **Isaac Lab RL env** — `Env`, `Scene`, `Manager-based` vs `Direct` task API, parallel environment vectorisation on GPU.
- Describe the **training-time loop** (Isaac Lab + PyTorch RL library — rsl_rl / skrl / Stable-Baselines3 / RL Games) and the **validation-time loop** (Gazebo + ROS 2 + `ros2_control`).
- Define the **contract with `ai-infra-ml-platform`** — container images, dataset layout, job spec, checkpoint format, metric schema, run-provenance — that governs how your Isaac Lab runs are submitted, scheduled, monitored, and evaluated.

## Reading pointers

- Gazebo project. [*Gazebo Sim documentation (Harmonic / Ionic / Jetty)*](https://gazebosim.org/docs/).
- `ros_gz`. [*ros_gz bridge*](https://github.com/gazebosim/ros_gz) — maintained alongside the Gazebo release cadence.
- NVIDIA. [*Isaac Sim documentation*](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html) and the [*Isaac Lab documentation*](https://isaac-sim.github.io/IsaacLab/).
- Makoviychuk, Wawrzyniak, Guo, Lu, Storey, Macklin, Hoeller, Rudin, Allshire, Handa, State. *Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning*. NeurIPS 2021 Datasets & Benchmarks. The paper on the parallel-env design that Isaac Lab inherits.
- Mittal, Yu, Yu, Liu, Ramos, Kang, Allshire, Handa, Rudin, Garg. *ORBIT: A Unified Simulation Framework for Interactive Robot Learning*. IEEE RA-L 8(6), 2023. Orbit — the predecessor of Isaac Lab (merged 2024).
- Rudin, Hoeller, Reist, Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. The first high-visibility paper using the parallel-env pattern; the methodology Isaac Lab ships.
- NVIDIA. [*Isaac Replicator*](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html) — the synthetic-data generation API on top of Isaac Sim.

## Gazebo Sim

### Versioning and naming

The name has moved. **Gazebo Classic** (gazebo7 / 9 / 11) is retired as of 2025. The current product is called **Gazebo** (older: *Ignition Gazebo*). Releases are yearly: **Gazebo Garden** (2022), **Gazebo Harmonic** (LTS, September 2023), **Gazebo Ionic** (2024), **Gazebo Jetty** (2025). Harmonic is pinned to ROS 2 Jazzy as the default pairing; other combinations are supported through the `ros_gz` matrix.

The CLI is `gz` (`gz sim`, `gz topic`, `gz service`, `gz model`, `gz sdf`). Gazebo Classic's `gazebo` / `roslaunch` CLIs do not apply here.

### Running the stack

```bash
# Launch Gazebo Sim with a world:
gz sim shapes.sdf

# ROS 2 bridge — map gz topics to ROS 2 topics:
ros2 run ros_gz_bridge parameter_bridge /clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock
ros2 run ros_gz_bridge parameter_bridge \
  /lidar@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan \
  /cmd_vel@geometry_msgs/msg/Twist]gz.msgs.Twist

# Spawn a robot from a URDF (through xacro) into the running sim:
ros2 run ros_gz_sim create -topic /robot_description -name my_robot
```

The bridge syntax `]` (ros→gz) and `[` (gz→ros) and `@` (type mapping) is the one you will look up quarterly; the `ros_gz_bridge` README is the canonical reference.

### `gz_ros2_control`

`gz_ros2_control::GazeboSimSystem` is the `ros2_control` hardware plugin that wraps a Gazebo Sim model. In the URDF:

```xml
<ros2_control name="GazeboSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>
  </hardware>
  <joint name="joint1">
    <command_interface name="effort"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
    <state_interface name="effort"/>
  </joint>
  <!-- ... -->
</ros2_control>

<gazebo>
  <plugin filename="gz_ros2_control-system" name="gz_ros2_control::GazeboSimROS2ControlPlugin">
    <parameters>$(find my_bringup)/config/controllers.yaml</parameters>
  </plugin>
</gazebo>
```

The result: the same `controllers.yaml` and the same `joint_trajectory_controller` from chapter 03 drive the sim and the real robot. Swap the hardware plugin in the URDF and the stack transfers.

### What Gazebo is good at

- **Validation.** Replay a rosbag through the controller stack; measure trajectory tracking; regress against previous runs. CI-friendly because it is CPU-only and headless.
- **Perception validation.** Sensor plugins publish realistic (if not photoreal) `sensor_msgs` messages that the mod-103 perception stack consumes unchanged.
- **Behaviour validation.** The Nav2 BT and MoveIt 2 scenes run end-to-end in Gazebo without a GPU.
- **Low-friction.** `apt install ros-jazzy-ros-gz` and you are running; no license keys, no driver dance.

### What Gazebo is not good at

- **High-throughput RL.** One simulator instance per world; wall-clock-bound. Running 4096 parallel training envs in Gazebo is impractical.
- **Photorealistic rendering.** Gazebo's OpenGL path is adequate for depth / segmentation but not for trainable RGB policies.
- **Tight contact-rich manipulation.** The ODE / DART / Bullet physics back-ends work, but are not where the frontier manipulation research runs.

## NVIDIA Isaac Sim

**Isaac Sim** is NVIDIA's Omniverse-based robotics simulator. Core architecture:

- **PhysX 5.x** — NVIDIA's GPU-accelerated rigid-body + articulation physics back-end. Supports articulations, joint-based contacts, deformable bodies (FEM), fluids (PBD), and cloth.
- **RTX renderer** — physically-based path-tracing on Ampere / Ada / Blackwell GPUs. Material graphs (MDL), raytraced sensors (RTX Lidar, RTX Camera).
- **USD scene** — chapter 05's `.usd` stage is the native scene; everything in Isaac Sim is a USD prim.
- **OmniGraph** — a node-based visual-programming / dataflow layer for building reactive sensor pipelines without exiting USD.
- **Extensions.** `omni.isaac.ros2_bridge` for the ROS 2 side; `omni.replicator` for synthetic data; `omni.isaac.lab` for the RL harness.

Minimum system: a recent NVIDIA GPU (the docs enumerate supported SKUs; Ampere-class or better in practice), 32 GB RAM, Ubuntu 22.04 or 24.04 on x86_64.

### Isaac Sim ↔ ROS 2 bridge

`omni.isaac.ros2_bridge` runs an rclpy-equivalent client inside Isaac Sim, so a camera prim with a `ROS2CameraPublisher` OmniGraph node publishes `sensor_msgs/Image` and `sensor_msgs/CameraInfo` natively onto a ROS 2 topic. No bridge daemon, no RMW swap. This matters when you want to run an Isaac-Sim-rendered scene through the Nav2 / MoveIt 2 stack unchanged for perception-in-the-loop validation.

### Replicator

**Isaac Replicator** is the synthetic-data generator layered on Isaac Sim. The engineering pattern:

```python
import omni.replicator.core as rep

camera = rep.create.camera(position=(0, 0, 1))
render_product = rep.create.render_product(camera, (1280, 720))

with rep.trigger.on_frame(num_frames=10000):
    with rep.randomizer.light():
        rep.modify.pose(position=rep.distribution.uniform((-5, -5, 1), (5, 5, 3)))
    with rep.randomizer.material():
        rep.modify.shade(shading=rep.distribution.choice(materials))
    with rep.randomizer.pose():
        rep.modify.pose(position=rep.distribution.uniform(...))

writer = rep.WriterRegistry.get("BasicWriter")
writer.initialize(output_dir="./data", rgb=True, bounding_box_2d_tight=True)
writer.attach([render_product])
```

Mod-105 picks up Replicator in anger for synthetic-data programs; this chapter's job is to know that this path exists and that it is the same simulator as the RL training path.

## Isaac Lab — the RL training harness

**Isaac Lab** (the project formerly split between NVIDIA's Orbit and Isaac Gym Preview) is an open-source RL env framework on top of Isaac Sim. The two take-aways:

1. **The env is vectorised.** `num_envs=4096` means 4096 independent robots stepping on the same GPU; a step function returns a tensor of shape `(num_envs, obs_dim)` and takes a tensor of shape `(num_envs, action_dim)`.
2. **The APIs are Gymnasium-compatible.** `reset()`, `step()`, `observation_space`, `action_space` — the same vocabulary as `gym`/`gymnasium`, with a vectorised extension.

Two authoring APIs:

- **Manager-based env (`envs.ManagerBasedEnv`)** — compose the env out of **Managers** (ObservationManager, ActionManager, RewardManager, TerminationManager, EventManager, CurriculumManager). Declarative; good for the common case.
- **Direct env (`envs.DirectRLEnv`)** — subclass and write the step function yourself. Imperative; good for research or for unusual envs that do not fit the manager composition cleanly.

### A minimal manager-based env sketch

```python
from isaaclab.envs import ManagerBasedRLEnvCfg, ManagerBasedRLEnv
from isaaclab.scene import InteractiveSceneCfg
from isaaclab.assets import ArticulationCfg
from isaaclab.managers import SceneEntityCfg, RewardTermCfg, ObservationTermCfg

@configclass
class Cartpole(InteractiveSceneCfg):
    robot: ArticulationCfg = CartpoleCfg(prim_path="/World/envs/env_.*/Robot")
    # ground, lights, ...

@configclass
class CartpoleCfg(ManagerBasedRLEnvCfg):
    scene = Cartpole(num_envs=4096, env_spacing=4.0)
    decimation = 2
    episode_length_s = 5.0
    actions = ActionsCfg()          # defines action space
    observations = ObservationsCfg()
    rewards = RewardsCfg()
    terminations = TerminationsCfg()
    events = EventCfg()             # domain randomisation, resets

env = ManagerBasedRLEnv(cfg=CartpoleCfg())
obs, _ = env.reset()
for t in range(1000):
    actions = policy(obs)                            # torch tensor (num_envs, dim)
    obs, reward, done, truncated, info = env.step(actions)
```

### Training backends

Isaac Lab plugs into several RL libraries without rewriting the env:

- **`rsl_rl`** — ETH's PPO / A2C library; the backend Rudin et al.'s legged-RL paper uses.
- **`skrl`** — a modular RL library with PPO, SAC, DDPG, and population-based variants.
- **`RL Games`** — NVIDIA's RL library optimised for Isaac Gym / Isaac Lab parallel envs.
- **Stable-Baselines3** — the standard Gymnasium-compatible library; supported through a vectorisation wrapper.

Which one you pick is mostly ergonomic — the env is the same, the training loop is thin.

### What Isaac Lab is good at

- **Throughput.** 50k–500k steps per second on a single consumer GPU for a small env; ~10× that on an H100 / A100. Trains a quadruped locomotion policy in minutes.
- **Physics realism.** PhysX articulations with proper contact; the policy transfers to real hardware when paired with domain randomisation (mod-105).
- **Sensor realism.** RTX-rendered images, physically-based LiDAR; the perception front-end can be part of the RL loop.
- **Distributed scale.** Multi-GPU and multi-node runs through the ML platform.

### What Isaac Lab is not good at

- **ROS 2-native.** The Isaac Sim ROS 2 bridge works but is not the fast path; training runs do not spin up the `ros2_control` stack. Validate in Gazebo after training.
- **No-GPU hosts.** You cannot run Isaac Lab in CI on a CPU-only runner. Gazebo is your regression gate; Isaac Lab is the training gate.
- **Non-x86 / non-Linux.** Isaac Sim ships on x86_64 Linux and Windows; ARM / macOS are out.

## The dual-simulator loop — training time vs validation time

The canonical workflow on this track:

```
+--------------------------+    checkpoint   +----------------------------+
| TRAINING TIME            |  ------------>  | VALIDATION TIME            |
|                          |                 |                            |
| Isaac Sim + Isaac Lab    |                 | Gazebo Sim + ros2_control  |
|                          |                 |                            |
| • 4096 parallel envs     |                 | • 1 env, realtime          |
| • Domain randomisation   |                 | • Full ROS 2 stack         |
| • GPU-only               |                 | • CPU-only; CI-friendly    |
| • RL (PPO / SAC)         |                 | • Nav2 / MoveIt 2 BT       |
| • Replicator synth data  |                 | • Rosbag replay            |
| • runs on ML platform    |                 | • Headless on PR builds    |
+--------------------------+                 +----------------------------+
            ^                                           |
            |            sim-to-real program             |
            +-------------- mod-105 --------------------+
                                                        |
                                                        v
                                         +----------------------------+
                                         | DEPLOYMENT (mod-111)       |
                                         | Real robot + preempt_rt    |
                                         +----------------------------+
```

The engineer's contract per side:

- **Training time (Isaac Lab).** Output: a trained policy checkpoint, a frozen Replicator dataset, a metrics manifest, and a run-provenance record. Input: an RL env config plus a domain-randomisation sweep spec.
- **Validation time (Gazebo).** Output: a pass / fail against a batch of rosbag replays and scenario rollouts. Input: the policy checkpoint and the Gazebo scene matching the real workcell.

The two must agree on:

- **URDF / USD identity.** One digital twin (chapter 05) with CI-validated round-trip.
- **Observation schema.** The same `obs` keys and shapes; the policy binary cannot be aware of which simulator produced them.
- **Action schema.** Same action space, same scaling, same clamp.
- **Time base.** Both sims publish `/clock`; the policy must handle either sim or real time behind `use_sim_time`.

## Coordinating with `ai-infra-ml-platform` (peer, level 30)

The `ai-infra-ml-platform` engineer owns the compute platform your Isaac Lab runs on — the Kubernetes / Slurm clusters, the container registry, the dataset lake, the experiment tracker, the model registry. You coordinate across a **contract** that pins the following:

1. **Container image.** The ML platform publishes a base image `isaaclab:<version>-cuda<version>` with Isaac Sim and Isaac Lab pre-installed, matching their driver / CUDA set. You add your env + training code on top. Pinning the base lets the platform roll CUDA or Isaac Lab without rebuilding every project.
2. **Job spec.** A declarative training job — image, entry point, args, resource request (GPU count, GPU memory, CPU, RAM), queue, priority, preemptibility. Platforms like SkyPilot, Determined, Run:AI, or a bespoke Argo workflow all expose this shape.
3. **Dataset layout.** Replicator output, logs, policy checkpoints go to a shared object store (S3 / GCS / on-prem MinIO) under a path convention the platform agrees. The ML platform owns the lifecycle policy; you own the schema.
4. **Checkpoint format.** A torch `state_dict` plus an `env_cfg` snapshot plus a provenance hash. The ML platform's model registry (MLflow, W&B Model Registry, custom) tracks it.
5. **Metric schema.** The RL training process publishes `scalar`, `histogram`, `video` metrics to the experiment tracker. Agree a namespace (`train/*`, `rollout/*`, `eval/*`).
6. **Run provenance.** Git SHA of code, git SHA of asset pack, container digest, hardware (GPU SKU + count), seed, run-ID. The ML platform stores it; you ensure your training loop emits it.
7. **Secrets / networking.** Credentials to the object store, the container registry, and (optionally) a corporate VPN. The platform hands these in; you do not bake them into the image.

Two anti-patterns the contract exists to prevent:

- **Bespoke-submission spiral.** Every project has its own `train.sh` that calls `ssh` and runs `tmux`. The contract exists so the team can switch providers without re-writing every training script.
- **Silent model drift.** A checkpoint ends up in production whose provenance is a single engineer's workstation. Every checkpoint that reaches validation has a run-ID; every run-ID has code + assets + hardware + seed.

The ML platform peer is *not* a robotics expert — they will not know what URDF is. The contract above abstracts your work into a job spec they can schedule, a model artefact they can track, and metrics they can display. Keep the interface shallow and strongly-typed.

## Common bugs the engineer debugs quarterly

- **Isaac Lab env throughput collapses from 100k steps/s to 10k.** A per-env Python side-effect inside `step()` (e.g. an `env.scene.light.set_color(...)` outside a vectorised path). Profile with `torch.profiler` and move the work into vectorised tensor ops.
- **Policy trained in Isaac Lab works there, fails in Gazebo.** Observation ordering disagrees between the two envs. Author one `make_observation(state) → dict` and reuse it on both sides.
- **PhysX solver blows up on a long articulation (e.g. a 7-DoF arm).** Contact iterations too low; mass ratio between parent and child link too high. Tune `physx.solver_position_iterations` upward; reduce the mass ratio in the URDF.
- **Isaac Sim ROS 2 bridge publishes at the wrong frame rate.** The bridge uses the sim clock; the subscriber has `use_sim_time=false`. Thread `use_sim_time` through.
- **Gazebo plugin not loading.** Legacy Gazebo-Classic `libgazebo_ros_*.so` plugins referenced in an SDF that now runs under Gazebo Sim (Harmonic). Replace with the `gz-sim-*-system` plugins.
- **Isaac Lab reset is "slow".** Per-env Python reset code; move to tensor-batched resets through the EventManager.
- **Training run OOMs on the ML platform.** `num_envs` × `tensor_dtype_bytes` × `rollout_length` × `K` exceeds GPU memory. Lower `num_envs`, drop per-env trajectory buffer, or switch to bfloat16 activations.

## Summary

- **Gazebo Sim** (current LTS: Harmonic, 2023) is the ROS 2-native validation simulator; it runs the same `ros2_control` / Nav2 / MoveIt 2 stack as the real robot and is cheap enough for CI.
- **NVIDIA Isaac Sim** (4.x) is the GPU-native photoreal simulator with PhysX articulations and RTX sensors, USD as the scene format; **Isaac Lab** (2.x) is the vectorised Gymnasium-compatible RL env on top, with `rsl_rl` / `skrl` / `RL Games` / SB3 backends.
- The engineer runs **training in Isaac Lab** (thousands of parallel envs on GPU, domain randomisation, RL) and **validation in Gazebo** (ROS 2 stack, rosbag replay, headless CI). The same digital twin drives both.
- The **contract with `ai-infra-ml-platform`** (peer, level 30) pins container, job spec, dataset layout, checkpoint format, metric schema, and run provenance; keep it shallow and strongly-typed so the platform can swap providers without touching your code.
- The **sim-to-real program** (mod-105) consumes both simulators; the **deployment stack** (mod-111) consumes the validated policy and wraps it in `PREEMPT_RT` real-time plumbing.

Chapter 07 picks up **NVIDIA Isaac ROS**, NITROS, and the explicit boundaries from this module to mod-105, mod-111, and the `ai-infra-ml-platform` peer.
