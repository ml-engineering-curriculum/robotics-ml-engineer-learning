# Bimanual Recipes — ACT, ALOHA Unleashed, and the IL / RL / Hybrid Choice

## Motivation

Bimanual manipulation — two arms coordinated, often with one stabilising while the other manipulates — is the task shape where the robotics-ML community has invested most heavily in **imitation learning scaling** rather than reinforcement learning. The reason is practical: writing a reward function for "fold this shirt" or "thread this cable through the loop" is prohibitively hard; demonstrating it via a teleoperation puppet rig is straightforward; and ALOHA / ALOHA Unleashed showed that scaled IL on coupled two-arm demonstrations clears the quality bar deployment requires.

This chapter is the companion to chapter 04. Chapter 04 handled the dexterous sub-task on a single hand; this chapter handles the bimanual sub-task across two arms, and defends the IL / RL / hybrid choice for coupled two-arm motion. **ACT** (mod-106 ch 03) is the policy architecture the field adopted; **ALOHA Unleashed** (mod-106 ch 05) is the scaled-IL recipe; **π₀ / RDT-1B** (mod-108 ch 05 / 06) are the VLA extensions that generalise across tasks. The staff-level work is to compose them correctly.

## Learning objectives

- Define **bimanual manipulation** and its three sub-task families — **coordinated manipulation** (both arms carry one object), **pass-and-receive** (one arm hands to the other), **asymmetric stabilise-and-manipulate** (one arm holds, the other acts).
- Walk the **ACT + ALOHA bimanual recipe** at engineer depth (mod-106 ch 03 is the long version; this chapter writes the manipulation-specific angle).
- Walk the **ALOHA Unleashed scaling recipe** — what the "simple recipe for dexterity" paper's claim actually is, and where it holds vs breaks.
- Defend the **IL / RL / hybrid choice** for bimanual tasks — IL dominates; hybrid applies in narrow bands; pure RL is almost never the right call.
- State the **mobile-bimanual composition** with Mobile ALOHA for base-coupled two-arm tasks.
- State the **VLA-bimanual composition** — π₀ and RDT-1B as the cross-task generalists; when they beat ALOHA Unleashed single-task.

## Reading pointers

### Primary

- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT + ALOHA)*. RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705). [aloha-2.github.io](https://aloha-2.github.io/) (ALOHA 2).
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117).
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126).
- Cheng Chi et al. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023 / IJRR 2024. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137). The diffusion-head alternative to ACT.

### VLA for bimanual

