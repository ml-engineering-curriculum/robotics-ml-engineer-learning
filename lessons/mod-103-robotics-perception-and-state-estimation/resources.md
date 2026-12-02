# Resources for mod-103-robotics-perception-and-state-estimation

Primary references by chapter. Where a link points to a specification, textbook, or library documentation, prefer the issuing body's canonical page. Where a link points to a paper, prefer the publisher or arXiv canonical URL.

## Primary textbooks

Core reading for the whole module:

- Sebastian Thrun, Wolfram Burgard, Dieter Fox. [*Probabilistic Robotics*](https://mitpress.mit.edu/9780262201629/probabilistic-robotics/). MIT Press, 2005. **Chapters 1–9 are the primary reading for this module** — chapters 1–4 (recursive estimation + Gaussian / non-parametric filters) for chapters 01–02 here, chapters 5–6 (motion + measurement models) for chapter 02, chapters 7–9 (localisation + mapping) for chapters 02–04.
- Timothy D. Barfoot. [*State Estimation for Robotics*](http://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser17.pdf). Cambridge University Press, 2017. **Chapters 2–4 and 7** for Lie-group estimation and the manifold-aware EKF / invariant-EKF depth. Free PDF on Barfoot's site.
- Frank Dellaert, Michael Kaess. *Factor Graphs for Robot Perception*. Foundations and Trends in Robotics 6(1-2), 2017. [publisher link](https://www.nowpublishers.com/article/Details/ROB-043) — the factor-graph data-structure reference that connects chapters 01, 03, and 04.
- Davide Scaramuzza, Friedrich Fraundorfer. *Visual odometry: part I and II* tutorials. IEEE Robotics & Automation Magazine 18(4) and 19(2), 2011/2012. Foundational VO vocabulary for chapter 03.
- Giorgio Grisetti, Rainer Kümmerle, Cyrill Stachniss, Wolfram Burgard. *A tutorial on graph-based SLAM*. IEEE Intelligent Transportation Systems Magazine 2(4), 2010. A clean short tutorial on the SLAM pose-graph backend used across chapters 03–04.

## Chapter 01 — Probabilistic robotics and the recursive Bayes filter

- Thrun, Burgard, Fox *Probabilistic Robotics* chapters 1–2 (introduction, recursive state estimation), chapter 4.1 (Bayes filter), chapter 5 (motion models — velocity 5.3, odometry 5.4), chapter 6 (measurement models — beam 6.3, likelihood-field 6.4, feature-based 6.6).
- Barfoot *State Estimation for Robotics* chapters 2–3 (probability refresher + recursive estimation).
- Dellaert, Kaess. *Factor Graphs for Robot Perception*. Foundations and Trends in Robotics 6:1-2, 2017.
- M. Kaess, H. Johannsson, R. Roberts, V. Ila, J. Leonard, F. Dellaert. *iSAM2: Incremental smoothing and mapping using the Bayes tree*. International Journal of Robotics Research 31(2), 2012.

## Chapter 02 — EKF, UKF, and particle filter at engineering depth

- Thrun et al. chapter 3 (Gaussian filters — KF 3.2, EKF 3.3, UKF 3.4, information filter 3.5), chapter 4 (nonparametric filters — histogram 4.1, particle filter 4.3), chapters 7–8 (localisation — Markov 7, Monte Carlo 8), chapter 9 (occupancy-grid mapping).
- Simon J. Julier, Jeffrey K. Uhlmann. *Unscented filtering and nonlinear estimation*. Proceedings of the IEEE 92(3), 2004.
- Rudolph van der Merwe. *Sigma-point Kalman filters for probabilistic inference in dynamic state-space models*. PhD thesis, OGI, 2004.
- Dieter Fox. *KLD-sampling: Adaptive particle filters*. NeurIPS 2001.
- Neil Gordon, D. J. Salmond, A. F. M. Smith. *Novel approach to nonlinear / non-Gaussian Bayesian state estimation*. IEE Proceedings-F 140(2), 1993. The bootstrap-filter paper.
- G. Kitagawa. *Monte Carlo filter and smoother for non-Gaussian nonlinear state-space models*. Journal of Computational and Graphical Statistics 5(1), 1996. Systematic resampling.
- Y. Bar-Shalom, X. Rong Li, T. Kirubarajan. *Estimation with Applications to Tracking and Navigation*. Wiley, 2001. Chapter 5 for NIS / NEES consistency tests.
- A. Barrau, S. Bonnabel. *The invariant extended Kalman filter as a stable observer*. IEEE Transactions on Automatic Control 62(4), 2017. The Lie-group EKF for floating-base robots.
- Kaess et al. *iSAM2* and the GTSAM website — [gtsam.org](https://gtsam.org/).
- Tom Moore et al. [`robot_localization`](https://github.com/cra-ros-pkg/robot_localization) — ROS 2 EKF / UKF node.
- Michel Hidalgo, David Lu!!, Dirk Thomas et al. [`nav2_amcl`](https://docs.nav2.org/configuration/packages/configuring-amcl.html) — Adaptive Monte Carlo Localisation.
- PX4 Autopilot. [`ecl/EKF` documentation](https://docs.px4.io/main/en/advanced_config/tuning_the_ecl_ekf.html). The EKF2 reference for drones.
- OpenVINS. P. Geneva, K. Eckenhoff, W. Lee, Y. Yang, G. Huang. *OpenVINS: A Research Platform for Visual-Inertial Estimation*. ICRA 2020. [OpenVINS GitHub](https://github.com/rpng/open_vins) — the MSCKF-family filter reference.

## Chapter 03 — Visual-inertial odometry and metric-semantic SLAM

- Campos, Elvira, Gómez Rodríguez, Montiel, Tardós. *ORB-SLAM3: An accurate open-source library for visual, visual-inertial and multi-map SLAM*. IEEE T-RO 37(6), 2021. [paper + code](https://github.com/UZ-SLAMLab/ORB_SLAM3).
- Mur-Artal, Montiel, Tardós. *ORB-SLAM: a versatile and accurate monocular SLAM system*. IEEE T-RO 31(5), 2015.
- Mur-Artal, Tardós. *Visual-Inertial Monocular SLAM with Map Reuse*. IEEE RA-L 2017.
- Forster, Carlone, Dellaert, Scaramuzza. *On-Manifold Preintegration for Real-Time Visual-Inertial Odometry*. IEEE T-RO 2017 (full) and RSS 2015 (short).
- Rosinol, Abate, Chang, Carlone. *Kimera: an open-source library for real-time metric-semantic localization and mapping*. ICRA 2020 and IJRR 2021. [Kimera organisation](https://github.com/MIT-SPARK).
- Hughes, Chang, Carlone. *Hydra: A real-time spatial perception system for 3D scene graph construction and optimization*. RSS 2022.
- Hughes, Strader, Chang, Carlone. *Foundations of spatial perception for robotics: Hierarchical representations and real-time systems*. International Journal of Robotics Research, 2024. The current Hydra reference paper.
- Rosinol et al. *Kimera-Multi: Robust, distributed, dense metric-semantic SLAM for multi-robot systems*. IEEE Transactions on Robotics 38(4), 2022.
- Qin, Li, Shen. *VINS-Mono: A robust and versatile monocular visual-inertial state estimator*. IEEE T-RO 34(4), 2018. [VINS-Fusion](https://github.com/HKUST-Aerial-Robotics/VINS-Fusion).
- Leutenegger, Lynen, Bosse, Siegwart, Furgale. *Keyframe-based visual-inertial odometry using nonlinear optimization*. International Journal of Robotics Research 34(3), 2015. The OKVIS lineage.
- Teed, Deng. *DROID-SLAM: Deep visual SLAM for monocular, stereo, and RGB-D cameras*. NeurIPS 2021.
- Engel, Koltun, Cremers. *Direct Sparse Odometry*. IEEE T-PAMI 40(3), 2018.
- Pizzoli, Forster, Scaramuzza. *REMODE: Probabilistic, Monocular Dense Reconstruction in Real Time*. ICRA 2014.
- Paul Furgale et al. [Kalibr](https://github.com/ethz-asl/kalibr) — calibration toolbox for camera-IMU and multi-camera-IMU.

## Chapter 04 — 2-D and 3-D LiDAR SLAM — Cartographer and RTAB-Map

- Wolfgang Hess, Damon Kohler, Holger Rapp, Daniel Andor. *Real-Time Loop Closure in 2D LIDAR SLAM*. ICRA 2016. [Cartographer GitHub](https://github.com/cartographer-project/cartographer); for ROS 2 current support see the community-maintained `cartographer_ros2` forks.
- Mathieu Labbé, François Michaud. *RTAB-Map as an open-source lidar and visual simultaneous localization and mapping library for large-scale and long-term online operation*. Journal of Field Robotics 36(2), 2019. [RTAB-Map website](http://introlab.github.io/rtabmap/).
- Mathieu Labbé, François Michaud. *Appearance-Based Loop Closure Detection for Online Large-Scale and Long-Term Operation*. IEEE T-RO 29(3), 2013.
- Ji Zhang, Sanjiv Singh. *LOAM: Lidar odometry and mapping in real-time*. RSS 2014.
- Tixiao Shan, Brendan Englot. *LeGO-LOAM: Lightweight and ground-optimized lidar odometry and mapping on variable terrain*. IROS 2018.
- Tixiao Shan, Brendan Englot, Drew Meyers, Wei Wang, Carlo Ratti, Daniela Rus. *LIO-SAM: Tightly-coupled Lidar Inertial Odometry via Smoothing and Mapping*. IROS 2020. [LIO-SAM GitHub](https://github.com/TixiaoShan/LIO-SAM).
- Wei Xu, Yixi Cai, Dongjiao He, Jiarong Lin, Fu Zhang. *FAST-LIO2: Fast Direct LiDAR-inertial Odometry*. IEEE T-RO 38(4), 2022. [FAST-LIO GitHub](https://github.com/hku-mars/FAST_LIO).
- Peter Biber, Wolfgang Straßer. *The Normal Distributions Transform: A new approach to laser scan matching*. IROS 2003.
- Aleksandr Segal, Dirk Hähnel, Sebastian Thrun. *Generalized-ICP*. RSS 2009.
- Edwin B. Olson. *Real-time correlative scan matching*. ICRA 2009.
- Kenji Koide, Jun Miura, Emanuele Menegatti. *A portable 3D LIDAR-based SLAM system for pedestrian trajectory extraction*. Advanced Robotics 33(23), 2019 (HDL Graph SLAM).
- G. Kim, A. Kim. *Scan Context: Egocentric spatial descriptor for place recognition within 3D point cloud map*. IROS 2018.
- Nav2 project. [*Navigation2*](https://docs.nav2.org/) — the downstream navigation stack the Cartographer / AMCL map feeds.
- Kenji Koide. [`direct_visual_lidar_calibration`](https://github.com/koide3/direct_visual_lidar_calibration). AIST, 2023.

## Chapter 05 — Multi-modal sensor fusion — calibration, time sync, and latency

- Paul Furgale, Joern Rehder, Roland Siegwart. *Unified temporal and spatial calibration for multi-sensor systems*. IROS 2013.
- Joern Rehder, Janosch Nikolic, Thomas Schneider, Timo Hinzmann, Roland Siegwart. *Extending Kalibr: calibrating the extrinsics of multiple IMUs and of individual axes*. ICRA 2016.
- J. Maye, P. Furgale, R. Siegwart. *Self-supervised calibration for robotic systems*. IV 2013.
- IEEE 1588-2019 — *Standard for a Precision Clock Synchronization Protocol (PTP)*. [standards.ieee.org](https://standards.ieee.org/standard/1588-2019.html).
- Open Robotics. [*ROS 2 Clock & Time* concept docs](https://docs.ros.org/en/humble/Concepts/About-ROS-2-Clock-Topics.html) and [*About QoS* docs](https://docs.ros.org/en/humble/Concepts/About-Quality-of-Service-Settings.html).
- Dave Gerth et al. *Robot Operating System 2: Design, Architecture, and Uses In The Wild*. Science Robotics 7, 2022.
- IEEE Std 647-2006 — *Standard specification format guide and test procedure for single-axis laser gyros*, and the IEEE 528-2001 inertial-sensor terminology standard. Allan-variance analysis context.
- Jim Ferris, Alex Williams et al. [`allan_variance_ros`](https://github.com/ori-drs/allan_variance_ros). Oxford Dynamic Robot Systems Group.
- OpenRobotics. [`robot_localization` documentation](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html) — Tom Moore's EKF / UKF ROS node.
- Omari, Blösch, Gohl, Siegwart. *Dense visual-inertial navigation system for mobile robots*. ICRA 2015.
- Lambert, Rose, Barfoot. *Performance analysis of a loosely-coupled GNSS-INS system*. GPS Solutions 23(3), 2019.
- Linux Foundation [`linuxptp` project](http://linuxptp.sourceforge.net/) — `ptp4l`, `phc2sys`, `pmc`.

## Chapter 06 — Consuming the deep CV perception contract

- Alexander Kirillov, Eric Mintun, Nikhila Ravi, et al. *Segment Anything*. ICCV 2023. [SAM project](https://segment-anything.com/).
- Nikhila Ravi, Valentin Gabeur, Yuan-Ting Hu, et al. *SAM 2: Segment Anything in Images and Videos*. Meta FAIR technical report, 2024. [SAM 2 project](https://ai.meta.com/sam2/).
- Shilong Liu, Zhaoyang Zeng, Tianhe Ren, et al. *Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection*. ECCV 2024.
- Matthias Minderer, Alexey Gritsenko, Neil Houlsby. *OWL-ViT / OWLv2: Scaling Open-Vocabulary Object Detection*. NeurIPS 2023.
- Nicolai Wojke, Alex Bewley, Dietrich Paulus. *Simple online and realtime tracking with a deep association metric*. ICIP 2017 (Deep-SORT).
- Yifu Zhang, Peize Sun, Yi Jiang, et al. *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*. ECCV 2022.
- Nir Aharon, Roy Orfaig, Ben-Zion Bobrovsky. *BoT-SORT: Robust Associations Multi-Pedestrian Tracking*. arXiv:2206.14651, 2022.
- Martin Sundermeyer, Arsalan Mousavian, Rudolph Triebel, Dieter Fox. *Contact-GraspNet: Efficient 6-DoF Grasp Generation in Cluttered Scenes*. ICRA 2021.
- Hao-Shu Fang, Chenxi Wang, Minghao Gou, Cewu Lu. *AnyGrasp: Robust and Efficient Grasp Perception in Spatial and Temporal Domains*. IEEE T-RO 39(5), 2023.
- Bowen Wen, Wei Yang, Jan Kautz, Stan Birchfield. *FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects*. CVPR 2024.
- Rosinol et al. (Hydra / Kimera-DSG — see chapter 03 above).
- ROS 2 [`vision_msgs`](https://github.com/ros-perception/vision_msgs).
- [`foxglove_msgs`](https://github.com/foxglove/ros_foxglove_msgs) — scene-entity / annotation messages.

## Chapter 07 — The perception + state-estimation output contract

- Tony Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning fine-grained bimanual manipulation with low-cost hardware* (ACT, ALOHA). RSS 2023. [ALOHA](https://tonyzhaozh.github.io/aloha/).
- Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song. *Diffusion Policy: Visuomotor policy learning via action diffusion*. RSS 2023.
- Octo Model Team. *Octo: An Open-Source Generalist Robot Policy*. RSS 2024. [Octo project](https://octo-models.github.io/).
- Brohan et al. (RT-2) / Open X-Embodiment Collaboration. *Open X-Embodiment: Robotic Learning Datasets and RT-X Models*. ICRA 2024.
- Physical Intelligence. *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024 technical report ([Physical Intelligence publications](https://www.physicalintelligence.company/)).
- Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, et al. *OpenVLA: An Open-Source Vision-Language-Action Model*. CoRL 2024.
- Chelsea Finn, Sergey Levine, Pieter Abbeel. *A reduction of imitation learning and structured prediction to no-regret online learning* (DAgger). AISTATS 2011.
- ROS 2 [`control_msgs`](https://github.com/ros-controls/control_msgs) and [`nav2_msgs`](https://github.com/ros-planning/navigation2).
- Gymnasium Robotics API, Open-source RL benchmark conventions. [Gymnasium Robotics](https://robotics.farama.org/).

## Reading lists the engineer monitors for this module

- [Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/) — perception, SLAM, state-estimation, sensor-fusion sessions.
- [Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/) — perception + policy integration.
- [IEEE Transactions on Robotics (T-RO)](https://www.ieee-ras.org/publications/t-ro) — the journal of record for SLAM / VIO depth.
- [IEEE Robotics and Automation Letters (RA-L)](https://www.ieee-ras.org/publications/ra-l) — short-form results, often paired with ICRA / IROS.
- [MIT-SPARK on GitHub](https://github.com/MIT-SPARK) — the Carlone group — Kimera, Hydra, Kimera-Multi, and friends.
- [Stack-of-Tasks organisation](https://github.com/stack-of-tasks) — Pinocchio, pink, hpp-fcl, IK / dynamics libraries this track reuses.
- [HKU-MARS](https://github.com/hku-mars) — FAST-LIO, Point-LIO, and the 3-D LiDAR-inertial lineage.
- [ETH ASL](https://asl.ethz.ch/) and [ETH Robotic Systems Lab (RSL)](https://rsl.ethz.ch/) — Kalibr, Allan-variance tooling, open-source estimators.

## Out-of-scope pointers (what mod-103 *does not* cover but references)

- Deep CV depth — detector / segmentor / tracker / VLM training, SAM 2 architecture internals, and 6-DoF grasp-network training — belongs to the `computer-vision-engineer` peer track.
- Formal control-theory analyses of perception-in-the-loop controllers — Lyapunov / passivity / control-barrier-function proofs on the composite system — belong to the planned `robotics-controls-engineer` track.
- ROS 2 + real-time middleware wrapping of the perception stack — mod-104.
- Sim-to-real transfer of the perception stack — mod-105.
- Imitation learning / RL / VLA depth consuming the output contract — mod-106, mod-107, mod-108.
- Deployment, monitoring, and safety case for the composite stack — mod-111.
