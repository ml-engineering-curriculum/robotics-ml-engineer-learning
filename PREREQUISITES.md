# Prerequisites for the Robotics ML Engineer track

**Role level:** 40 (staff-altitude deep specialist — ML Engineering family)

This track assumes the inherited depth below. Lower-level tracks own these skills primarily; this packet does not re-teach them.

## Assumed lower-level tracks

- [`ai-infra-junior-engineer-learning`](../ai-infra-junior-engineer-learning) (level 10) — engineering-craft prerequisites: Linux, Git, Python, packaging, HTTP APIs.
- [`ml-engineer-learning`](../ml-engineer-learning) (level 20) — classical ML, PyTorch / sklearn fundamentals, training-loop basics, experiment hygiene, model packaging. This curriculum assumes fluent PyTorch and basic distributed training.
- [`senior-ml-engineer-learning`](../senior-ml-engineer-learning) (level 30) — single-team ML engineering: production training loop, model packaging + registry, experiment loop at team scope, one-model reliability, single-A/B experimentation. This track builds on top at staff altitude.

## Assumed working knowledge (not taught here)

- **Python and numeric stack** — NumPy, SciPy, matplotlib, basic pandas — at the level required to author policy networks, training loops, sensor-processing scripts, and evaluation reports.
- **PyTorch depth** — `torch.nn` module authoring, custom datasets / data loaders, mixed-precision + grad-scaler, basic distributed launch (`torchrun`, DDP). Deep platform-engineering depth (FSDP, DeepSpeed, Megatron, TorchTitan, cluster orchestration) is linked to [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning) (peer, level 25) and consumed, not owned, here.
- **Deep-learning fundamentals** — SGD / Adam / LR-scheduler families, dropout + batch-norm + layer-norm, standard regularisation, basic transformer architecture. Inherited from [`ml-engineer-learning`](../ml-engineer-learning).
- **Basic robotics vocabulary** — rigid-body kinematics, degrees of freedom, control-loop frequencies, sensor types (RGBD, LiDAR, IMU, encoders, force-torque, tactile), ROS basics. This track refreshes in mod-101 and goes to depth in mod-102/103/104 but does not teach from zero — Lynch & Park *Modern Robotics* chapters 1-5 or an undergraduate robotics course is the expected starting point.
- **Basic linear algebra + probability** — rotations (SO(3), SE(3), quaternions), covariance, Gaussian + Bayes, Markov decision processes — at engineering fluency.
- **Experiment hygiene** — Weights & Biases or MLflow experiment-tracking fluency, basic model-registry semantics, A/B evaluation — inherited from [`senior-ml-engineer-learning`](../senior-ml-engineer-learning).

## Not taught here (linked out)

