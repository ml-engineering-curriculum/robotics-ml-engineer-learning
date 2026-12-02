# Resources for mod-104-ros2-and-robotics-simulation-stack

Primary references by chapter. Prefer the issuing body's canonical page (Open Robotics docs, OMG specifications, NVIDIA developer docs) over third-party tutorials; prefer publisher or arXiv canonical URLs for papers.

## Project docs that span the whole module

- Open Robotics. [*ROS 2 documentation (Jazzy Jalisco)*](https://docs.ros.org/en/jazzy/index.html) — the authoritative ROS 2 reference. Humble parallel: [docs.ros.org/en/humble](https://docs.ros.org/en/humble/index.html).
- Open Robotics. [*ROS 2 Design articles*](https://design.ros2.org/) — the architectural rationale documents. `node_lifecycle.html`, `quality_of_service.html`, `ros_middleware_interface.html`, `topic_and_service_names.html` are each worth reading end-to-end.
- Dirk Thomas, William Woodall, Esteve Fernandez. *Next-generation ROS: Building on DDS*. ROSCon 2014 — the DDS-switch design-rationale talk.
- Steven Macenski, Tully Foote, Brian Gerkey, Chris Lalancette, William Woodall. *Robot Operating System 2: Design, architecture, and uses in the wild*. Science Robotics 7(66), 2022.
- ROS 2 Enhancement Proposals (REPs). [*REP index*](https://ros.org/reps/rep-0000.html) — in particular **REP 2000** (ROS 2 releases and target platforms), **REP 2007** (type adaptation), **REP 2014** (QoS presets), **REP 2008** (ROS 2 hardware acceleration).

## Chapter 01 — ROS 2 architecture, nodes, DDS middleware, and QoS

- Open Robotics. [*ROS 2 Concepts*](https://docs.ros.org/en/jazzy/Concepts.html) — nodes, topics, services, actions, parameters, discovery, DDS, QoS.
- Open Robotics. [*About Quality of Service Settings*](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) and [*About different middleware vendors*](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html).
- Object Management Group. [*Data Distribution Service (DDS) 1.4*](https://www.omg.org/spec/DDS/1.4/) and [*DDS Interoperability Wire Protocol (DDSI-RTPS) 2.5*](https://www.omg.org/spec/DDSI-RTPS/2.5/).
- eProsima. [*Fast DDS documentation*](https://fast-dds.docs.eprosima.com/).
- Eclipse Cyclone DDS. [*Cyclone DDS documentation*](https://cyclonedds.io/docs/cyclonedds/latest/).
- RTI. [*Connext DDS documentation*](https://community.rti.com/documentation).
- ZettaScale. [*Zenoh documentation*](https://zenoh.io/docs/overview/what-is-zenoh/) and the ROS 2 RMW implementation [`rmw_zenoh`](https://github.com/ros2/rmw_zenoh).
- Open Robotics. [*ROS 2 executors design*](https://design.ros2.org/articles/executor.html) and [*rclcpp executors*](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html).

## Chapter 02 — Lifecycle nodes, services, actions, parameters, and launch choreography

- Open Robotics. [*Managed nodes (lifecycle) design*](https://design.ros2.org/articles/node_lifecycle.html) and the [`lifecycle_msgs` reference](https://github.com/ros2/rcl_interfaces/tree/jazzy/lifecycle_msgs).
- Open Robotics. [*Actions design article*](https://design.ros2.org/articles/actions.html) and the [*Understanding actions*](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) tutorial.
- Open Robotics. [*About parameters*](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Parameters.html) and [*About services*](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Services.html).
- Open Robotics. [*Launch system*](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html) and the [`launch` / `launch_ros` reference](https://github.com/ros2/launch) / [`launch_ros`](https://github.com/ros2/launch_ros).
- Open Robotics. [*Composition*](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Composition.html) — `ComposableNodeContainer`, intra-process communication.
- Mabel Zhang, Shane Loretz, Louise Poubel. *Composable nodes in practice*. ROSCon 2020 talk.

## Chapter 03 — `ros2_control` and the controller stack

- `ros2_control` project. [*Concepts*](https://control.ros.org/jazzy/doc/getting_started/getting_started.html) and the [*Architecture*](https://control.ros.org/jazzy/doc/ros2_control/doc/architecture.html).
- `ros2_control` project. [*Writing a new hardware component*](https://control.ros.org/jazzy/doc/ros2_control/hardware_interface/doc/writing_new_hardware_component.html) and [*Writing a new controller*](https://control.ros.org/jazzy/doc/ros2_controllers/doc/writing_new_controller.html).
- `ros2_control` project. [*Controllers list*](https://control.ros.org/jazzy/doc/ros2_controllers/doc/controllers_index.html) — joint_trajectory_controller, diff_drive_controller, admittance_controller, and the full catalogue.
- `ros-controls`. [`ros2_control_demos`](https://github.com/ros-controls/ros2_control_demos) — the reference packages mirrored to `apt`.
- `gazebosim`. [`gz_ros2_control`](https://github.com/ros-controls/gz_ros2_control) — the Gazebo Sim hardware interface plugin.
- Victor Lopez, Denis Stogl. *ros2_control: A Framework for Hardware-Software Interaction*. ROSCon 2021.
- Bence Magyar, Adolfo Rodríguez Tsouroukdissian. *The ros_control tutorial lineage* (originally ROS 1, still useful for conceptual grounding).

## Chapter 04 — Nav2 for navigation and MoveIt 2 for manipulation planning

### Nav2

- Nav2 project. [*Navigation2 documentation*](https://docs.nav2.org/) — architecture, configuration, plugin reference, tuning guides.
- Steven Macenski, Francisco Martín, Ruffin White, Jonatan Ginés Clavero. *The Marathon 2: A Navigation System*. IROS 2020.
- Steven Macenski, Tully Foote, Brian Gerkey, et al. *From the desks of ROS maintainers: A survey of modern & capable mobile robotics algorithms in the Robot Operating System 2*. Robotics and Autonomous Systems 150, 2022.
- Steven Macenski, Ivona Jambrecic. *SLAM Toolbox: SLAM for the dynamic world*. Journal of Open Source Software 6(61), 2021.
- Open Robotics. [`behaviortree.cpp`](https://www.behaviortree.dev/) — the BT engine Nav2 uses, and Groot2 the BT editor.
- Davide Faconti et al. *BehaviorTree.CPP* (Groot). [BehaviorTree.CPP documentation](https://www.behaviortree.dev/).

### MoveIt 2

- MoveIt project. [*MoveIt 2 documentation*](https://moveit.picknik.ai/main/index.html).
- Sachin Chitta, Ioan Şucan, Steve Cousins. *MoveIt!* IEEE Robotics & Automation Magazine 19(1), 2012 — the original paper (MoveIt! for ROS 1; ported to ROS 2 as MoveIt 2).
- Ioan A. Şucan, Mark Moll, Lydia E. Kavraki. *The Open Motion Planning Library*. IEEE Robotics & Automation Magazine 19(4), 2012 — OMPL, the default planner library.
- Christoph Rösmann et al. *Pilz Industrial Motion Planner*. [MoveIt 2 Pilz documentation](https://moveit.picknik.ai/main/doc/examples/pilz_industrial_motion_planner/pilz_industrial_motion_planner.html).
- Mrinal Kalakrishnan, Sachin Chitta, Evangelos Theodorou, Peter Pastor, Stefan Schaal. *STOMP: Stochastic Trajectory Optimization for Motion Planning*. ICRA 2011.
- Matt Zucker, Nathan Ratliff, Anca D. Dragan, Mihail Pivtoraiko, Matthew Klingensmith, Christopher M. Dellin, J. Andrew Bagnell, Siddhartha S. Srinivasa. *CHOMP: Covariant Hamiltonian optimization for motion planning*. International Journal of Robotics Research 32(9-10), 2013.
- John Schulman, Yan Duan, Jonathan Ho, Alex Lee, Ibrahim Awwal, Henry Bradlow, Jia Pan, Sachin Patil, Ken Goldberg, Pieter Abbeel. *Motion planning with sequential convex optimization and convex collision checking* (TrajOpt). International Journal of Robotics Research 33(9), 2014.
- MoveIt project. [*MoveIt Servo*](https://moveit.picknik.ai/main/doc/examples/realtime_servo/realtime_servo_tutorial.html).

## Chapter 05 — URDF, SDF, USD, and the parameterised digital twin

- Open Robotics. [*URDF tutorials*](https://wiki.ros.org/urdf) and the [URDF XML reference](https://wiki.ros.org/urdf/XML).
- Open Robotics. [`urdf_parser` / `urdfdom`](https://github.com/ros/urdf_parser_py) and [`xacro`](https://github.com/ros/xacro/wiki).
- Open Robotics. [*SDFormat specification*](https://sdformat.org/spec).
- Gazebo project. [*URDF ↔ SDF conversion*](https://gazebosim.org/docs/harmonic/sdformat_urdf_conversion/).
- Pixar. [*Universal Scene Description (USD)*](https://openusd.org/release/intro.html) — architecture, composition arcs, schemas.
- NVIDIA. [*Isaac Sim URDF Importer*](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup/import_urdf.html) and the [*USD physics schema*](https://openusd.org/dev/api/usd_physics_page_front.html).
- Trimesh project. [`trimesh` documentation](https://trimsh.org/) — mesh inertia, convex decomposition.
- NVIDIA. [*PhysX 5*](https://nvidia-omniverse.github.io/PhysX/) documentation — articulation, contact, solver behaviour.

## Chapter 06 — Gazebo Sim, Isaac Sim, and Isaac Lab

### Gazebo Sim

- Gazebo project. [*Gazebo documentation*](https://gazebosim.org/docs/) — Harmonic LTS and later.
- Gazebo project. [`gz-sim`](https://github.com/gazebosim/gz-sim), [`gz-sensors`](https://github.com/gazebosim/gz-sensors), [`gz-plugin`](https://github.com/gazebosim/gz-plugin) repositories.
- Gazebo project. [*Migration from Gazebo Classic*](https://gazebosim.org/docs/harmonic/migration-from-gazebo-classic).
- Open Source Robotics Foundation / Gazebo. [`ros_gz`](https://github.com/gazebosim/ros_gz) — ROS 2 bridge and wrappers; version matrix in the README.

### Isaac Sim

- NVIDIA. [*Isaac Sim documentation*](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html).
- NVIDIA. [*Isaac Sim ROS 2 bridge*](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/index.html).
- NVIDIA. [*Isaac Replicator*](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html) — synthetic-data generation API.

### Isaac Lab

- NVIDIA. [*Isaac Lab documentation*](https://isaac-sim.github.io/IsaacLab/).
- NVIDIA. [*Isaac Lab GitHub*](https://github.com/isaac-sim/IsaacLab) — task catalogue and tutorials.
- Mayank Mittal, Calvin Yu, Qinxi Yu, Jingzhou Liu, Nikita Rudin, David Hoeller, Jia Lin Yuan, et al. *Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments*. IEEE RA-L 8(6), 2023 — Isaac Lab's direct predecessor.
- Viktor Makoviychuk, Lukasz Wawrzyniak, Yunrong Guo, Michelle Lu, Kier Storey, Miles Macklin, David Hoeller, Nikita Rudin, Arthur Allshire, Ankur Handa, Gavriel State. *Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning*. NeurIPS 2021 Datasets and Benchmarks.
- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021 — the methodology Isaac Lab inherits.

### RL backends

- ETH ASL / RSL. [`rsl_rl`](https://github.com/leggedrobotics/rsl_rl) — PPO / A2C from the ETH legged-robotics group.
- Antonio Serrano-Muñoz et al. [`skrl`](https://skrl.readthedocs.io/) — modular PyTorch RL library.
- Denys Makoviichuk, Viktor Makoviychuk. [`rl_games`](https://github.com/Denys88/rl_games) — the RL library Isaac Gym's reference tasks use.
- Antonin Raffin, Ashley Hill, Adam Gleave, Anssi Kanervisto, Maximilian Ernestus, Noah Dormann. *Stable-Baselines3: Reliable Reinforcement Learning Implementations*. JMLR 22(268), 2021.

## Chapter 07 — NVIDIA Isaac ROS, NITROS, and the module boundaries

- NVIDIA. [*Isaac ROS documentation*](https://nvidia-isaac-ros.github.io/) — GEM reference and compute-platform matrix.
- NVIDIA. [*Isaac ROS NITROS*](https://nvidia-isaac-ros.github.io/concepts/nitros/index.html) — the type-adapter framework (REP 2007 in ROS 2 parlance).
- NVIDIA. [*Isaac Perceptor*](https://nvidia-isaac-ros.github.io/reference_workflows/isaac_perceptor/index.html) — the Nova Carter perception reference stack.
- NVIDIA. [*cuMotion*](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/index.html) — GPU-accelerated motion planning with a MoveIt 2 interface.
- NVIDIA. [*cuVSLAM* and the `isaac_ros_visual_slam` package](https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_visual_slam/index.html).
- NVIDIA. [*nvblox* and `isaac_ros_nvblox`](https://github.com/nvidia-isaac/nvblox).
- NVIDIA. [*Jetson Orin developer resources*](https://developer.nvidia.com/embedded/jetson-orin).

### Real-time boundary (pointers to mod-111)

- The Linux Foundation / OSADL. [*PREEMPT_RT patch*](https://wiki.linuxfoundation.org/realtime/start) and the [OSADL latency monitoring farm](https://www.osadl.org/Latency-plots.latency-plots.0.html).
- IEEE 1588-2019 — *Precision Clock Synchronization Protocol (PTP)*; [`linuxptp`](https://linuxptp.sourceforge.net/).
- Open Robotics. [*ros2_tracing*](https://github.com/ros2/ros2_tracing) — LTTng-based tracing for ROS 2 real-time analysis.
- Carlos San Vicente Gutiérrez, Lander Usategui, Víctor Mayoral Vilches. [*Real-time Linux and the ROS 2 experience*](https://arxiv.org/abs/1808.10821). arXiv:1808.10821, 2018 (and the follow-up industry notes from Acutronic Robotics).

### Sim-to-real boundary (pointers to mod-105)

- Josh Tobin, Rachel Fong, Alex Ray, Jonas Schneider, Wojciech Zaremba, Pieter Abbeel. *Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World*. IROS 2017 — foundational DR paper.
- OpenAI, Marcin Andrychowicz, Bowen Baker, Maciek Chociej, Rafal Jozefowicz, Bob McGrew, Jakub Pachocki, Arthur Petron, Matthias Plappert, Glenn Powell, Alex Ray, Jonas Schneider, Szymon Sidor, Josh Tobin, Peter Welinder, Lilian Weng, Wojciech Zaremba. *Learning Dexterous In-Hand Manipulation*. International Journal of Robotics Research 39(1), 2020.
- Yevgen Chebotar, Ankur Handa, Viktor Makoviychuk, Miles Macklin, Jan Issac, Nathan Ratliff, Dieter Fox. *Closing the Sim-to-Real Loop: Adapting Simulation Randomization with Real World Experience*. ICRA 2019.

## Reading lists the engineer monitors for this module

- [ROSCon](https://roscon.ros.org/) — annual conference; every design change to ROS 2 is announced here.
- [IROS](https://ieeexplore.ieee.org/xpl/conhome/1000393/all-proceedings) and [ICRA](https://ieeexplore.ieee.org/xpl/conhome/1000639/all-proceedings) — IEEE robotics flagships; new simulators, planners, controllers land here.
- [*Science Robotics*](https://www.science.org/journal/scirobotics) — survey articles, platform papers.
- [Isaac Sim release notes](https://docs.isaacsim.omniverse.nvidia.com/latest/overview.html) and [NVIDIA GTC robotics track](https://www.nvidia.com/gtc/sessions/) — simulator release cadence and new GEMs.
- [Open Source Robotics Foundation blog](https://foundation.ros.org/blog/) — release management, LTS support windows.
- [MoveIt blog](https://moveit.picknik.ai/) and the [Nav2 blog](https://navigation.ros.org/blog/).

## Out-of-scope pointers (what mod-104 *does not* cover but references)

- Real-time Linux configuration, deterministic DDS tuning, CPU / IRQ isolation, OTA, and the safety case — **mod-111**.
- Domain randomisation, synthetic-data programs, sim-to-real validation suite, and system identification at depth — **mod-105**.
- Imitation-learning / RL / VLA policy training on top of the Isaac Lab harness — **mod-106, mod-107, mod-108**.
- Manipulation-at-production-depth engineering around MoveIt 2 and Nav2 — **mod-109**.
- Locomotion-specific controllers and whole-body control extensions on top of `ros2_control` — **mod-110**.
- ML-platform (Kubernetes / Slurm / experiment tracker / model registry) internals — the `ai-infra-ml-platform` peer track (level 30).
