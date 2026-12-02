# Resources for mod-106-imitation-learning-and-demonstration-programs

Primary references by chapter. Prefer the author's canonical page or arXiv over third-party mirrors; prefer upstream codebases over blog posts; prefer the dataset's project page over the paper when the two disagree (projects live, papers are frozen).

## Reference frameworks and projects used across the module

- HuggingFace. [`lerobot` GitHub](https://github.com/huggingface/lerobot) and [docs](https://huggingface.co/docs/lerobot). The shared dataset schema + policy framework this module adopts.
- HuggingFace. [`datasets`](https://huggingface.co/docs/datasets) library and [Hub datasets docs](https://huggingface.co/docs/hub/datasets).
- Tony Z. Zhao et al. [ALOHA codebase](https://github.com/tonyzhaozh/aloha) (hardware + firmware) and [ACT codebase](https://github.com/tonyzhaozh/act).
- Cheng Chi et al. [Diffusion Policy codebase](https://github.com/real-stanford/diffusion_policy) and [project page](https://diffusion-policy.cs.columbia.edu/).
- [Mobile ALOHA](https://mobile-aloha.github.io/) and the [ALOHA Unleashed](https://aloha-unleashed.github.io/) project pages.
- [UMI project](https://umi-gripper.github.io/).
- [DROID project](https://droid-dataset.github.io/).
- [BridgeData V2 project](https://rail-berkeley.github.io/bridgedata/).
- [RoboSet / RoboAgent](https://robopen.github.io/).

## Chapter 01 — The IL program and the per-task decision rubric

- Dean A. Pomerleau. *ALVINN: An Autonomous Land Vehicle in a Neural Network*. NIPS 1988. BC origin paper on a real robot.
- Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning* (**DAgger**). AISTATS 2011. [arXiv:1011.0686](https://arxiv.org/abs/1011.0686).
- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (**ACT + ALOHA**). RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705).
- Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023 / IJRR 2024. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137).
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117).
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126).
- Cheng Chi et al. *Universal Manipulation Interface (UMI)*. RSS 2024. [arXiv:2402.10329](https://arxiv.org/abs/2402.10329).
- Alexander Khazatsky et al. *DROID*. RSS 2024. [arXiv:2403.12945](https://arxiv.org/abs/2403.12945).
- Rhys Johannink, Shikhar Bahl, et al. *Residual Reinforcement Learning for Robot Control*. ICRA 2019. [arXiv:1812.03201](https://arxiv.org/abs/1812.03201).

## Chapter 02 — Behavioral cloning and DAgger

- Pomerleau (above).
- Ross, Gordon, Bagnell (above).
- Michael Kelly, Chelsea Sidrane, Katherine Driggs-Campbell, Mykel J. Kochenderfer. *HG-DAgger: Interactive Imitation Learning with Human Experts*. ICRA 2019. [arXiv:1810.02890](https://arxiv.org/abs/1810.02890).
- Jonathan Zhang, Kris Cho. *SafeDAgger: Query-Efficient Imitation Learning for End-to-End Autonomous Driving*. AAAI 2017. [arXiv:1605.06450](https://arxiv.org/abs/1605.06450).
- Kunal Menda, Katherine Driggs-Campbell, Mykel J. Kochenderfer. *EnsembleDAgger: A Bayesian Approach to Safe Imitation Learning*. IROS 2019. [arXiv:1807.08364](https://arxiv.org/abs/1807.08364).
- Jonathan Ho, Stefano Ermon. *Generative Adversarial Imitation Learning (GAIL)*. NeurIPS 2016. [arXiv:1606.03476](https://arxiv.org/abs/1606.03476). Adversarial-IL counterpoint.
- Chelsea Finn, Sergey Levine. *Guided Cost Learning*. ICML 2016. (The other adversarial-IL counterpoint.)

## Chapter 03 — ACT and the ALOHA bimanual recipe

- Zhao, Kumar, Levine, Finn. ACT + ALOHA (above).
- Diederik P. Kingma, Max Welling. *Auto-Encoding Variational Bayes* (CVAE ancestor). ICLR 2014. [arXiv:1312.6114](https://arxiv.org/abs/1312.6114).
- Nicolas Carion, Francisco Massa, Gabriel Synnaeve, Nicolas Usunier, Alexander Kirillov, Sergey Zagoruyko. *End-to-End Object Detection with Transformers* (**DETR**). ECCV 2020. [arXiv:2005.12872](https://arxiv.org/abs/2005.12872). The transformer-encoder-decoder pattern ACT adopts.
- HuggingFace. [LeRobot ACT implementation](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/act).
- Trossen Robotics. [ALOHA 2 Hardware](https://www.trossenrobotics.com/aloha-2) (commercial build of the open-source rig).

## Chapter 04 — Diffusion Policy

- Chi, Feng, Du, Xu, Cousineau, Burchfiel, Song. Diffusion Policy (above).
- Jonathan Ho, Ajay Jain, Pieter Abbeel. *Denoising Diffusion Probabilistic Models (DDPM)*. NeurIPS 2020. [arXiv:2006.11239](https://arxiv.org/abs/2006.11239).
- Jiaming Song, Chenlin Meng, Stefano Ermon. *Denoising Diffusion Implicit Models (DDIM)*. ICLR 2021. [arXiv:2010.02502](https://arxiv.org/abs/2010.02502).
- Yang Song, Prafulla Dhariwal, Mark Chen, Ilya Sutskever. *Consistency Models*. ICML 2023. [arXiv:2303.01469](https://arxiv.org/abs/2303.01469).
- HuggingFace. [LeRobot Diffusion Policy](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/diffusion).
- Ethan Perez, Florian Strub, Harm de Vries, Vincent Dumoulin, Aaron Courville. *FiLM: Visual Reasoning with a General Conditioning Layer*. AAAI 2018. [arXiv:1709.07871](https://arxiv.org/abs/1709.07871). The feature-modulation pattern the CNN-based Diffusion Policy uses.
- Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024. (Downstream — adopts the diffusion head.)
- Physical Intelligence (π0). *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024. [arXiv:2410.24164](https://arxiv.org/abs/2410.24164). (Downstream VLA with a flow / diffusion head.)
- NVIDIA. *GR00T N1*. 2025. [GR00T release notes](https://developer.nvidia.com/gr00t). (Downstream humanoid foundation model; adopts diffusion / flow heads.)

## Chapter 05 — Mobile ALOHA and ALOHA Unleashed

- Fu, Zhao, Finn. Mobile ALOHA (above).
- Zhao, Tompson, Driess, Florence, et al. ALOHA Unleashed (above).
- Chi et al. Diffusion Policy (above). The head Unleashed adopts.
- Octo (above). The VLA this scaled-IL regime feeds forward into.
- Robotic Agents team. *Open X-Embodiment Collaboration*. 2023. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864).

## Chapter 06 — Teleoperation rigs and the demonstration-collection program

### Rig references

- Zhao et al. ACT + ALOHA (above).
- Fu, Zhao, Finn. Mobile ALOHA (above).
- Cheng Chi et al. *Universal Manipulation Interface (UMI)* (above).
- Khazatsky et al. *DROID* (above).
- Homer Walke, Kevin Black, Abraham Lee, et al. *BridgeData V2: A Dataset for Robot Learning at Scale*. CoRL 2023. [arXiv:2308.12952](https://arxiv.org/abs/2308.12952).
- Homanga Bharadhwaj, Jay Vakil, Mohit Sharma, Abhinav Gupta, Shubham Tulsiani, Vikash Kumar. *RoboAgent: Generalization and Efficiency in Robot Manipulation via Semantic Augmentations and Action Chunking* (RoboSet). ICRA 2024. [arXiv:2309.01918](https://arxiv.org/abs/2309.01918).

### Teleop methodology

- Maya Cakmak, Leila Takayama. *Teaching People How to Teach Robots*. HRI 2014.
- Brenna D. Argall, Sonia Chernova, Manuela Veloso, Brett Browning. *A survey of robot learning from demonstration*. Robotics and Autonomous Systems 57(5), 2009.
- Jacob Cohen. *A coefficient of agreement for nominal scales*. Educational and Psychological Measurement, 1960. (Cohen's κ.)
- James S. Fleiss. *Measuring nominal scale agreement among many raters*. Psychological Bulletin, 1971. (Fleiss' κ.)
- Ronny Luss, Donald J. Berndt. *Using Dynamic Time Warping to Find Patterns in Time Series*. (DTW reference; many editions.)

## Chapter 07 — LeRobot + HF Hub dataset versioning, and Datasheets for Datasets

- HuggingFace `lerobot` + `datasets` + Hub docs (above).
- Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford. *Datasheets for Datasets*. CACM 64(12), 2021. [arXiv:1803.09010](https://arxiv.org/abs/1803.09010).
- Iterative / DVC project. [dvc.org](https://dvc.org/).
- Open X-Embodiment Collaboration (above).
- Mod-105 ch 07 — the sim-to-real transfer-eval contract that cites dataset provenance.

## Chapter 08 — The robotics-specific visual-encoder standard

### Internet-scale pretrained encoders

- Maxime Oquab, Timothée Darcet, Théo Moutakanni, et al. *DINOv2: Learning Robust Visual Features without Supervision*. TMLR 2024. [arXiv:2304.07193](https://arxiv.org/abs/2304.07193). [github.com/facebookresearch/dinov2](https://github.com/facebookresearch/dinov2).
- Xiaohua Zhai, Basil Mustafa, Alexander Kolesnikov, Lucas Beyer. *Sigmoid Loss for Language Image Pre-Training (SigLIP)*. ICCV 2023. [arXiv:2303.15343](https://arxiv.org/abs/2303.15343). [github.com/google-research/big_vision](https://github.com/google-research/big_vision).

### Robotics-pretrained encoders

- Suraj Nair, Aravind Rajeswaran, Vikash Kumar, Chelsea Finn, Abhinav Gupta. *R3M: A Universal Visual Representation for Robot Manipulation*. CoRL 2022. [arXiv:2203.12601](https://arxiv.org/abs/2203.12601).
- Yecheng Jason Ma, Shagun Sodhani, Dinesh Jayaraman, Osbert Bastani, Vikash Kumar, Amy Zhang. *VIP: Towards Universal Visual Reward and Representation via Value-Implicit Pre-Training*. ICLR 2023. [arXiv:2210.00030](https://arxiv.org/abs/2210.00030).
- Siddharth Karamcheti, Suraj Nair, Annie Chen, Thomas Kollar, Chelsea Finn, Dorsa Sadigh, Percy Liang. *Language-Driven Representation Learning for Robotics (Voltron)*. RSS 2023. [arXiv:2302.12766](https://arxiv.org/abs/2302.12766).
- Tete Xiao, Ilija Radosavovic, Trevor Darrell, Jitendra Malik. *Masked Visual Pre-training for Motor Control (MVP)*. 2022. [arXiv:2203.06173](https://arxiv.org/abs/2203.06173).

### Comparative studies

- Simone Parisi, Aravind Rajeswaran, Senthil Purushwalkam, Abhinav Gupta. *The (Un)Surprising Effectiveness of Pre-Trained Vision Models for Control*. ICML 2022. [arXiv:2203.03580](https://arxiv.org/abs/2203.03580).
- Sudeep Dasari, Mohan Kumar Srirama, Unnat Jain, Abhinav Gupta. *An Unbiased Look at Datasets for Visuo-Motor Pre-Training*. CoRL 2023. [arXiv:2310.09289](https://arxiv.org/abs/2310.09289).

### CV peer overlap

- `computer-vision-engineer-learning` (peer track, level 40) — backbone portfolio authority.

## Chapter 09 — The IL-recipe standard and the staff-level hand-off

### IL-recipe references

- All chapters 02–08 primary refs.

### Post-training (the `fine-tuning-engineer` peer's deliverables)

- Paul F. Christiano, Jan Leike, Tom Brown, Miljan Martic, Shane Legg, Dario Amodei. *Deep Reinforcement Learning from Human Preferences*. NeurIPS 2017. [arXiv:1706.03741](https://arxiv.org/abs/1706.03741). (RLHF ancestor.)
- Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, Chelsea Finn. *Direct Preference Optimization: Your Language Model is Secretly a Reward Model (DPO)*. NeurIPS 2023. [arXiv:2305.18290](https://arxiv.org/abs/2305.18290).
- Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen. *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR 2022. [arXiv:2106.09685](https://arxiv.org/abs/2106.09685).
- Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke Zettlemoyer. *QLoRA: Efficient Finetuning of Quantized LLMs*. NeurIPS 2023. [arXiv:2305.14314](https://arxiv.org/abs/2305.14314).
- Haokun Liu, Derek Tam, Mohammed Muqeeth, Jay Mohta, Tenghao Huang, Mohit Bansal, Colin Raffel. *IA3 — Few-Shot Parameter-Efficient Fine-Tuning*. NeurIPS 2022. [arXiv:2205.05638](https://arxiv.org/abs/2205.05638).

## Downstream integrations

- **Mod-108 (VLA / robot foundation models)** — RT-2, OpenVLA, Octo, π0, GR00T.
  - Brianna Zitkovich et al. *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control*. CoRL 2023. [arXiv:2307.15818](https://arxiv.org/abs/2307.15818).
  - Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, et al. *OpenVLA: An Open-Source Vision-Language-Action Model*. CoRL 2024. [arXiv:2406.09246](https://arxiv.org/abs/2406.09246).
  - Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024.
  - Physical Intelligence. *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024. [arXiv:2410.24164](https://arxiv.org/abs/2410.24164).
  - NVIDIA. *GR00T N1*. 2025.

## Reading lists the engineer monitors for this module

- [CoRL](https://www.corl-conf.org/) — the robot-learning flagship.
- [RSS](http://www.roboticsconference.org/) — the second robot-learning flagship.
- [ICRA](https://ieeexplore.ieee.org/xpl/conhome/1000639/all-proceedings) and [IROS](https://ieeexplore.ieee.org/xpl/conhome/1000393/all-proceedings) — the IEEE robotics flagships.
- [NeurIPS Datasets & Benchmarks](https://nips.cc/) — most new demonstration corpora publish here.
- [Hugging Face Robotics](https://huggingface.co/lerobot) — the LeRobot community.
- Sergey Levine's and Chelsea Finn's lab pages; Shuran Song's group page; Marco Hutter's RSL; Dieter Fox's lab.

## Out-of-scope pointers (what this module *does not* cover but references)

- **Deep CV synthetic data, domain adaptation, labelled perception datasets** — owned by `computer-vision-engineer-learning` (peer, level 40).
- **Deep RL algorithms (PPO internals, off-policy flywheels, TD-MPC)** — mod-107.
- **Robot foundation models / VLA (OpenVLA, RT-2, π0, Octo, GR00T)** — mod-108.
- **Long-horizon manipulation production depth** — mod-109.
- **Locomotion and whole-body control** — mod-110.
- **Real-time deployment, `PREEMPT_RT`, safety case, incident response** — mod-111.
- **RLHF / DPO / PEFT recipes applied to IL heads** — `fine-tuning-engineer` peer track (level 30).
- **ML-platform internals (Kubernetes / Slurm / experiment tracker / model registry)** — `ai-infra-ml-platform-learning` peer.
- **Benchmark / statistical methodology** — `model-evaluation-engineer-learning` peer.
