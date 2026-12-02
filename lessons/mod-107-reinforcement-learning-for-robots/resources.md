# Resources for mod-107-reinforcement-learning-for-robots

Primary references by chapter. Prefer the author's canonical page or arXiv over third-party mirrors; prefer upstream codebases over blog posts; prefer the benchmark's project page over the paper when the two disagree (projects live, papers are frozen).

## Reference frameworks and projects used across the module

- Antonin Raffin et al. [`stable-baselines3` GitHub](https://github.com/DLR-RM/stable-baselines3) and [docs](https://stable-baselines3.readthedocs.io/). The production-reference RL library.
- Shengyi Huang et al. [`CleanRL` GitHub](https://github.com/vwxyzjn/cleanrl) and [docs](https://docs.cleanrl.dev/). Single-file reference implementations.
- Jiayi Weng et al. [`Tianshou` GitHub](https://github.com/thu-ml/tianshou) and [docs](https://tianshou.org/).
- Ray Team. [`Ray RLlib` docs](https://docs.ray.io/en/latest/rllib/index.html) and [GitHub](https://github.com/ray-project/ray).
- Takuma Seno. [`d3rlpy` GitHub](https://github.com/takuseno/d3rlpy) and [docs](https://d3rlpy.readthedocs.io/). Offline-RL reference library.
- Nikita Rudin, David Hoeller. [`rsl_rl`](https://github.com/leggedrobotics/rsl_rl). Massively-parallel PPO; the locomotion reference.
- Denys Makoviichuk. [`rl_games`](https://github.com/Denys88/rl_games). The Isaac Gym / Lab PPO reference.
- Danijar Hafner. [`dreamerv3`](https://github.com/danijar/dreamerv3). The authors' JAX reference.
- Rishabh Agarwal et al. [`rliable` GitHub](https://github.com/google-research/rliable) and [project](https://agarwl.github.io/rliable/). The RL reporting-standard library.

## Chapter 01 — The RL program and the per-task decision rubric

- Richard S. Sutton, Andrew G. Barto. *Reinforcement Learning: An Introduction*, 2nd edition. MIT Press, 2018. [Author-hosted PDF](http://incompleteideas.net/book/the-book-2nd.html).
- Dimitri P. Bertsekas. *Reinforcement Learning and Optimal Control*. Athena Scientific, 2019.
- John Schulman et al. *Proximal Policy Optimization Algorithms*. [arXiv:1707.06347](https://arxiv.org/abs/1707.06347).
- Tuomas Haarnoja et al. *Soft Actor-Critic*. ICML 2018. [arXiv:1801.01290](https://arxiv.org/abs/1801.01290).
- Scott Fujimoto, Herke van Hoof, David Meger. *Addressing Function Approximation Error in Actor-Critic Methods (TD3)*. ICML 2018. [arXiv:1802.09477](https://arxiv.org/abs/1802.09477).
- Sergey Levine, Aviral Kumar, George Tucker, Justin Fu. *Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems*. [arXiv:2005.01643](https://arxiv.org/abs/2005.01643).
- Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap. *Mastering Diverse Domains through World Models (DreamerV3)*. [arXiv:2301.04104](https://arxiv.org/abs/2301.04104).
- Yecheng Jason Ma et al. *Eureka: Human-Level Reward Design via Coding Large Language Models*. ICLR 2024. [arXiv:2310.12931](https://arxiv.org/abs/2310.12931).
- Rutav Shah et al. *DemoStart*. 2024. [arXiv:2409.06613](https://arxiv.org/abs/2409.06613).
- Rishabh Agarwal et al. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264).
- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2021. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978).

## Chapter 02 — Sutton & Barto foundations

- Sutton, Barto (above).
- Csaba Szepesvári. *Algorithms for Reinforcement Learning*. Morgan & Claypool, 2010. [Author page](https://sites.ualberta.ca/~szepesva/RLBook.html).
- David Silver. [*UCL Reinforcement Learning course*](https://www.davidsilver.uk/teaching/).
- John Schulman et al. *High-Dimensional Continuous Control Using Generalized Advantage Estimation (GAE)*. ICLR 2016. [arXiv:1506.02438](https://arxiv.org/abs/1506.02438).
- Volodymyr Mnih et al. *Human-level control through deep reinforcement learning (DQN)*. Nature 2015. [DOI](https://doi.org/10.1038/nature14236).
- Hado van Hasselt. *Double Q-learning*. NeurIPS 2010.

## Chapter 03 — PPO, SAC, and TD3 as production baselines

- Schulman et al. PPO (above).
- Schulman et al. GAE (above).
- Haarnoja et al. SAC (above).
- Tuomas Haarnoja et al. *Soft Actor-Critic Algorithms and Applications*. [arXiv:1812.05905](https://arxiv.org/abs/1812.05905). Auto-tuned entropy.
- Fujimoto, van Hoof, Meger. TD3 (above).
- Logan Engstrom et al. *Implementation Matters in Deep RL*. ICLR 2020. [arXiv:2005.12729](https://arxiv.org/abs/2005.12729).
- Marcin Andrychowicz et al. *What Matters In On-Policy Reinforcement Learning?*. ICLR 2021. [arXiv:2006.05990](https://arxiv.org/abs/2006.05990).
- Antonin Raffin et al. *Stable-Baselines3*. JMLR 22(268), 2021. [JMLR](https://jmlr.org/papers/v22/20-1364.html).
- Shengyi Huang et al. *CleanRL*. JMLR 23(274), 2022. [JMLR](https://jmlr.org/papers/v23/21-1342.html).
- Rudin et al. 2021 (above).
- Prafulla Dhariwal et al. [`openai/baselines`](https://github.com/openai/baselines). The historical reference SB3 and CleanRL both trace from.

## Chapter 04 — RLlib and Tianshou — when to escalate

- Eric Liang et al. *RLlib: Abstractions for Distributed Reinforcement Learning*. ICML 2018. [arXiv:1712.09381](https://arxiv.org/abs/1712.09381).
- Lasse Espeholt et al. *IMPALA*. ICML 2018. [arXiv:1802.01561](https://arxiv.org/abs/1802.01561).
- Dan Horgan et al. *Distributed Prioritized Experience Replay (Ape-X)*. ICLR 2018. [arXiv:1803.00933](https://arxiv.org/abs/1803.00933).
- Lasse Espeholt et al. *SEED RL*. ICLR 2020. [arXiv:1910.06591](https://arxiv.org/abs/1910.06591).
- Weng et al. Tianshou (above).
- Matteo Hessel et al. *Rainbow*. AAAI 2018. [arXiv:1710.02298](https://arxiv.org/abs/1710.02298).
- Will Dabney et al. *QR-DQN*. AAAI 2018. [arXiv:1710.10044](https://arxiv.org/abs/1710.10044).
- Marc G. Bellemare, Will Dabney, Rémi Munos. *A Distributional Perspective on Reinforcement Learning (C51)*. ICML 2017. [arXiv:1707.06887](https://arxiv.org/abs/1707.06887).
- Xinyue Chen et al. *Randomized Ensembled Double Q-Learning (REDQ)*. ICLR 2021. [arXiv:2101.05982](https://arxiv.org/abs/2101.05982).
- Yury Burda et al. *Random Network Distillation (RND)*. ICLR 2019. [arXiv:1810.12894](https://arxiv.org/abs/1810.12894).
- Deepak Pathak et al. *Curiosity-driven Exploration by Self-supervised Prediction (ICM)*. ICML 2017. [arXiv:1705.05363](https://arxiv.org/abs/1705.05363).

## Chapter 05 — Offline RL — IQL, CQL, BCQ

- Levine, Kumar, Tucker, Fu. Offline RL survey (above).
- Scott Fujimoto, David Meger, Doina Precup. *BCQ*. ICML 2019. [arXiv:1812.02900](https://arxiv.org/abs/1812.02900).
- Aviral Kumar, Aurick Zhou, George Tucker, Sergey Levine. *CQL*. NeurIPS 2020. [arXiv:2006.04779](https://arxiv.org/abs/2006.04779).
- Ilya Kostrikov, Ashvin Nair, Sergey Levine. *IQL*. ICLR 2022. [arXiv:2110.06169](https://arxiv.org/abs/2110.06169).
- Scott Fujimoto, Shixiang Shane Gu. *TD3+BC*. NeurIPS 2021. [arXiv:2106.06860](https://arxiv.org/abs/2106.06860).
- Yifan Wu, George Tucker, Ofir Nachum. *Behavior Regularized Offline Reinforcement Learning*. [arXiv:1911.11361](https://arxiv.org/abs/1911.11361).
- Lili Chen et al. *Decision Transformer*. NeurIPS 2021. [arXiv:2106.01345](https://arxiv.org/abs/2106.01345).
- Rafael Rafailov et al. *RvS: What is Essential for Offline RL via Supervised Learning?*. ICLR 2022. [arXiv:2112.10751](https://arxiv.org/abs/2112.10751).
- Justin Fu et al. *D4RL: Datasets for Deep Data-Driven Reinforcement Learning*. [arXiv:2004.07219](https://arxiv.org/abs/2004.07219).
- Open X-Embodiment Collaboration. *Open X-Embodiment*. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864).
- Ashvin Nair et al. *AWAC*. [arXiv:2006.09359](https://arxiv.org/abs/2006.09359).
- Xue Bin Peng et al. *Advantage-Weighted Regression (AWR)*. [arXiv:1910.00177](https://arxiv.org/abs/1910.00177).
- Takuma Seno, Michita Imai. *d3rlpy*. JMLR 23(315), 2022. [JMLR](https://jmlr.org/papers/v23/22-0193.html).
- Yi Zhao et al. *Finetuning Offline World Models in the Real World*. CoRL 2023 / 2024.

## Chapter 06 — Model-based RL and DreamerV3

- David Ha, Jürgen Schmidhuber. *World Models*. [arXiv:1803.10122](https://arxiv.org/abs/1803.10122).
- Danijar Hafner et al. *PlaNet*. ICML 2019. [arXiv:1811.04551](https://arxiv.org/abs/1811.04551).
- Danijar Hafner et al. *Dreamer / DreamerV1*. ICLR 2020. [arXiv:1912.01603](https://arxiv.org/abs/1912.01603).
- Danijar Hafner et al. *DreamerV2*. ICLR 2021. [arXiv:2010.02193](https://arxiv.org/abs/2010.02193).
- Danijar Hafner et al. *DreamerV3*. [arXiv:2301.04104](https://arxiv.org/abs/2301.04104). [Project page](https://danijar.com/project/dreamerv3/).
- Julian Schrittwieser et al. *MuZero*. Nature 2020. [arXiv:1911.08265](https://arxiv.org/abs/1911.08265).
- Nicklas Hansen, Hao Su, Xiaolong Wang. *TD-MPC*. ICML 2022. [arXiv:2203.04955](https://arxiv.org/abs/2203.04955).
- Nicklas Hansen, Hao Su, Xiaolong Wang. *TD-MPC2*. ICLR 2024. [arXiv:2310.16828](https://arxiv.org/abs/2310.16828).
- Michael Janner et al. *MBPO*. NeurIPS 2019. [arXiv:1906.08253](https://arxiv.org/abs/1906.08253).
- Kurtland Chua et al. *PETS*. NeurIPS 2018. [arXiv:1805.12114](https://arxiv.org/abs/1805.12114).
- Tingwu Wang et al. *Benchmarking Model-Based Reinforcement Learning*. [arXiv:1907.02057](https://arxiv.org/abs/1907.02057).
- Yarden As et al. *ActSafe: Active Exploration with Safety Constraints for Reinforcement Learning*. 2024.

## Chapter 07 — Reward engineering at staff altitude

- Dario Amodei et al. *Concrete Problems in AI Safety*. [arXiv:1606.06565](https://arxiv.org/abs/1606.06565).
- Andrew Y. Ng, Daishi Harada, Stuart Russell. *Policy Invariance Under Reward Transformations: Theory and Application to Reward Shaping*. ICML 1999. [Russell's page](https://people.eecs.berkeley.edu/~russell/papers/ml99-shaping.pdf).
- Victoria Krakovna et al. *Specification gaming*. 2020. [DeepMind blog](https://www.deepmind.com/blog/specification-gaming-the-flip-side-of-ai-ingenuity).
- Burda et al. RND (above).
- Marcin Andrychowicz et al. *Hindsight Experience Replay (HER)*. NeurIPS 2017. [arXiv:1707.01495](https://arxiv.org/abs/1707.01495).
- OpenAI et al. *Automatic Domain Randomization (ADR)*. 2019.
- Yecheng Jason Ma et al. *Eureka*. ICLR 2024. [arXiv:2310.12931](https://arxiv.org/abs/2310.12931).
- Yecheng Jason Ma et al. *DrEureka*. RSS 2024. [arXiv:2406.01967](https://arxiv.org/abs/2406.01967).
- Wenhao Yu et al. *Language to Rewards for Robotic Skill Synthesis*. CoRL 2023. [arXiv:2306.08647](https://arxiv.org/abs/2306.08647).
- Rutav Shah et al. *DemoStart*. 2024. [arXiv:2409.06613](https://arxiv.org/abs/2409.06613).
- Aravind Rajeswaran et al. *DAPG*. RSS 2018. [arXiv:1709.10087](https://arxiv.org/abs/1709.10087).
- Tim Salimans, Richard Chen. *Learning Montezuma's Revenge from a Single Demonstration*. 2018. [arXiv:1812.03381](https://arxiv.org/abs/1812.03381).

## Chapter 08 — Benchmarks and the RL reporting standard

### Reporting discipline

- Peter Henderson et al. *Deep Reinforcement Learning That Matters*. AAAI 2018. [arXiv:1709.06560](https://arxiv.org/abs/1709.06560).
- Rishabh Agarwal et al. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264).
- Engstrom et al. (above).
- Andrychowicz et al. (above).
- Edwin B. Wilson. *Probable Inference, the Law of Succession, and Statistical Inference*. JASA 1927.
- C. J. Clopper, E. S. Pearson. *The use of confidence or fiducial limits illustrated in the case of the binomial*. Biometrika 1934.

### Benchmarks

- Tianhe Yu et al. *Meta-World: A Benchmark and Evaluation for Multi-Task and Meta Reinforcement Learning*. CoRL 2019. [arXiv:1910.10897](https://arxiv.org/abs/1910.10897). [Project](https://meta-world.github.io/).
- Jiayuan Gu et al. *ManiSkill2*. ICLR 2023. [arXiv:2302.04659](https://arxiv.org/abs/2302.04659). [Project](https://maniskill2.github.io/).
- Stone Tao et al. *ManiSkill3*. 2024. [arXiv:2410.00425](https://arxiv.org/abs/2410.00425). [Project](https://maniskill.ai/).
- Carmelo Sferrazza et al. *HumanoidBench*. RSS 2024. [arXiv:2403.10506](https://arxiv.org/abs/2403.10506). [Project](https://humanoid-bench.github.io/).
- Firas Al-Hafez et al. *LocoMuJoCo*. NeurIPS 2023 Workshop. [arXiv:2311.02496](https://arxiv.org/abs/2311.02496). [Project](https://locomujoco.readthedocs.io/).
- Yuval Tassa et al. *dm_control*. 2020. [arXiv:2006.12983](https://arxiv.org/abs/2006.12983). [GitHub](https://github.com/google-deepmind/dm_control).
- Vishal Rao et al. *Isaac Lab Reference Environments*. [NVIDIA Isaac Lab](https://isaac-sim.github.io/IsaacLab/).
- Tianhe Yu et al. *Atari-100k benchmark setup*. (Via the Dreamer / IRIS line.)
- Rudin et al. 2021 (above). The locomotion benchmark pattern.

## Chapter 09 — The RL algorithm-library standard and peer hand-offs

### RL recipe references

- All chapters 02–08 primary refs.

### Peer-track references

- `training-pipeline-engineer-learning` (peer track, level 25) — distributed-training-platform authority.
- `model-evaluation-engineer-learning` (peer track, level 30) — benchmark + statistical methodology authority.
- `fine-tuning-engineer-learning` (peer track, level 30) — RLHF / DPO / PEFT post-training authority (mod-106 ch 09 + mod-108 use this hand-off).

### Related deliverables cited inside the standard

- Mod-105 ch 02 — DR + ADR config schema.
- Mod-105 ch 05 — massively-parallel RL harness.
- Mod-105 ch 07 — sim-to-real transfer-eval contract.
- Mod-106 ch 06 — demonstration-collection program (feeds offline-RL data).
- Mod-106 ch 07 — LeRobot dataset-versioning convention.
- Mod-106 ch 08 — robotics-specific visual-encoder standard.
- Mod-106 ch 09 — IL-recipe standard; the IL↔RL boundary.

## Reading lists the engineer monitors for this module

- [NeurIPS](https://neurips.cc/) — the deep-RL algorithm flagship.
- [ICML](https://icml.cc/) — the deep-RL algorithm flagship (sibling).
- [ICLR](https://iclr.cc/) — deep-RL + offline-RL + world-model papers.
- [CoRL](https://www.corl-conf.org/) — the robot-learning flagship.
- [RSS](http://www.roboticsconference.org/) — the second robot-learning flagship.
- [ICRA](https://ieeexplore.ieee.org/xpl/conhome/1000639/all-proceedings) and [IROS](https://ieeexplore.ieee.org/xpl/conhome/1000393/all-proceedings) — the IEEE robotics flagships.
- [NeurIPS Datasets & Benchmarks](https://nips.cc/) — most new benchmark suites publish here.
- Sergey Levine's and Chelsea Finn's lab pages; Shuran Song's group page; Marco Hutter's RSL; Jakob Foerster's group; Danijar Hafner's page.
- [`rliable` blog](https://agarwl.github.io/rliable/) and the `rliable` issue tracker — the reporting-standard tooling is actively maintained.

## Out-of-scope pointers (what this module *does not* cover but references)

- **Imitation learning and demonstration-data programs** — mod-106.
- **Massively-parallel RL training harness** (MuJoCo MJX, Isaac Lab) — mod-105 ch 05.
- **Sim-to-real program + transfer-eval contract** — mod-105.
- **Robot foundation models / VLA (OpenVLA, RT-2, π0, Octo, GR00T)** — mod-108.
- **Long-horizon manipulation production depth** — mod-109.
- **Locomotion and whole-body control at production rigour** — mod-110 (consumes this module's PPO recipe).
- **Real-time deployment, `PREEMPT_RT`, safety case, incident response** — mod-111.
- **Program leadership, quarterly reviews, standard-maintenance cadence** — mod-112.
- **Distributed-training-platform internals (Kubernetes / Slurm / Ray cluster ops)** — `training-pipeline-engineer` peer.
- **Benchmark / statistical methodology at organisational breadth** — `model-evaluation-engineer` peer.
- **RLHF / DPO / PEFT recipes applied to IL / VLA heads** — `fine-tuning-engineer` peer track.
