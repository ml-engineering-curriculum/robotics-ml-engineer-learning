# NVIDIA Isaac ROS, NITROS, and the Boundaries to mod-105 / mod-111 / ai-infra-ml-platform

## Motivation

Chapters 01–06 gave you the generic ROS 2 stack and the dual simulator. The last engineering gap is **GPU-accelerated ROS 2 perception** — the piece that keeps your deep-learned perception models from being the bottleneck on a Jetson Orin / x86_64 workstation that is already running controllers, planners, and sensor drivers on the same box. **NVIDIA Isaac ROS** is the collection of GPU-accelerated ROS 2 packages (**Isaac ROS GEMs**) that does that, and **NITROS** is the type-adapter framework that lets those packages pass GPU-resident tensors between each other without round-tripping through main memory.

This chapter pins the Isaac ROS story, then draws the three boundary lines this module has to defend: to **mod-111** on the real-time deployment plumbing, to **mod-105** on the sim-to-real program the simulators feed, and to **`ai-infra-ml-platform`** (peer, level 30) on the training-compute contract. These boundaries define what you *stop* doing in mod-104 and where you pick the thread back up in the next modules.

## Learning objectives

- Describe **Isaac ROS** — the shipped GEMs, the reference compute platforms (**Jetson Orin** family, x86_64 + discrete GPU), and the deployment story.
- Describe **NITROS** — the GPU-shared-memory type-adapter framework on top of ROS 2 that eliminates host round-trips between CUDA-aware nodes.
- Use the **Nova Carter** / **Isaac Perceptor** reference stack as a template for a GPU-accelerated Nav2 bringup.
- Cite the **boundary to mod-111**: `PREEMPT_RT` kernel, realtime QoS, deterministic DDS tuning, CPU isolation, safety case. Mod-104 points; mod-111 implements.
- Cite the **boundary to mod-105**: the sim-to-real program that consumes Gazebo + Isaac Sim + Isaac Lab + Replicator — domain randomisation, synthetic-data-only training, sim-to-real validation suite.
- Cite the **boundary to `ai-infra-ml-platform`**: container, job spec, dataset layout, checkpoint format, metric schema, run provenance (chapter 06). Mod-104 agrees the contract; the platform peer implements the infra.

## Reading pointers

