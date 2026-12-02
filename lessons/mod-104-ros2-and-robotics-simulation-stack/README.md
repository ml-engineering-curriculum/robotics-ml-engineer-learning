# mod-104-ros2-and-robotics-simulation-stack: ROS 2 and the Robotics Simulation / Developer Stack

**Estimated effort:** 14 hours

## What this module does

Wraps the controllers of mod-102 and the perception / state-estimation stack of mod-103 in the production middleware the robotics-ML engineer actually ships: **ROS 2**, the controller framework **`ros2_control`**, the navigation stack **Nav2**, the motion planner **MoveIt 2**, the dual simulator standard **Gazebo Sim + NVIDIA Isaac Sim** with **Isaac Lab** as the RL training-time harness, and the **NVIDIA Isaac ROS** GPU-accelerated GEMs that keep the ROS 2 perception path from being the bottleneck. The engineer leaves this module able to author ROS 2 nodes (rclcpp / rclpy) with the right QoS and lifecycle choreography, parameterise and compose a digital-twin robot description (URDF / SDF / USD), run the training-time RL loop in Isaac Lab and the validation-time ROS 2-native loop in Gazebo, and pin the contract with the `ai-infra-ml-platform` peer.

Real-time middleware tuning (`PREEMPT_RT` kernel, realtime QoS, CPU isolation, cgroup pinning) opens in mod-111 and is only *pointed at* here. The sim-to-real program that consumes the two simulators — domain randomisation, synthetic-data pipelines, the sim-to-real validation suite — opens in mod-105. Deep-CV perception internals remain the scope of the `computer-vision-engineer` peer track.

## Learning objectives

- Author ROS 2 nodes (rclcpp / rclpy) over the DDS middleware; use lifecycle nodes, QoS profiles, actions, services, and `ros2_control` for controller integration; use **Nav2** for navigation and **MoveIt 2** for manipulation motion planning.
- Set up **Gazebo Sim** (formerly Ignition Gazebo) and **Isaac Sim + Isaac Lab** as the dual-simulator standard; use NVIDIA **Isaac ROS** accelerated GEMs (Nova Carter reference platform, visual SLAM, DNN inference, NITROS) for the GPU-accelerated ROS 2 path.
- Author URDF / SDF / USD robot descriptions; set up a parameterised digital-twin of one real robot covering kinematics, dynamics, contact properties, and sensor models.
- Set up the training-time simulation loop in **Isaac Lab** (Gym-like RL env around Isaac Sim) and the validation-time simulation loop in Gazebo for ROS 2-native validation; coordinate with `ai-infra-ml-platform` (peer, level 30) on the ML-platform contract.
- Cite the boundary to mod-111 on the real-time deployment side of ROS 2 (`PREEMPT_RT`, realtime QoS) and to mod-105 on the sim-to-real program the simulators feed.

## Lecture chapters

1. [01 — ROS 2 architecture, nodes, DDS middleware, and QoS](01-ros2-architecture-nodes-and-dds-middleware.md)
2. [02 — Lifecycle nodes, services, actions, parameters, and executors](02-ros2-lifecycle-services-actions-and-executors.md)
3. [03 — `ros2_control` and the controller stack](03-ros2-control-and-the-controller-stack.md)
4. [04 — Nav2 for navigation and MoveIt 2 for manipulation planning](04-nav2-and-moveit2.md)
5. [05 — URDF, SDF, USD, and the parameterised digital twin](05-urdf-sdf-usd-and-the-digital-twin.md)
6. [06 — Gazebo Sim, Isaac Sim, and Isaac Lab — the dual-simulator stack](06-gazebo-isaac-sim-and-isaac-lab.md)
7. [07 — NVIDIA Isaac ROS, NITROS, and the boundaries to mod-105 / mod-111 / ai-infra-ml-platform](07-isaac-ros-and-module-boundaries.md)

## Exercises

1. [exercise-01 — ROS 2 node topology and lifecycle](exercises/exercise-01-ros2-node-topology-and-lifecycle.md)
2. [exercise-02 — MoveIt 2 and Nav2 integration drill](exercises/exercise-02-moveit2-and-nav2-integration-drill.md)
3. [exercise-03 — Gazebo and Isaac Sim dual-simulator setup](exercises/exercise-03-gazebo-and-isaac-sim-dual-simulator-setup.md)
4. [exercise-04 — URDF / USD digital-twin authoring](exercises/exercise-04-urdf-usd-digital-twin-authoring.md)
5. [exercise-05 — Isaac Lab RL environment wrapping](exercises/exercise-05-isaac-lab-rl-environment-wrapping.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- Mod-101 (role positioning, embodied-AI stack vocabulary).
- Mod-102 (robot kinematics, dynamics, control foundations — `ros2_control` wraps those controllers).
- Mod-103 (perception + state-estimation output contract — the ROS 2 topics / services this module publishes and consumes).
- Working Ubuntu 22.04 or 24.04 host (or devcontainer). **ROS 2 Jazzy Jalisco** (LTS, May 2024, EOL May 2029) is the pinned release for this module — Humble Hawksbill remains a valid alternate.
- A CUDA-capable NVIDIA GPU (Ampere / Ada / Blackwell) is required for Isaac Sim / Isaac Lab / Isaac ROS chapters 06–07; the Gazebo path works CPU-only. Isaac Sim ships `omni.isaac.lab` as a conda-installable package on x86_64 Linux.

## Structure

- `01-…md` … `07-…md` — lecture chapters.
- `exercises/` — hands-on prompts (solutions live in the paired `robotics-ml-engineer-solutions` repo).
- `labs/` — reserved for long-form labs (none in this module; longer labs open in the integration projects).
- `quizzes/` — knowledge checks (self-assessment lives inside the exercises here).
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-105** — Sim-to-real and synthetic-data programs. Consumes the two simulators this module sets up and adds domain randomisation, synthetic-data generation (Isaac Replicator), and the sim-to-real validation suite.
- **Mod-106 / mod-107 / mod-108** — Imitation, RL, and VLA policy stacks. Chapter 07 of mod-106 and the RL loop of mod-107 run on top of the Isaac Lab harness introduced here.
- **Mod-111** — Deployment and robot safety engineering. Picks up `PREEMPT_RT`, realtime QoS, deterministic DDS tuning, and the production monitoring / safety case this module's middleware feeds.
