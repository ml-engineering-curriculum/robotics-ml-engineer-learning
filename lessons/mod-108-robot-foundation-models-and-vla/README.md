# mod-108-robot-foundation-models-and-vla: Robot Foundation Models and Vision-Language-Action (VLA) Models

**Estimated effort:** 20 hours

## What this module does

Mod-106 shipped the imitation-learning (IL) program — the task-by-task recipes (BC, ACT, Diffusion Policy), the demonstration-collection discipline, the LeRobot dataset-versioning convention, and the robotics-specific visual-encoder standard. Mod-107 shipped the reinforcement-learning (RL) program on top of the massively-parallel training harness from mod-105. Those two modules cover every policy the organisation trains **one task at a time** — one checkpoint per deployment.

This module is the exit from that regime. Since 2022 the field has produced a different kind of policy: a **Vision-Language-Action (VLA) foundation model** — a single network that consumes image streams, natural-language task instructions, and proprioceptive state, and emits actions for many task families and often many embodiments. RT-1 (Google 2022), RT-2 (2023), Open X-Embodiment and RT-X (DeepMind + 21 institutions 2023), OpenVLA (Stanford + MIT 2024), Octo (Berkeley + Stanford 2024), π₀ (Physical Intelligence 2024), NVIDIA Isaac GR00T N1 (2024–2026), and RDT-1B (Tsinghua 2024) are the lineage.

At staff altitude the robotics-ML engineer does not "train a VLA from scratch" — in 2026 only a small number of industrial labs do that. They also do not blindly use whichever open-weight VLA is topping leaderboards this quarter. They author the organisation's **VLA program**: the decision rubric that picks a VLA family per deployment surface, the fine-tune recipe on a subset of Open X-Embodiment that generalises to a new embodiment, the composition with language-grounded planners (SayCan, Code-as-Policies, ReKep) when long-horizon reasoning is required, and the evaluation plan plus robotics-specific hallucination / grounding / constraint-violation reporting standard that any VLA promotion is gated on.

The module ships six deliverables the organisation adopts:

1. The **VLA family comparison** — RT-1 / RT-2 / Open X-Embodiment / RT-X as the foundational read, plus the five open families (OpenVLA, Octo, π₀, GR00T N1, RDT-1B) at engineer depth.
2. The **OpenVLA fine-tune recipe on a subset of OXE** that generalises to a new embodiment — the "ship a VLA fine-tune" learning objective's working artefact.
3. The **visual-encoder standard for VLA** — DINOv2 / SigLIP as general-purpose; R3M / VIP / Voltron / MVP as robotics-specific pretrained representations; the defended choice per surface.
4. The **language-grounded planning composition** — SayCan, Code-as-Policies, ReKep keypoint-constraint planning, composed with a VLA policy as the low-level executor.
5. The **VLA evaluation plan + hallucination / grounding / constraint-violation reporting standard** — the robotics-specific extension of the AI-eval reporting conventions.
6. The **VLA standard + four peer hand-offs** — the single-document version of (1)–(5) plus the contracts to the `senior-agentic-ai-engineer`, `fine-tuning-engineer`, `nlp-engineer`, and `ai-eval-engineer` peers.

The staff-level deliverable the module culminates in is **the VLA standard + the four peer hand-offs**, authored in chapter 10, defended at design review, versioned, and reviewed quarterly.

## Learning objectives

- Read **RT-1, RT-2, and the Open X-Embodiment / RT-X paper** at engineer depth; ship a **VLA fine-tune on a subset of Open X-Embodiment** that generalises to a new embodiment.
- Compare open VLA families — **OpenVLA** (Llama-based), **Octo** (transformer-decoder generalist), **π₀** (Physical Intelligence, flow-matching head), **NVIDIA Isaac GR00T N1** (humanoid-focused), **RDT-1B** (diffusion head for bimanual) — and defend the staff-level choice per deployment surface (humanoid, mobile-manipulation, dexterous, surgical).
- Pick the **pretrained visual-encoder standard** — **DINOv2 / SigLIP** as general-purpose encoders; **R3M / VIP / Voltron / MVP** as robotics-specific pretrained representations — and defend the choice.
- Ship **language-grounded planning** — **SayCan**, **Code-as-Policies**, **ReKep** keypoint-constraint planning — composed with a VLA policy as the low-level executor; hand off the deep agent-orchestration layer to `senior-agentic-ai-engineer` (peer, level 40).
- Author the **VLA evaluation plan** — Open X-Embodiment eval, Google RT-2 eval, Octo eval, the task-specific manipulation / mobile-manipulation benchmark suite — and the **robotics-specific hallucination / grounding / constraint-violation reporting standard**.
- Hand off deep post-training recipe (**SFT / PEFT / LoRA / RLHF / DPO on VLA corpora**) to `fine-tuning-engineer` (peer, level 30); hand off the **language-side of VLA** to `nlp-engineer` (peer, level 30); hand off **app-layer agent-loop evaluation** to `ai-eval-engineer` (peer, level 30).

## Lecture chapters

