# Resources for mod-110-locomotion-and-whole-body-control

Primary references by chapter. Prefer the author's canonical page or arXiv over third-party mirrors; prefer upstream codebases over blog posts; prefer the dataset's project page over the paper when the two disagree (projects live, papers are frozen).

## Reference frameworks and projects used across the module

- NVIDIA. [Isaac Lab](https://isaac-sim.github.io/IsaacLab/) + [Isaac Sim](https://developer.nvidia.com/isaac/sim) — the GPU-parallel training substrate for every recipe in chapters 02–04.
- DeepMind / Google. [MuJoCo](https://mujoco.org/) + [MJX](https://mujoco.readthedocs.io/en/stable/mjx.html) — the physics engine that HumanoidBench, LocoMuJoCo, and the dm_control locomotion suite are built on.
- ETH Robotic Systems Lab. [legged_gym](https://github.com/leggedrobotics/legged_gym) — the open-source Isaac Gym / Isaac Lab quadruped training codebase.
- ETH Robotic Systems Lab. [OCS2](https://github.com/leggedrobotics/ocs2) — the trajectory-optimisation MPC framework used across the ANYmal ecosystem.
- LAAS-CNRS / Stack-of-Tasks. [Crocoddyl](https://github.com/loco-3d/crocoddyl) — the FDDP / Box-FDDP optimal-control solver stack over Pinocchio.
- LAAS-CNRS / Stack-of-Tasks. [Pinocchio](https://github.com/stack-of-tasks/pinocchio) — the rigid-body dynamics library both Crocoddyl and many research codebases build on.
- Max Planck Institute for Intelligent Systems. [AMASS](https://amass.is.tue.mpg.de/) — the unified human-motion corpus in SMPL body model.
- Max Planck Institute for Intelligent Systems. [SMPL](https://smpl.is.tue.mpg.de/) + [SMPL-X](https://smpl-x.is.tue.mpg.de/) — the body models AMASS is expressed in.

## Chapter 01 — The locomotion program and the per-platform decision rubric

- The mod-109 ch 01 manipulation-program rubric (the sibling program this module mirrors).
- The mod-107 ch 01 reinforcement-learning program rubric.
- The mod-105 ch 01 sim-to-real program.
- ISO 13482:2014 — *Robots and robotic devices — Safety requirements for personal care robots* (boundary reference; mod-111 ingests).

## Chapter 02 — Quadruped locomotion — RMA, Walk These Ways, Isaac Gym legged-gym

### Legged-gym and the Isaac-Gym recipe

- Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter. *Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning*. CoRL 2022. [arXiv:2109.11978](https://arxiv.org/abs/2109.11978). [legged_gym repository](https://github.com/leggedrobotics/legged_gym).
- Mayank Mittal, Calvin Yu, Qinxi Yu, Jingzhou Liu, Nikita Rudin, David Hoeller, Jia Lin Yuan, Pooria Poorsarvi Tehrani, Ritvik Singh, Yunrong Guo, Hammad Mazhar, Ajay Mandlekar, Buck Babich, Gavriel State, Marco Hutter, Animesh Garg. *Orbit: A Unified Simulation Framework for Interactive Robot Learning Environments* (precursor to Isaac Lab). RA-L 2023. [arXiv:2301.04195](https://arxiv.org/abs/2301.04195). [Isaac Lab docs](https://isaac-sim.github.io/IsaacLab/).

### Rapid Motor Adaptation (RMA)

- Ashish Kumar, Zipeng Fu, Deepak Pathak, Jitendra Malik. *RMA: Rapid Motor Adaptation for Legged Robots*. RSS 2021. [arXiv:2107.04034](https://arxiv.org/abs/2107.04034). [ashish-kmr.github.io/rma-legged-robots](https://ashish-kmr.github.io/rma-legged-robots/).
- Zipeng Fu, Ashish Kumar, Jitendra Malik, Deepak Pathak. *Minimizing Energy Consumption Leads to the Emergence of Gaits in Legged Robots*. CoRL 2021. [arXiv:2111.01674](https://arxiv.org/abs/2111.01674).

### Walk These Ways

- Gabriel B. Margolis, Pulkit Agrawal. *Walk These Ways: Tuning Robot Control for Generalization with Multiplicity of Behavior*. CoRL 2022. [arXiv:2212.03238](https://arxiv.org/abs/2212.03238). [gmargo11.github.io/walk-these-ways](https://gmargo11.github.io/walk-these-ways/).

### Extreme Parkour / Perceptive Quadruped (referenced for terrain extension)

- Zipeng Fu, Xuxin Cheng, Deepak Pathak. *Deep Whole-Body Control: Learning a Unified Policy for Manipulation and Locomotion*. CoRL 2022. [arXiv:2210.10044](https://arxiv.org/abs/2210.10044).
- Xuxin Cheng, Kexin Shi, Ananye Agarwal, Deepak Pathak. *Extreme Parkour with Legged Robots*. ICRA 2024. [arXiv:2309.14341](https://arxiv.org/abs/2309.14341). [extreme-parkour.github.io](https://extreme-parkour.github.io/).
- Ziwen Zhuang, Zipeng Fu, Jianren Wang, Christopher Atkeson, Soeren Schwertfeger, Chelsea Finn, Hang Zhao. *Robot Parkour Learning*. CoRL 2023. [arXiv:2309.05665](https://arxiv.org/abs/2309.05665). [robot-parkour.github.io](https://robot-parkour.github.io/).

### Actuator identification / "actuator net"

- Jemin Hwangbo, Joonho Lee, Alexey Dosovitskiy, Dario Bellicoso, Vassilios Tsounis, Vladlen Koltun, Marco Hutter. *Learning Agile and Dynamic Motor Skills for Legged Robots*. Science Robotics 2019. [doi:10.1126/scirobotics.aau5872](https://www.science.org/doi/10.1126/scirobotics.aau5872).

### Platforms

- Unitree Robotics. [Go1 / Go2 / H1 / B1 product line](https://www.unitree.com/).
- ANYbotics. [ANYmal](https://www.anybotics.com/robotics/anymal/).

## Chapter 03 — Bipedal locomotion — Cassie, Berkeley Humanoid, blind and perceptive

### Cassie sim-to-real RL

- Jonah Siekmann, Yesh Godse, Alan Fern, Jonathan Hurst. *Sim-to-Real Learning of All Common Bipedal Gaits via Periodic Reward Composition*. ICRA 2021. [arXiv:2011.01387](https://arxiv.org/abs/2011.01387).
- Jonah Siekmann, Kevin Green, John Warila, Alan Fern, Jonathan Hurst. *Blind Bipedal Stair Traversal via Sim-to-Real Reinforcement Learning*. RSS 2021. [arXiv:2105.08328](https://arxiv.org/abs/2105.08328).
- Jonah Siekmann, Yesh Godse, Alan Fern, Jonathan Hurst. *Learning Memory-Based Control for Human-Scale Bipedal Locomotion*. RSS 2020. [arXiv:2006.02402](https://arxiv.org/abs/2006.02402).
- Devin Crowley, Jeremy Dao, Helei Duan, Kevin Green, Jonathan Hurst, Alan Fern. *Optimizing Bipedal Locomotion for The 100m Dash with Comparison to Human Running*. ICRA 2023. [arXiv:2206.13337](https://arxiv.org/abs/2206.13337).
- Zhongyu Li, Xuxin Cheng, Xue Bin Peng, Pieter Abbeel, Sergey Levine, Glen Berseth, Koushil Sreenath. *Reinforcement Learning for Robust Parameterized Locomotion Control of Bipedal Robots*. ICRA 2021. [arXiv:2103.14295](https://arxiv.org/abs/2103.14295).
- Zhongyu Li, Xue Bin Peng, Pieter Abbeel, Sergey Levine, Glen Berseth, Koushil Sreenath. *Robust and Versatile Bipedal Jumping Control through Reinforcement Learning*. RSS 2023. [arXiv:2302.09450](https://arxiv.org/abs/2302.09450).

### Berkeley Humanoid

- Qiayuan Liao, Bike Zhang, Xuanyu Huang, Xiaoyu Huang, Zhongyu Li, Koushil Sreenath. *Berkeley Humanoid: A Research Platform for Learning-based Control*. 2024. [arXiv:2407.21781](https://arxiv.org/abs/2407.21781). [berkeley-humanoid.com](https://berkeley-humanoid.com/).

### DeepMimic (reference-motion reward lineage)

- Xue Bin Peng, Pieter Abbeel, Sergey Levine, Michiel van de Panne. *DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills*. SIGGRAPH 2018. [arXiv:1804.02717](https://arxiv.org/abs/1804.02717).

### Hardware

- Agility Robotics. [Cassie](https://agilityrobotics.com/robots) / Digit product line.
- Michigan Robotics. *The ATRIAS / Cassie lineage* — background. [robotics.umich.edu](https://robotics.umich.edu/).

## Chapter 04 — Humanoid whole-body control — H2O / OmniH2O / EWBC

### Motion retargeting + AMASS

- Naureen Mahmood, Nima Ghorbani, Nikolaus F. Troje, Gerard Pons-Moll, Michael J. Black. *AMASS: Archive of Motion Capture as Surface Shapes*. ICCV 2019. [arXiv:1904.03278](https://arxiv.org/abs/1904.03278). [amass.is.tue.mpg.de](https://amass.is.tue.mpg.de/).
- Matthew Loper, Naureen Mahmood, Javier Romero, Gerard Pons-Moll, Michael J. Black. *SMPL: A Skinned Multi-Person Linear Model*. SIGGRAPH Asia 2015. [smpl.is.tue.mpg.de](https://smpl.is.tue.mpg.de/).
- Georgios Pavlakos, Vasileios Choutas, Nima Ghorbani, Timo Bolkart, Ahmed A. A. Osman, Dimitrios Tzionas, Michael J. Black. *Expressive Body Capture: 3D Hands, Face, and Body from a Single Image* (**SMPL-X**). CVPR 2019. [smpl-x.is.tue.mpg.de](https://smpl-x.is.tue.mpg.de/).

### H2O, OmniH2O

- Tairan He, Zhengyi Luo, Wenli Xiao, Chong Zhang, Kris Kitani, Changliu Liu, Guanya Shi. *Learning Human-to-Humanoid Real-Time Whole-Body Teleoperation* (**H2O**). IROS 2024. [arXiv:2403.04436](https://arxiv.org/abs/2403.04436). [human2humanoid.com](https://human2humanoid.com/).
- Tairan He, Zhengyi Luo, Xialin He, Wenli Xiao, Chong Zhang, Weinan Zhang, Kris Kitani, Changliu Liu, Guanya Shi. *OmniH2O: Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning*. CoRL 2024. [arXiv:2406.08858](https://arxiv.org/abs/2406.08858). [omni.human2humanoid.com](https://omni.human2humanoid.com/).

### Expressive Whole-Body Control

- Xuxin Cheng, Yandong Ji, Junming Chen, Ruihan Yang, Ge Yang, Xiaolong Wang. *Expressive Whole-Body Control for Humanoid Robots*. RSS 2024. [arXiv:2402.16796](https://arxiv.org/abs/2402.16796). [expressive-humanoid.github.io](https://expressive-humanoid.github.io/).

### Related humanoid-learning references

- Zhengyi Luo, Jinkun Cao, Kris Kitani, Weipeng Xu. *Perpetual Humanoid Control for Real-time Simulated Avatars* (**PHC**). ICCV 2023. [arXiv:2305.06456](https://arxiv.org/abs/2305.06456).
- Zhengyi Luo, Jinkun Cao, Josh Merel, Alexander Winkler, Jing Huang, Kris Kitani, Weipeng Xu. *Universal Humanoid Motion Representations for Physics-Based Control*. ICLR 2024. [arXiv:2310.04582](https://arxiv.org/abs/2310.04582).
- NVIDIA. *Project GR00T* — foundation model for humanoids. [developer.nvidia.com/project-gr00t](https://developer.nvidia.com/project-gr00t).

### Humanoid platforms referenced

- Unitree. [H1](https://www.unitree.com/h1) / [G1](https://www.unitree.com/g1).
- Fourier Intelligence. [GR-1](https://www.fftai.com/).
- Boston Dynamics. [Atlas](https://bostondynamics.com/atlas/).
- Figure. [Figure 01 / 02](https://www.figure.ai/).
- Tesla. [Optimus](https://www.tesla.com/we-robot).
- Agility Robotics. [Digit](https://agilityrobotics.com/robots).

## Chapter 05 — Classical MPC baselines and learned-policy hybrids

### Whole-body QP / task-space control (mod-102 cross-reference)

- Luis Sentis, Oussama Khatib. *Synthesis of Whole-Body Behaviors through Hierarchical Control of Behavioral Primitives*. International Journal of Humanoid Robotics 2005.
- Alexander Herzog, Nicholas Rotella, Sean Mason, Felix Grimminger, Stefan Schaal, Ludovic Righetti. *Momentum control with hierarchical inverse dynamics on a torque-controlled humanoid*. Autonomous Robots 2016.
- Neville Hogan. *Impedance Control: An Approach to Manipulation*. JDSMC 1985 — the impedance-control foundation chapter 05 composes on top of.

### OCS2

- Farbod Farshidian, Edo Jelavic, Alexander W. Winkler, Marco Hutter. *Robust whole-body motion control of legged robots*. IROS 2017.
- Jan Carius, René Ranftl, Vladlen Koltun, Marco Hutter. *Trajectory Optimization with Implicit Hard Contacts*. RA-L 2018.
- [github.com/leggedrobotics/ocs2](https://github.com/leggedrobotics/ocs2).

### Crocoddyl

- Carlos Mastalli, Rohan Budhiraja, Wolfgang Merkt, Guilhem Saurel, Bilal Hammoud, Maximilien Naveau, Justin Carpentier, Ludovic Righetti, Sethu Vijayakumar, Nicolas Mansard. *Crocoddyl: An Efficient and Versatile Framework for Multi-Contact Optimal Control*. ICRA 2020. [arXiv:1909.04947](https://arxiv.org/abs/1909.04947). [github.com/loco-3d/crocoddyl](https://github.com/loco-3d/crocoddyl).

### Residual policy learning

- Tobias Johannink, Shikhar Bahl, Ashvin Nair, Jianlan Luo, Avinash Kumar, Matthias Loskyll, Juan Aparicio Ojea, Eugen Solowjow, Sergey Levine. *Residual Reinforcement Learning for Robot Control*. ICRA 2019. [arXiv:1812.03201](https://arxiv.org/abs/1812.03201).
- Tom Silver, Kelsey Allen, Josh Tenenbaum, Leslie Kaelbling. *Residual Policy Learning*. 2018. [arXiv:1812.06298](https://arxiv.org/abs/1812.06298).

### Dial-MPC and sampling-MPC hybrids

- Haoru Xue, Chaoyi Pan, Zeji Yi, Guannan Qu, Guanya Shi. *Full-Order Sampling-Based MPC for Torque-Level Locomotion Control via Diffusion-Style Annealing* (**Dial-MPC**). 2024. [arXiv:2409.15610](https://arxiv.org/abs/2409.15610). [lecar-lab.github.io/dial-mpc](https://lecar-lab.github.io/dial-mpc/).
- Grady Williams, Paul Drews, Brian Goldfain, James M. Rehg, Evangelos A. Theodorou. *Information-Theoretic Model Predictive Control: Theory and Applications to Autonomous Driving* (MPPI — the sampling-MPC foundation). T-RO 2018.

### Reduced-order models

- Shuuji Kajita, Fumio Kanehiro, Kenji Kaneko, Kiyoshi Fujiwara, Kensuke Harada, Kazuhito Yokoi, Hirohisa Hirukawa. *Biped Walking Pattern Generation by Using Preview Control of Zero-Moment Point* (LIPM / ZMP). ICRA 2003.
- Twan Koolen, Tomomichi Sugihara, Jerry Pratt, Russ Tedrake. *Capturability-based analysis and control of legged locomotion, Parts 1 and 2*. IJRR 2012.
- Johannes Englsberger, Christian Ott, Alin Albu-Schäffer. *Three-Dimensional Bipedal Walking Control Based on Divergent Component of Motion* (DCM). T-RO 2015.

## Chapter 06 — Locomotion benchmarks — HumanoidBench, LocoMuJoCo, dm_control locomotion

### HumanoidBench

- Carmelo Sferrazza, Dun-Ming Huang, Xingyu Lin, Youngwoon Lee, Pieter Abbeel. *HumanoidBench: Simulated Humanoid Benchmark for Whole-Body Locomotion and Manipulation*. 2024. [arXiv:2403.10506](https://arxiv.org/abs/2403.10506). [humanoid-bench.github.io](https://humanoid-bench.github.io/).

### LocoMuJoCo

- Firas Al-Hafez, Guoping Zhao, Jan Peters, Davide Tateo. *LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Locomotion*. NeurIPS 2023 Workshop. [arXiv:2311.02496](https://arxiv.org/abs/2311.02496). [github.com/robfiras/loco-mujoco](https://github.com/robfiras/loco-mujoco).

### dm_control locomotion suite

- Saran Tunyasuvunakool, Alistair Muldal, Yotam Doron, Siqi Liu, Steven Bohez, Josh Merel, Tom Erez, Timothy Lillicrap, Nicolas Heess, Yuval Tassa. *dm_control: Software and Tasks for Continuous Control*. Software Impacts 2020. [arXiv:2006.12983](https://arxiv.org/abs/2006.12983). [github.com/google-deepmind/dm_control](https://github.com/google-deepmind/dm_control).
- Yuval Tassa, Yotam Doron, Alistair Muldal, Tom Erez, Yazhe Li, Diego de Las Casas, David Budden, Abbas Abdolmaleki, Josh Merel, Andrew Lefrancq, Timothy Lillicrap, Martin Riedmiller. *DeepMind Control Suite*. 2018. [arXiv:1801.00690](https://arxiv.org/abs/1801.00690).
- Josh Merel, Saran Tunyasuvunakool, Arun Ahuja, Yuval Tassa, Leonard Hasenclever, Vu Pham, Tom Erez, Greg Wayne, Nicolas Heess. *Catch & Carry: Reusable Neural Controllers for Vision-Guided Whole-Body Tasks* (humanoid locomotion extension). SIGGRAPH 2020. [arXiv:1911.06636](https://arxiv.org/abs/1911.06636).

## Chapter 07 — The locomotion / whole-body-control reporting standard

### Cost of transport and energetics

- Steven H. Collins, Andy Ruina, Russ Tedrake, Martijn Wisse. *Efficient Bipedal Robots Based on Passive-Dynamic Walkers*. Science 2005. [doi:10.1126/science.1107799](https://www.science.org/doi/10.1126/science.1107799) — the canonical CoT comparison paper.
- Pranav A. Bhounsule, Jason Cortell, Anoop Grewal, Bram Hendriksen, J. G. Daniel Karssen, Chandana Paul, Andy Ruina. *Low-bandwidth reflex-based control for lower power walking: 65 km on a single battery charge*. IJRR 2014.

### Reduced-order model margins

- Twan Koolen et al. — see chapter 05 references.
- Johannes Englsberger et al. — see chapter 05 references.
- Pierre-Brice Wieber. *Trajectory Free Linear Model Predictive Control for Stable Walking in the Presence of Strong Perturbations*. Humanoids 2006 — CoP / ZMP MPC foundation.

### Statistical reporting (cross-reference to mod-107)

- Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville, Marc G. Bellemare. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). [github.com/google-research/rliable](https://github.com/google-research/rliable).
- The mod-107 ch 08 RL reporting-discipline chapter — authoritative on seeds, IQM, and CIs.

## Chapter 08 — Vertical boundaries and the locomotion / whole-body-control standard

### Humanoid-in-public safety

- ISO 13482:2014 — *Robots and robotic devices — Safety requirements for personal care robots*. [iso.org/standard/53820.html](https://www.iso.org/standard/53820.html).
- IEC 61508 — *Functional safety of electrical/electronic/programmable electronic safety-related systems* (background).
- ISO 10218-1:2011 and ISO 10218-2:2011 — *Robots and robotic devices — Safety requirements for industrial robots* (contrast reference; not the humanoid-in-public standard).
- The mod-111 deployment and safety-engineering chapter (TBD — this module hands off to it).

### Hardware peer track (SEA / torque control, future track)

- Gill A. Pratt, Matthew M. Williamson. *Series Elastic Actuators*. IROS 1995 — the SEA foundation paper.
- Sangok Seok, Albert Wang, David Otten, Sangbae Kim. *Actuator design for high force proprioceptive control in fast legged locomotion* (QDD / proprioceptive actuator foundation). IROS 2012.
- Benjamin Katz, Jared Di Carlo, Sangbae Kim. *Mini Cheetah: A Platform for Pushing the Limits of Dynamic Quadruped Control*. ICRA 2019 — canonical QDD biped / quadruped reference.
- MIT Biomimetics Lab. *Mini Cheetah and Cheetah 3*. [biomimetics.mit.edu](https://biomimetics.mit.edu/) (background).
