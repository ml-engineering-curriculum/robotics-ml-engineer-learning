# Resources for mod-105-sim-to-real-and-synthetic-data-programs

Primary references by chapter. Prefer the author's canonical page or arXiv over third-party mirrors; prefer the upstream simulator docs over blog posts; prefer the benchmark repo's `README` over the paper when the two disagree (the repo is live, the paper is frozen).

## Project docs that span the whole module

- Wenshuai Zhao, Jorge Peña Queralta, Tomi Westerlund. *Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey*. SSCI 2020. [arXiv:2009.13303](https://arxiv.org/abs/2009.13303). The reference taxonomy this module uses.
- Josh Tobin, Rachel Fong, Alex Ray, Jonas Schneider, Wojciech Zaremba, Pieter Abbeel. *Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World*. IROS 2017. [arXiv:1703.06907](https://arxiv.org/abs/1703.06907). The foundational DR paper.
- OpenAI et al. *Learning Dexterous In-Hand Manipulation*. IJRR 39(1), 2020. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177). The ADR production-scale validation.
- OpenAI et al. *Solving Rubik's Cube with a Robot Hand*. 2019. [arXiv:1910.07113](https://arxiv.org/abs/1910.07113). Extended ADR ablations.
- Mod-104 chapters 05 (URDF / USD) and 06 (Gazebo / Isaac Sim / Isaac Lab) — the simulator stack this module builds on.

## Chapter 01 — The reality gap and the sim-to-real program

- Zhao et al. (above).
- Tobin et al. (above).
- Fereshteh Sadeghi, Sergey Levine. *CAD2RL: Real Single-Image Flight without a Single Real Image*. RSS 2017. [arXiv:1611.04201](https://arxiv.org/abs/1611.04201). The complementary DR foundation.
- Xue Bin Peng, Marcin Andrychowicz, Wojciech Zaremba, Pieter Abbeel. *Sim-to-Real Transfer of Robotic Control with Dynamics Randomization*. ICRA 2018. [arXiv:1710.06537](https://arxiv.org/abs/1710.06537).
- Lerrel Pinto, James Davidson, Rahul Sukthankar, Abhinav Gupta. *Robust Adversarial Reinforcement Learning*. ICML 2017. [arXiv:1703.02702](https://arxiv.org/abs/1703.02702). Adversarial counterpart to DR.

## Chapter 02 — Visual, dynamics, and sensor domain randomization

- Tobin et al. (above).
- OpenAI dexterous-hand papers (above).
- Peng et al. (above).
- Yevgen Chebotar, Ankur Handa, Viktor Makoviychuk, Miles Macklin, Jan Issac, Nathan Ratliff, Dieter Fox. *Closing the Sim-to-Real Loop: Adapting Simulation Randomization Using Real World Experience* (**SimOpt**). ICRA 2019. [arXiv:1810.05687](https://arxiv.org/abs/1810.05687).
- NVIDIA. [*Isaac Replicator*](https://docs.isaacsim.omniverse.nvidia.com/latest/replicator_tutorials/index.html).
- NVIDIA. [*Isaac Lab Events / Randomization API*](https://isaac-sim.github.io/IsaacLab/main/source/api/lab/isaaclab.managers.html#isaaclab.managers.EventManager).
- Google DeepMind. [*MJX documentation*](https://mujoco.readthedocs.io/en/stable/mjx.html).
- Mikita Cimbola, Martim Brandao, Pierre-Louis Lemaignan. *Describable Textures Dataset (DTD)*. CVPR 2014 (background on texture banks for visual DR).

## Chapter 03 — System identification and residual-policy correction

### sysID lineage

- Lennart Ljung. *System Identification: Theory for the User*. Prentice Hall, 1999. The textbook.
- Mrinal Kalakrishnan, Jonas Buchli, Peter Pastor, Michael Mistry, Stefan Schaal. *Fast, robust quadruped locomotion over challenging terrain*. ICRA 2010. Swing-test / parameter-fitting lineage.
- Twan Koolen et al. *Design of a Momentum-Based Control Framework and Application to the Humanoid Robot Atlas*. IJHR 13(1), 2016. Inertial-parameter identification on humanoids.
- Pinocchio project. [Pinocchio documentation](https://stack-of-tasks.github.io/pinocchio/) — the dynamics library typically used for the inverse-dynamics term in actuator fitting.
- Drake project. [Drake documentation](https://drake.mit.edu/). An alternative with `pydrake.multibody.parsing.Parser` and a mature system-identification module.

### Residual policies

- Rhys Johannink et al. *Residual Reinforcement Learning for Robot Control*. ICRA 2019. [arXiv:1812.03201](https://arxiv.org/abs/1812.03201).
- Tom Silver, Kelsey R. Allen, Josh Tenenbaum, Leslie Pack Kaelbling. *Residual Policy Learning*. 2018. [arXiv:1812.06298](https://arxiv.org/abs/1812.06298).
- Antti Alakuijala, Gabriel Dulac-Arnold, Olivier Pietquin, Sergey Levine. *Residual Reinforcement Learning from Demonstrations*. 2020. [arXiv:2106.08050](https://arxiv.org/abs/2106.08050).

### Rapid Motor Adaptation (RMA)

- Ashish Kumar, Zipeng Fu, Deepak Pathak, Jitendra Malik. *RMA: Rapid Motor Adaptation for Legged Robots*. RSS 2021. [arXiv:2107.04034](https://arxiv.org/abs/2107.04034).
- Zipeng Fu, Xuxin Cheng, Deepak Pathak. *Deep Whole-Body Control: Learning a Unified Policy for Manipulation and Locomotion*. CoRL 2022. [arXiv:2210.10044](https://arxiv.org/abs/2210.10044).

## Chapter 04 — The simulator-choice matrix

### Simulator papers + docs

- Emanuel Todorov, Tom Erez, Yuval Tassa. *MuJoCo: A physics engine for model-based control*. IROS 2012.
- Google DeepMind. [*MuJoCo documentation*](https://mujoco.readthedocs.io/en/stable/) and [*MJX*](https://mujoco.readthedocs.io/en/stable/mjx.html).
- NVIDIA. [*Isaac Sim documentation*](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html).
- NVIDIA. [*Isaac Lab documentation*](https://isaac-sim.github.io/IsaacLab/).
- Viktor Makoviychuk et al. *Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning*. NeurIPS 2021 D&B. [arXiv:2108.10470](https://arxiv.org/abs/2108.10470).
- Mayank Mittal et al. *Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments*. IEEE RA-L 8(6), 2023.
- Erwin Coumans, Yunfei Bai. *PyBullet documentation*. [pybullet.org](https://pybullet.org/).
- Yuke Zhu et al. *robosuite*. [robosuite.ai](https://robosuite.ai/) and [arXiv:2009.12293](https://arxiv.org/abs/2009.12293).
- Chengshu Li, Ruohan Zhang, et al. *iGibson* and *OmniGibson*. [behavior.stanford.edu](https://behavior.stanford.edu/).
- Manolis Savva et al. *Habitat: A Platform for Embodied AI Research*. ICCV 2019. Xavi Puig et al. *Habitat 3.0*. ICLR 2024.
- Gazebo project. [*Gazebo documentation*](https://gazebosim.org/docs/).

### Comparative surveys

- Jad Abou-Chakra, Krishan Rana, Feras Dayoub, Niko Suenderhauf. *Physics-based simulation of robots for research — a review*. 2023.
- Erwin Coumans et al. (PyBullet comparative benchmarks) and Makoviychuk et al. (Isaac Gym comparison tables) are the standard throughput references.

## Chapter 05 — Massively-parallel RL with MuJoCo MJX and Isaac Lab

### Parallel-env lineage

- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978).
- Makoviychuk et al. *Isaac Gym*. (above).
- Mittal et al. *Orbit*. (above).

### Reference implementations

- ETH ASL / RSL. [`rsl_rl`](https://github.com/leggedrobotics/rsl_rl).
- [`skrl`](https://skrl.readthedocs.io/).
- Denys Makoviichuk, Viktor Makoviychuk. [`rl_games`](https://github.com/Denys88/rl_games).
- Antonin Raffin et al. *Stable-Baselines3*. JMLR 22(268), 2021. [SB3 documentation](https://stable-baselines3.readthedocs.io/).
- Google DeepMind. [*MuJoCo Playground*](https://github.com/google-deepmind/mujoco_playground) — reference MJX training scripts.

### Algorithms

- John Schulman et al. *Proximal Policy Optimization Algorithms*. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347).
- Tuomas Haarnoja et al. *Soft Actor-Critic*. [arXiv:1801.01290](https://arxiv.org/abs/1801.01290). (Mod-107's deep RL stack; referenced here as the off-policy sibling of PPO.)

### Tracking / provenance

- Weights & Biases. [*W&B documentation*](https://docs.wandb.ai/).
- MLflow. [*MLflow documentation*](https://mlflow.org/docs/latest/index.html) (alternative tracker).
- `ai-infra-ml-platform-learning` (peer track) — the ML-platform contract pattern.

## Chapter 06 — Manipulation-scaled benchmarks

### ManiSkill

- Jiayuan Gu et al. *ManiSkill (1 / 2 / 3)*. [maniskill.ai](https://www.maniskill.ai/).
- ManiSkill2: [arXiv:2302.04659](https://arxiv.org/abs/2302.04659).
- ManiSkill3 repo: [github.com/haosulab/ManiSkill](https://github.com/haosulab/ManiSkill).

### RoboCasa

- Soroush Nasiriany et al. *RoboCasa*. RSS 2024. [robocasa.ai](https://robocasa.ai/) and [arXiv:2406.02523](https://arxiv.org/abs/2406.02523).

### OmniGibson / BEHAVIOR-1K

- [behavior.stanford.edu](https://behavior.stanford.edu/).
- Chengshu Li, Ruohan Zhang, et al. *BEHAVIOR-1K*. CoRL 2022 + updates. [arXiv:2403.09227](https://arxiv.org/abs/2403.09227).
- OmniGibson documentation: [behavior.stanford.edu/omnigibson](https://behavior.stanford.edu/omnigibson/).

### RLBench

- Stephen James et al. *RLBench: The Robot Learning Benchmark & Learning Environment*. RA-L 5(2), 2020. [arXiv:1909.12271](https://arxiv.org/abs/1909.12271).
- RLBench repo: [github.com/stepjam/RLBench](https://github.com/stepjam/RLBench).

### LIBERO

- Bo Liu et al. *LIBERO*. NeurIPS 2023 D&B. [arXiv:2306.03310](https://arxiv.org/abs/2306.03310).
- LIBERO repo: [github.com/Lifelong-Robot-Learning/LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO).

### COLOSSEUM

- Wilbert Pumacay et al. *The COLOSSEUM*. RSS 2024. [robot-colosseum.github.io](https://robot-colosseum.github.io/) and [arXiv:2402.08191](https://arxiv.org/abs/2402.08191).

## Chapter 07 — The sim-to-real transfer-eval contract

- Zhao et al. survey (above) — evaluation section.
- OpenAI dexterous-hand papers (above) — the transfer-report convention this chapter formalises.
- Pumacay et al. COLOSSEUM (above) — the perturbation-robustness report template.
- ISO 10218-1:2011 / ISO 10218-2:2011 — *Robots and robotic devices — Safety requirements for industrial robots*.
- IEC 61508 — *Functional safety of electrical / electronic / programmable electronic safety-related systems*.
- Mod-111 (future chapter) — the deployment gate that consumes this contract.
- Mod-112 (future chapter) — the program-leadership chapter that governs the review cadence.

## Chapter 08 — Robotics synthetic-data programs

### Behaviour-level data

- Ajay Mandlekar, Soroush Nasiriany, Bowen Wen, Iretiayo Akinola, Yashraj Narang, Linxi Fan, Yuke Zhu, Dieter Fox. *MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations*. CoRL 2023. [arXiv:2310.17596](https://arxiv.org/abs/2310.17596).
- Andy Zeng et al. *Transporter Networks*. CoRL 2020. [arXiv:2010.14406](https://arxiv.org/abs/2010.14406).
- Robotic Agents team. *Open X-Embodiment Collaboration*. 2023. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864).
- Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024.

### Task graphs / long-horizon

- Danfei Xu, Suraj Nair, Yuke Zhu, Julian Gao, Animesh Garg, Li Fei-Fei, Silvio Savarese. *Neural Task Programming*. ICRA 2018. [arXiv:1710.01813](https://arxiv.org/abs/1710.01813).
- Mohit Shridhar, Lucas Manuelli, Dieter Fox. *CLIPort: What and Where Pathways for Robotic Manipulation*. CoRL 2021. [arXiv:2109.12098](https://arxiv.org/abs/2109.12098).
- BEHAVIOR-1K's BDDL predicate language (link under chapter 06).

### CV-peer overlap

- `computer-vision-engineer-learning` (peer track, level 40) — the synthetic-data portfolio owner.
- HuggingFace LeRobot. [`lerobot`](https://github.com/huggingface/lerobot) — the shared dataset schema target (mod-106 covers this).

## Reading lists the engineer monitors for this module

- [CoRL](https://www.corl-conf.org/) — the robot-learning flagship; every sim-to-real result of note lands here.
- [RSS](http://www.roboticsconference.org/) — the second robot-learning flagship; stronger on perception / planning / sim integration.
- [ICRA](https://ieeexplore.ieee.org/xpl/conhome/1000639/all-proceedings) and [IROS](https://ieeexplore.ieee.org/xpl/conhome/1000393/all-proceedings) — the IEEE robotics flagships.
- [NeurIPS Datasets & Benchmarks](https://nips.cc/Conferences/2024/CallForPapers) — the venue for new benchmarks (ManiSkill, OmniGibson, Isaac Gym, LIBERO all published here).
- [NVIDIA GTC — Robotics track](https://www.nvidia.com/gtc/sessions/) — Isaac Sim / Lab release-note cadence.
- [MuJoCo release notes](https://mujoco.readthedocs.io/en/stable/changelog.html) and the MJX changelog.
- The authors' personal blogs that have been load-bearing for the field: Sergey Levine's and Pieter Abbeel's group pages, Marco Hutter's RSL blog, Dieter Fox's lab page.

## Out-of-scope pointers (what this module *does not* cover but references)

- **Deep CV synthetic data, domain adaptation, and labelled perception datasets** — owned by `computer-vision-engineer-learning` (peer, level 40); this module consumes the output.
- **Deep RL algorithms (PPO internals, off-policy flywheels, TD-MPC)** — mod-107.
- **Imitation-learning recipes (BC, ACT, Diffusion Policy, UMI, LeRobot)** — mod-106.
- **Robot foundation models / VLA (OpenVLA, RT-2, π0, GR00T)** — mod-108.
- **Real-time deployment, `PREEMPT_RT`, safety case, incident response** — mod-111.
- **ML-platform internals (Kubernetes / Slurm / experiment tracker / model registry)** — `ai-infra-ml-platform-learning` (peer, level 30).
- **Benchmark / statistical / calibration methodology** — `model-evaluation-engineer-learning` (peer, level 30).
