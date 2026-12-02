# Resources for mod-109-manipulation-at-production-depth

Primary references by chapter. Prefer the author's canonical page or arXiv over third-party mirrors; prefer upstream codebases over blog posts; prefer the dataset's project page over the paper when the two disagree (projects live, papers are frozen).

## Reference frameworks and projects used across the module

- NVIDIA. [Isaac Lab](https://isaac-sim.github.io/IsaacLab/) + [Isaac Sim](https://developer.nvidia.com/isaac/sim) — the RL simulator substrate for chapters 04 and 07.
- SAPIEN / UCSD. [SAPIEN](https://sapien.ucsd.edu/) — the ManiSkill substrate.
- DeepMind. [MuJoCo](https://mujoco.org/) + MJX — the RoboSuite substrate.
- Imperial College. [RLBench](https://github.com/stepjam/RLBench) + [PyRep](https://github.com/stepjam/PyRep) — the COLOSSEUM substrate.
- HuggingFace. [`lerobot` GitHub](https://github.com/huggingface/lerobot) and [docs](https://huggingface.co/docs/lerobot). The shared dataset schema + policy framework.
- Meta AI. [TACTO](https://github.com/facebookresearch/tacto) — the DIGIT simulator.
- [`graspnet.net`](https://graspnet.net/) — the GraspNet / AnyGrasp project.

## Chapter 01 — The manipulation program and the per-task-shape decision rubric

- The mod-106 ch 01 imitation-learning program rubric.
- The mod-107 ch 01 reinforcement-learning program rubric.
- The mod-108 ch 01 VLA program and decision rubric.

## Chapter 02 — 6-DoF grasp planning — Dex-Net, GraspNet-1Billion, AnyGrasp, Contact-GraspNet

### Grasp planner papers

- Jeffrey Mahler, Jacky Liang, Sherdil Niyaz, Michael Laskey, Richard Doan, Xinyu Liu, Juan Aparicio Ojea, Ken Goldberg. *Dex-Net 2.0: Deep Learning to Plan Robust Grasps with Synthetic Point Clouds and Analytic Grasp Metrics*. RSS 2017. [arXiv:1703.09312](https://arxiv.org/abs/1703.09312). [berkeleyautomation.github.io/dex-net](https://berkeleyautomation.github.io/dex-net/).
- Jeffrey Mahler, Matthew Matl, Vishal Satish, Michael Danielczuk, Bill DeRose, Stephen McKinley, Ken Goldberg. *Learning Ambidextrous Robot Grasping Policies* (**Dex-Net 4.0**). Science Robotics 2019. [doi:10.1126/scirobotics.aau4984](https://www.science.org/doi/10.1126/scirobotics.aau4984).
- Hao-Shu Fang, Chenxi Wang, Minghao Gou, Cewu Lu. *GraspNet-1Billion: A Large-Scale Benchmark for General Object Grasping*. CVPR 2020. [arXiv:1912.13470](https://arxiv.org/abs/1912.13470). [graspnet.net](https://graspnet.net/).
- Hao-Shu Fang, Chenxi Wang, Hongjie Fang, Minghao Gou, Jirong Liu, Hengxu Yan, Wenhai Liu, Yichen Xie, Cewu Lu. *AnyGrasp: Robust and Efficient Grasp Perception in Spatial and Temporal Domains*. T-RO 2023. [arXiv:2212.08333](https://arxiv.org/abs/2212.08333). [graspnet.net/anygrasp.html](https://graspnet.net/anygrasp.html).
- Martin Sundermeyer, Arsalan Mousavian, Rudolph Triebel, Dieter Fox. *Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes*. ICRA 2021. [arXiv:2103.14127](https://arxiv.org/abs/2103.14127). [github.com/NVlabs/contact_graspnet](https://github.com/NVlabs/contact_graspnet).

### Grasp mechanics and background

- Richard M. Murray, Zexiang Li, S. Shankar Sastry. *A Mathematical Introduction to Robotic Manipulation*. CRC Press 1994. [cds.caltech.edu/~murray/mlswiki/MLS.html](https://www.cds.caltech.edu/~murray/mlswiki/MLS.html). Chapter 5 — force closure.
- Antonio Bicchi, Vijay Kumar. *Robotic Grasping and Contact: A Review*. ICRA 2000. The classic review.

### Backbone and encoder references

- Charles R. Qi, Hao Su, Kaichun Mo, Leonidas J. Guibas. *PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation*. CVPR 2017. [arXiv:1612.00593](https://arxiv.org/abs/1612.00593).
- Charles R. Qi, Li Yi, Hao Su, Leonidas J. Guibas. *PointNet++*. NeurIPS 2017. [arXiv:1706.02413](https://arxiv.org/abs/1706.02413).
- Fabian B. Fuchs, Daniel E. Worrall, Volker Fischer, Max Welling. *SE(3)-Transformers*. NeurIPS 2020. [arXiv:2006.10503](https://arxiv.org/abs/2006.10503).

## Chapter 03 — Transporter Networks and VLA composition

### Transporter family papers

- Andy Zeng, Pete Florence, Jonathan Tompson, Stefan Welker, Jonathan Chien, Maria Attarian, Travis Armstrong, Ivan Krasin, Dan Duong, Vikas Sindhwani, Johnny Lee. *Transporter Networks: Rearranging the Visual World for Robotic Manipulation*. CoRL 2020. [arXiv:2010.14406](https://arxiv.org/abs/2010.14406). [transporternets.github.io](https://transporternets.github.io/).
- Mohit Shridhar, Lucas Manuelli, Dieter Fox. *CLIPort: What and Where Pathways for Robotic Manipulation*. CoRL 2021. [arXiv:2109.12098](https://arxiv.org/abs/2109.12098). [cliport.github.io](https://cliport.github.io/).
- Mohit Shridhar, Lucas Manuelli, Dieter Fox. *Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation* (**PerAct**). CoRL 2022. [arXiv:2209.05451](https://arxiv.org/abs/2209.05451). [peract.github.io](https://peract.github.io/).
- Ankit Goyal, Jie Xu, Yijie Guo, Valts Blukis, Yu-Wei Chao, Dieter Fox. *RVT: Robotic View Transformer for 3D Object Manipulation*. CoRL 2023. [arXiv:2306.14896](https://arxiv.org/abs/2306.14896). [robotic-view-transformer.github.io](https://robotic-view-transformer.github.io/).
- Ankit Goyal, Valts Blukis, Jie Xu, Yijie Guo, Yu-Wei Chao, Dieter Fox. *RVT-2: Learning Precise Manipulation from Few Demonstrations*. RSS 2024. [arXiv:2406.08545](https://arxiv.org/abs/2406.08545).

### Equivariance

- Taco Cohen, Max Welling. *Group Equivariant Convolutional Networks*. ICML 2016. [arXiv:1602.07576](https://arxiv.org/abs/1602.07576).
- Haojie Huang, Dian Wang, Robin Walters, Robert Platt. *Equivariant Transporter Network*. RSS 2022. [arXiv:2202.09400](https://arxiv.org/abs/2202.09400).

### Benchmarks

- Andy Zeng et al. *Ravens* — the Transporter companion. [github.com/google-research/ravens](https://github.com/google-research/ravens).
- Stephen James, Zicong Ma, David Rovick Arrojo, Andrew J. Davison. *RLBench: The Robot Learning Benchmark & Learning Environment*. RA-L 2020. [arXiv:1909.12271](https://arxiv.org/abs/1909.12271). [github.com/stepjam/RLBench](https://github.com/stepjam/RLBench).

### VLA composition — cross-reference mod-108

- OpenVLA — see mod-108 ch 03 references.
- π₀, π₀.₅ — see mod-108 ch 05 references.
- RDT-1B — see mod-108 ch 06 references.
- SayCan, Code-as-Policies, ReKep — see mod-108 ch 08 references.

## Chapter 04 — Dexterous manipulation — in-hand reorientation and tool use

### In-hand reorientation

- OpenAI, Marcin Andrychowicz, Bowen Baker, Maciek Chociej, Rafal Jozefowicz, Bob McGrew, Jakub Pachocki, Arthur Petron, Matthias Plappert, Glenn Powell, Alex Ray, Jonas Schneider, Szymon Sidor, Josh Tobin, Peter Welinder, Lilian Weng, Wojciech Zaremba. *Learning Dexterous In-Hand Manipulation*. IJRR 2020 / arXiv 2018. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177). The Dactyl paper.
- OpenAI, Ilge Akkaya, Marcin Andrychowicz, Maciek Chociej, Mateusz Litwin, Bob McGrew, Arthur Petron, Alex Paino, Matthias Plappert, Glenn Powell, Raphael Ribas, Jonas Schneider, Nikolas Tezak, Jerry Tworek, Peter Welinder, Lilian Weng, Qiming Yuan, Wojciech Zaremba, Lei Zhang. *Solving Rubik's Cube with a Robot Hand*. 2019. [arXiv:1910.07113](https://arxiv.org/abs/1910.07113). ADR origin.
- Tao Chen, Jie Xu, Pulkit Agrawal. *A System for General In-Hand Object Re-Orientation*. CoRL 2021. [arXiv:2111.03043](https://arxiv.org/abs/2111.03043).
- Haozhi Qi, Ashish Kumar, Roberto Calandra, Yi Ma, Jitendra Malik. *In-Hand Object Rotation via Rapid Motor Adaptation*. CoRL 2022. [arXiv:2210.04887](https://arxiv.org/abs/2210.04887).
- Haozhi Qi, Brent Yi, Sudharshan Suresh, Mike Lambeta, Yi Ma, Roberto Calandra, Jitendra Malik. *General In-Hand Object Rotation with Vision and Touch*. CoRL 2023. [arXiv:2309.09979](https://arxiv.org/abs/2309.09979).

### Dexterous teleoperation and imitation learning

- Ankur Handa, Karl Van Wyk, Wei Yang, Jacky Liang, Yu-Wei Chao, Qian Wan, Stan Birchfield, Nathan Ratliff, Dieter Fox. *DexPilot: Vision Based Teleoperation of Dexterous Robotic Hand-Arm System*. ICRA 2020. [arXiv:1910.03135](https://arxiv.org/abs/1910.03135).
- Yuzhe Qin, Wei Yang, Binghao Huang, Karl Van Wyk, Hao Su, Xiaolong Wang, Yu-Wei Chao, Dieter Fox. *AnyTeleop: A General Vision-Based Dexterous Robot Arm-Hand Teleoperation System*. RSS 2023. [arXiv:2307.04577](https://arxiv.org/abs/2307.04577).
- Priyam Parashar, Jesse Zhang, Jiashun Wang, et al. *DexArt: Benchmarking Generalizable Dexterous Manipulation with Articulated Objects*. CVPR 2023. [arXiv:2305.05706](https://arxiv.org/abs/2305.05706).
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126).

### Hybrid IL + RL

- Jianlan Luo, Zheyuan Hu, Charles Xu, You Liang Tan, Jacob Berg, Archit Sharma, Stefan Schaal, Chelsea Finn, Abhishek Gupta, Sergey Levine. *SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning*. ICRA 2024. [arXiv:2401.16013](https://arxiv.org/abs/2401.16013).
- Jianlan Luo et al. *HIL-SERL* extension — human-in-the-loop residual RL. See the SERL project page.

### Hand platforms

- Shadow Robot. [Dexterous Hand](https://www.shadowrobot.com/dexterous-hand-series/).
- Wonik Robotics. [Allegro Hand](https://www.wonikrobotics.com/robot-hand).
- Kenneth Shaw, Ananye Agarwal, Deepak Pathak. *LEAP Hand: Low-Cost, Efficient, and Anthropomorphic Hand for Robot Learning*. RSS 2023. [arXiv:2309.06440](https://arxiv.org/abs/2309.06440). [leap-hand.github.io](https://leap-hand.github.io/).

## Chapter 05 — Bimanual recipes — ACT, ALOHA Unleashed, and the IL / RL / hybrid choice

### Bimanual IL

- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (**ACT + ALOHA**). RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705). [tonyzhaozh.github.io/aloha](https://tonyzhaozh.github.io/aloha/).
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117). [mobile-aloha.github.io](https://mobile-aloha.github.io/).
- Tony Z. Zhao et al. *ALOHA Unleashed* (above).
- Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023 / IJRR 2024. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137).

### Bimanual VLA

- Physical Intelligence. *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024. [arXiv:2410.24164](https://arxiv.org/abs/2410.24164). [physicalintelligence.company/blog/pi0](https://www.physicalintelligence.company/blog/pi0).
- Physical Intelligence. *π0.5: a Vision-Language-Action Model with Open-World Generalization*. 2025. [physicalintelligence.company/blog/pi05](https://www.physicalintelligence.company/blog/pi05).
- RoboticsDiffusion team. *RDT-1B: A Diffusion Foundation Model for Bimanual Manipulation*. 2024. [arXiv:2410.07864](https://arxiv.org/abs/2410.07864). [rdt-robotics.github.io](https://rdt-robotics.github.io/).

### Hardware

- Trossen Robotics. [ALOHA 2 Hardware](https://www.trossenrobotics.com/aloha-2).

## Chapter 06 — Tactile-guided manipulation — GelSight, DIGIT, and compliant contact

### Sensor hardware primary references

- Micah K. Johnson, Edward H. Adelson. *Retrographic Sensing for the Measurement of Surface Texture and Shape* (GelSight origin). CVPR 2009. [doi:10.1109/CVPR.2009.5206534](https://ieeexplore.ieee.org/document/5206534).
- Wenzhen Yuan, Siyuan Dong, Edward H. Adelson. *GelSight: High-Resolution Robot Tactile Sensors for Estimating Geometry and Force*. Sensors 2017. [doi:10.3390/s17122762](https://www.mdpi.com/1424-8220/17/12/2762).
- Mike Lambeta, Po-Wei Chou, Stephen Tian, Brian Yang, Benjamin Maloon, Victoria Rose Most, Dave Stroud, Raymond Santos, Ahmad Byagowi, Gregg Kammerer, Dinesh Jayaraman, Roberto Calandra. *DIGIT: A Novel Design for a Low-Cost Compact High-Resolution Tactile Sensor with Application to In-Hand Manipulation*. RA-L 2020. [arXiv:2005.14679](https://arxiv.org/abs/2005.14679). [digit.ml](https://digit.ml/).
- Nathan F. Lepora. *TacTip Family: Soft Optical Tactile Sensors*. [softroboticstoolkit.com/tactip](https://softroboticstoolkit.com/tactip).
- Alex Alspach, Kunimatsu Hashimoto, Naveen Kuppuswamy, Russ Tedrake. *Soft-bubble: A highly compliant dense geometry tactile sensor for robot manipulation*. RoboSoft 2019. [arXiv:1904.02252](https://arxiv.org/abs/1904.02252).
- Raunaq Bhirangi, Tess Hellebrekers, Carmel Majidi, Abhinav Gupta. *ReSkin: versatile, replaceable, lasting tactile skins*. CoRL 2021. [arXiv:2111.00071](https://arxiv.org/abs/2111.00071).

### Tactile signal models

- Siyuan Dong, Wenzhen Yuan, Edward H. Adelson. *Improved GelSight tactile sensor for measuring geometry and slip*. IROS 2017. [arXiv:1708.00922](https://arxiv.org/abs/1708.00922).
- Roberto Calandra, Andrew Owens, Dinesh Jayaraman, Justin Lin, Wenzhen Yuan, Jitendra Malik, Edward H. Adelson, Sergey Levine. *More Than a Feeling: Learning to Grasp and Regrasp Using Vision and Touch*. RA-L 2018. [arXiv:1805.11085](https://arxiv.org/abs/1805.11085).
- Siddharth Suresh, Zilin Si, Joshua G. Mangelson, Wenzhen Yuan, Michael Kaess. *MidasTouch: Monte-Carlo Inference over Distributions across Sliding Touch*. CoRL 2022. [arXiv:2210.14210](https://arxiv.org/abs/2210.14210).

### Compliant control background

- Neville Hogan. *Impedance Control: An Approach to Manipulation*. JDSMC 1985.
- Russ Tedrake. *Underactuated Robotics*. [underactuated.mit.edu](https://underactuated.mit.edu/). Compliant-contact chapters.

### Simulators

- Shaoxiong Wang, Mike Lambeta, Po-Wei Chou, Roberto Calandra. *TACTO: A Fast, Flexible, and Open-Source Simulator for High-Resolution Vision-Based Tactile Sensors*. RA-L 2022. [arXiv:2012.08456](https://arxiv.org/abs/2012.08456). [github.com/facebookresearch/tacto](https://github.com/facebookresearch/tacto).

## Chapter 07 — Manipulation benchmarks and generalisation-gap reporting

### Benchmarks

- Jiayuan Gu, Fanbo Xiang, Xuanlin Li, Zhan Ling, Xiqiang Liu, Tongzhou Mu, Yihe Tang, Stone Tao, Xinyue Wei, Yunchao Yao, Xiaodi Yuan, Pengwei Xie, Zhiao Huang, Rui Chen, Hao Su. *ManiSkill2: A Unified Benchmark for Generalizable Manipulation Skills*. ICLR 2023. [arXiv:2302.04659](https://arxiv.org/abs/2302.04659). [maniskill2.github.io](https://maniskill2.github.io/).
- Stone Tao, Fanbo Xiang, Arth Shukla, Yuzhe Qin, Xander Hinrichsen, Xiaodi Yuan, Chen Bao, Xinsong Lin, Yulin Liu, Tse-kai Chan, et al. *ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI*. 2024. [maniskill.ai](https://maniskill.ai/).
- Yuke Zhu, Josiah Wong, Ajay Mandlekar, Roberto Martín-Martín, Abhishek Joshi, Soroush Nasiriany, Yifeng Zhu. *robosuite: A Modular Simulation Framework and Benchmark for Robot Learning*. 2020. [robosuite.ai](https://robosuite.ai/). [github.com/ARISE-Initiative/robosuite](https://github.com/ARISE-Initiative/robosuite).
- Ajay Mandlekar, Soroush Nasiriany, Bowen Wen, Iretiayo Akinola, Yashraj Narang, Linxi Fan, Yuke Zhu, Dieter Fox. *MimicGen: A Data Generation System for Scalable Robot Learning using Human Demonstrations*. CoRL 2023. [arXiv:2310.17596](https://arxiv.org/abs/2310.17596). [mimicgen.github.io](https://mimicgen.github.io/).
- Bo Liu, Yifeng Zhu, Chongkai Gao, Yihao Feng, Qiang Liu, Yuke Zhu, Peter Stone. *LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning*. NeurIPS 2023. [arXiv:2306.03310](https://arxiv.org/abs/2306.03310). [libero-project.github.io](https://libero-project.github.io/).
- Wilbert Pumacay, Ishika Singh, Jiafei Duan, Ranjay Krishna, Jesse Thomason, Dieter Fox. *THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation*. RSS 2024. [arXiv:2402.08191](https://arxiv.org/abs/2402.08191). [robot-colosseum.github.io](https://robot-colosseum.github.io/).

### Reporting methodology

- Rishabh Agarwal, Max Schwarzer, Pablo Samuel Castro, Aaron Courville, Marc G. Bellemare. *Deep Reinforcement Learning at the Edge of the Statistical Precipice*. NeurIPS 2021. [arXiv:2108.13264](https://arxiv.org/abs/2108.13264). [github.com/google-research/rliable](https://github.com/google-research/rliable).
- Edwin B. Wilson. *Probable inference, the law of succession, and statistical inference*. JASA 1927. The Wilson CI reference.
- C. J. Clopper, E. S. Pearson. *The use of confidence or fiducial limits illustrated in the case of the binomial*. Biometrika 1934.
- The mod-107 ch 08 RL reporting-discipline chapter.
- The mod-108 ch 09 VLA hallucination / grounding / constraint-violation reporting chapter.

## Chapter 08 — Vertical boundaries and the manipulation standard

### Surgical boundary (into mod-111)

- The mod-111 surgical safety-case chapter (TBD — this module hands off to it).
- US FDA. *510(k) Premarket Notification* overview.
- Intuitive Surgical. [da Vinci surgical system](https://www.intuitive.com/en-us/products-and-services/da-vinci) — the industry reference.

### Warehouse / industrial integration boundary

- International Federation of Robotics. *World Robotics 2024 — Service Robots and Industrial Robots*. The industry overview.
- IEC 61508 and ISO 10218 — the industrial-robot safety standards (boundary reference).
- ISO/TS 15066 — the collaborative-robot safety standard.
