# Job Requirements — Robotics ML Engineer

**Role level:** 40 (staff-altitude deep specialist — ML Engineering family)
**Track:** `robotics-ml-engineer-learning`
**Research window:** 2026-09-12 → 2026-12-11 (last 90 days)
**Today:** 2026-12-11
**Live postings sampled this cycle:** 35 (target was ≥ 25)

This file documents the requirements catalog used to seed the Robotics ML Engineer curriculum. Raw normalised data lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json); the planned curriculum lives in [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json); the cycle's proposed additions (empty this cycle) live in [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json).

## Status — 2026-12 cycle complete; scaffold confirmed

The 2026-12 autonomous research cycle fanned out across Greenhouse / Lever / Ashby / Workday + aggregator mirrors covering all seven industry verticals the role is hired against, and sampled **35 in-scope postings** — above the ≥ 25 threshold. Distribution: humanoid robotics 14 (Figure, Apptronik, Boston Dynamics, Persona AI); robot-foundation-model labs 9 (Physical Intelligence, Skild AI, NVIDIA GR00T / Isaac, Scaled Foundations, Google DeepMind Robotics, Amazon FAR); autonomous vehicles 4 (Waymo, Zoox, Nuro, Kodiak); mobile manipulation 4 (Dexterity, Diligent, Pickle, Amazon Robotics); surgical robotics 1 (Intuitive Surgical); defense / aerial 3 (Anduril, Shield AI, Skydio). Full normalised data is in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `postings[]`.

**Outcome:** every observed theme maps to one of the existing 12 modules or ownership-defers to a peer / higher-level track per the role's ownership rule. **No theme crossed the continuity-bias gate (≥ 3 postings AND ≥ 0.30 frequency AND no incremental fit) for a net-new module, exercise, or project.** [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) is intentionally empty this cycle. The two closest emerging candidates — robotics-MLOps platform ownership (n = 6, freq ≈ 0.17) and agentic LLM / System-2 planners composed over a robot policy (n = 4, freq ≈ 0.11) — remain below the gate and are already covered either by ownership-defer to the `training-pipeline-engineer` + `ai-infra-mlops` peers or by mod-108's language-grounded-planning content with a hand-off to `senior-agentic-ai-engineer`.

**Excluded per ownership rule:** Agility Robotics Senior Staff AI SWE Perception and Zipline Sr/Staff MLE Droid Perception (pure perception — owned by `computer-vision-engineer` peer at level 40); Apptronik Senior Perception Learning Engineer and Carbon Robotics Deep Learning Engineer (pure CV, no policy / control); Toyota Research Institute Research Scientist, Robot Learning (PhD + first-author CoRL / RSS / ICRA — belongs in a future `robotics-research-scientist` track).

**Known sampling gaps this cycle:** OpenAI Robotics (openai.com/careers blocked structured fetch — > 15 open roles confirmed index-only); Meta MSL Robotics (Meta Careers blocks WebFetch); Hugging Face LeRobot (roles surfaced but closed to applications); Tesla Optimus and 1X Technologies (no public Greenhouse / Lever / Ashby presence surfaced); ABB / Covariant Physical AI, Symbotic, Dusty Robotics, Blue River / John Deere, Fourier / Unitree / NEURA (postings outside the strict 90-day window). Next cycle should sharpen fetch paths for these.

**Requirement grounding:** on top of posting evidence, every requirement theme continues to cite the canonical public references the role is hired against:

