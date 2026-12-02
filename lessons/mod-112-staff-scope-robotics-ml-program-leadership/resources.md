# Resources for mod-112-staff-scope-robotics-ml-program-leadership

Primary references by chapter. Where a link is to a standard or regulation, prefer the issuing body's canonical page over a mirror. For evolving regulatory texts — the EU AI Act and EU Machinery Regulation 2023/1230 — always verify the current consolidated text at EUR-Lex before citing in a binding artefact; this module's chapters flag such citations with `<!-- needs-research -->` where the specific article / clause numbering may have shifted between proposal and adoption.

## Paper venues and reading-cadence feeds (chapter 03; mod-101 chapter 05)

Open proceedings and submission venues:

- [Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/) — single-track robotics-systems conference; open proceedings.
- [Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/) — PMLR proceedings; current volume rotates annually.
- [IEEE International Conference on Robotics and Automation (ICRA)](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/icra) — IEEE Xplore.
- [IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/iros) — IEEE Xplore.
- [Neural Information Processing Systems (NeurIPS)](https://proceedings.neurips.cc/) — open proceedings.
- [International Conference on Learning Representations (ICLR)](https://openreview.net/group?id=ICLR.cc) — OpenReview.
- [International Conference on Machine Learning (ICML)](https://proceedings.mlr.press/) — PMLR proceedings.
- [AAAI](https://aaai.org/) and [IJCAI](https://www.ijcai.org/) — planning-adjacent classical-AI venues.

Vertical-specific venues (optional rotation):

- [IEEE RAS *Humanoids*](https://www.ieee-ras.org/conferences-workshops/financially-co-sponsored/humanoids).
- [International Symposium on Medical Robotics (ISMR)](https://ismr.gatech.edu/).
- [Field and Service Robotics (FSR)](https://www.cmu.edu/fsr/) proceedings via Springer SPAR series.
- [IEEE Conference on Automation Science and Engineering (CASE)](https://www.ieee-ras.org/conferences-workshops/fully-sponsored/case).

arXiv surfaces:

- [arXiv `cs.RO`](https://arxiv.org/list/cs.RO/recent) — robotics listings.
- [arXiv `cs.LG`](https://arxiv.org/list/cs.LG/recent) — machine learning.
- [arXiv `cs.AI`](https://arxiv.org/list/cs.AI/recent) — AI.
- [arXiv `cs.CV`](https://arxiv.org/list/cs.CV/recent) — computer vision (for the CV-peer joint-forum pattern).

Lab blogs the role tracks (chapter 03):

- [Google DeepMind](https://deepmind.google/discover/blog/) and [Google Research](https://research.google/blog/).
- [NVIDIA Research](https://research.nvidia.com/) and [NVIDIA Developer](https://developer.nvidia.com/blog/).
- [Physical Intelligence](https://www.physicalintelligence.company/blog).
- [Toyota Research Institute](https://www.tri.global/news).
- [OpenAI](https://openai.com/blog) and [Meta FAIR](https://ai.meta.com/research/).
- [Berkeley BAIR](https://bair.berkeley.edu/blog/), [Stanford SAIL](https://ai.stanford.edu/blog/), [CMU Robotics Institute](https://www.ri.cmu.edu/).

## Open-source releases monitored (chapter 02 axis landscape; chapter 03 feeds)

Robot foundation models and VLAs:

- [Open X-Embodiment](https://robotics-transformer-x.github.io/) and the RT-X paper.
- [OpenVLA](https://openvla.github.io/) — open-weights VLA on Open X-Embodiment.
- [Octo](https://octo-models.github.io/) — generalist robot policy; CoRL 2024.
- [Physical Intelligence π₀](https://www.physicalintelligence.company/blog/pi0) — flow-matching VLA.
- [NVIDIA Isaac GR00T N1](https://developer.nvidia.com/isaac/gr00t) — humanoid foundation model.

Simulation platforms (chapter 02 axis 2):

- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) and [Isaac Lab](https://isaac-sim.github.io/IsaacLab/).
- [MuJoCo](https://mujoco.org/) and [MuJoCo MJX](https://mujoco.readthedocs.io/en/stable/mjx.html).
- [Gazebo](https://gazebosim.org/).
- [Drake](https://drake.mit.edu/).

Teleoperation rigs (chapter 02 axis 3):

- [ALOHA / Mobile ALOHA / ALOHA Unleashed](https://tonyzhaozh.github.io/aloha/).
- [Universal Manipulation Interface (UMI)](https://umi-gripper.github.io/).

Imitation-learning libraries and open demonstration datasets (chapter 02 axis 4):

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot).
- [Open X-Embodiment](https://robotics-transformer-x.github.io/).
- [DROID](https://droid-dataset.github.io/).
- [BridgeData V2](https://rail-berkeley.github.io/bridgedata/).

## Experiment tracking and model-registry platforms (chapter 05)

- [Weights & Biases (W&B)](https://docs.wandb.ai/) — Artifacts, Model Registry, Reports; the W&B Python client API docs.
- [MLflow](https://mlflow.org/docs/latest/index.html) — Models, Model Registry, Tracking Server; the MLflow Python client API docs.
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) — Mitchell et al., FAT* 2019 — the community-reference model-card schema the register's model-card column extends (chapter 05; mod-111 chapter 11).
- [Hugging Face Model Card metadata specification](https://huggingface.co/docs/hub/model-cards) — a working cross-platform baseline a robotics register can extend.

## Horizontal AI-risk frameworks (chapter 05; mod-111 chapter 11)

- [NIST AI Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework) — the GOVERN / MAP / MEASURE / MANAGE backbone the chapter-05 register sits inside.
- [NIST AI 100-2 — Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations](https://csrc.nist.gov/pubs/ai/100/2/e2023/final) — the authoritative adversarial-ML taxonomy.
- [MITRE ATLAS — Adversarial Threat Landscape for AI Systems](https://atlas.mitre.org/) — ML-system attack case-studies and tactics / techniques catalogue.

## EU regulatory surface (chapter 05)

Verify the current consolidated text at EUR-Lex before any binding citation; the AI Act in particular phases in over multiple deadlines after entry into force.

- [Regulation (EU) 2024/1689 — Artificial Intelligence Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — the AI Act, including Annex III (high-risk AI use cases) and the Annex-I harmonisation-legislation route for safety-component AI.
- [Regulation (EU) 2023/1230 — Machinery Regulation](https://eur-lex.europa.eu/eli/reg/2023/1230/oj) — replaces the Machinery Directive 2006/42/EC; brings AI-driven safety-related control components under the MR's conformity-assessment umbrella.
- [EUR-Lex AI Act consolidated-text landing page](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689) — the authoritative current text.
- [EUR-Lex Machinery Regulation consolidated-text landing page](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32023R1230) — the authoritative current text.

## Per-vertical regulatory anchors (mod-111; chapter 04 regulator brief; chapter 05 register classifications)

Industrial + mobile (chapter 05 rows for industrial and warehouse fleets):

- [ISO 10218-1:2011](https://www.iso.org/standard/51330.html) and [ISO 10218-2:2011](https://www.iso.org/standard/41571.html) — safety of industrial robots. (Revisions underway; verify current edition.)
- [ISO/TS 15066:2016](https://www.iso.org/standard/62996.html) — collaborative robots.
- [ANSI/RIA R15.06 and R15.08](https://www.automate.org/) — US adoption and industrial-mobile-robot standard.

Personal-care / humanoid-in-consumer:

- [ISO 13482:2014](https://www.iso.org/standard/53820.html) — personal-care robots.

Programmable-safety horizontal (both industrial and humanoid):

- [ISO 13849](https://www.iso.org/standard/69883.html) — safety-related parts of control systems.
- [ISO 13850](https://www.iso.org/standard/59970.html) — emergency-stop function.
- [IEC 61508](https://www.iec.ch/functionalsafety) — functional safety of E/E/PE safety-related systems.
- [IEC 62443](https://www.iec.ch/cyber-security) — industrial cybersecurity.

Low-speed AV / AV:

- [ISO 22737:2021](https://www.iso.org/standard/73772.html) — low-speed automated driving systems.
- [ISO 21448:2022](https://www.iso.org/standard/77490.html) — Safety Of The Intended Functionality (SOTIF).
- [ISO 26262](https://www.iso.org/standard/68383.html) — road vehicles functional safety.

Surgical robotics:

- [FDA Robotically-Assisted Surgical Devices](https://www.fda.gov/medical-devices/surgery-devices/robotically-assisted-surgical-devices) — RASD device-information page.
- [FDA AI/ML Software as a Medical Device action plan and PCCP guidance](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-software-medical-device).
- [IEC 62304](https://www.iec.ch/) — medical-device software lifecycle processes.

## Program-leadership references (chapters 01, 06, 07)

Primary engineering-career-ladder references in the public record (consult for comparative perspective; chapter 06 authors the robotics-specific rubric):

- [Will Larson, *An Elegant Puzzle: Systems of Engineering Management*](https://lethain.com/elegant-puzzle/) — the engineering-manager peer's primary reference.
- [Camille Fournier, *The Manager's Path*](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) — the manager-track path chapter 07 cites.
- [Rands in Repose (Michael Lopp), *Managing Humans* / *The Art of Leadership*](https://randsinrepose.com/) — operational engineering-management essays.
- [Google re:Work](https://rework.withgoogle.com/) — Google's open rubrics and research on team effectiveness; useful as a cross-industry reference point when authoring the chapter-06 rubric.
- [progression.fyi](https://progression.fyi/) — a public collection of engineering career-ladders from multiple companies; useful for comparative shape in chapter 06.

Published career-ladder notes relevant to staff-altitude framing:

- [Will Larson, "Staff Engineer" materials](https://staffeng.com/) — the public-record reference for the staff-engineer role.
- [Charity Majors on the Engineer/Manager Pendulum](https://charity.wtf/2017/05/11/the-engineer-manager-pendulum/) — relevant to the chapter-07 boundary to the engineering-manager peer.

## Peer tracks the module names

- [`computer-vision-engineer-learning`](../../../computer-vision-engineer-learning) (peer, level 40) — chapter 02 axis 1 visual-encoder joint call; chapter 03 joint-forum pattern.
- [`staff-ml-engineer-learning`](../../../staff-ml-engineer-learning) (peer, level 40) — chapter 07 sideways boundary; the generalist-ladder counterpart.
- [`senior-agentic-ai-engineer-learning`](../../../senior-agentic-ai-engineer-learning) (peer, level 40) — chapter 03 joint-forum pattern; chapter 02 roadmap interlock at the planner-over-VLA boundary.
- [`ai-infra-team-lead-learning`](../../../ai-infra-team-lead-learning) (peer, level 40) — chapter 06 paired promotion-case authoring; chapter 07 engineering-manager boundary.
- [`principal-ml-engineer-learning`](../../../principal-ml-engineer-learning) (level 50) — chapter 07 up boundary; industry-wide direction + board-level framing.
- [`training-pipeline-engineer-learning`](../../../training-pipeline-engineer-learning) (peer, level 25) — chapter 02 peer-dependency.
- [`fine-tuning-engineer-learning`](../../../fine-tuning-engineer-learning) (peer, level 30) — chapter 02 peer-dependency.
- [`model-evaluation-engineer-learning`](../../../model-evaluation-engineer-learning) (peer, level 30) — chapter 02 peer-dependency.
- [`ai-eval-engineer-learning`](../../../ai-eval-engineer-learning) (peer, level 30) — chapter 02 peer-dependency.
- [`nlp-engineer-learning`](../../../nlp-engineer-learning) (peer, level 30) — chapter 02 peer-dependency.
- [`ai-infra-performance-learning`](../../../ai-infra-performance-learning) (peer, level 30) — mod-111 chapter 12 hand-off; chapter 04 infra brief peer boundary.
- [`ai-infra-mlops-learning`](../../../ai-infra-mlops-learning) (peer, level 25) and [`ai-infra-ml-platform-learning`](../../../ai-infra-ml-platform-learning) (peer, level 30) — chapter 04 infra brief peer boundary.
- [`ai-risk-engineer-learning`](../../../ai-risk-engineer-learning) (peer, level 25) — chapter 05 risk contract.
- [`ai-infra-security-learning`](../../../ai-infra-security-learning) (peer, level 35) — chapter 05 risk contract; IEC 62443 slice (mod-111 chapter 10).

## Cross-references into the track

- [mod-101 chapter 01 — Role positioning on the level ladder](../mod-101-robotics-ml-role-and-embodied-ai-stack/01-role-positioning-on-the-level-ladder.md) — individual deferral contract this module scales up.
- [mod-101 chapter 05 — Paper-reading cadence at staff altitude](../mod-101-robotics-ml-role-and-embodied-ai-stack/05-paper-reading-cadence-at-staff-altitude.md) — individual paper obligation chapter 03 operationalises as a program.
- [mod-108 — Robot Foundation Models and VLA](../mod-108-robot-foundation-models-and-vla/) — chapter 02 axis 1 technical depth.
- [mod-105 — Sim-to-real + synthetic data](../mod-105-sim-to-real-and-synthetic-data-programs/) — chapter 02 axis 2 and axis 4 technical depth.
- [mod-106 — Imitation learning + demonstration programs](../mod-106-imitation-learning-and-demonstration-programs/) — chapter 02 axis 3 and axis 4 technical depth.
- [mod-111 chapter 11 — Packaging the safety case](../mod-111-deployment-and-robot-safety-engineering/11-packaging-the-safety-case.md) — chapter 05's register columns and the model-card schema it extends.
- [mod-111 chapters 06-10 — Per-vertical safety cases](../mod-111-deployment-and-robot-safety-engineering/) — chapter 04 regulator brief + chapter 05 register's standards-in-scope column.
- [`CURRICULUM.md`](../../CURRICULUM.md) and [`PREREQUISITES.md`](../../PREREQUISITES.md) — the ownership rule and the lower-level-track deferrals the chapter-02 peer-dependency section, chapter-06 D5 rubric dimension, and chapter-07 boundary citations draw from.