| Topic | Owner | Reason |
|---|---|---|
| Deep CV depth (backbones, detection / segmentation / tracking, 3D vision, VLM, generative vision, CV compression / edge deploy) at staff altitude | [`computer-vision-engineer-learning`](../computer-vision-engineer-learning) (peer, level 40) | This role authors the robotics-specific perception slice (state estimation, VIO / SLAM, tactile + proprioception fusion) and consumes deep CV depth from that peer |
| Distributed-training platform engineering (FSDP / DeepSpeed / Megatron / TorchTitan / cluster orchestration) | [`training-pipeline-engineer-learning`](../training-pipeline-engineer-learning) (level 25) | This role authors the robotics training-job contract; peer builds the platform |
| Deep CUDA-kernel, fused-op, CUDA-graph, TensorRT-plugin authoring | [`ai-infra-performance-learning`](../ai-infra-performance-learning) (level 30) | Working compression + edge-deploy depth in mod-111; deep kernel-authoring linked out |
| Full post-training stack for VLAs and diffusion-policy heads (SFT / PEFT / LoRA / RLHF / DPO recipe engineering) | [`fine-tuning-engineer-learning`](../fine-tuning-engineer-learning) (level 30) | Staff-altitude architectural call in mod-106 + mod-108; deep recipes linked out |
| Benchmark / statistical / judge-vs-human calibration methodology depth | [`model-evaluation-engineer-learning`](../model-evaluation-engineer-learning) (level 30) | Methodology used across mod-105 / 107 / 108 / 109 / 110; deep methodology-of-methodology linked out |
| Application-layer agent-loop evaluation engineering (traces, judges, eval-gated CI/CD, online eval) for VLAs embedded in a product surface | [`ai-eval-engineer-learning`](../ai-eval-engineer-learning) (level 30) | Hand-off in mod-108 + mod-112 |
| NLP / language-side depth for the VLA language contract | [`nlp-engineer-learning`](../nlp-engineer-learning) (level 30) | Vision-side of VLA lives here; language-side linked out |
| Agent-of-agents orchestration that drives a robot from a planner / LLM layer | [`senior-agentic-ai-engineer-learning`](../senior-agentic-ai-engineer-learning) (peer, level 40) | Policy / control / embodied-AI layer lives here; agentic orchestration above linked out |
| Engineering craft of AI risk (red-team programs, adversarial-ML engineering, fairness, privacy, guardrails) at program scope | [`ai-risk-engineer-learning`](../ai-risk-engineer-learning) (level 25) | Robotics-specific fail-safe + distribution-shift evidence lives in mod-111; deep governance program engineering linked out |
| Deep ML/AI security at platform scale (model-extraction defence at the edge, telemetry integrity, MLSecOps for robot fleets) | [`ai-infra-security-learning`](../ai-infra-security-learning) (level 35) | Robotics-specific telemetry / adversarial robustness at working depth here; platform-scale linked out |
| MLOps pipeline implementation (CI/CD, registry, deployment gates) | [`ai-infra-mlops-learning`](../ai-infra-mlops-learning) (level 25) + [`ai-infra-ml-platform-learning`](../ai-infra-ml-platform-learning) (level 30) | This role authors the robot-model release / canary / rollback contract; peers implement |
| Classical robotics-controls / motion-planning engineering beyond the working-depth MPC / impedance baseline | — (future `robotics-controls-engineer` track if bootstrapped) | Working-depth control baseline lives in mod-102; deep classical-controls depth linked out |
| Robotics-hardware engineering (mechanical, electrical, firmware beyond ROS 2 nodes; actuator bringup, SEA tuning, torque-control stack) | — (future `robotics-hardware-engineer` track if bootstrapped) | Policy / learning side owned here; hardware-bringup side linked out |
| Regulatory-affairs leadership (FDA 510(k) / PMA submission authoring for surgical robots; EU-Machinery conformity assessment leadership) + functional-safety-practitioner leadership (ISO 10218 / IEC 61508 safety-case authoring) | Regulatory-affairs / FS-engineer tracks (not in this monorepo) | ML-engineering evidence slice authored in mod-111; program leadership linked out |
| Org- and industry-wide ML technical direction, multi-year robotics-ML platform strategy, board-level framing | [`principal-ml-engineer-learning`](../principal-ml-engineer-learning) (level 50) | Linked up |

## Recommended reading before starting

- Lynch & Park, [*Modern Robotics: Mechanics, Planning, and Control*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) — chapters 1-6 at minimum.
- Siciliano et al., [*Robotics: Modelling, Planning and Control*](https://link.springer.com/book/10.1007/978-1-84628-642-1) — chapters 1-4.
- Thrun, Burgard, Fox, [*Probabilistic Robotics*](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/) — chapters 1-9 for the state-estimation foundation mod-103 assumes.
- Sutton & Barto, [*Reinforcement Learning: An Introduction* (2nd ed.)](http://incompleteideas.net/book/the-book-2nd.html) — chapters 1-8 for the RL vocabulary mod-107 assumes.
- [ROS 2 documentation](https://docs.ros.org/en/rolling/) and the [NVIDIA Isaac Lab tutorials](https://isaac-sim.github.io/IsaacLab/) — comfortable launching a basic ROS 2 workspace and an Isaac Lab RL env.
- A recent RSS / CoRL / ICRA best-paper tour — stay fluent with [RSS proceedings](https://roboticsproceedings.org/), [CoRL proceedings](https://proceedings.mlr.press/v229/), and the paper-reading cadence this track operationalises.
