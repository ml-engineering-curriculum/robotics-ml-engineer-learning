# Resources for mod-102-robot-kinematics-dynamics-control-foundations

Primary references by chapter. Where a link points to a specification, textbook, or library documentation, prefer the issuing body's canonical page. Where a link points to a paper, prefer the publisher or arXiv canonical URL.

## Primary textbooks

Core reading for the whole module:

- Kevin M. Lynch and Frank C. Park. [*Modern Robotics: Mechanics, Planning, and Control*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics). Cambridge University Press, 2017. Free online. **Chapters 6–13 are the primary reading for this module** (6 inverse kinematics, 7 kinematics of closed chains, 8 dynamics, 9 trajectory generation, 10 motion planning, 11 robot control, 12 robot control with interaction, 13 wheeled mobile robots).
- Bruno Siciliano, Lorenzo Sciavicco, Luigi Villani, Giuseppe Oriolo. [*Robotics: Modelling, Planning and Control*](https://link.springer.com/book/10.1007/978-1-84628-642-1). Springer, 2009. **Chapters 5–9 for depth on dynamics, motion control, and interaction control.**
- Richard Murray, Zexiang Li, Shankar Sastry. [*A Mathematical Introduction to Robotic Manipulation*](https://www.cds.caltech.edu/~murray/mlswiki/index.php/Main_Page). CRC Press, 1994. **Chapters 2–4 are the primary reading for the screw-theoretic and Lie-group derivations this module cites.**
- Roy Featherstone. [*Rigid Body Dynamics Algorithms*](https://link.springer.com/book/10.1007/978-1-4899-7560-7). Springer, 2008. The canonical reference for the spatial-algebra RNEA / CRBA / ABA implemented in Pinocchio, rbdl, Drake, and MuJoCo.

## Chapter 01 — Forward and inverse kinematics

- Lynch & Park chapters 4, 5, 6.
- Siciliano et al. chapters 2 and 3.
- Murray-Li-Sastry chapters 2 and 3.
- [Pinocchio documentation](https://stack-of-tasks.github.io/pinocchio/) — Stack-of-Tasks. Focus on the "Overview", "Algorithms", and "Spatial Algebra" pages, plus the floating-base tutorial.
- J. Carpentier, G. Saurel, G. Buondonno, J. Mirabel, F. Lamiraux, O. Stasse, N. Mansard. *The Pinocchio C++ library — a fast and flexible implementation of rigid body dynamics algorithms and their analytical derivatives*. SII 2019.
- P. Beeson, B. Ames. *TRAC-IK: An open-source library for improved solving of generic inverse kinematics*. Humanoids 2015. [GitHub](https://traclabs.com/projects/trac-ik/).
- P. Ruppel et al. *BIO-IK: A memetic evolutionary algorithm for generic multi-objective inverse kinematics*. [BioIK page](https://github.com/TAMS-Group/bio_ik).
- R. Diankov. *Automated construction of robotic manipulation programs*. PhD thesis, CMU, 2010. [IKFast](http://openrave.org/docs/latest_stable/openravepy/ikfast/) analytic-IK code generator.

## Chapter 02 — Rigid-body dynamics and the manipulator Jacobian

- Lynch & Park chapter 8; Siciliano chapter 7; Murray-Li-Sastry chapter 4; Featherstone *Rigid Body Dynamics Algorithms*.
- Pinocchio documentation's "Algorithms" page — `pinocchio::rnea`, `pinocchio::crba`, `pinocchio::aba`, `pinocchio::computeJointJacobians`, `pinocchio::getFrameJacobian`.
- J. Carpentier, N. Mansard. *Analytical derivatives of rigid body dynamics algorithms*. RSS 2018. The paper the Crocoddyl / Pinocchio differentiable-dynamics stack is built on.
- M. W. Spong, S. Hutchinson, M. Vidyasagar. *Robot Modeling and Control*. Wiley, 2020. Textbook-depth Newton-Euler + Lagrangian walkthroughs if you want a second angle on the derivations.

## Chapter 03 — Task-space and impedance control

- Lynch & Park chapter 11 (robot control) and chapter 12 (motion control with interaction).
- Siciliano et al. chapters 8 (motion control) and 9 (force control — impedance, admittance, hybrid).
- O. Khatib. *A unified approach for motion and force control of robot manipulators: The operational space formulation*. IEEE J. Robotics and Automation, 1987.
- N. Hogan. *Impedance control: An approach to manipulation (Parts I–III)*. ASME Journal of Dynamic Systems, Measurement, and Control, 1985.
- A. Albu-Schäffer, C. Ott, G. Hirzinger. *A unified passivity-based control framework for position, torque and impedance control of flexible joint robots*. International Journal of Robotics Research, 2007. The DLR / KUKA LBR impedance stack.
- C. Ott. *Cartesian impedance control of redundant and flexible-joint robots*. Springer Tracts in Advanced Robotics, 2008.
- B. Siciliano, L. Villani. *Robot Force Control*. Springer, 1999. Hybrid-control and admittance-control foundation.
- [`pink` — Stack-of-Tasks differential IK / task-space QP library](https://github.com/stephane-caron/pink).
- Franka Robotics documentation — Cartesian impedance mode; UR e-series documentation — force mode; KUKA LBR Sunrise documentation — impedance interface. (Vendor pages; current URLs vary by version.)

## Chapter 04 — Model predictive control

- Lynch & Park chapter 11.7 (LQR), chapter 9 (trajectory generation).
- J. Rawlings, D. Mayne, M. Diehl. [*Model Predictive Control: Theory, Computation, and Design* (2nd ed.)](https://sites.engineering.ucsb.edu/~jbraw/mpc/). Nob Hill, 2017. The canonical MPC text; free PDF on Rawlings' site.
- J. Andersson, J. Gillis, G. Horn, J. Rawlings, M. Diehl. *CasADi — A software framework for nonlinear optimization and optimal control*. Mathematical Programming Computation 11, 2019. [CasADi website](https://web.casadi.org/).
- C. Mastalli et al. *Crocoddyl: An efficient and versatile framework for multi-contact optimal control*. ICRA 2020. [Crocoddyl GitHub](https://github.com/loco-3d/crocoddyl).
- R. Grandia, F. Jenelten, S. Yang, F. Farshidian, M. Hutter. *Perceptive locomotion through nonlinear model predictive control*. IEEE Transactions on Robotics, 2023. [OCS2 project](https://leggedrobotics.github.io/ocs2/).
- M. Neunert et al. *Whole-body nonlinear model predictive control through contacts for quadrupeds*. IEEE Robotics and Automation Letters, 2018.
- G. Williams, A. Aldrich, E. Theodorou. *Model Predictive Path Integral Control: From Theory to Parallel Computation*. Journal of Guidance, Control, and Dynamics, 2017 (and the 2016 AIAA Guidance and Control paper). MPPI foundation.
- [`acados`](https://docs.acados.org/) — real-time MPC framework built on HPIPM and CasADi.
- G. Frison, M. Diehl. *HPIPM: a high-performance quadratic programming framework for model predictive control*. IFAC 2020.
- H. J. Ferreau, C. Kirches, A. Potschka, H. G. Bock, M. Diehl. *qpOASES: a parametric active-set algorithm for quadratic programming*. Mathematical Programming Computation 6, 2014.
- B. Stellato et al. *OSQP: An operator splitting solver for quadratic programs*. Mathematical Programming Computation 12, 2020. [OSQP](https://osqp.org/).
- A. Wächter, L. T. Biegler. *On the implementation of an interior-point filter line-search algorithm for large-scale nonlinear programming*. Mathematical Programming 106, 2006. [IPOPT](https://coin-or.github.io/Ipopt/).

## Chapter 05 — Whole-body QP for legged / humanoid

- L. Sentis, O. Khatib. *Synthesis of whole-body behaviours through hierarchical control of behavioural primitives*. International Journal of Humanoid Robotics 2(4), 2005.
- N. Mansard, F. Chaumette. *Task sequencing for high-level sensor-based control*. IEEE Transactions on Robotics 23(1), 2007.
- A. Escande, N. Mansard, P-B. Wieber. *Hierarchical quadratic programming: fast online humanoid-robot motion generation*. International Journal of Robotics Research 33(7), 2014.
- S. Feng, E. Whitman, X. Xinjilefu, C. G. Atkeson. *Optimization-based full-body control for the DARPA Robotics Challenge*. Journal of Field Robotics 32(2), 2015.
- S. Kuindersma, R. Deits, M. Fallon, A. Valenzuela, H. Dai, F. Permenter, T. Koolen, P. Marion, R. Tedrake. *Optimization-based locomotion planning, estimation, and control design for the Atlas humanoid robot*. Autonomous Robots 40, 2016.
- A. Del Prete, N. Mansard, O. E. Ramos, O. Stasse, F. Nori. *Implementing torque-control with high-ratio gear boxes and without joint-torque sensors*. International Journal of Humanoid Robotics 2016.
- T. Koolen, S. Bertrand, G. Thomas, T. de Boer, T. Wu, J. Smith, J. Englsberger, J. Pratt. *Design of a momentum-based control framework and application to the humanoid robot Atlas*. International Journal of Humanoid Robotics 2016.
- IIT [**OpenSoT**](https://github.com/ADVRHumanoids/OpenSoT) — stack-of-tasks library.
- LAAS [**TSID**](https://github.com/stack-of-tasks/tsid) — task-space inverse dynamics.
- ETH Zurich [**ControlToolbox**](https://github.com/ethz-adrl/control-toolbox) — optimal control library.
- INRIA [**proxQP**](https://simple-robotics.github.io/proxsuite/) — proximal QP solver optimised for robotics.

## Chapter 06 — Drake and MoveIt

- R. Tedrake and the Drake Development Team. [*Drake: Model-based design and verification for robotics*](https://drake.mit.edu). 2019-present. Documentation, tutorials, and GitHub.
- M. Elandt, E. Drumwright, M. Sherman, A. Ruina. *A pressure-field model for fast, robust approximation of net contact force and moment between nominally rigid objects*. IROS 2019.
- R. Tedrake. [*Robotic Manipulation: Perception, Planning, and Control*](https://manipulation.mit.edu/). MIT course notes with Drake examples; the companion to the chapter's Drake content.
- S. Chitta, I. Sucan, S. Cousins. *MoveIt!*. IEEE Robotics and Automation Magazine, 2012.
- [MoveIt 2 documentation](https://moveit.picknik.ai/) — tutorials, planning-pipeline configuration, Servo, Pilz Industrial Motion Planner.
- I. A. Sucan, M. Moll, L. E. Kavraki. *The Open Motion Planning Library*. IEEE Robotics and Automation Magazine 19(4), 2012. [OMPL](https://ompl.kavrakilab.org/).
- M. Zucker, N. Ratliff, A. D. Dragan, M. Pivtoraiko, M. Klingensmith, C. M. Dellin, J. A. Bagnell, S. S. Srinivasa. *CHOMP: Covariant Hamiltonian optimization for motion planning*. International Journal of Robotics Research 32(9-10), 2013.
- M. Kalakrishnan, S. Chitta, E. Theodorou, P. Pastor, S. Schaal. *STOMP: Stochastic trajectory optimization for motion planning*. ICRA 2011.
- [Pilz Industrial Motion Planner](https://moveit.picknik.ai/main/doc/examples/pilz_industrial_motion_planner/pilz_industrial_motion_planner.html) — MoveIt plugin for deterministic PTP / LIN / CIRC motion profiles.

### Simulator cross-references

- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) and [Isaac Lab](https://isaac-sim.github.io/IsaacLab/) — mod-104 and mod-105 depth.
- [MuJoCo](https://mujoco.org/) and [MuJoCo MJX](https://mujoco.readthedocs.io/en/stable/mjx.html).
- [Gazebo](https://gazebosim.org/).
- [PyBullet](https://pybullet.org/).
- [SAPIEN](https://sapien.ucsd.edu/) — the physics stack under ManiSkill.

## Chapter 07 — Hand-off to learned policies

- T. Johannink, S. Bahl, A. Nair, J. Luo, A. Kumar, M. Loskyll, J. A. Ojea, E. Solowjow, S. Levine. *Residual reinforcement learning for robot control*. ICRA 2019.
- T. Silver, K. R. Allen, J. Tenenbaum, L. P. Kaelbling. *Residual policy learning*. arXiv:1812.06298, 2018.
- H. Wang, Y. Tan, X. Pang, X. B. Peng. *DIAL-MPC: Diffusion-inspired annealing for legged-locomotion model-predictive control*. CoRL 2024.
- G. Williams, P. Drews, B. Goldfain, J. M. Rehg, E. A. Theodorou. *Information-theoretic MPC for model-based reinforcement learning*. ICRA 2017.
- T. Z. Zhao, V. Kumar, S. Levine, C. Finn. *Learning fine-grained bimanual manipulation with low-cost hardware* (ACT, ALOHA). RSS 2023. [ALOHA](https://tonyzhaozh.github.io/aloha/).
- C. Chi, S. Feng, Y. Du, Z. Xu, E. Cousineau, B. Burchfiel, S. Song. *Diffusion policy: visuomotor policy learning via action diffusion*. RSS 2023.
- T. Haarnoja et al. *Learning agile soccer skills for a bipedal robot with deep reinforcement learning*. Science Robotics, 2024.
- A. Kumar, Z. Fu, D. Pathak, J. Malik. *RMA: Rapid Motor Adaptation for legged robots*. RSS 2021. Mod-110 depth.
- G. Margolis, G.-H. Yang, K. Paigwar, T. Chen, P. Agrawal. *Walk these ways: tuning robot control for generalized locomotion*. CoRL 2022.
- P. Florence, C. Lynch, A. Zeng, O. A. Ramirez, A. Wahid, L. Downs, A. Wong, J. Lee, I. Mordatch, J. Tompson. *Implicit behavioral cloning*. CoRL 2021.
- S. Levine, C. Finn, T. Darrell, P. Abbeel. *End-to-end training of deep visuomotor policies*. JMLR 17, 2016. (Historical foundational paper for policy / controller co-design.)

## Reading lists the engineer monitors for this module

- [Robotics: Science and Systems (RSS)](https://roboticsproceedings.org/) — control, manipulation, locomotion sessions.
- [Conference on Robot Learning (CoRL)](https://proceedings.mlr.press/) — the current primary venue for hybrid control + learning.
- [IEEE Transactions on Robotics (T-RO)](https://www.ieee-ras.org/publications/t-ro) — journal-depth classical-controls papers that anchor the above conferences.
- [IEEE Robotics and Automation Letters (RA-L)](https://www.ieee-ras.org/publications/ra-l) — short-form control results, often paired with ICRA / IROS presentations.
- Stack-of-Tasks organisation on GitHub — Pinocchio, Crocoddyl, pink, proxQP, hpp-fcl, tsid. The code shadow of the control-literature above.

## Out-of-scope pointers (what mod-102 *does not* cover but references)

- Formal control-theory depth — Lyapunov stability, passivity proofs, control-barrier-function synthesis, robust control — belongs to the planned `robotics-controls-engineer` track. Canonical textbooks: H. K. Khalil, *Nonlinear Systems*; A. van der Schaft, *L2-gain and Passivity Techniques in Nonlinear Control*; A. D. Ames et al. on control-barrier functions.
- ROS 2 and real-time wrapping of the controllers above — mod-104 and mod-111.
- Sim-to-real transfer of the controllers above — mod-105.
- Hand-off with imitation learning / RL / VLAs in depth — mod-106, mod-107, mod-108.
- Deployment safety case for the composite stack — mod-111.
