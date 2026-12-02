# Dexterous Manipulation — In-Hand Reorientation and Tool Use

## Motivation

Grasping (chapter 02) and pick-and-place (chapter 03) treat the gripper as a one-DoF binary (open / closed). **Dexterous manipulation** replaces that gripper with a **multi-fingered hand** — Shadow Dexterous Hand (24 DoF), Allegro (16 DoF), LEAP (16 DoF, open-source), Inspire RH8DR, and the humanoid-platform hands on Figure, Optimus, GR00T, and Digit. The problem shape changes: contact is multi-point, in-hand, often simultaneous with motion; the action space is 16–24 joint-torque dimensions at 100–1000 Hz; and the relevant task families — in-hand cube reorientation, tool grasp + use (screwdriver, wrench, knife), small-parts assembly — look nothing like the pick-and-place shapes chapters 02 and 03 cover.

The 2017–2026 literature settled on three recipe families: **RL on massively-parallel simulation** (OpenAI Dactyl, 2018; subsequent in-hand reorientation work from Berkeley / Columbia / Shadow Robot; NVIDIA's humanoid-hand releases), **large-demo-budget imitation learning** (ALOHA Unleashed style, extended with dexterous teleop interfaces), and **hybrid IL + RL** (BC warm-start → residual RL, or RL in sim → IL on real demos for sim-to-real correction). Tool use adds one wrinkle: the tool is not the end-effector; the tool's tip is. The policy has to reason about grasped-object affordances, which is a sub-problem the standalone grasp planner does not handle.

This chapter walks each recipe family at engineer depth, defends the IL / RL / hybrid choice per sub-task of dexterous manipulation, scopes what multi-fingered-hand hardware and sensing the module uses without re-engineering (hardware peer owns deep sensor engineering), and writes the "when to use an RL recipe from mod-107 vs an IL recipe from mod-106" rule for this task family.

## Learning objectives

- Define **dexterous manipulation** and its three sub-task families — **in-hand reorientation**, **in-hand repositioning / pinch grasping**, **tool use** (with a tool held in the hand).
- Walk the **three recipe families** — RL on parallel sim, large-demo IL, hybrid — and name the production reference in each.
- Defend the **per-sub-task choice** — in-hand reorientation = RL-first; tool use = IL-first; pinch grasping = hybrid — at a design review.
- State the **four hardware hand platforms** (Shadow, Allegro, LEAP, Inspire) and the **dexterous-hand sim platforms** (IsaacLab + IsaacGym, Mujoco + MJX, Drake) the recipes train on.
- State the **sim-to-real gap for dexterous tasks** and the generalisation-gap number to expect (chapter 07 reports it).
- Scope the **hardware-engineering boundary** — tendon routing, miniature sensors, actuator thermals are not this module's responsibility.

## Reading pointers

### In-hand reorientation (RL-first)

- OpenAI, Marcin Andrychowicz et al. *Learning Dexterous In-Hand Manipulation*. IJRR 2020 / arXiv 2018. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177). The Dactyl paper.
- OpenAI, Ilge Akkaya et al. *Solving Rubik's Cube with a Robot Hand*. 2019. [arXiv:1910.07113](https://arxiv.org/abs/1910.07113). Dactyl's successor; ADR (automatic domain randomisation) origin paper.
- Tao Chen, Jie Xu, Pulkit Agrawal. *A System for General In-Hand Object Re-Orientation*. CoRL 2021. [arXiv:2111.03043](https://arxiv.org/abs/2111.03043).
- Haozhi Qi, Ashish Kumar, Roberto Calandra, Yi Ma, Jitendra Malik. *In-Hand Object Rotation via Rapid Motor Adaptation*. CoRL 2022. [arXiv:2210.04887](https://arxiv.org/abs/2210.04887).
- Haozhi Qi, Brent Yi, Sudharshan Suresh, Mike Lambeta, Yi Ma, Roberto Calandra, Jitendra Malik. *General In-Hand Object Rotation with Vision and Touch*. CoRL 2023. [arXiv:2309.09979](https://arxiv.org/abs/2309.09979). Adds tactile input.

### Dexterous imitation learning

- Priyam Parashar, Jesse Zhang, Jiashun Wang, et al. *DexArt: Benchmarking Generalizable Dexterous Manipulation with Articulated Objects*. CVPR 2023. [arXiv:2305.05706](https://arxiv.org/abs/2305.05706).
- Ankur Handa, Karl Van Wyk, Wei Yang, et al. *DexPilot: Vision Based Teleoperation of Dexterous Robotic Hand-Arm System*. ICRA 2020. [arXiv:1910.03135](https://arxiv.org/abs/1910.03135). The hand-tracking teleop pipeline.
- Yuzhe Qin et al. *AnyTeleop: A General Vision-Based Dexterous Robot Arm-Hand Teleoperation System*. RSS 2023. [arXiv:2307.04577](https://arxiv.org/abs/2307.04577). Open-source dexterous teleop.
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126). The scaled-IL recipe (bimanual; dexterous grippers).

### Tool use

- Mohit Shridhar, Alessandro Maria Meddina, et al. (tool-use extensions of CLIPort and PerAct) — see chapter 03 references.
- Google DeepMind. *RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control*. 2023. [arXiv:2307.15818](https://arxiv.org/abs/2307.15818). The famous "pick up the extinct animal" example: tool-use-adjacent semantic generalisation.
- Jianlan Luo et al. *Serl: A Software Suite for Sample-Efficient Robotic Reinforcement Learning* and the *HIL-SERL* extension (human-in-the-loop residual RL) are the hybrid references.

### Hands and simulators

- Shadow Robot. *Dexterous Hand* documentation. [shadowrobot.com](https://www.shadowrobot.com/dexterous-hand-series/).
- WonikRobotics. *Allegro Hand* documentation.
- Kenneth Shaw, Ananye Agarwal, Deepak Pathak. *LEAP Hand*. RSS 2023. [arXiv:2309.06440](https://arxiv.org/abs/2309.06440). Open-source anthropomorphic hand.
- NVIDIA. *Isaac Lab* (and the deprecated *Isaac Gym*). [isaac-sim.github.io/IsaacLab](https://isaac-sim.github.io/IsaacLab/).
- DeepMind. *MuJoCo* and *MJX*. [mujoco.org](https://mujoco.org/).

## The three dexterous sub-task families

### In-hand reorientation

Rotate / re-pose an object held in the hand without dropping it. Benchmark: OpenAI Dactyl's cube + alphabet-block; the research literature's standard dexterous RL benchmark.

- **Why it is hard**: continuous contact-breaking and -making; the object's pose is partially observed; the hand's finger-contact pattern changes mid-motion.
- **Why RL wins**: the reward is simple ("object reaches target orientation without being dropped"); exploration via random finger motions produces useful credit.
- **Why IL loses**: human teleop of 16-24-DoF hands is awkward; demo quality is low relative to RL's self-exploration.

### In-hand repositioning / pinch grasping

Pinch a small object (screw, button, washer) between fingertips; reposition it within the grip for the next operation (e.g., insert into a hole).

- **Why it is intermediate**: reward is harder to specify ("the screw is in the right pinch pose") but demos are feasible (humans can teach via hand-tracking teleop).
- **Why hybrid works**: IL warm-start on 100–500 demos; residual RL to clean up the sim-to-real pose gap.

### Tool use

Grasp a tool (screwdriver, wrench, knife, brush); use it (turn a screw, unscrew a bolt, cut, sweep). The policy has to reason about the tool's tip as the effective end-effector, not the hand.

- **Why it is IL-first**: humans are good at demonstrating tool use; demos are plentiful.
- **Why RL alone fails**: reward specification is task-specific ("the bolt turned") and often requires an external sensor (torque, vision of the bolt rotation) not easy to provide in sim.
- **Why hybrid works**: IL on 200+ demos per tool, residual RL for in-hand slip correction.

## Recipe family 1 — RL on massively-parallel simulation

### The Dactyl pattern

Train a policy on massively-parallel simulation (IsaacGym / IsaacLab in 2026; MuJoCo MJX as alternative) with **domain randomisation** (DR) — randomise object mass, friction, hand geometry, actuator strength, camera parameters, lighting — to produce a policy that transfers zero-shot to real.

The 2026 recipe:

1. **IsaacLab RL harness** (mod-107 ch 03) running PPO across 4096–32768 parallel environments.
2. **ADR (automatic domain randomisation)** — the OpenAI Rubik's-cube paper's contribution. The DR range expands when the policy succeeds in-range, contracts when it fails. The equilibrium range is tight enough to permit learning and wide enough to cover real-world variation.
3. **Vision + proprioception input stack.** Pure proprioception (no vision) suffices for some in-hand reorientation tasks (Dactyl v1); vision is needed for object pose estimation and for generalisation across object shape.
4. **Fingertip tactile (optional).** Qi et al. 2023 shows tactile-with-vision dominates vision-only for dexterous reorientation of unseen objects; chapter 06 writes the tactile integration.

### Sim-to-real reality

The sim-to-real success rates for in-hand reorientation, 2024–2026, on a Shadow Dexterous Hand or an Allegro Hand:

- **Simplified in-hand** (block reorientation, no tactile): 85–95% sim; 70–85% real (chapter 07 reports this gap).
- **Rich in-hand** (varied object shapes): 70–85% sim; 50–70% real.
- **Tool use via pure RL**: rare published success; the field has moved to IL for tool use.

### When to pick RL

- Reward is specifiable in sim (object pose target, drop penalty).
- The task is contact-rich and demos are low-quality.
- The deployment hardware has good hand-pose repeatability (RL plans in joint space, so hand repeatability matters).

### When not to

- Reward is hard to specify (tool use that depends on an external sensor).
- Demos are plentiful and high-quality.
- The deployment hardware is fragile or unique (RL generates many finger-collision events; a $100k Shadow Hand is not the prototype hardware).

## Recipe family 2 — Large-demo-budget imitation learning

### The ALOHA Unleashed pattern — applied to dexterous grippers

ALOHA and ALOHA Unleashed (mod-106 chapters 03 and 05) use **puppeteering teleop** — two leader arms that the operator moves, and two follower arms that mirror. For dexterous hands, the analogous recipe is **vision-based hand tracking** (DexPilot, AnyTeleop) — a camera tracks the operator's hand; a retargeting layer maps human hand poses to the robot hand's joint space; the robot mimics in real-time.

The 2026 IL recipe for dexterous:

1. **Teleop rig**: AnyTeleop (hand tracking + arm teleop) or the ALOHA Unleashed puppet rig adapted to dexterous grippers.
2. **Demo budget**: 500–5000 demonstrations per task (ALOHA Unleashed shows 1000+ gives strong single-task results).
3. **Policy**: Diffusion Policy (mod-106 ch 04) or ACT (mod-106 ch 03) with dexterous action heads.
4. **Camera setup**: 2–4 cameras (wrist + overhead + third-person).

### Reality

- Tool-use tasks hit 80–95% success on in-distribution with 500–1000 demos.
- Novel-tool generalisation is poor (<30% without additional training data).
- In-hand reorientation is still weaker than RL — IL is not the right recipe for this sub-task.

### When to pick IL

- Humans can demonstrate the task; demos are feasible and high-quality.
- The task is semantically rich (tool use, assembly with specific procedures).
- Demo budget >500 is realistic.

### When not to

- Demos require 16–24-DoF hand coordination that teleop cannot clean produce.
- Task is contact-rich in a way demos cannot cover (the demo misses the slip events the policy has to handle).

## Recipe family 3 — Hybrid IL + RL

### The hybrid patterns

Two dominant patterns, both from the mod-106 + mod-107 boundary:

**Pattern A — BC warm-start + residual RL.**

1. Train BC on 100–500 demos (mod-106 ch 02 recipe).
2. Fine-tune with residual RL (mod-107 ch 09; HIL-SERL reference) — the RL policy outputs small corrections on top of the BC action.
3. Train in sim with DR; deploy to real.

Benefits: BC's warm-start skips the RL exploration problem; residual RL fixes BC's compounding errors and sim-to-real gaps.

**Pattern B — RL in sim + IL for sim-to-real correction.**

1. Train RL on sim with DR to reasonable success.
2. Collect 50–200 real-world demos.
3. Fine-tune the RL policy with IL on the real demos (behavioral cloning with the RL policy as the initialization).

Benefits: RL's exploration solves the task in sim; real-world IL closes the sim-to-real gap at a fraction of the demo budget of pure IL.

### When to pick hybrid

- Pinch grasping / repositioning: reward is partially specifiable (object in pose) but demos are feasible.
- Tool use with slip correction: IL for the task, RL for the "did not drop, did not slip" residual.
- Dexterous assembly with sub-mm precision: IL for the approach, RL for the final 2mm.

## The per-sub-task defended choice

| Sub-task | First choice | Fallback | Why |
|---|---|---|---|
| **In-hand reorientation (block, cube)** | **RL on parallel sim** (Dactyl-style) + fingertip tactile (ch 06) | Qi et al. 2023 with tactile | Reward is simple; exploration is cheap in sim; IL is awkward |
| **In-hand reorientation (varied object shapes)** | **RL + vision + tactile** | Hybrid BC + residual RL | Harder; still RL-leaning but visual + tactile integration moves the needle |
| **In-hand repositioning / pinch** | **Hybrid** (Pattern A) | IL alone with 1000+ demos | Specifiable reward + demonstrable; hybrid dominates |
| **Tool use (screwdriver, knife)** | **IL** (ALOHA Unleashed style) with 500+ demos | **Hybrid** (Pattern B) with less demo | Demos are the authoritative teaching signal |
| **Tool use with novel tool at test time** | **IL + VLA fine-tune** (mod-108 ch 03) | — | IL alone does not generalise to novel tools; VLA's cross-embodiment + cross-object pretraining helps |
| **Dexterous assembly with sub-mm precision** | **Hybrid** (Pattern A) with impedance control (mod-102) | IL alone may plateau | The sub-mm residual needs RL; the approach needs demos |

## Dexterous hand platforms

| Hand | DoF | Actuation | Cost (2025) | Notes |
|---|---|---|---|---|
| Shadow Dexterous Hand | 24 | Tendon (pneumatic or electric) | ~$150k | Research-grade; most published RL dexterous work runs on this |
| Allegro Hand | 16 | Direct-drive | ~$15–25k | Most published IL dexterous work runs on this |
| LEAP Hand | 16 | Direct-drive, 3D-printable | ~$2k | Open-source; the reproducibility-first platform |
| Inspire RH8DR | 6 (anthropomorphic) | Tendon | ~$3–5k | Mass-market; coarser than Allegro |
| Figure / Optimus / GR00T hands | 11–16 | Varies | OEM-specific | Humanoid-platform integrated hands; vendor-API consumer |

Humanoid hands (Figure, Optimus, GR00T) are **vendor-API consumers**, not research-replacement platforms; chapter 05 of mod-110 writes the hand-off.

## The hardware-engineering boundary

Deep dexterous-hand hardware engineering — tendon routing, miniature actuator design, fingertip sensor fabrication, actuator thermal management, finger self-collision avoidance in mechanics — is **the hardware peer's authority**, not this module's. This module's engineer:

- **Consumes** the hand's ROS 2 / vendor-API joint-command interface.
- **Owns** the policy, the simulator model (URDF + collision meshes + actuator model), the DR ranges, the sim-to-real contract.
- **Does not own** the hand's mechanical design, the tendon-friction model's accuracy, the fingertip-sensor circuit design.

If the sim-to-real gap is traced to a hardware-model error (e.g., tendon friction is wrong in URDF), that is a hardware-peer bug, not a policy bug.

## Common failure modes

- **"Our Dactyl-reproduction in-hand reorientation plateaus at 70%."** Likely sim-to-real: tendon friction, actuator strength, or finger-mass distribution in URDF is off. The fix is chapter 07 of mod-104 (URDF fidelity) + chapter 05 of mod-105 (DR ranges wider). 70% → 85% is a reasonable expectation; 95% is at the limit of 2026 open-source.
- **"IL tool use works on in-distribution tools but fails on a new screwdriver with a different handle."** Expected. IL-only generalisation to novel tools is weak. Compose with a VLA (mod-108) for open-set tool reasoning.
- **"Hybrid BC + residual RL diverges during residual training."** The residual RL step needs a tight clip on the residual magnitude; ungated residual RL destroys the BC prior. HIL-SERL's gating + human-in-the-loop monitor is the standard fix.
- **"Dexterous teleop demos have 10x the variance of ALOHA bimanual demos."** Expected. Hand teleop is harder than arm teleop; invest in operator training + the AnyTeleop hand-tracking stack rather than giving up on demos.
- **"Our RL policy damages the hand."** RL in sim does not respect hardware limits unless the simulator does. Add joint-torque / joint-velocity penalties to the reward; chapter 07 of mod-107 covers reward engineering for safety.

## Summary

- **Dexterous manipulation** has three sub-task families: in-hand reorientation, in-hand repositioning / pinch grasping, tool use. Each has a different recipe-family winner.
- **Three recipe families**: RL on parallel sim (Dactyl-style), large-demo IL (ALOHA Unleashed adapted to dexterous), hybrid (BC + residual RL, or RL + real-demo correction).
- **Per-sub-task defended choice**: in-hand reorientation = RL; tool use = IL; pinch / assembly = hybrid.
- **Four research hand platforms** (Shadow, Allegro, LEAP, Inspire); **humanoid-integrated hands** are vendor-API consumers not re-engineered here.
- **Hardware engineering** (tendon routing, fingertip sensors, actuator thermals) is the **hardware peer's authority**; this module consumes the hand's command interface and owns the policy + simulator + sim-to-real contract.

Chapter 05 extends the dexterous recipe to **bimanual** — two hands coordinated — with ACT and ALOHA Unleashed as the IL anchors and the IL / RL / hybrid defended choice for coupled motion.