- NVIDIA. [*Isaac ROS documentation*](https://nvidia-isaac-ros.github.io/) — GEM reference, compute-platform matrix, Dockerised dev container.
- NVIDIA. [*Isaac ROS NITROS*](https://nvidia-isaac-ros.github.io/concepts/nitros/index.html) — the type-adapter framework.
- NVIDIA. [*Isaac Perceptor*](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/index.html) — the perception-stack reference for the Nova Carter platform.
- NVIDIA. [*cuMotion*](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/index.html) — GPU-accelerated motion planning that drops into MoveIt 2.
- NVIDIA. [*Jetson Orin Technical Brief*](https://developer.nvidia.com/embedded/jetson-orin) — the reference compute platform.

## Isaac ROS — what ships and why

Isaac ROS is a set of ROS 2 packages that replace CPU-only ROS 2 implementations of CV / navigation / motion-planning pipelines with CUDA / TensorRT-accelerated ones. The GEMs you reach for most often on this track:

| Isaac ROS GEM | What it accelerates | ROS 2 equivalent it replaces or augments |
| --- | --- | --- |
| `isaac_ros_image_proc` | Rectify, resize, format conversion on GPU | `image_proc` (CPU) |
| `isaac_ros_visual_slam` | Visual-inertial SLAM (cuVSLAM) | A hand-rolled ORB-SLAM3 / VINS-Fusion wrapping |
| `isaac_ros_nvblox` | Dense 3D voxel reconstruction on GPU; produces 2D costmap layers and 3D ESDF | `octomap_server` / hand-rolled voxel grid |
| `isaac_ros_apriltag` | AprilTag detection with CUDA | `apriltag_ros` |
| `isaac_ros_dnn_image_encoder` + `isaac_ros_tensor_rt` | TensorRT inference nodes with CUDA I/O | A Python ONNXRuntime node |
| `isaac_ros_detectnet` / `isaac_ros_object_detection` | Pretrained TAO detectors, inference | A hand-rolled TensorRT wrapper |
| `isaac_ros_cumotion` | GPU-accelerated motion planning that integrates with MoveIt 2 | OMPL on CPU |
| `isaac_ros_foundation_pose` | FoundationPose 6D-pose estimation / tracking | Hand-rolled pose estimator |
| `isaac_ros_freespace_segmentation` | BiSeNet-based freespace / semantic for Nav2 costmaps | Classical floor-plane fitting |
| `isaac_ros_mission_client` | Isaac Mission Dispatch integration for fleet orchestration | Fleet-level RMF bridge |

The GEMs are shipped as source + pre-built container images; a `docker run isaac_ros_dev:latest` boots a devcontainer with ROS 2 + CUDA + TensorRT + the full GEM set pinned to a known-good matrix.

### Reference compute

Isaac ROS targets two reference platforms, and the engineer must pick one per deployment:

- **NVIDIA Jetson AGX Orin / Orin NX / Orin Nano** — ARM64 SoCs with integrated CUDA GPUs; the typical on-robot compute for small-to-medium robots. Jetpack (NVIDIA's L4T distribution) plus CUDA / cuDNN / TensorRT is the bootstrap.
- **x86_64 workstation + discrete NVIDIA GPU** — Ampere / Ada / Blackwell; the typical bench / development compute, also the compute on heavier robots.

Both run the same GEMs with the same ROS 2 APIs; the only differences are the base image (L4T on Orin vs Ubuntu on x86) and the GPU memory ceiling.

### Nova Carter + Isaac Perceptor

**Nova Carter** is NVIDIA's reference AMR platform: Segway RMP-based differential-drive base, 3× stereo cameras, 2D LiDAR, and an onboard Jetson AGX Orin. **Isaac Perceptor** is the pre-integrated Isaac ROS perception stack targeting Nova Carter: cuVSLAM, nvblox, freespace segmentation, Nav2 integration. It is the canonical example to clone and adapt when you stand up your own GPU-accelerated Nav2 pipeline.

## NITROS — the type-adapter story

In vanilla ROS 2, an `Image` message moves between two nodes in the same process as a `std::shared_ptr` (chapter 02 intra-process comms), or across processes as a serialised DDS payload. On a GPU-heavy pipeline — camera node → rectification → DNN inference → tracker — the image is on the GPU most of the time, and copying it back to host between nodes burns 5–15 ms per copy and kills the throughput.

**NITROS** (NVIDIA Isaac Transport for ROS 2) is a type-adapter framework that lets a NITROS-aware publisher hand a GPU-resident tensor to a NITROS-aware subscriber *without* a host round-trip. Under the hood it uses CUDA inter-process shared memory (IPC) and the ROS 2 type-adaptation feature (REP 2007). On the user side you pick a NITROS message type (e.g. `nitros_image::NitrosImage`) and the nodes negotiate the fast path at discovery.

The engineering impact: a four-node perception pipeline that measured 20 ms host-to-host on vanilla ROS 2 drops to ~5 ms on NITROS, with the bulk of the saving in avoided copies. NITROS composable nodes drop into a `component_container` exactly like chapter 02's composable nodes; you do not rewrite the pipeline.

```python
# Launch pattern — a NITROS-aware pipeline in one container
NITROS_container = ComposableNodeContainer(
    name="perception",
    package="rclcpp_components",
    executable="component_container_mt",
    composable_node_descriptions=[
        ComposableNode(
            package="isaac_ros_image_proc",
            plugin="nvidia::isaac_ros::image_proc::RectifyNode",
            name="rectify"),
        ComposableNode(
            package="isaac_ros_stereo_image_proc",
            plugin="nvidia::isaac_ros::stereo_image_proc::DisparityNode",
            name="disparity"),
        ComposableNode(
            package="isaac_ros_nvblox",
            plugin="nvidia::isaac_ros::nvblox::NvbloxNode",
            name="nvblox"),
    ],
)
```

## Putting it together — a GPU-accelerated Nav2 bringup

The engineering shape for a Nova-Carter-class AMR:

1. **Sensors** publish standard `sensor_msgs` from an Isaac-ROS camera driver + a LiDAR driver.
2. **Stereo perception** (`isaac_ros_image_proc` + `isaac_ros_stereo_image_proc`) runs on NITROS, producing GPU-resident disparity + rectified images.
3. **cuVSLAM** (`isaac_ros_visual_slam`) consumes stereo + IMU, publishes pose + TF.
4. **nvblox** (`isaac_ros_nvblox`) fuses depth from stereo (and, optionally, a direct depth sensor) into a GPU-resident TSDF; publishes a 2-D costmap layer and a 3-D ESDF.
5. **Nav2** (chapter 04) runs with the nvblox-provided costmap layer in `local_costmap`; AMCL / cuVSLAM provides the pose; MPPI or DWB in the controller server.
6. **ros2_control** (chapter 03) + a `diff_drive_controller` closes the loop.

Every step above is the same ROS 2 / Nav2 pattern you learned in chapters 03–04 — the only difference is the choice of perception plugin that provides the map and the pose. The engineer's job is composition, not replacement.

## Boundary — mod-111 (deployment and robot safety engineering)

Mod-104 stops at "the ROS 2 stack runs and the simulator + real-robot interfaces compile." **Mod-111 opens the deployment and safety engineering** that wraps the stack in production rigor. Specifically, mod-111 covers:

- **`PREEMPT_RT` kernel.** Linux with the real-time preemption patch set; latency guarantees below 100 µs on properly tuned hardware. Mod-104 says "do not `malloc` in `update()`"; mod-111 says "and here is how the kernel is configured so the scheduler honours that."
- **Realtime QoS and transport tuning.** DDS transport buffer sizes, participant discovery rate, shared-memory transport pinning (Fast DDS SHM transport, Cyclone DDS iceoryx integration). Mod-104 picks the QoS; mod-111 pins the transport.
- **CPU isolation, IRQ pinning, `isolcpus`, cgroup v2 CPU and memory limits.** The policy / controller / safety nodes get dedicated CPUs; the perception nodes get another set; the logging / diagnostics live on a shared pool.
- **Determinism tooling.** `cyclictest`, `tracecompass`, `ros2 trace` (LTTng-based), the Linux Foundation's realtime test suite.
- **Safety case.** The composite stack has a safety case against the applicable standard (ISO 13849, ISO 10218, ANSI R15.06, ISO 15066 for collaborative robots). Mod-104 produces evidence (sim-validation suite, rosbag replay, controller-tuning logs); mod-111 compiles it.
- **Monitoring / telemetry.** `prometheus_exporter_ros2`, structured logs into Loki / Elastic, incident response, fleet dashboards. Mod-104 instruments; mod-111 standardises the schema.
- **Over-the-air update, bootloader, A/B partitioning, rollback.** How a trained + validated binary actually reaches the robot and reverses out on failure. Entirely mod-111.

The one-line rule: **mod-104 makes the stack run; mod-111 makes it deployable.** When a reviewer asks for realtime jitter numbers in a mod-104 PR, link mod-111.

## Boundary — mod-105 (sim-to-real and synthetic-data programs)

Mod-104 stood up the two simulators; **mod-105 opens the sim-to-real program they feed.** Specifically, mod-105 covers:

- **Domain randomisation.** Lighting, texture, physics-parameter, sensor-noise, dynamics-parameter sweeps during Isaac Lab training; the engineering of writing them, parameterising them, sampling them, ablating them. Mod-104 sets up the sim; mod-105 sets up the sweep.
- **Synthetic-data programs with Replicator.** Frozen datasets, dataset provenance, label schemas, train / val / test discipline, targeted generation for rare events. Mod-104 points at Replicator; mod-105 operates it.
- **Real-data co-training.** Mixing synthetic data from Replicator with real-robot logs; the ratio, the curriculum, the evaluation gates.
- **Sim-to-real validation suite.** A standard battery of scenario rollouts in Gazebo + real-robot replays that gate every checkpoint. Mod-104 provides the Gazebo environment; mod-105 defines the suite.
- **System identification.** Closed-loop fitting of simulator dynamics to a real-robot log — friction, backlash, motor constants. Mod-104 provides the twin; mod-105 tightens it.

The one-line rule: **mod-104 stands up the twin and the simulators; mod-105 closes the sim-to-real loop that uses them.**

## Boundary — `ai-infra-ml-platform` (peer track, level 30)

Chapter 06 already pinned the contract with the ML platform peer. To summarise and anchor:

- You own: env config, training code, observation / action schema, reward design, domain-randomisation spec.
- They own: Kubernetes / Slurm cluster, container registry, dataset lake, experiment tracker, model registry, GPU driver / CUDA / Isaac Lab base image, scheduling policy.
- You agree: container image, job spec, dataset path convention, checkpoint format, metric schema, run-provenance record.

A clean sign of the boundary working: a new engineer on the robotics-ML track submits a training job without knowing what cluster it ran on; a new engineer on the ML platform team upgrades CUDA without touching any robotics code. If either of those breaks, the contract has rotted and the two tracks are coupling where they should not.

## Common bugs the engineer debugs quarterly

- **Isaac ROS GEM container does not detect the GPU.** `docker run` without `--gpus all` or without the NVIDIA Container Toolkit installed. Rebuild the dev container.
- **NITROS fast path silently degrades to host copies.** One node in the pipeline is not NITROS-aware; the type adapter falls back to serialisation. Visible as throughput cliff; `ros2 topic hz` diagnoses.
- **cuVSLAM diverges on a texture-starved scene.** Add a secondary IMU constraint or fall back to a 2D-LiDAR SLAM (chapter on mod-103 LiDAR SLAM).
- **nvblox costmap shows phantom obstacles from old frames.** TSDF integration weight too conservative; tune the decay or add an aging layer.
- **Jetson Orin runs out of GPU memory.** Isaac Lab was launched at `num_envs` tuned for a workstation; drop it for on-device tests.
- **Mod-111 jitter tests fail while mod-104 everything "works".** You malloc'd inside a controller `update()`. Back to chapter 03.

## Summary

- **NVIDIA Isaac ROS** is the GPU-accelerated ROS 2 package set — cuVSLAM, nvblox, cuMotion, DetectNet, FoundationPose, AprilTag, image_proc, and more — targeted at Jetson Orin and x86_64 + dGPU compute. GEMs drop into Nav2 and MoveIt 2 without rewriting the application layer.
- **NITROS** is the GPU-shared-memory type-adapter framework; a NITROS-aware pipeline keeps images and tensors on-GPU between nodes and avoids host round-trips.
- **Nova Carter + Isaac Perceptor** is the canonical reference stack to clone for a GPU-accelerated AMR bringup.
- **Boundary to mod-111**: realtime kernel, CPU isolation, deterministic DDS, safety case, OTA — mod-104 points, mod-111 implements.
- **Boundary to mod-105**: domain randomisation, synthetic-data programs, real-data co-training, sim-to-real validation suite, system identification — mod-104 stands up the simulators; mod-105 operates the program.
- **Boundary to `ai-infra-ml-platform` (peer, level 30)**: container, job spec, dataset layout, checkpoint format, metric schema, run provenance — a shallow strongly-typed contract that both tracks respect.

The stack that reaches a real robot is the composition of this module (ROS 2 + simulators), mod-105 (sim-to-real program), and mod-111 (deployment + safety). The next three modules (mod-105, mod-106, mod-107, mod-108) consume the simulators and the ROS 2 wiring this module sets up.
