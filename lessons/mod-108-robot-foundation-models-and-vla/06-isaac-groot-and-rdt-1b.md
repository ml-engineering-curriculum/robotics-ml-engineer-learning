# NVIDIA Isaac GR00T N1 and RDT-1B — Humanoid and Bimanual-Dexterous VLAs

## Motivation

Chapters 03–05 covered the three OXE-anchored VLA families (OpenVLA, Octo, π₀) that the rubric considers for the mobile-manipulation and dexterous surfaces. This chapter covers the two **surface-specific** families that complete the portfolio:

- **NVIDIA Isaac GR00T N1(.5)** — a humanoid-focused VLA pretrained on synthetic data generated in Isaac Sim (NVIDIA's simulator from mod-104 ch 03) plus real teleoperation data. The humanoid surface's first-choice recipe in chapter 01's rubric.
- **RDT-1B (Robotics Diffusion Transformer)** — a bimanual + dexterous VLA with a diffusion action head, trained on an OXE superset by Tsinghua. The dexterous surface's first-choice recipe for multi-modal action distributions.

Both are open-weights. Both are the strongest-published family for their specific surface in 2026. Reading them together in one chapter is deliberate: they both answer a question the OXE-anchored generalists cannot — *what does a VLA look like when the deployment surface is not well-covered by OXE?* GR00T answers by **pretraining on synthetic humanoid data**; RDT-1B answers by **widening the action distribution with diffusion so that bimanual-dexterous multi-modality is representable**.

The chapter closes the "compare open VLA families" learning objective. Chapter 07 shifts to the visual-encoder layer that sits beneath all of them.

## Learning objectives

- Describe **Isaac GR00T N1** — the NVIDIA humanoid-focused VLA: dual-system architecture (fast action expert + slow VLM reasoning), Isaac-Sim synthetic-data substrate, and the Isaac Lab / Omniverse ecosystem it ships into.
- Describe **RDT-1B** — the diffusion-head bimanual VLA: scaled diffusion transformer, dual-arm pretrain corpus, and the multi-modal action distribution it represents.
- Pick the right family for a **humanoid** vs **bimanual-dexterous** vs **manipulation-at-dexterous-hand** surface at chapter 01's rubric depth.
- Deploy GR00T on an NVIDIA humanoid reference stack (or compatible); deploy RDT-1B on a bimanual deployment with diffusion-head sampling budgeted.
- Hand off the **synthetic-data generation side** of GR00T to mod-104 and mod-105, and the **locomotion / whole-body control side** to mod-110.
- Diagnose the **GR00T-specific and RDT-1B-specific failure modes** that distinguish them from the OXE-anchored families.

## Reading pointers

### Isaac GR00T N1

- NVIDIA Research. *NVIDIA Isaac GR00T N1: An Open Foundation Model for Generalist Humanoid Robots*. 2025. [arXiv:2503.14734](https://arxiv.org/abs/2503.14734). [github.com/NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T).
- NVIDIA Isaac Sim + Isaac Lab + Omniverse documentation. [developer.nvidia.com/isaac-sim](https://developer.nvidia.com/isaac-sim), [isaac-sim.github.io/IsaacLab](https://isaac-sim.github.io/IsaacLab/).
- NVIDIA. *GR00T-Teleop / GR00T-Mimic / GR00T-Dreams blog + release notes.* [developer.nvidia.com/isaac/gr00t](https://developer.nvidia.com/isaac/gr00t). The N1.5 refresh (announced at COMPUTEX, May 2025) is on Hugging Face as [`nvidia/GR00T-N1.5-3B`](https://huggingface.co/nvidia/GR00T-N1.5-3B); check the [Isaac-GR00T releases page](https://github.com/NVIDIA/Isaac-GR00T/releases) for later point versions.
- Shuang Li, Qifeng Wu, et al. *HumanPlus / Humanoid foundation model lineage.* The surrounding humanoid-VLA ecosystem.

### RDT-1B

- Songming Liu, Lingxuan Wu, Bangguo Yu, Hang Zhao, Jun Zhu. *RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation*. ICLR 2025. [arXiv:2410.07864](https://arxiv.org/abs/2410.07864). [rdt-robotics.github.io](https://rdt-robotics.github.io/rdt-robotics/). [github.com/thu-ml/RoboticsDiffusionTransformer](https://github.com/thu-ml/RoboticsDiffusionTransformer).
- William Peebles, Saining Xie. *Scalable Diffusion Models with Transformers* (**DiT**). ICCV 2023. [arXiv:2212.09748](https://arxiv.org/abs/2212.09748). The diffusion-transformer architecture RDT-1B scales.
- Diffusion Policy primary ref (mod-106 ch 04) — the diffusion-head IL recipe RDT-1B is a VLA-scale version of.

### Cross-reference

- Mod-104 ch 03 — Isaac Sim + Isaac Lab (GR00T's synthetic-data substrate).
- Mod-105 — sim-to-real; GR00T's synthetic data gets the same DR and SysID discipline.
- Mod-110 — locomotion / whole-body control; GR00T's locomotion-side composes with mod-110.

## Part A — Isaac GR00T N1

### What GR00T N1 is

An open-weights VLA with a **dual-system architecture**:

- **System 2 (slow, reasoning)** — a VLM that processes the image stream + language instruction and emits a latent plan.
- **System 1 (fast, actuation)** — a diffusion-transformer action expert that cross-attends into System 2's latent plan and emits action chunks at high rate.

The explicit dual-system naming is the paper's branding; architecturally it is close to π₀'s backbone + action-expert split, with a diffusion head (closer to RDT-1B) rather than flow matching.

### Why humanoid-focused

GR00T N1 is pretrained on a corpus that NVIDIA explicitly engineered for humanoid data coverage:

1. **Real teleoperation data** across multiple humanoid platforms.
2. **Synthetic data generated in Isaac Sim** via two procedural generators the paper describes:
   - **GR00T-Mimic / GR00T-Teleop** — amplifying real teleop traces into procedurally-varied synthetic trajectories.
   - **GR00T-Dreams** — generating novel synthetic trajectories from LLM-written task descriptions + an Isaac Sim rollout.
3. **Internet video + human motion-capture** for the upper-body priors.

The result: a VLA whose pretraining distribution covers humanoid upper-body manipulation and whole-body coordination at a scale no open OXE-anchored family touches.

### What GR00T N1 is **not**

- **Not a whole-body locomotion controller.** GR00T N1 emits upper-body + base-task-target intent; the humanoid's gait and fall-recovery are mod-110's RL-trained controllers.
- **Not a standalone deployment stack.** The NVIDIA Isaac ecosystem (Isaac Sim + Isaac Lab + the reference Isaac Manipulator / Isaac Humanoid stacks) is the intended deployment context. Standalone-use outside that ecosystem is possible but off the published path.
- **Not OXE-anchored.** The pretraining corpus is NVIDIA-generated; the chapter 02 OXE evaluation methodology still applies to measure held-out generalisation, but the pretrain distribution is a superset of OXE rather than a subset.

### The deployment stack

```
  humanoid sensors ----> ROS 2 bridge ----> GR00T N1 (VLM + action expert)
  (RGB, proprio, IMU)                             |
                                                  v
                                  System 2 plan + System 1 action chunk
                                                  |
                                                  v
                             mod-110 locomotion controller (RL-trained PPO)
                             + mod-102 base controller
                                                  |
                                                  v
                                   joint commands @ 1 kHz
```

The composition is layered: GR00T emits intent; mod-110's whole-body controller and mod-102's inner-loop controller translate intent to joint commands.

### GR00T post-training on a new humanoid

Published recipe follows π₀-flavoured patterns:

- **Start from GR00T N1 (or N1.5) checkpoint.**
- **Collect teleop demos on the deployment humanoid** (NVIDIA publishes a teleop-rig recipe; third-party rigs work with adapter configs).
- **Amplify demos** optionally via GR00T-Mimic in Isaac Sim.
- **Two-LR post-train** on the mixed real + synthetic corpus.
- **Eval** on humanoid-specific benchmarks (HumanoidBench from mod-107 ch 08; GR00T-specific benchmarks the NVIDIA release includes).

### The dual-system split at engineer depth

The System 1 / System 2 split matters for latency budgeting:

- **System 2 (VLM)** runs at **1–3 Hz**; its plan is cached and reused for many System 1 inferences.
- **System 1 (action expert)** runs at **20–30 Hz** by sampling a short diffusion chunk per call and executing it.

The engineer's deployment-side control-loop design:

```
every 1 s:    run System 2 (plan)
every 50 ms:  run System 1 (action chunk) conditioned on the cached plan
every  1 ms:  mod-102 base controller consumes the chunk
```

If the plan needs to replan because the scene changed, the engineer triggers a System 2 refresh explicitly.

### Common bugs with GR00T

- **"GR00T walks fine in sim and falls on real."** GR00T N1 does not train the locomotion controller; that is mod-110's PPO-trained policy. If the mod-110 locomotion controller is not the version GR00T expects, gait quality drops.
- **"GR00T's upper-body manipulation is strong; whole-body manipulation fails."** The whole-body coordination requires explicit base-pose planning from System 2 that System 1 respects — a chapter 08 composition problem. Compose with a geometric planner (ReKep-style) if the task needs explicit base placement.
- **"Synthetic data from GR00T-Mimic improved sim eval; real eval regressed."** Sim-to-real gap; apply mod-105's domain randomisation and transfer-eval contract. Synthetic data is upstream data, not a substitute for the sim-to-real discipline.
- **"GR00T refuses the task a teleoperator just completed."** Instruction-tuning distribution drift; the teleop demo's recorded instruction may not match the production phrasing. Augment instructions or hand off to `nlp-engineer` for the paraphrase pass.

## Part B — RDT-1B

### What RDT-1B is

A **1-billion-parameter diffusion transformer** (DiT-flavoured) VLA, trained from scratch on a bimanual-manipulation superset of OXE (RDT's pretraining mixture extends OXE with explicit bimanual slices and multi-modal action distributions).

Architecture highlights:

- **Vision tower** — SigLIP-based; multi-camera inputs supported natively.
- **Language tower** — T5-XXL-encoded instructions.
- **Backbone** — DiT-flavoured transformer trained on the diffusion objective.
- **Action head** — diffusion over chunked actions, following the Diffusion Policy recipe (mod-106 ch 04) at VLA scale.

### Why bimanual + dexterous

RDT-1B's pretrain corpus explicitly over-weights bimanual data — ALOHA, Mobile ALOHA, BridgeData, and other bimanual-labelled slices. The diffusion head captures the multi-modal action distributions that bimanual coordination demands: two arms can solve a task via multiple distinct motion plans, and a unimodal regression head collapses them to a mean that may solve neither.

The rubric's "dexterous surface → RDT-1B" picks RDT-1B over π₀ when:

- The deployment is bimanual (RDT-1B's pretrain advantage).
- The task's action distribution is genuinely multi-modal (the diffusion-head win over flow-matching is largest here).
- The compute budget permits the diffusion-sampling latency.

### Inference latency

- Diffusion sampling with 10–50 DDIM steps per chunk.
- On an A100 at bf16: **~5–10 Hz** effective control rate at 20 DDIM steps.
- Chunk size is comparable to π₀'s (tens of steps).
- Can be sped up with distillation (DDPM → consistency model, etc.), but this is active research as of 2026.

### Fine-tune on a new bimanual deployment

- Load the RDT-1B checkpoint.
- Convert dataset to the RDT action convention (per-arm delta end-effector pose + gripper); per-dim normalisation.
- LoRA fine-tune on the deployment corpus; the open repo's config is a reasonable starting point.
- Eval on the bimanual slice of the deployment's eval set + a specific bimanual-coordination eval from chapter 09.

### Common bugs with RDT-1B

- **"RDT-1B is slower than our control loop needs."** Diffusion-sampling cost is the bottleneck. Shrink DDIM steps or distil; if neither works, π₀ is the faster-head alternative at lower multi-modality headroom.
- **"Our RDT-1B fine-tune collapses one of the two arms."** Action normalisation is per-arm; if the normalisation is computed over a dataset with one arm mostly stationary, the normalisation squashes the other. Recompute per-arm; verify against the pretrain's convention.
- **"The diffusion head outputs are visually smooth but physically infeasible."** The action-expert produces actions that violate joint limits; the base controller clamps them silently. Add joint-limit regularisation at training or a feasibility layer at deployment.
- **"RDT-1B fine-tuned on single-arm regressed vs OpenVLA single-arm fine-tuned."** Expected. RDT-1B's architectural slant is bimanual; its single-arm distribution is thinner than OpenVLA's. Use the right tool for the surface.

## Part C — The per-surface decision, revisited

The chapter 01 rubric's surface table, now with all five families:

| Surface | First-choice | Fallback | When to escalate |
|---|---|---|---|
| **Mobile manipulation** | π₀.₅ | OpenVLA | Octo if latency critical |
| **Humanoid** | GR00T N1(.5) | π₀ | Full fine-tune with mod-110 whole-body control |
| **Bimanual dexterous** | RDT-1B | π₀ (bimanual slice) | Diffusion head distilled for latency |
| **Dexterous single-hand** | π₀ or RDT-1B | OpenVLA fine-tune | Hand off to `fine-tuning-engineer` for specialised post-train |
| **Surgical** | OpenVLA fine-tuned on in-house corpus | π₀ post-train | Mod-111 safety certification |
| **Latency-critical manipulation** | Octo-base | π₀ (chunk + no diffusion) | Avoid RDT-1B (diffusion sampling cost) |
| **Language-flexible multi-task** | OpenVLA | π₀ | GR00T if humanoid |

Chapter 10's standard pins this table verbatim and adds the per-row rationale.

## Hand-offs — where this chapter stops

- **To mod-104** — Isaac Sim / Isaac Lab, the synthetic-data substrate GR00T's `GR00T-Mimic` and `GR00T-Dreams` live in.
- **To mod-105** — sim-to-real, especially domain randomisation applied to GR00T's synthetic-data pipeline.
- **To mod-110** — locomotion / whole-body control; the GR00T output's inner-loop consumer.
- **To the `fine-tuning-engineer` peer** — the deep post-training recipe on GR00T, RDT-1B, or their fine-tunes. This chapter writes the robotics-side inputs; the peer picks the recipe.

## Summary

- **Isaac GR00T N1(.5)** — NVIDIA's open-weights humanoid-focused VLA. Dual-system (VLM reasoning + diffusion action expert) architecture; pretrained on real teleop + Isaac-Sim synthetic humanoid data. The humanoid-surface first-choice.
- **RDT-1B** — Tsinghua's open-weights 1B-parameter diffusion-transformer VLA. Bimanual-heavy pretrain; diffusion head represents multi-modal action distributions. The dexterous-bimanual-surface first-choice.
- Both are **surface-specific** and intentionally not OXE-anchored at pretrain; both pass the chapter 09 OXE-held-out eval as a generalisation check.
- **GR00T composes with mod-110** for whole-body locomotion; **RDT-1B's diffusion-sampling cost** is the production bottleneck that chapter 10's standard calls out as a deployment risk.
- The **completed per-surface rubric** now covers mobile-manipulation (π₀.₅), humanoid (GR00T), bimanual-dexterous (RDT-1B), dexterous-single-hand (π₀), and surgical (OpenVLA fine-tune); chapter 10 pins the table.

Chapter 07 shifts to the layer every VLA shares — the pretrained visual encoder — and writes the robotics-specific decision grid the module stands on.