1. [01 — The VLA program and the per-deployment-surface decision rubric](01-vla-program-and-decision-rubric.md)
2. [02 — RT-1, RT-2, and the Open X-Embodiment / RT-X foundational read](02-rt1-rt2-rtx-foundational-read.md)
3. [03 — OpenVLA — the Llama-based VLA fine-tune on Open X-Embodiment](03-openvla-fine-tune-on-open-x-embodiment.md)
4. [04 — Octo — the transformer-decoder generalist policy](04-octo-generalist-policy.md)
5. [05 — π₀ — the flow-matching VLA from Physical Intelligence](05-pi-zero-flow-matching-vla.md)
6. [06 — NVIDIA Isaac GR00T N1 and RDT-1B — humanoid and bimanual-dexterous VLAs](06-isaac-groot-and-rdt-1b.md)
7. [07 — The visual-encoder standard for VLA](07-visual-encoder-standard-for-vla.md)
8. [08 — Language-grounded planning — SayCan, Code-as-Policies, and ReKep](08-language-grounded-planning-saycan-codeaspolicies-rekep.md)
9. [09 — The VLA evaluation plan and the robotics-specific hallucination / grounding / constraint-violation reporting standard](09-vla-eval-plan-and-reporting-standard.md)
10. [10 — The VLA standard and the four peer hand-offs](10-vla-standard-and-peer-handoffs.md)

## Exercises

1. [exercise-01 — RT-1 / RT-2 / RT-X foundational read](exercises/exercise-01-rt-1-rt-2-rt-x-foundational-read.md)
2. [exercise-02 — OpenVLA fine-tune on a subset of Open X-Embodiment](exercises/exercise-02-openvla-fine-tune-on-open-x-embodiment.md)
3. [exercise-03 — Octo generalist policy walkthrough](exercises/exercise-03-octo-generalist-policy-walkthrough.md)
4. [exercise-04 — π₀ flow-matching VLA walkthrough](exercises/exercise-04-pi-zero-flow-matching-vla-walkthrough.md)
5. [exercise-05 — Isaac GR00T + RDT-1B walkthrough](exercises/exercise-05-isaac-groot-humanoid-foundation-model-walkthrough.md)
6. [exercise-06 — Visual-encoder standard — DINOv2 / SigLIP / R3M / VIP](exercises/exercise-06-visual-encoder-standard-dinov2-siglip-r3m-vip.md)
7. [exercise-07 — SayCan / Code-as-Policies / ReKep grounded planning](exercises/exercise-07-saycan-code-as-policies-rekep-grounded-planning.md)
8. [exercise-08 — VLA eval plan authoring](exercises/exercise-08-vla-eval-plan-authoring.md)
9. [exercise-09 — VLA hand-off contracts to fine-tuning / NLP / AI-eval peers](exercises/exercise-09-vla-handoff-contracts-to-fine-tuning-nlp-eval-peers.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary).
- **Mod-102** (dynamics and control — the base-controller layer every VLA's actions flow through).
- **Mod-103** (perception and state estimation — the observation stream VLAs consume).
- **Mod-104** (ROS 2, Gazebo, Isaac Sim + Isaac Lab, URDF / USD digital twin).
- **Mod-105** (sim-to-real program, including the massively-parallel RL *harness* GR00T's synthetic-data pipeline runs on).
- **Mod-106** (imitation learning — the IL recipe this module's VLA fine-tune extends; the visual-encoder standard this module's chapter 07 extends).
- **Mod-107** (reinforcement learning for robots — the offline-RL recipe this module's value-pretraining consumes; the reward-engineering discipline that governs VLA RL fine-tunes).
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 24 GB VRAM for LoRA; multi-GPU access — locally or cluster — for full fine-tune in exercise-02).
- A Hugging Face account for pulling OpenVLA / Octo / π₀ / RDT-1B checkpoints and OXE / LeRobot datasets.
- A Weights & Biases account; create a project `robotics-ml-mod-108`.
- API access to a capable LLM (Claude, GPT, or equivalent) for the exercise-07 planner composition.
- For exercise-05, access to Isaac Sim 4.x (NVIDIA-stack workstation).

## Structure

- `01-…md` … `10-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](https://github.com/ml-engineering-curriculum/robotics-ml-engineer-solutions) repo, generated separately).
- `labs/` — reserved for long-form labs; deep VLA integration labs are consolidated into **project-102** and **project-103**, not here.
- `quizzes/` — knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-109** — Manipulation at Production Depth. Consumes this module's VLA + planner composition for long-horizon manipulation; the dexterous-surface VLA (π₀ / RDT-1B) plugs directly into mod-109 recipes.
- **Mod-110** — Locomotion and Whole-Body Control. Consumes this module's humanoid-surface VLA (GR00T N1) as an upper-body policy composed with mod-110's RL-trained locomotion controller.
- **Mod-111** — Deployment and Safety Engineering. The eval-contract gate consumes this module's chapter-09 reporting (grounding / hallucination / constraint-violation) as the robotics-side input.
- **Mod-112** — Staff-Scope Program Leadership. Picks up the standard-maintenance and quarterly-review cadence this module's chapter 10 writes.
- **Project-102** — VLA Fine-Tune and Safe Deploy. The capstone project this module's fine-tune recipes + eval plan + deployment plumbing flow into end-to-end.
- **Project-103** — End-to-End Vertical Robotics System. The portfolio-scale capstone that composes IL + RL + VLA + sim-to-real + deployment.
- **`senior-agentic-ai-engineer` peer** (level 40) — deep agent orchestration authority; chapter 10 writes the VLA-as-executor hand-off this module scopes to.
- **`fine-tuning-engineer` peer** (level 30) — deep SFT / PEFT / LoRA / RLHF / DPO recipe authority; chapters 03 and 10 write the robotics-side-of-the-hand-off this peer consumes.
- **`nlp-engineer` peer** (level 30) — language-side authority; chapter 10 writes the hand-off this peer consumes.
- **`ai-eval-engineer` peer** (level 30) — app-layer agent-loop eval authority; chapters 09 and 10 write the hand-off.
- **`computer-vision-engineer` peer** (level 40) — backbone-portfolio authority; chapter 07 co-authors the encoder grid with this peer.
