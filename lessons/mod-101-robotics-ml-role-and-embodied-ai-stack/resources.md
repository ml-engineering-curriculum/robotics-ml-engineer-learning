# Resources for mod-101-robotics-ml-role-and-embodied-ai-stack

Primary references by chapter. Where a link is to a specification, standard, or foundational textbook, prefer the issuing body's page over a mirror. Where a link is to a paper, prefer the publisher or arXiv canonical URL over a secondary summary.

## Classical-robotics textbooks (chapters 03, exercise 03, and prerequisite for the whole track)

- Kevin M. Lynch and Frank C. Park. [*Modern Robotics: Mechanics, Planning, and Control*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics). Cambridge University Press, 2017. Free online with lecture videos. **Required reading for chapters 1–6.**
- Bruno Siciliano, Lorenzo Sciavicco, Luigi Villani, Giuseppe Oriolo. [*Robotics: Modelling, Planning and Control*](https://link.springer.com/book/10.1007/978-1-84628-642-1). Springer, 2009. **Required reading for chapters 1–4.**
- Sebastian Thrun, Wolfram Burgard, Dieter Fox. [*Probabilistic Robotics*](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/). MIT Press, 2005. Foundation for state estimation (mod-103).
- Richard Murray, Zexiang Li, Shankar Sastry. [*A Mathematical Introduction to Robotic Manipulation*](https://www.cds.caltech.edu/~murray/mlswiki/index.php/Main_Page). CRC Press, 1994. Classical reference the modern PoE formulation builds on.

## Reinforcement-learning foundation (chapter 05 references, mod-107 depth)

- Richard Sutton and Andrew Barto. [*Reinforcement Learning: An Introduction* (2nd ed.)](http://incompleteideas.net/book/the-book-2nd.html). MIT Press, 2018. Free HTML. **Chapters 1–8 are the prerequisite for mod-107.**

## Stack components referenced in chapter 02

### Robot middleware and simulation

- [ROS 2 documentation](https://docs.ros.org/en/rolling/) — the production robotics middleware. QoS, lifecycle nodes, actions, real-time.
- [MoveIt 2](https://moveit.ai/) — motion-planning framework for ROS 2. Exposes KDL, TRAC-IK, BioIK solvers.
- [Nav2](https://docs.nav2.org/) — navigation stack for ROS 2.
- [`ros2_control`](https://control.ros.org/) — real-time control framework.
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) and [Isaac Lab](https://isaac-sim.github.io/IsaacLab/) — the current reference simulator / RL training stack.
- [Gazebo](https://gazebosim.org/) — open-source robot simulator.
- [MuJoCo](https://mujoco.org/) and [MuJoCo MJX](https://mujoco.readthedocs.io/en/stable/mjx.html) — physics simulator, with JAX-based massively-parallel variant.
- [Drake](https://drake.mit.edu/) — multibody dynamics and control, high-fidelity contact.

### State estimation and SLAM

- [`robot_localization`](https://github.com/cra-ros-pkg/robot_localization) — ROS 2 EKF / UKF package.
- [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) — visual + visual-inertial SLAM; Campos et al., *IEEE Transactions on Robotics*, 2021.
- [Kimera](https://github.com/MIT-SPARK/Kimera) — metric-semantic VIO + SLAM; Rosinol et al., ICRA / RSS line.
- [Cartographer](https://github.com/cartographer-project/cartographer) — 2D / 3D LiDAR SLAM.
- [GTSAM](https://gtsam.org/) and [Ceres Solver](http://ceres-solver.org/) — factor-graph / nonlinear-least-squares backends.

### Perception + VLA

- [`DINOv2`](https://github.com/facebookresearch/dinov2) — self-supervised vision backbone. Oquab et al., *TMLR*, 2024.
- [`SigLIP`](https://arxiv.org/abs/2303.15343) — sigmoid-loss image-text pretraining. Zhai et al., ICCV 2023.
- [`R3M`](https://sites.google.com/view/robot-r3m/), [`VIP`](https://arxiv.org/abs/2210.00030), [`Voltron`](https://arxiv.org/abs/2302.12766), [`MVP`](https://arxiv.org/abs/2203.06173) — robotics-specific pretrained visual encoders.
- [Open X-Embodiment](https://robotics-transformer-x.github.io/) — cross-embodiment dataset and the RT-X paper (Open X-Embodiment Collaboration, 2023).
- [OpenVLA](https://openvla.github.io/) — open-weights VLA on Open X-Embodiment.
- [Octo](https://octo-models.github.io/) — generalist robot policy; CoRL 2024.
- [Physical Intelligence π₀](https://www.physicalintelligence.company/blog/pi0) — flow-matching VLA.
- [NVIDIA Isaac GR00T N1](https://developer.nvidia.com/isaac/gr00t) — humanoid foundation model.
- [SayCan](https://say-can.github.io/) — language-grounded robot planning. Ahn et al., CoRL 2022.
- [Code-as-Policies](https://code-as-policies.github.io/) — LLM-generated robot policies. Liang et al., ICRA 2023.
- [ReKep](https://rekep-robot.github.io/) — relational keypoint constraints for robotic manipulation. Huang et al., CoRL 2024.

### Imitation-learning references

- [ACT / ALOHA](https://tonyzhaozh.github.io/aloha/) — Action Chunking Transformer. Zhao et al., RSS 2023.
- [Mobile ALOHA](https://mobile-aloha.github.io/) — mobile bimanual teleoperation. Fu et al., 2024.
- [ALOHA Unleashed](https://aloha-unleashed.github.io/) — Zhao et al., 2024.
- [Diffusion Policy](https://diffusion-policy.cs.columbia.edu/) — Chi et al., RSS 2023.
- [Universal Manipulation Interface (UMI)](https://umi-gripper.github.io/) — Chi et al., 2024.
- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) — the shipping reference library for IL on robots.
- [DROID](https://droid-dataset.github.io/) and [BridgeData V2](https://rail-berkeley.github.io/bridgedata/) — open demonstration datasets.

### Reinforcement-learning stacks

- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/), [CleanRL](https://github.com/vwxyzjn/cleanrl), [RLlib](https://docs.ray.io/en/latest/rllib/), [Tianshou](https://github.com/thu-ml/tianshou) — production RL baselines.
- [DreamerV3](https://arxiv.org/abs/2301.04104) — world-model RL. Hafner et al., 2023.
- [Eureka](https://eureka-research.github.io/) — LLM-designed reward functions. Ma et al., 2023.

### Low-level control

- [`CasADi`](https://web.casadi.org/) — symbolic framework for nonlinear optimization and optimal control.
- [`Crocoddyl`](https://github.com/loco-3d/crocoddyl) — contact-RObot COntrol by Differential DYnamic programming Library.
- [`OCS2`](https://leggedrobotics.github.io/ocs2/) — Optimal Control for Switched Systems.
- [`Pinocchio`](https://stack-of-tasks.github.io/pinocchio/) — rigid-body dynamics for robotics.

### Deployment + inference

- [ONNX](https://onnx.ai/) — model interchange format.
- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt) — optimised inference for NVIDIA GPUs.
- [NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server).
- [`torch.export` + `AOTInductor`](https://pytorch.org/docs/stable/export.html) — PyTorch's native ahead-of-time compile path.
- [ONNX Runtime](https://onnxruntime.ai/).
- [NVIDIA Jetson platform](https://developer.nvidia.com/embedded-computing) — Orin, Thor.
- [NVIDIA DRIVE platform](https://developer.nvidia.com/drive) — AV reference compute.
- [`PREEMPT_RT`](https://wiki.linuxfoundation.org/realtime/start) — real-time Linux kernel patch set.

## Grasping + manipulation references (chapter 02 example, mod-109 depth)

- [Dex-Net 2.0 / 4.0](https://berkeleyautomation.github.io/dex-net/) — grasp-quality learning. Mahler et al.
- [GraspNet-1Billion](https://graspnet.net/) — Fang et al., CVPR 2020.
- [AnyGrasp](https://graspnet.net/anygrasp.html) — Fang et al.
- [Contact-GraspNet](https://research.nvidia.com/publication/2021-03_contact-graspnet-efficient-6-dof-grasp-generation-cluttered-scenes) — Sundermeyer et al., ICRA 2021.
- [Transporter Networks](https://transporternets.github.io/) — Zeng et al., CoRL 2020.

## Benchmark suites (chapter 02 reference, mod-105 / 107 / 108 / 109 depth)

- [ManiSkill](https://www.maniskill.ai/) — manipulation benchmark on SAPIEN.
- [RoboCasa](https://robocasa.ai/) — kitchen-scale manipulation.
- [OmniGibson](https://behavior.stanford.edu/omnigibson/) and [BEHAVIOR-1K](https://behavior.stanford.edu/behavior-1k).
- [RLBench](https://sites.google.com/view/rlbench) — James et al., IEEE RA-L 2020.
- [LIBERO](https://libero-project.github.io/) — Liu et al., NeurIPS 2023.
- [COLOSSEUM](https://robot-colosseum.github.io/) — Pumacay et al., RSS 2024.
- [MetaWorld](https://meta-world.github.io/) — Yu et al., CoRL 2019.
- [HumanoidBench](https://sferrazza.cc/humanoidbench_site/) — Sferrazza et al., 2024.
- [`dm_control`](https://github.com/google-deepmind/dm_control) — DeepMind continuous-control suite.

## Regulatory anchors (chapter 04, mod-111 depth)

Verify current editions and enforcement dates against the issuing body before citing in any binding artefact.

- **ISO** — standards catalogue at [iso.org](https://www.iso.org/).
  - ISO 10218-1 / ISO 10218-2 — safety of industrial robots and robot integration.
  - ISO/TS 15066 — collaborative robots.
  - ISO 13482 — personal-care robots.
  - ISO 13849 — safety-related parts of control systems.
  - ISO 13850 — emergency-stop function.
  - ISO 26262 — road vehicles functional safety.
  - ISO 21448 — Safety Of The Intended Functionality (SOTIF).
  - ISO 22737 — Low-Speed Automated Driving Systems.
  - ISO 3691-4 — driverless industrial trucks.
  - ISO 13485 — medical devices quality management.
- **IEC** — [iec.ch](https://www.iec.ch/).
  - IEC 61508 — functional safety of E/E/PE safety-related systems.
  - IEC 60601 — medical electrical equipment (particular-standards family).
  - IEC 62443 — industrial cybersecurity.
- **ANSI** — [ansi.org](https://www.ansi.org/) and the [Robotics Industries Association portal](https://www.automate.org/).
  - ANSI R15.06 — US adoption of ISO 10218.
  - ANSI R15.08 — industrial mobile robots.
- **EU** — [EUR-Lex](https://eur-lex.europa.eu/).
  - Regulation (EU) 2023/1230 — Machinery Regulation.
  - Regulation (EU) 2024/1689 — AI Act.
  - Regulation (EU) 2017/745 — Medical Device Regulation (MDR).
- **United States**
  - [FDA Robotically Assisted Surgical Devices](https://www.fda.gov/medical-devices/surgery-devices/robotically-assisted-surgical-devices) — RASD device-information page.
  - [FDA AI/ML Software as a Medical Device action plan and PCCP guidance](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-software-medical-device).
  - [NHTSA automated driving systems](https://www.nhtsa.gov/vehicle-safety/automated-vehicles-safety).
  - [FAA Part 107 — Small UAS Rule](https://www.faa.gov/uas/commercial_operators).
- **UNECE WP.29** — [unece.org/transport/vehicle-regulations](https://unece.org/transport/vehicle-regulations). R155 (cybersecurity), R156 (software updates), AD-specific regulations.
- **DoD AI Ethical Principles** — [defense.gov AI ethics](https://www.defense.gov/News/Releases/Release/Article/2091996/dod-adopts-ethical-principles-for-artificial-intelligence/).

## Paper venues (chapter 05 and mod-112)

- [Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/) — open proceedings.
- [Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/v229/) — PMLR proceedings; current volume rotates annually.
- [IEEE ICRA](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/icra) — IEEE Xplore.
- [IEEE/RSJ IROS](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/iros) — IEEE Xplore.
- [NeurIPS proceedings](https://proceedings.neurips.cc/).
- [ICLR (OpenReview)](https://openreview.net/group?id=ICLR.cc).
- [ICML proceedings](https://proceedings.mlr.press/).
- [arXiv cs.RO](https://arxiv.org/list/cs.RO/recent), [cs.LG](https://arxiv.org/list/cs.LG/recent), [cs.AI](https://arxiv.org/list/cs.AI/recent).

## Lab blogs the role monitors

- [Google DeepMind](https://deepmind.google/discover/blog/) and the [Google Research blog](https://research.google/blog/).
- [NVIDIA Research](https://research.nvidia.com/) and the [NVIDIA Developer blog](https://developer.nvidia.com/blog/).
- [Physical Intelligence](https://www.physicalintelligence.company/blog).
- [Toyota Research Institute](https://www.tri.global/news).
- [OpenAI](https://openai.com/blog), [Meta FAIR](https://ai.meta.com/research/).
- Academic: [Berkeley BAIR](https://bair.berkeley.edu/blog/), [Stanford SAIL](https://ai.stanford.edu/blog/), [CMU Robotics Institute](https://www.ri.cmu.edu/).