- Physical Intelligence. *π0: A Vision-Language-Action Flow Model for General Robot Control*. 2024. [arXiv:2410.24164](https://arxiv.org/abs/2410.24164).
- RoboticsDiffusion team. *RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation*. 2024. [arXiv:2410.07864](https://arxiv.org/abs/2410.07864). [rdt-robotics.github.io](https://rdt-robotics.github.io/).

### Hardware

- Trossen Robotics. [ALOHA 2 Hardware](https://www.trossenrobotics.com/aloha-2). The 2024 commercial build.
- [Mobile ALOHA project page](https://mobile-aloha.github.io/).

## The three bimanual sub-task families

### Coordinated manipulation

Both arms carry one object; motion must be coupled.

- Examples: lift a large box, carry a tray, pass a mug from one position to another while maintaining its orientation.
- Why hard: the two arms must obey a **tight coupling constraint** (object-pose rigidity); a small error in either arm propagates to object slip or drop.
- Why IL works: humans are natural at this via puppet teleop; the coupling is implicit in the demo.

### Pass-and-receive

One arm hands an object to the other, for a subsequent single-arm operation.

- Examples: pass a screwdriver, hand off a bagged item, re-grasp an object into the preferred pose for the second-arm's task.
- Why hard: the hand-off timing + grasp pose matching.
- Why IL works: again, the timing is naturally captured in demos.

### Asymmetric stabilise-and-manipulate

One arm holds an object stable while the other acts on it.

- Examples: hold a bottle while unscrewing the cap; hold a shirt while folding; hold a connector while plugging in a cable.
- Why hard: the stabilising arm must apply the right force (too little = slip; too much = damage); the manipulating arm's motion changes the forces on the stabilising arm.
- Why IL works for the motion; why **compliance + tactile** matters for the forces (chapter 06).

## The ACT + ALOHA bimanual recipe

ACT (Action Chunking Transformer) and ALOHA (A Low-cost Open-source Hardware system for bimanual teleoperAtion) are a paired system, not two separate pieces.

### ALOHA hardware

- **Two leader + two follower arms**, 6-DoF each (ViperX 300 or equivalent). Leader arm is the operator's puppet; follower arm mirrors.
- **4 cameras**: top, front, and one wrist camera per arm.
- **Grippers**: parallel-jaw on each follower.
- **Total cost**: ~$20k (original); ALOHA 2 is the 2024 commercial build.

### ACT policy architecture

- **Input**: 4 camera streams + proprioception (14-dim: 2 arms × 7 DoF each).
- **Encoder**: ResNet-18 per camera (or DINOv2 in the 2024 LeRobot-hosted version).
- **Decoder**: transformer that emits an **action chunk** — k consecutive 14-dim actions (k=100 is common).
- **CVAE regularisation**: the policy is a conditional VAE with a style latent, which enables mode-selection via the style prior at inference.
- **Loss**: L1 on the action chunk + KL on the style latent.

### Why chunking matters for bimanual

Executing one action per inference call means the two arms get independent decisions. Chunking emits a coordinated sequence, and the two arms' commands inside the chunk are generated together — they *cannot* desynchronise in that chunk.

### Why CVAE matters for bimanual

Bimanual demos often contain multimodal strategies (hand off left-to-right, or right-to-left, depending on starting configuration). A deterministic L1-regression head averages the modes; a CVAE-style policy samples one mode per rollout.

### Training recipe

- **Demos**: 50–200 for single-task bimanual at the ACT original paper's reports.
- **Training**: ~3 hours on an RTX 4090 for the ACT architecture.
- **Inference**: ~30 Hz, well within bimanual-task real-time budget.
- **Deployment**: directly on ALOHA follower arms, or on any bimanual arm pair with equivalent 7-DoF-per-arm action space.

## The ALOHA Unleashed scaling recipe

### What Unleashed claims

**"A simple recipe for robot dexterity."** The paper's thesis: for a wide range of dexterous bimanual tasks, scaling the demo count (1000–5000 demos per task) and using a diffusion-head policy (not ACT) and a modern vision backbone produces near-human-quality policies without architectural novelty.

### The recipe

- **Teleop rig**: ALOHA 2 or equivalent bimanual puppet.
- **Demo budget**: 1000+ demos per task. The paper reports 5000 for some tasks.
- **Policy**: Diffusion Policy (not ACT) with multi-camera input.
- **Camera**: 4-camera setup, standardised placement.
- **Training**: 24–96 GPU-hours on a modern cluster per task.

### Where it holds

- **In-distribution**: on the demonstrated task in the demonstrated setting, 80–98% success.
- **Novel variations of the demonstrated task** (different object colour, slight scene rearrangement): 60–85%.
- **Novel but task-similar scenes**: the regime π₀ / RDT-1B dominate.

### Where it breaks

- **Novel tasks** (not in the demo set): essentially zero. Unleashed is task-specific IL.
- **Deployments with different camera setup**: significant degradation.
- **Wildly OOD scenes**: no recovery; the policy executes the closest-training-neighbor behaviour.

### When to use Unleashed vs a VLA

| Scenario | Unleashed single-task | π₀ / RDT-1B generalist |
|---|---|---|
| One task, long production life, demos available | ✅ | — |
| 10+ tasks, shared hardware, budget constrained | — | ✅ |
| Novel objects at test time | — | ✅ |
| Sub-mm precision | ✅ | Falls short |
| Cross-embodiment transfer (new arm) | — | ✅ (via mod-108 fine-tune) |

## The IL / RL / hybrid choice for bimanual

Unlike chapter 04's dexterous case, bimanual is **IL-dominated**. The defense:

### IL is first choice for almost all bimanual

- **Demos are feasible.** Puppet teleop makes bimanual demos cheap. One trained operator can produce ~50–200 demos / hour on ALOHA 2.
- **Reward specification is hard.** "The shirt is folded correctly" is hard to capture in a dense reward.
- **Coupling is natural in demos.** The operator's two hands are naturally coordinated; the demo captures that.
- **Published evidence is overwhelming.** Every bimanual deployment paper 2023–2026 uses IL as the primary policy; RL is at most a residual.

### RL is rarely the first choice

- **Pure RL for bimanual coordination requires reward specification** the field has not solved for the common tasks. The few successful pure-RL bimanual results are narrow (e.g., lifting one specific box).
- **Simulation of coupling is hard.** Rigid-body sim struggles with the dynamics of two hands coupled through a soft object (cloth, cable).

### Hybrid is the narrow-band fallback

Hybrid (BC warm-start + residual RL) applies to bimanual when:

- **Sub-mm precision** is required and IL plateaus 2–5mm short of the target. Residual RL closes the gap.
- **The task has an easy-to-specify residual** — e.g., "the two grippers' force on the object is balanced to within 1N."
- **A real-robot RL loop is feasible** — the robot can execute ~100 real trials per training epoch safely.

The hybrid references are HIL-SERL (chapter 09 of mod-107) and SERL extensions; the recipe is detailed there.

## Mobile-bimanual composition

**Mobile ALOHA** is ALOHA on a wheeled base, with the two arms mounted. The policy learns to jointly control:

- Base linear + angular velocity.
- Two arms' joint positions.

The ACT architecture extends by adding **2 more action dimensions** (base linear + angular) to the 14-dim ACT output, producing 16-dim action chunks. The demo rig adds a leg-powered omni-wheel base the operator controls alongside the puppet arms.

The composition pattern for mobile-bimanual production:

```
  Instruction: "bring the mug from the kitchen to the office"
                 |
                 v
          VLA (π₀.₅, mod-108 ch 05) emits navigation sub-goals and manipulation sub-goals
                 |
                 v
          Navigation: nav2 or Mobile-ALOHA-learned base
          Manipulation: Mobile-ALOHA-learned bimanual policy at destination
                 |
                 v
          Base controller + two-arm controllers
```

Chapter 03 of mod-110 picks up the whole-body-coordination details.

## The VLA-bimanual composition

**π₀** is the Physical Intelligence flow-matching VLA with bimanual + mobile-manipulation evidence; **RDT-1B** is the Tsinghua diffusion-head bimanual VLA pretrained on OXE-scale data. Both consume the LeRobot / OXE data format; both can be fine-tuned on ALOHA-collected bimanual data; both outperform Unleashed-single-task on cross-task generalisation.

The composition is straightforward: **pick a VLA (mod-108 ch 05 / 06), fine-tune on your bimanual LeRobot dataset, deploy in place of an ACT or Diffusion-Policy head.** The remaining chapters of mod-108 (chapter 07 on the visual encoder, chapter 08 on language-grounded planning) pass through unchanged.

### When the VLA beats Unleashed

- Multi-task deployment.
- Novel-object generalisation.
- When fine-tune data is limited (<500 demos per task but across many tasks).

### When Unleashed beats the VLA

- Single-task deployment, long production life.
- Sub-mm precision requirements.
- Latency ceiling tighter than the VLA's 100ms inference.

## Common failure modes

- **"ACT trained on 100 demos, task success is 40%."** For single-arm this is reasonable; for bimanual with tight coupling it is low. Budget 200–500 demos for a first bimanual single-task policy; ALOHA Unleashed shows the big gains are at 1000+.
- **"Unleashed numbers don't reproduce on our setup."** Camera placement and lighting matter more than the paper emphasises. Reproduce the 4-camera ALOHA 2 placement before changing the training recipe.
- **"RDT-1B fine-tune diverges on our bimanual corpus."** Likely OXE-vs-your-data normalisation mismatch. Chapter 06 of mod-108 covers this; the fix is matching the action-normalisation statistics to the published fine-tune.
- **"Our mobile-bimanual policy works in isolation; integration with nav2 fails."** The transition between navigation and manipulation phases is an implicit mode switch Mobile ALOHA's policy handles implicitly; nav2 + separate manipulation policy requires an explicit state machine (mod-104 ch 04).
- **"Two-arm force imbalance causes drops."** ACT / Diffusion Policy predict position, not force. Compliant-contact + chapter-06 tactile close the force loop; alternatively, mod-102's impedance control adapts position commands into force-modulated motions.

## The IL / RL / hybrid defended summary

| Bimanual sub-task | Recipe | Policy |
|---|---|---|
| Coordinated manipulation, in-distribution, single task | **IL** | ACT or Diffusion Policy (ALOHA Unleashed) |
| Coordinated manipulation, multi-task / novel object | **IL (VLA fine-tune)** | π₀ or RDT-1B |
| Pass-and-receive, in-distribution | **IL** | ACT |
| Asymmetric stabilise-and-manipulate | **IL + tactile (ch 06)** | ACT + GelSight finger extension |
| Sub-mm precision bimanual | **Hybrid** | ACT warm-start + residual RL |
| Pure RL bimanual | Not recommended | — |

## Summary

- **Bimanual manipulation is IL-dominated**. ACT + ALOHA is the architecture; ALOHA Unleashed is the scaling recipe; π₀ and RDT-1B are the generalist VLA extensions.
- **Three sub-tasks** — coordinated, pass-and-receive, asymmetric stabilise-and-manipulate — each has a defended recipe.
- **IL beats RL** for almost all bimanual tasks because demos are feasible and reward specification is hard.
- **Hybrid** is the narrow-band fallback for sub-mm precision.
- **Mobile-bimanual** is Mobile ALOHA (single policy covers base + two arms) or a VLA-plus-nav2 composition.
- **VLA vs Unleashed**: multi-task and novel-object favour VLA; single-task-long-life and sub-mm precision favour Unleashed.

Chapter 06 closes the loop with **tactile-guided manipulation** — GelSight and DIGIT consumption, force closure, compliant contact — the sensor layer that chapters 02–05 referred to without authoring.
