# Humanoid Whole-Body Control — H2O / OmniH2O, Expressive Whole-Body Control, and HumanoidBench

## Motivation

A full humanoid is a biped with an expressive upper body coupled into balance. The arm-swing is not a decoration — it is part of the control authority the policy uses to stay upright, the energetic cost of a motion, and the visual legibility of a gesture. The 2024 humanoid-learning wave converged on a shared recipe: **retarget motions from a large human-motion corpus (AMASS) to the humanoid's URDF, train a whole-body policy to track those motions at scale in Isaac Lab, and deploy**. H2O, OmniH2O, Expressive Whole-Body Control (EWBC), and the companion HumanoidBench evaluation stack are the reference implementations.

This chapter writes that recipe at the level a staff engineer needs to pick between variants, defend the retargeting choice, defend the Isaac-Lab-scaled-parallel training path, and interface the whole-body controller with the mod-108 / mod-109 upper-body policies a humanoid actually has to execute at deploy time. Chapter 05 then adds the classical-MPC hybrids that the controls organisation will often require to sign off on this stack.

## Learning objectives

- Reproduce **AMASS → humanoid** motion retargeting — the data pipeline that takes human mocap in SMPL-X / SMPL-H and re-expresses it on the humanoid's URDF.
- Reproduce **H2O (Human-to-humanOid)** and **OmniH2O** at the structural level — teacher–student training over retargeted motions with a scaled-parallel Isaac Lab path.
- Reproduce **Expressive Whole-Body Control (EWBC)** — the whole-body policy that tracks a reference motion while carrying a decoupled upper-body command.
- Defend the **HumanoidBench** benchmark portfolio and the four-axis reporting the chapter 07 standard requires.
- Name the **four interface contracts** between the whole-body controller and the mod-108 VLA / mod-109 manipulation upper-body policies.

## The structural recipe — human-to-humanoid in 2026

By 2024 the humanoid whole-body learning literature converged on a stack that reads like this:

```
1. Acquire reference motions.
     Source: AMASS (a unified motion corpus in SMPL body model);
             or hand-choreographed sequences; or text-to-motion generators.
2. Retarget to the target humanoid.
     Map SMPL / SMPL-X body model → humanoid URDF joint set,
     then kinematically clean (foot-skating, IK infeasibility, joint limits).
3. Feasibility-filter.
     Remove motions the specific humanoid cannot balance through.
     This is the step most reproduction failures skip.
4. Train a whole-body policy in Isaac Lab at scaled parallel.
     Teacher-student with reference motion as privileged "future-plan" input;
     student uses current proprioception + a compact motion feature only.
5. Compose with a decoupled upper-body command path.
     (EWBC's contribution: track locomotion + accept an independent arm command).
6. Deploy. Evaluate on HumanoidBench and the reporting standard of chapter 07.
```

Each step below writes the detail.

## AMASS and motion retargeting

### What AMASS is

**AMASS** (Mahmood et al. 2019, Archive of Motion Capture as Surface Shapes) is a unified large-scale human-motion corpus. It aggregates 15+ mocap datasets — CMU, BMLrub, KIT, HumanEva, and many more — and re-expresses each under the unified **SMPL body model** so that every motion is represented as a sequence of SMPL body parameters (joint angles + shape parameters + root pose).

AMASS contains thousands of hours of human motion. For humanoid whole-body learning this is the training-distribution-defining corpus of 2024.

### What retargeting is

**Retargeting** is the process of mapping a motion expressed on a human skeleton to a motion expressed on the humanoid's URDF skeleton. The two skeletons differ in:

- **Joint count and topology** (humans have more flexible spines; humanoids have discrete joints).
- **Limb lengths and inertias** (a humanoid is not shaped like the average AMASS subject).
- **Joint limits** (the humanoid's knee may not hyperextend; the elbow may not rotate past π).
- **Contact-pair geometry** (SMPL's foot is a surface; a humanoid foot is a plate with specific contact points).

A standard retargeting pipeline:

1. **Skeleton alignment** — match the human body model's root and major segments to the humanoid's URDF frames.
2. **IK to the humanoid** — solve for the humanoid's joint positions that match the human's end-effector positions (hands, feet, pelvis).
3. **Joint-limit clamping** — enforce the humanoid's joint ranges; mark heavily-clamped frames as potentially infeasible.
4. **Foot-contact repair** — AMASS motions include small amounts of foot-skating; repair via inverse kinematics anchored to a contact schedule.
5. **Smooth / resample** — resample to the training frame rate (often 50 Hz) and lightly low-pass filter.

Retargeting is **where most reproduction failures live**. If your retargeting pipeline is wrong, every downstream training result will be contaminated by motions the humanoid physically cannot execute.

### Feasibility filtering

A critical post-retargeting step: **drop motions the humanoid cannot balance through**. The H2O and OmniH2O papers both describe this. The simple-but-sufficient version:

- For each retargeted motion, run it in a MuJoCo / Isaac Sim rigid-body simulation **in kinematic-mode with fictitious supporting forces** and check whether the ground-reaction forces required to realise the motion are within the actuator and friction envelope.
- Drop motions whose required contact-force exceeds platform limits.
- Drop motions whose required joint-torque exceeds actuator limits.

Published humanoid-motion training corpora are typically ~20–40% of raw AMASS after feasibility filtering.

## H2O — Human-to-humanOid motion imitation

### What H2O does

**H2O** (He et al. 2024, "Human-to-Humanoid Real-Time Whole-Body Teleoperation and Imitation") trains a **whole-body motion-tracking policy** that takes a reference motion and produces torques to track it. The policy's structure:

- **Observation.** Current humanoid proprioceptive state + a short future window of the reference motion (typically 1–2 seconds, downsampled).
- **Action.** Joint-position targets at a PD residual, 50 Hz.
- **Reward.** Reference-motion matching (per-joint pose + global root + end-effector position), with stability penalties.
- **Training.** Isaac Gym / Isaac Lab, teacher–student with a privileged encoder analogous to RMA.
- **Data.** Retargeted + feasibility-filtered AMASS.

The deployed H2O policy accepts a reference motion at inference time and tracks it. The classical use case is **teleoperation**: a human performer's live motion is retargeted and fed as the reference; the humanoid mirrors.

### What OmniH2O adds

**OmniH2O** (He et al. 2024, "OmniH2O: Universal and Dexterous Human-to-Humanoid Whole-Body Teleoperation and Learning") extends H2O to:

- A **universal retargeting pipeline** that handles multiple humanoid platforms from one trained policy family.
- Learning from the collected whole-body demonstrations — not just teleoperation but learning closed-loop policies via BC over the OmniH2O-produced data.
- Explicit integration with manipulation (dexterous hands on top of the whole-body policy).

Pick **H2O** when you want the basic teleoperation-and-imitation recipe on a single humanoid; pick **OmniH2O** when you need multi-platform retargeting or an explicit BC-from-teleop pipeline.

## Expressive Whole-Body Control (EWBC)

### What EWBC does

**Expressive Whole-Body Control** (Cheng et al. 2024, "Expressive Whole-Body Control for Humanoid Robots") adds a **decoupled upper-body command**. Instead of tracking a single reference motion for the whole body, EWBC:

- Tracks the **lower body** against a reference locomotion.
- Accepts the **upper body** as a *command* — any arm pose, driven by any upper-layer source (a VLA, a manipulation policy, a hand-crafted gesture).
- Uses a reward structure that encourages the whole-body policy to compensate for the upper-body command at the base, maintaining balance despite being asked to e.g. reach at full extension.

The architectural win is enormous for a production humanoid: the mod-108 VLA or mod-109 manipulation policy can emit arm commands without having to worry about balance; the whole-body controller absorbs the balance cost. This is chapter 04's **primary production recipe** for humanoids with manipulation-capable upper bodies.

### When to pick EWBC over H2O / OmniH2O

| Scenario | Pick |
|---|---|
| Teleoperation: a human performer drives the whole body | **H2O** or **OmniH2O** |
| Learning: BC from mocap or teleop data for a whole-body skill | **H2O** → BC on teleop data, or **OmniH2O** pipeline |
| Composing a manipulation stack on top of whole-body control | **EWBC** — the decoupled upper-body command path is what mod-109 writes into |
| Composing a VLA policy on top of whole-body control | **EWBC** — same reason |
| Multi-platform humanoid-robot training | **OmniH2O** |

## The scaled-parallel Isaac Lab training path

Every recipe above assumes the training happens at **Isaac Lab scale** — 4096 to 16384 parallel environments on a single GPU. This is the training path mod-107 writes; this chapter specialises it to humanoids.

Key specifics:

- **GPU memory.** A full humanoid URDF (28–30 actuated DoF) at 8192 parallel envs with contact pairs fits on an A100 / H100 class GPU. On an RTX class desktop GPU, drop to 2048–4096 envs.
- **Contact pair count.** Humanoid training is contact-heavy; Isaac Lab's contact-filter settings matter. Enable only the contact pairs you need (foot-ground, hand-table, body-self-collision for self-collision prevention); every extra contact pair costs memory and time.
- **Episode length.** 1000–2000 steps at 50 Hz = 20–40 s of sim time per episode. Long enough to fail from a disturbance; short enough to reset efficiently.
- **Reset distribution.** Reset from a **distribution of states** sampled from the retargeted motion corpus, not just the T-pose. Starting from only T-pose produces policies that can only recover from T-pose-near perturbations.

The **~1–3 billion env steps** figure the H2O / OmniH2O / EWBC papers report is where to expect convergence. In GPU-time that is 24–72 hours on an A100 class card.

## HumanoidBench — the companion benchmark

### What HumanoidBench is

**HumanoidBench** (Sferrazza et al. 2024, UC Berkeley) is the companion humanoid benchmark that defines **27 whole-body tasks** — walking, running, sitting, lifting, pushing, bimanual manipulation — on a unified humanoid platform in MuJoCo. Chapter 06 writes the benchmark portfolio in detail; this section writes what HumanoidBench specifically covers.

HumanoidBench is the right benchmark for:

- Comparing a new whole-body policy against the published baselines on a common substrate.
- Testing the *generalisation* of a policy across 27 tasks rather than one specialised walk.
- Providing a reference eval-protocol for the four-axis reporting standard chapter 07 writes.

HumanoidBench is **not** sufficient alone — its humanoid MuJoCo model is a specific one, and Isaac Lab training results do not automatically transfer. Cross-check with LocoMuJoCo and / or dm_control's humanoid as chapter 06 writes.

## The interface contract — whole-body controller ↔ upper-body policy

A production humanoid runs a whole-body controller from this chapter **plus** an upper-body policy from mod-108 (VLA) or mod-109 (manipulation). The two have to share. The contract:

### 1. Action-space partitioning

Clearly partition the DoF into **lower-body + torso** (whole-body controller) vs **arms + hands** (upper-body policy). Overlap is permitted only at the torso; the whole-body controller owns the torso and the upper-body policy only *requests* a torso pitch / yaw.

### 2. Rate matching

The whole-body controller runs at 50 Hz (standard for EWBC-class policies). The upper-body policy may run at 10–20 Hz (VLA-class) or 50 Hz (ACT / Diffusion-Policy-class). The whole-body controller interpolates the upper-body command between arrivals; the interface specifies the hold-last vs linearly-interpolate behaviour.

### 3. Safety saturation

The upper-body policy may command an arm pose the whole-body controller cannot accommodate without losing balance (e.g. a full-extension reach at high centre-of-mass excursion). The whole-body controller **saturates** the upper-body command to the envelope it can balance through; the saturation policy is specified in the interface.

### 4. Failure handling

If the whole-body controller is about to fall, it **overrides** the upper-body command with a recovery arm pose (e.g. arms-out for inertia management). The upper-body policy observes that override and surfaces it to the caller.

The above is the chapter's **ask of the composition**; the exact specification per deployment is written in the module standard (chapter 08).

## Common bugs and mitigations

- **"Our retargeted motions look right in the viewer but the humanoid falls in training."** You skipped feasibility filtering. Run the kinematic-mode contact-force check before training.
- **"The policy tracks the reference but the balance oscillates."** Reference-matching reward is dominant over stability reward; rebalance the weights. The H2O reward weights published in the paper are the right starting point.
- **"OmniH2O works on their humanoid but not ours."** The retargeting pipeline is tuned per-skeleton. Re-run retargeting for your URDF; do not expect a universal-skeleton policy to transfer without that step.
- **"EWBC works in sim, fails on hardware with the VLA on top."** The rate-matching contract is wrong — the VLA at 10 Hz is commanding arm poses that have not been interpolated. Fix the interface before blaming the training.
- **"HumanoidBench score looks good; our Isaac Lab policy is bad."** The two substrates (HumanoidBench's MuJoCo humanoid vs Isaac Lab's humanoid) are different. Pick one as the primary and cross-check with the other; do not conflate.
- **"The policy falls when we add a payload."** You trained with no payload DR. Add it to the DR distribution and retrain, or deploy with payload compensation in the whole-body QP (chapter 05).
- **"The humanoid executes motions with arm-swing that looks unnatural."** The reference-motion corpus was pose-driven (mocap) but the humanoid's inertia matrix is different from a human's; the "natural" arm-swing for a 60 kg humanoid is not the same as for a 70 kg human. Either accept the aesthetic gap or retrain with inertia-aware arm-swing rewards.

## Example — the whole-body-plus-upper-body stack, sketched

```python
# Whole-body policy (EWBC-style)
class WholeBodyController:
    def __init__(self, policy_ckpt):
        self.policy = load(policy_ckpt)   # trained via EWBC recipe
        self.last_upper_cmd = default_upper_cmd()

    def step(self, obs, reference_lower_motion, upper_cmd):
        # Saturate upper command to envelope the policy can balance through.
        upper_cmd = saturate(upper_cmd, obs)
        self.last_upper_cmd = upper_cmd
        return self.policy(obs, reference_lower_motion, upper_cmd)

# Mod-109 manipulation policy supplies the upper command at ~20 Hz.
class UpperBodyBridge:
    def __init__(self, manipulation_policy):
        self.manip = manipulation_policy   # mod-109 ACT / Diffusion / VLA
        self.last_cmd = None
        self.last_t = 0.0

    def get_command(self, now):
        if now - self.last_t > 1/20:
            self.last_cmd = self.manip.predict_arm_pose()
            self.last_t = now
        return self.last_cmd

# Main 50 Hz loop.
wbc   = WholeBodyController("checkpoints/ewbc_our_humanoid.pt")
upper = UpperBodyBridge(manipulation_policy)
for t in loop_at(50):
    obs = robot.get_obs()
    ref = planner.next_lower_body_reference(obs)
    up  = upper.get_command(t)
    act = wbc.step(obs, ref, up)
    robot.command(act)
```

The exercises in `exercises/exercise-04-h2o-omnih2o-motion-retargeting.md` and `exercises/exercise-05-expressive-whole-body-control-walkthrough.md` walk the reader through concrete implementations.

## Summary

- **Humanoid whole-body control in 2026 is built on retargeted AMASS motions.** The pipeline is (retarget → feasibility-filter → scaled-parallel Isaac Lab training → deploy); each step is load-bearing.
- **H2O / OmniH2O** are the whole-body-motion-tracking recipes — teleoperation + imitation from motion data. **OmniH2O** adds universal retargeting and BC-from-teleop.
- **EWBC** adds a **decoupled upper-body command** so that a mod-108 VLA or a mod-109 manipulation policy can drive the arms independently of the whole-body controller's locomotion. This is the production composition recipe.
- The **interface contract** between the whole-body controller and the upper-body policy specifies action-space partitioning, rate matching, safety saturation, and failure handling.
- **HumanoidBench** is the companion benchmark; chapter 06 writes the portfolio.
- Training lives on the mod-107 scaled-parallel Isaac Lab path; sim-to-real lives on mod-105's DR + transfer-eval contract.

Chapter 05 picks up the classical-MPC + learned-policy hybrids (OCS2, Crocoddyl, whole-body QP, residual policies, Dial-MPC) that the controls organisation often requires on top of any of these recipes.