- **Canonical textbooks** — [Lynch & Park, *Modern Robotics: Mechanics, Planning, and Control* (2017)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics), [Siciliano et al., *Robotics: Modelling, Planning and Control* (Springer 2009)](https://link.springer.com/book/10.1007/978-1-84628-642-1), [Murray, Li, Sastry, *A Mathematical Introduction to Robotic Manipulation* (1994)](https://www.cds.caltech.edu/~murray/mlswiki/?title=First_edition), [Thrun, Burgard, Fox, *Probabilistic Robotics* (MIT Press 2005)](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/), [Corke, *Robotics, Vision and Control* (3rd ed. 2023)](https://petercorke.com/books/robotics-vision-and-control/), [Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed. 2018)](http://incompleteideas.net/book/the-book-2nd.html), [Rawlings, Mayne, Diehl, *Model Predictive Control: Theory, Computation, and Design* (2nd ed.)](https://sites.engineering.ucsb.edu/~jbraw/mpc/).
- **Core open-source robotics stack** — [ROS 2](https://docs.ros.org/en/rolling/), [MoveIt 2](https://moveit.ai/), [Nav2](https://docs.nav2.org/), [NVIDIA Isaac ROS](https://nvidia-isaac-ros.github.io/), [Gazebo (Ignition)](https://gazebosim.org/docs), [Drake](https://drake.mit.edu/), [Pinocchio](https://stack-of-tasks.github.io/pinocchio/), [OCS2](https://leggedrobotics.github.io/ocs2/), [Crocoddyl](https://github.com/loco-3d/crocoddyl), [CasADi](https://web.casadi.org/).
- **Simulators and RL / IL benchmarks** — [NVIDIA Isaac Sim / Isaac Lab](https://developer.nvidia.com/isaac/sim), [MuJoCo](https://mujoco.readthedocs.io/) + [MuJoCo MJX](https://mujoco.readthedocs.io/en/stable/mjx.html), [dm_control](https://github.com/google-deepmind/dm_control), [PyBullet](https://pybullet.org/), [RoboSuite](https://robosuite.ai/docs/overview.html), [ManiSkill](https://maniskill.readthedocs.io/), [RoboCasa](https://robocasa.ai/), [BEHAVIOR-1K](https://behavior.stanford.edu/behavior-1k) + [OmniGibson](https://behavior.stanford.edu/omnigibson/), [MetaWorld](https://meta-world.github.io/), [HumanoidBench](https://humanoid-bench.github.io/), [LocoMuJoCo](https://github.com/robfiras/loco-mujoco), [AI Habitat](https://aihabitat.org/), [RLBench](https://arxiv.org/abs/1909.12271), [LIBERO](https://arxiv.org/abs/2306.03310), [COLOSSEUM](https://arxiv.org/abs/2402.08191).
- **RL / IL algorithm references** — [PPO](https://arxiv.org/abs/1707.06347), [SAC](https://arxiv.org/abs/1801.01290), [TD3](https://arxiv.org/abs/1802.09477), [IQL](https://arxiv.org/abs/2110.06169), [CQL](https://arxiv.org/abs/2006.04779), [BCQ](https://arxiv.org/abs/1812.02900), [DreamerV3](https://arxiv.org/abs/2301.04104), [World Models](https://arxiv.org/abs/1803.10122), [DAgger](https://arxiv.org/abs/1011.0686), [Action Chunking Transformer + ALOHA](https://arxiv.org/abs/2304.13705), [Mobile ALOHA](https://arxiv.org/abs/2401.02117), [ALOHA Unleashed](https://arxiv.org/abs/2410.13126), [Diffusion Policy](https://arxiv.org/abs/2303.04137), [Universal Manipulation Interface (UMI)](https://arxiv.org/abs/2402.10329), [Eureka](https://arxiv.org/abs/2310.12931).
- **RL / IL implementation libraries** — [Gymnasium](https://gymnasium.farama.org/), [Stable-Baselines3](https://stable-baselines3.readthedocs.io/), [Ray RLlib](https://docs.ray.io/en/latest/rllib/index.html), [CleanRL](https://docs.cleanrl.dev/), [Tianshou](https://tianshou.org/), [RoboMimic](https://robomimic.github.io/docs/introduction/overview.html), [LeRobot (Hugging Face)](https://huggingface.co/docs/lerobot/index).
- **Robot foundation models + VLA references** — [Open X-Embodiment (RT-X)](https://arxiv.org/abs/2310.08864), [RT-1](https://arxiv.org/abs/2212.06817), [RT-2](https://arxiv.org/abs/2307.15818), [OpenVLA](https://arxiv.org/abs/2406.09246), [Octo](https://arxiv.org/abs/2405.12213), [π₀ (Physical Intelligence)](https://arxiv.org/abs/2410.24164), [RDT-1B](https://arxiv.org/abs/2410.07864), [NVIDIA Isaac GR00T N1](https://developer.nvidia.com/isaac/gr00t), [DROID](https://arxiv.org/abs/2403.12945), [BridgeData V2](https://arxiv.org/abs/2308.12952), [RoboSet](https://robopen.github.io/roboset/).
- **Pretrained visual representations for robotics** — [R3M](https://arxiv.org/abs/2203.12601), [VIP](https://arxiv.org/abs/2210.00030), [Voltron](https://arxiv.org/abs/2302.12766), [MVP](https://arxiv.org/abs/2203.06173), [DINOv2](https://arxiv.org/abs/2304.07193), [SigLIP](https://arxiv.org/abs/2303.15343).
- **Language-grounded planning** — [SayCan](https://arxiv.org/abs/2204.01691), [Code-as-Policies](https://arxiv.org/abs/2209.07753), [ReKep](https://arxiv.org/abs/2409.01652), [Grounding DINO](https://arxiv.org/abs/2303.05499), [SAM 2](https://arxiv.org/abs/2408.00714).
- **Manipulation references** — [Dex-Net 2.0 / 4.0](https://berkeleyautomation.github.io/dex-net/), [GraspNet-1Billion](https://graspnet.net/), [AnyGrasp](https://arxiv.org/abs/2212.08333), [Contact-GraspNet](https://arxiv.org/abs/2103.14127), [Transporter Networks](https://arxiv.org/abs/2010.14406).
- **Locomotion / whole-body control references** — [RMA](https://arxiv.org/abs/2107.04034), [Isaac Gym legged-gym](https://arxiv.org/abs/2109.11978), [Walk These Ways](https://arxiv.org/abs/2212.03238), [Cassie sim-to-real](https://arxiv.org/abs/2105.08328), [H2O / OmniH2O](https://arxiv.org/abs/2403.04436), [Expressive Whole-Body Control](https://arxiv.org/abs/2402.16796), [ANYmal perceptive locomotion (Science Robotics 2022)](https://www.science.org/doi/10.1126/scirobotics.abk2822).
- **Sim-to-real references** — [Domain Randomization (Tobin et al.)](https://arxiv.org/abs/1703.06907), [Sim-to-Real survey (Zhao et al.)](https://arxiv.org/abs/2009.13303), [Isaac Lab tutorials](https://isaac-sim.github.io/IsaacLab/).
- **Robotics state-estimation and SLAM** — [ORB-SLAM3](https://arxiv.org/abs/2007.11898), [Kimera](https://github.com/MIT-SPARK/Kimera), [RTAB-Map](http://introlab.github.io/rtabmap/), [Google Cartographer](https://google-cartographer.readthedocs.io/).
- **Deployment and edge inference** — [ONNX Runtime](https://onnxruntime.ai/docs/), [NVIDIA TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/), [Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server/latest/), [torch.export + AOTInductor](https://pytorch.org/docs/stable/export.html), [NVIDIA Jetson](https://developer.nvidia.com/embedded-computing), [ROS 2 Real-Time guidance](https://docs.ros.org/en/rolling/Tutorials/Miscellaneous/Real-Time-Programming.html), [MLPerf Inference](https://mlcommons.org/benchmarks/inference-datacenter/).
- **Robot safety and regulation** — [ISO 10218-1:2025](https://www.iso.org/standard/73933.html) + [ISO 10218-2:2025](https://www.iso.org/standard/73934.html), [ISO/TS 15066:2016](https://www.iso.org/standard/62996.html), [ISO 13482:2014](https://www.iso.org/standard/53820.html), [IEC 61508](https://www.iec.ch/functional-safety), [ANSI/RIA R15.06](https://www.automate.org/industry-insights/industrial-robot-safety-standards-ria-r15-06) + [ANSI R15.08-1](https://www.automate.org/industry-insights/new-r15-08-safety-standard), [IEC 62443](https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards), [ISO 22737 (LSADS)](https://www.iso.org/standard/73767.html), [ISO 21448 (SOTIF)](https://www.iso.org/standard/77490.html), [ISO 26262](https://www.iso.org/standard/68383.html), [EU Machinery Regulation 2023/1230](https://eur-lex.europa.eu/eli/reg/2023/1230/oj), [EU AI Act 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [FDA Robotically-Assisted Surgical Devices](https://www.fda.gov/medical-devices/surgery-devices/computer-assisted-surgical-systems), [NIST AI RMF](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), [NIST AI 100-2](https://csrc.nist.gov/publications/detail/nistir/8269/draft), [MITRE ATLAS](https://atlas.mitre.org/).
- **Tracking / experiment / documentation references** — [Weights & Biases](https://docs.wandb.ai/), [MLflow](https://mlflow.org/docs/latest/index.html), [Model Cards (Mitchell et al. 2019)](https://arxiv.org/abs/1810.03993), [Datasheets for Datasets (Gebru et al. 2018)](https://arxiv.org/abs/1803.09010).
- **Paper-reading currency** — [Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/), [Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/v229/), [ICRA / IROS proceedings (IEEE Xplore)](https://ieeexplore.ieee.org/xpl/conhome/1000639/all-proceedings).

Every requirement theme below cites at least one such reference *and* now carries posting-frequency evidence against the 35-posting sample.

## Methodology

1. Sourced the canonical task domains for a Robotics ML Engineer at staff altitude (level 40, ML Engineering family) from the public references catalogued in [`.aicg/job-requirements.json → authoritative_references`](.aicg/job-requirements.json).
2. Mapped each task domain to (a) the role on our level ladder that should own it primarily and (b) the curriculum module that will cover it.
3. Applied the **ownership rule** — assign coverage to the lowest-level role that genuinely requires the skill; higher-level tracks link back rather than duplicate. In particular, deferred:
   - *Down* to [`senior-ml-engineer-learning`](../senior-ml-engineer-learning) (level 30) for single-team ML engineering; to [`ml-engineer-learning`](../ml-engineer-learning) (level 20) for classical ML / PyTorch / sklearn / packaging fundamentals; to [`ai-infra-junior-engineer-learning`](../ai-infra-junior-engineer-learning) (level 10) for engineering-craft prerequisites.
   - *Sideways at same level* to [`computer-vision-engineer-learning`](../computer-vision-engineer-learning) (peer, level 40) for deep CV depth (backbones, detection / segmentation / tracking, 3D vision, VLM, generative vision, CV compression / edge deploy) — consumed here, not re-taught; to [`staff-ml-engineer-learning`](../staff-ml-engineer-learning) (level 40, generalist ladder counterpart) for the multi-team ML program framing that is domain-agnostic; to [`senior-agentic-ai-engineer-learning`](../senior-agentic-ai-engineer-learning) (level 40) for agent-of-agents orchestration layered above a robot policy; to [`ai-infra-senior-architect-learning`](../ai-infra-senior-architect-learning) (level 40) for cross-service infra architecture; to [`ai-infra-team-lead-learning`](../ai-infra-team-lead-learning) (level 40) for the engineering-manager path.
   - *Sideways at lower level* to [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning) (peer, level 25) for distributed-training platform engineering; to [`ai-infra-performance-learning`](../ai-infra-performance-learning) (peer, level 30) for deep CUDA-kernel / fused-op / TensorRT-plugin depth; to [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning) (peer, level 30) for the deep post-training stack (SFT / PEFT / LoRA / RLHF / DPO) that VLA fine-tunes use; to [`model-evaluation-engineer-learning`](../model-evaluation-engineer-learning) (peer, level 30) for benchmark / statistical / calibration methodology; to [`ai-eval-engineer-learning`](../ai-eval-engineer-learning) (peer, level 30) for the application-layer agent-loop evaluation harness; to [`nlp-engineer-learning`](../nlp-engineer-learning) (peer, level 30) for the language side of VLA models.
   - *Sideways to governance / security* to [`ai-risk-engineer-learning`](../ai-risk-engineer-learning) (peer, level 25) for the engineering craft of AI risk; to [`ai-infra-security-learning`](../ai-infra-security-learning) (level 35) for deep ML/AI security at platform scale.
   - *Up* to [`principal-ml-engineer-learning`](../principal-ml-engineer-learning) (level 50) for org- and industry-wide ML technical direction, multi-year robotics-ML platform strategy, and board-level framing.
   - *Out of scope* to classical robotics-controls / motion-planning engineering beyond the working-depth MPC / impedance baseline this role stays fluent in (future `robotics-controls-engineer` track if ever bootstrapped), to robotics-hardware engineering (mechanical, electrical, firmware beyond ROS 2 nodes — future `robotics-hardware-engineer` track), and to functional-safety-practitioner leadership (full ISO 10218 / IEC 61508 safety-case authoring and full FDA RASD submission authoring — this role authors the ML-engineering slice of the evidence, not the certification program).
4. Flagged everything that has not yet been validated against in-window postings so the first autonomous cycle can demote any requirement whose evidence stays empty.

## Requirement themes → curriculum ownership

The table below lists each requirement theme, its posting frequency against the n = 35 sample from this cycle, its owner per the level hierarchy, and the curriculum coverage path. Frequencies ≥ 0.30 indicate a load-bearing theme; **bold** entries are the two most-cited themes.

| # | Theme | Freq | Owner role | Coverage |
|---|---|---|---|---|
| 1 | Positioning the Robotics ML Engineer at staff altitude — owning the embodied-AI stack architecture across perception, state estimation, policy, control, and the data / train / sim-to-real / eval / deploy contracts spanning teams and peer tracks | 1.00 (35/35) | `robotics-ml-engineer` (this) | [`mod-101-robotics-ml-role-and-embodied-ai-stack`](lessons/mod-101-robotics-ml-role-and-embodied-ai-stack) |
| 2 | Robot kinematics, dynamics, and control at engineering depth — forward / inverse kinematics, screw-theory manipulator Jacobians, Lagrangian dynamics, PID / impedance / task-space control, MPC, whole-body control (Pinocchio, Drake, OCS2, Crocoddyl, MoveIt) | 0.31 (11/35) | `robotics-ml-engineer` | [`mod-102-robot-kinematics-dynamics-control-foundations`](lessons/mod-102-robot-kinematics-dynamics-control-foundations) |
| 3 | Robotics-specific perception and state estimation — EKF / UKF / particle filters, VIO (ORB-SLAM3, Kimera), 2D/3D LiDAR SLAM (Cartographer, RTAB-Map), multi-modal fusion with tactile and F/T and proprioception | 0.29 (10/35) | `robotics-ml-engineer` | [`mod-103-robotics-perception-and-state-estimation`](lessons/mod-103-robotics-perception-and-state-estimation) |
| 4 | ROS 2 and the simulation + developer stack — ROS 2 (DDS, QoS, lifecycle nodes), MoveIt 2, Nav2, Gazebo, Isaac Sim / Isaac Lab, Isaac ROS accelerated GEMs, URDF / SDF / USD robot descriptions | 0.37 (13/35) | `robotics-ml-engineer` | [`mod-104-ros2-and-robotics-simulation-stack`](lessons/mod-104-ros2-and-robotics-simulation-stack) |
| 5 | Sim-to-real transfer at program scope — domain randomization and invariance, system identification, residual policy correction, MuJoCo MJX + Isaac Lab scaled-parallel RL, ManiSkill / RoboCasa / OmniGibson / BEHAVIOR-1K / RLBench / LIBERO / COLOSSEUM | 0.34 (12/35) | `robotics-ml-engineer` | [`mod-105-sim-to-real-and-synthetic-data-programs`](lessons/mod-105-sim-to-real-and-synthetic-data-programs) |
| 6 | Imitation learning and demonstration-data programs — BC, DAgger, Action Chunking Transformer + ALOHA / Mobile ALOHA / ALOHA Unleashed, Diffusion Policy, UMI, DROID / BridgeData V2 / RoboSet, LeRobot | 0.40 (14/35) | `robotics-ml-engineer` | [`mod-106-imitation-learning-and-demonstration-programs`](lessons/mod-106-imitation-learning-and-demonstration-programs) |
| 7 | Reinforcement learning for robots at production rigour — PPO / SAC / TD3 baselines (SB3, CleanRL, RLlib, Tianshou); offline RL (IQL, CQL, BCQ); model-based RL (DreamerV3, world models); reward shaping + Eureka; MetaWorld / ManiSkill / HumanoidBench / LocoMuJoCo / dm_control | 0.40 (14/35) | `robotics-ml-engineer` | [`mod-107-reinforcement-learning-for-robots`](lessons/mod-107-reinforcement-learning-for-robots) |
| 8 | Robot foundation models and Vision-Language-Action (VLA) models — RT-1 / RT-2 / RT-X, OpenVLA, Octo, π₀, GR00T N1, RDT-1B; pretrained visual representations (DINOv2, SigLIP, R3M, VIP, Voltron, MVP); language-grounded planning (SayCan, Code-as-Policies, ReKep) | **0.46 (16/35)** | `robotics-ml-engineer` | [`mod-108-robot-foundation-models-and-vla`](lessons/mod-108-robot-foundation-models-and-vla) |
| 9 | Manipulation at production depth — 6-DoF grasping (Dex-Net, GraspNet-1Billion, AnyGrasp, Contact-GraspNet), dexterous and bimanual manipulation, Transporter-style spatial-equivariant architectures, tactile-guided manipulation, in-hand manipulation | 0.29 (10/35) | `robotics-ml-engineer` | [`mod-109-manipulation-at-production-depth`](lessons/mod-109-manipulation-at-production-depth) |
| 10 | Locomotion and whole-body control — quadrupeds (RMA, Walk These Ways, Isaac Gym legged-gym), bipeds (Cassie, Berkeley Humanoid), humanoid whole-body control (H2O / OmniH2O, Expressive Whole-Body); massively-parallel Isaac Lab training; classical MPC baselines | 0.14 (5/35); 0.36 in humanoid subset (5/14) | `robotics-ml-engineer` | [`mod-110-locomotion-and-whole-body-control`](lessons/mod-110-locomotion-and-whole-body-control) |
| 11 | Deployment to robot hardware under real-time and safety constraints — control-loop-safe inference (ONNX / TensorRT / Triton / torch.export) on Jetson Orin / Thor; ROS 2 real-time (preempt_rt); emergency-stop + fail-safe; alignment to ISO 10218 + ISO/TS 15066 + ISO 13482 + IEC 61508 + ANSI R15.06 + R15.08 + EU Machinery Regulation + EU AI Act + ISO 22737 + ISO 21448 + ISO 26262 + FDA RASD | 0.37 (13/35) | `robotics-ml-engineer` | [`mod-111-deployment-and-robot-safety-engineering`](lessons/mod-111-deployment-and-robot-safety-engineering) |
| 12 | Staff-scope robotics ML program leadership — multi-team embodied-AI roadmap, build-vs-adopt call on robot foundation models vs. in-house training, RSS / CoRL / ICRA / IROS paper-reading currency, cross-audience briefing, portfolio-scope robot-risk register, mentorship of L25-L30 robotics / ML engineers | **0.80 (28/35)** | `robotics-ml-engineer` | [`mod-112-staff-scope-robotics-ml-program-leadership`](lessons/mod-112-staff-scope-robotics-ml-program-leadership) |
| 13 | Python / PyTorch / NumPy / SciPy fluency at the level required to author policy networks, distributed-training launches, ONNX / TensorRT export, and ROS 2 Python nodes | 1.00 (35/35) (prereq) | `ml-engineer` (level 20) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 14 | Single-team ML engineering — training loop, model packaging, experiment loop, one-model reliability, A/B experimentation | 0.77 (27/35) (prereq) | `senior-ml-engineer` (level 30) | Listed in [`PREREQUISITES.md`](PREREQUISITES.md); not re-taught |
| 15 | Deep CV depth — detection / segmentation / tracking / 3D vision / VLM / generative vision / CV compression — at the production-scale staff altitude | 0.26 (9/35) (peer) | `computer-vision-engineer` (level 40) | Consumed, not owned. Robot-specific perception + state estimation in mod-103; deep CV depth linked out |
| 16 | Distributed-training platform engineering (FSDP / DeepSpeed / Megatron / TorchTitan / cluster orchestration) that VLA pretraining + large-scale RL + IL training runs on | 0.29 (10/35) (peer) | `training-pipeline-engineer` (level 25) | Consumed, not owned; robotics training-job contract authored in mod-105 / 107 / 108. Watch: dedicated robotics-MLOps-platform IC roles = 6 postings (freq 0.17) — if next cycle lifts this ≥ 0.30, add an exercise to mod-111 or mod-112 rather than a new module |
| 17 | Deep GPU-kernel / fused-op / CUDA-graph / TensorRT-plugin optimisation beyond what this role covers at working depth in mod-111 | 0.17 (6/35) (peer) | `ai-infra-performance` (level 30) | Working depth in mod-111; deep depth linked out |
| 18 | Deep post-training stack for VLAs and robot foundation models (SFT / PEFT / LoRA / RLHF / DPO on vision-language-action corpora) beyond working depth | 0.23 (8/35) (peer) | `fine-tuning-engineer` (level 30) | Architectural judgement in mod-106 + mod-108; deep post-training linked out |
| 19 | Application-layer agent-loop evaluation engineering (traces, judges, eval-gated CI/CD, online eval) for VLAs embedded in a product surface or an agentic workflow | 0.11 (4/35) (peer) | `ai-eval-engineer` (level 30) | Hand-off defined in mod-108 + mod-112; depth linked out |
| 20 | Engineering craft of AI risk — red-team programs, adversarial-ML, fairness / privacy / guardrails — for robot policies and VLAs | 0.11 (4/35) (peer) | `ai-risk-engineer` (level 25) | Robotics-specific fail-safe + distribution-shift + adversarial-evaluation evidence in mod-111; deep governance depth linked out |
| 21 | Org- and industry-wide ML technical direction, multi-year robotics-ML platform strategy, board-level framing | 0.11 (4/35) (next-up) | `principal-ml-engineer` (level 50) | Linked out |

## Emerging themes — below curriculum threshold

These themes are watched for codification. Each is below the ≥ 0.30 continuity-bias gate against this cycle's n = 35 sample. Each is already partially covered by an existing module or ownership-defers to a peer / higher-level track. Full detail and per-theme posting evidence lives in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `emerging_themes_below_threshold`.

| # | Emerging theme | Freq this cycle | Current coverage | Recommendation |
|---|---|---|---|---|
| E1 | Generative world models for robotics / AV — Wayve GAIA-1 / GAIA-2, Tesla training-time world models, V-JEPA / V-JEPA 2, Google Genie 2, GR00T World Foundation Models — as both a pretraining signal and a planning surface | 0.11 (4/35) — Waymo, Nuro, BD Atlas, DeepMind Embodied Agents | Partially covered by mod-107 (DreamerV3 / world models) and mod-108 (robot foundation models) | Watch — extend mod-107 / mod-108 with a world-model exercise if market codifies ≥ 0.30 |
| E2 | Tactile and haptic pretraining at foundation-model scale (TAC-FM, GelSight / DIGIT datasets, visuo-tactile transformers) as a first-class modality alongside RGB | 0.06 (2/35) — Diligent (VLA + tactile), Persona AI Staff Data (F/T sensors) | Partially covered by mod-109 (tactile-guided manipulation) + mod-103 (F/T fusion) | Watch — informational only |
| E3 | Whole-body foundation models trained on human motion-capture corpora (AMASS) + human video (Ego4D, EgoExo4D) as the pretraining signal for humanoid locomotion + manipulation | 0.09 (3/35) — Figure WBC Infra, NVIDIA Humanoid, Scaled Foundations | Partially covered by mod-110 (H2O, Expressive Whole-Body) and mod-108 (robot foundation models) | Watch — if codified ≥ 0.30, fuse mod-108 + mod-110 into a dedicated 'humanoid foundation model' module |
| E4 | Fleet-learning — federated / continual adaptation from on-robot data at scale with privacy + safety controls | 0.00 (0/35) | Partially covered by mod-111 (deployment) and mod-112 (program leadership) | Watch — codify as its own module if scaled-humanoid programs make fleet-learning a dedicated role |
| E5 | Real-to-sim and video-pretrained-to-robot transfer (Vid2Robot, RoVi-Aug, Any-point Trajectory Model, Cosmos World Foundation Models) as an alternative to teleoperation-only data programs | 0.06 (2/35) — NVIDIA Humanoid (real-to-sim), Scaled Foundations | Partially covered by mod-105 (sim-to-real) and mod-106 (data programs) | Watch |
| E6 | **New this cycle.** MLOps platform ownership *for robotics* at staff-IC scope — Kubernetes-native platforms, dataset lifecycle (teleop + rosbag), experiment tracking, model registry, qualification frameworks, GPU-cluster orchestration | 0.17 (6/35) — Apptronik Staff MLOps, BD Staff MLOps, Shield AI Sr Staff ML Ops, Amazon FAR MTS Infra, Figure AI Training Infra, Skydio Autonomy ML & DL Infra | Ownership-defers to `training-pipeline-engineer` (level 25) + `ai-infra-mlops` (level 25) peers; robotics-specific contract authored in mod-105 / 106 / 107 / 111 | Watch — if next cycle lifts this ≥ 0.30, add a single exercise to mod-111 or mod-112 (*not* a new module) |
| E7 | **New this cycle.** Agentic LLM / System-2 planners composed above a robot policy — robot driven by an LLM reasoner that calls tools / memory / external APIs | 0.11 (4/35) — BD Atlas Agents, Apple, DeepMind Embodied Agents, Zoox (planner-ML) | Partially covered by mod-108 (SayCan, Code-as-Policies, ReKep) with hand-off to `senior-agentic-ai-engineer` (peer, level 40) | Watch — hand-off boundary already explicit; no change recommended this cycle |

## Posting evidence

35 in-scope postings sampled on 2026-12-11. Each posting carries verbatim required-qualification quotes, vertical tag, seniority bucket, and theme-tags in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `postings[]`. Summary table below (sorted by vertical, then employer):

### Humanoid robotics (14 postings)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Figure | Helix AI Engineer, Robot Learning | 2026-08-02 (live) | San Jose, CA | 200K – 400K |
| Figure | Senior Reinforcement Learning Engineer, Helix | 2026-08-02 (upd. 2026-10-07) | San Jose, CA | 200K – 400K |
| Figure | Staff AI Inference and Acceleration Engineer | Q4 2026 | San Jose, CA | 180K – 275K |
| Figure | AI Training Infrastructure Engineer – Humanoid WBC | 2026-08-02 (live) | San Jose, CA | 150K – 300K |
| Apptronik | Staff Software Engineer, ML (MLOps) | 2026-12-09 | Sunnyvale, CA | 285K – 340K |
| Apptronik | Principal Robotics Machine Learning Engineer | 2026-09-11 | Austin, TX | 245K – 295K |
| Apptronik | Senior / Staff Sim-to-Real Engineer (Tendon Hands) | 2026-11-07 | Austin, TX | 165K – 225K (est.) |
| Boston Dynamics | Senior Staff ML Engineer (Atlas foundation models) | 2026-12-04 | Waltham, MA | 180K – 220K |
| Boston Dynamics | Senior Staff ML Engineer - Atlas Agents Team | 2026-10-23 | Waltham, MA | 180K – 220K |
| Boston Dynamics | Staff ML Ops Engineer | 2026-12-06 | Waltham, MA | 150K – 180K |
| Boston Dynamics | Senior Research Scientist, RL - Atlas | 2026-12-08 | Waltham, MA | 140K – 185K |
| Persona AI | Staff, Robotics ML / Data Engineer | 2026-09-16 | Houston / Pensacola | n/a |
| Persona AI | Senior Engineer II, Machine Learning | 2026-11-09 | Houston, TX | n/a |
| Persona AI | Lead, Machine Learning Engineer | Q4 2026 | Houston, TX | n/a |

### Robot-foundation-model labs (9 postings)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Physical Intelligence (π) | Robotics Software Engineer | ~2026-09 | San Francisco, CA | n/a |
| Skild AI | Machine Learning Engineer, Reinforcement Learning | Q4 2026 | San Mateo, CA | 100K – 300K |
| NVIDIA | Senior Machine Learning Engineer - Humanoid Robotics | 2026-12-10 | Santa Clara, CA | 157K – 299K (L3) / 187K – 364K (L4) |
| NVIDIA | Senior Research Engineer, Robotics Systems (GR00T / GEAR) | 2026-11 | Santa Clara, CA | 184K – 287K (L4); 224K+ (Principal) |
| Google DeepMind | Senior Research Engineer, On-Device Inference, Robotics | Q4 2026 | Mountain View, CA | 207K – 301K + 20% bonus + equity |
| Google DeepMind | Research Engineer, Embodied Agents | Q4 2026 | Mountain View, CA | 174K – 253K + 15% bonus + equity |
| Amazon FAR | Member of Technical Staff - Infrastructure Engineer, FAR | Q4 2026 | San Francisco, CA | n/a |
| Amazon FAR | Principal Applied Scientist, FAR | Q4 2026 | San Francisco, CA | n/a |
| Scaled Foundations | Robotics Engineer: Foundation Model Training | 2026-09 | Redmond, WA | n/a |

### Autonomous vehicles (4 postings)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Waymo | Staff / Sr. Staff ML Engineer - World Modeling, Simulation | Q4 2026 | Mountain View, CA | 251K – 310K |
| Zoox | Senior Staff / Principal ML Engineer - Autonomy Behaviors | Q4 2026 | Foster City, CA | 340K – 492K |
| Nuro | Staff / Lead ML Engineer, Behavior & Planning | 2026-08-13 (live) | Mountain View, CA | 235K – 352K |
| Kodiak Robotics | Staff Software Engineer, Learned & Hybrid Behavior Planning | Q4 2026 | Mountain View, CA | 240K – 265K |

### Mobile manipulation (4 postings)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Dexterity | Senior / Staff Machine Learning Engineer | Q4 2026 | Redwood City, CA | 170K – 225K + equity |
| Pickle Robot | Staff Software Engineer, Applied ML Research | 2026-09-03 | Charlestown, MA | n/a |
| Amazon Robotics | Sr. Applied Scientist, Mobile Manipulation Robotics (I/O) | Q4 2026 | North Reading, MA | n/a |
| Diligent Robotics | Sr ML Engineer, Robotic Manipulation | Q4 2026 | Remote | n/a |

### Defense / aerial (3 postings)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Anduril Industries | Staff Robotics Software Engineer - Mission Autonomy | 2026-09-29 | Costa Mesa, CA | 260K – 345K |
| Shield AI | Senior Staff Engineer, ML Ops (R4941) | 2026-09-01 | San Mateo, CA | 280K – 420K + equity |
| Skydio | Autonomy Engineer - ML & DL Infrastructure | Q4 2026 | San Mateo, CA | 170K – 277K + equity |

### Surgical robotics (1 posting)

| Employer | Title | Date posted | Location | Salary (USD base) |
|---|---|---|---|---|
| Intuitive Surgical | Senior AI/ML Research Engineer - Model Development | Q4 2026 | Sunnyvale, CA | 196K – 283K (R1) / 167K – 240K (R2) |

**Source-fan-out note for next cycle:** sharpen fetch paths for OpenAI Robotics, Meta MSL Robotics, Hugging Face LeRobot, Tesla Optimus, 1X Technologies, and expand sampling of ABB / Covariant Physical AI, Symbotic, Dusty Robotics, Blue River / John Deere, and Fourier / Unitree / NEURA. See [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `research_status.sample_coverage` for the known gap list.

## Ownership map — quick reference for next cycle

When backfilling postings, use this ownership decision to keep the curriculum from drifting into peer territory:

- **ML Engineer** (level 20, [`ml-engineer-learning`](../ml-engineer-learning)) — classical ML, PyTorch, sklearn, packaging fundamentals. **This Robotics ML engineer assumes them and does not re-teach them.**
- **Senior ML Engineer** (level 30, [`senior-ml-engineer-learning`](../senior-ml-engineer-learning)) — single-team ML engineering, one-model reliability, A/B experimentation. **This Robotics ML engineer inherits them.**
- **Computer Vision Engineer** (peer, level 40, [`computer-vision-engineer-learning`](../computer-vision-engineer-learning)) — deep CV depth at staff altitude. **This Robotics ML engineer authors the robotics-specific perception slice (state estimation, VIO / SLAM, tactile + proprioception fusion) and consumes deep CV depth from that peer.**
- **NLP Engineer** (peer, level 30, [`nlp-engineer-learning`](../nlp-engineer-learning)) — language-specific depth. **This Robotics ML engineer consumes the language side of VLA and hands off multilingual / LLM depth.**
- **Fine-Tuning Engineer** (peer, level 30, [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning)) — post-training stack (SFT / PEFT / LoRA / RLHF / DPO). **This Robotics ML engineer owns the staff-altitude architectural call on VLA fine-tune; deep recipe depth linked out.**
- **Model Evaluation Engineer** (peer, level 30, [`model-evaluation-engineer-learning`](../model-evaluation-engineer-learning)) — benchmark / statistical / calibration methodology. **Used on robot benchmarks (MetaWorld, ManiSkill, HumanoidBench, LocoMuJoCo, RT-X eval); deep methodology linked out.**
- **AI Eval Engineer** (peer, level 30, [`ai-eval-engineer-learning`](../ai-eval-engineer-learning)) — application-layer LLM / agent / VLM eval engineering. **This Robotics ML engineer hands off the VLA-as-application evaluation contract.**
- **Training Pipeline Engineer** (peer, level 25, [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning)) — distributed-training platform. **This Robotics ML engineer authors the training-job contract for VLA / RL / IL training; peer builds the platform.**
- **AI Infra Performance** (peer, level 30, [`ai-infra-performance-learning`](../ai-infra-performance-learning)) — GPU-kernel / CUDA-graph / TensorRT-plugin depth. **This Robotics ML engineer covers robotics-specific compression + control-loop-safe inference at working depth; deep kernel-authoring linked out.**
- **AI Risk Engineer** (peer, level 25, [`ai-risk-engineer-learning`](../ai-risk-engineer-learning)) — engineering craft of AI risk. **This Robotics ML engineer produces robotics-specific fail-safe + adversarial-evaluation + distribution-shift evidence that peer packages into risk artifacts.**
- **Staff ML Engineer** (peer, level 40, [`staff-ml-engineer-learning`](../staff-ml-engineer-learning)) — generalist staff ML engineer in the same family. **This Robotics ML engineer is the robotics-specialist counterpart; the two coordinate on portfolio-scope ML strategy.**
- **Senior Agentic AI Engineer** (peer, level 40, [`senior-agentic-ai-engineer-learning`](../senior-agentic-ai-engineer-learning)) — agentic-systems altitude. **This Robotics ML engineer hands off agent-of-agents orchestration that drives a robot from a planner / LLM layer, while owning the policy / control / embodied-AI layer below.**
- **AI Infra Senior Architect** (peer, level 40, [`ai-infra-senior-architect-learning`](../ai-infra-senior-architect-learning)) — infra-architecture counterpart.
- **AI Infra Team Lead** (peer, level 40, [`ai-infra-team-lead-learning`](../ai-infra-team-lead-learning)) — engineering-manager path. **This Robotics ML engineer is the IC-staff counterpart.**
- **Principal ML Engineer** (next-up, level 50, [`principal-ml-engineer-learning`](../principal-ml-engineer-learning)) — org- and industry-wide ML technical direction. **Linked up.**

## Salary evidence

Ranges captured verbatim from pay-transparency disclosures (CA / WA / NY / CO baselines) and from aggregator mirrors where primary careers pages failed to render. Base salary unless flagged `+ equity` / `+ bonus`. Full breakdown in [`.aicg/job-requirements.json`](.aicg/job-requirements.json) `salary_summary`.

**By seniority bucket:**

| Bucket | n | Floor (base) | Ceiling (base) | Midpoint cluster |
|---|---|---|---|---|
| `level_40_ic_strict` (Staff / Principal / Lead IC with portfolio scope) | 22 | $150K | $492K | $235K – $310K |
| `senior_or_above_supplementary` (Senior IC citing staff-scope work) | 13 | $100K | $400K | $180K – $283K |

The `senior_or_above_supplementary` floor of $100K comes from the lower end of Skild AI's unusually wide Senior-through-Staff band ($100K – $300K). The `level_40_ic_strict` floor of $150K comes from BD Staff MLOps (the ML-Ops subset); the Robotics-ML-engineer-proper floor at level 40 sits closer to $180K.

**By vertical:**

| Vertical | n | Base-salary cluster | Notes |
|---|---|---|---|
| Humanoid | 14 | $150K – $400K | Figure and Apptronik set the compensation range; Boston Dynamics' published bands run lower on base but include competitive total comp. |
| Robot-foundation-model lab | 9 | $100K – $364K | NVIDIA level-dependent ceilings (L3 → L4 → Principal); DeepMind Sr RE at $207K – $301K + 20% bonus + equity. |
| Autonomous vehicles | 4 | $235K – $492K | Highest cluster observed. Zoox tops the sample at $340K – $492K base. |
| Mobile manipulation | 4 | $170K – $225K (where published) | Lower base + heavier equity reliance at startups (Dexterity, Pickle, Diligent). |
| Defense / aerial | 3 | $170K – $420K | Shield AI MLOps $280K – $420K + equity; Anduril $260K – $345K. U.S. Secret clearance eligibility required at Anduril + Shield AI. |
| Surgical | 1 | $167K – $283K | Intuitive Surgical Regions 1/2; FDA-regulated role includes safety-case authoring context. |
