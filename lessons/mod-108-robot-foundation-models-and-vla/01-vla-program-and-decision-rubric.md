# The VLA Program and the Per-Deployment-Surface Decision Rubric

## Motivation

Mod-106 shipped the imitation-learning (IL) program: the decision rubric, the ACT + ALOHA bimanual recipe, Diffusion Policy for single-arm dexterous visuomotor tasks, the demonstration-collection program, the LeRobot dataset-versioning convention, and the robotics-specific visual-encoder standard. Mod-107 shipped the reinforcement-learning (RL) program on top of the massively-parallel training harness from mod-105. Those two modules cover every policy the organisation trains **task-by-task** — one policy per task family, one checkpoint per deployment.

This module is the exit from that regime. Since 2022 the field has produced a different kind of policy: a **Vision-Language-Action (VLA) foundation model** — a single network that consumes image streams, natural-language task instructions, and proprioceptive state, and emits action tokens or continuous actions for many task families and often many embodiments. RT-1 (Google 2022), RT-2 (Google 2023), the Open X-Embodiment collaboration and RT-X (DeepMind + 21 institutions, 2023), OpenVLA (Stanford + MIT 2024), Octo (Berkeley + Stanford 2024), π₀ (Physical Intelligence 2024), NVIDIA Isaac GR00T N1 (NVIDIA 2024–2026), and RDT-1B (Tsinghua 2024) are the lineage.

At staff altitude the robotics-ML engineer does not "train a VLA from scratch" — in 2026 only a small number of industrial labs do that, and the recipe is still moving fast. They also do not simply "use whichever open-weight VLA Twitter is excited about this quarter." They author the organisation's **VLA program**: the decision rubric that picks a VLA family per deployment surface, the fine-tune recipe on a subset of Open X-Embodiment that generalises to a new embodiment, the composition with language-grounded planners (SayCan, Code-as-Policies, ReKep) when long-horizon reasoning is required, and the evaluation plan (plus the robotics-specific hallucination / grounding / constraint-violation reporting standard) that any VLA promotion is gated on.

This chapter writes the program, the per-deployment-surface rubric, and the module's boundaries to mod-106 (IL — the recipe VLA post-training builds on), mod-107 (RL — the offline-RL recipe VLA value pretraining consumes), mod-109 (manipulation at depth — the downstream consumer for manipulation surfaces), mod-110 (locomotion / whole-body — the downstream consumer for humanoid surfaces), mod-111 (deployment and safety — the eval-contract consumer), and the four peer tracks this module explicitly hands off to.

## Learning objectives

- Define a **VLA** at engineer depth — the three-stream (vision, language, proprio) input, the discrete-token / continuous-action / diffusion-head / flow-matching-head output choices, and the "generalist" vs "specialist" split.
- Name the **five VLA families** the module ships as the comparison portfolio — **OpenVLA**, **Octo**, **π₀**, **Isaac GR00T N1**, **RDT-1B** — and the one closed-source reference (**RT-2**) every engineer reads at depth.
- State the **four deployment surfaces** the rubric defends per-family choice against — **mobile manipulation, humanoid, dexterous, surgical** — and the per-surface trade-offs.
- Name the **six deliverables** this module produces and how they flow into mod-109, mod-110, mod-111, mod-112, project-102, and the four peer tracks.
- Pin the **four peer hand-offs** — `senior-agentic-ai-engineer` for deep agent orchestration, `fine-tuning-engineer` for SFT / PEFT / LoRA / RLHF / DPO on VLA corpora, `nlp-engineer` for the language-side of the VLA, `ai-eval-engineer` for app-layer agent-loop evaluation.
- Author a **per-deployment-surface decision rubric** mapping (embodiment, task horizon, demo budget, compute ceiling, latency budget, safety envelope) to a VLA family + fine-tune recipe.

## What a VLA is, at engineer depth

A Vision-Language-Action model has three input streams and one output stream.

### The three input streams

1. **Vision** — a stack of RGB frames, typically from multiple cameras (wrist, overhead, third-person). Encoded by a pretrained vision backbone (chapter 07 is the long version — DINOv2, SigLIP, R3M, VIP, Voltron, MVP are the options). Output is a sequence of patch tokens (ViT-style) or a pooled feature vector, concatenated per camera.
2. **Language** — a natural-language task instruction ("pick up the red block and place it on the blue plate"). Tokenised by the model's language tokeniser; embedded by its language encoder.
3. **Proprioception** — the robot's joint positions, joint velocities, gripper state, and (for mobile bases) base pose. Typically tokenised either as a short sequence of real-valued vectors projected through a linear layer, or discretised and fed as additional tokens into the language stream.

### The one output stream

The action head is the design knob that separates VLA families from each other.

| Action-head family | Output | VLA examples |
|---|---|---|
| **Discrete action tokens** | One token per action dimension per timestep, from a learned or fixed vocabulary (e.g. RT-2's 256-bin discretisation of each joint) | RT-1, RT-2, OpenVLA |
| **Continuous action regression** | Direct real-valued action vector, often with a small MLP or L1-regression head | Octo (default head), RDT-1B (base) |
| **Diffusion head** | A denoising model (U-Net or transformer) over action chunks; action is sampled via DDPM / DDIM | RDT-1B, Octo (diffusion variant) |
| **Flow-matching head** | A continuous-time flow model over action chunks; cheaper sampling than diffusion | π₀, π₀.₅ |

Chapters 03–06 cover each family in detail; the family the rubric picks depends mostly on the action head and the degree of cross-embodiment pretraining the model has absorbed.

### Generalist vs specialist

A **generalist VLA** is pretrained on a broad corpus — Open X-Embodiment is the canonical one, with ~22 embodiments and ~1 M trajectories — and fine-tuned per deployment. A **specialist VLA** is trained from scratch (or from a vision-language-model backbone) on a single-embodiment corpus for a single task family.

The 2026 rule-of-thumb: *specialists are not worth it below the Open X-Embodiment scale of pretraining data*. If the team has a few thousand demos for a single embodiment, the right move is to fine-tune a generalist — OpenVLA or π₀ or Octo — not to pretrain a specialist from scratch. Scratch-training is Physical Intelligence / NVIDIA / Google scale work.

## Why VLA, when the default is IL

Mod-106's IL program argued that IL wins the trade-off whenever the task is demonstrable, short, and reward-hard-to-specify. Mod-107's RL program wins the mirror case. The VLA argument is a third axis entirely: *when do you need a single model to cover many task shapes and generalise across embodiments?*

### The three regimes where a VLA earns its slot

1. **Multi-task generalist policies.** A mobile-manipulation robot that must do a dozen task families (pick-and-place of varied objects, drawer-open, wiping, pouring, folding) at mediocre reliability each is a better fit for a VLA than a dozen individual IL policies. The IL program is per-task; a VLA amortises the backbone cost.
2. **Cross-embodiment transfer.** When the team buys a new arm or a new robot and needs a baseline policy in weeks, not months, a VLA pretrained on Open X-Embodiment (which includes that arm or one close enough) is the warm start no per-task IL recipe matches.
3. **Language-conditioned generalist behaviour.** A deployment where operators or users describe tasks in natural language at runtime ("clear the table", "bring the mug from the kitchen"), rather than selecting from a fixed task menu, is only solvable with a language-conditioned policy. VLA is that policy.

### Three regimes where VLA is **not** the tool

- **Single-task dexterous precision at the limit of IL.** The 2026 Diffusion Policy recipe still outperforms every open VLA on a single-task in-distribution benchmark where ~1000 demos exist. If you ship one task to one arm forever, mod-106 wins.
- **Reward-well-specified locomotion / whole-body gait.** PPO on the massively-parallel sim harness (mod-107 ch 03; mod-110 is downstream of this) dominates VLAs on gait tasks — VLAs do not yet credibly ship whole-body locomotion.
- **Hard real-time control inside the inner control loop.** VLA inference latency is in the 10–100 ms range (chapter 03–06 cover the specifics); a 1 kHz joint-torque controller is not a VLA's job. The VLA sits on top of the base controller, not inside it.

### The historical curve

- **2017–2022 — vision-language-models at scale.** CLIP (2021), Flamingo (2022), PaLI (2022) established the VLM backbone that VLAs would later inherit.
- **2022 — RT-1 (Google).** First credible transformer-based robot-task policy at the scale of 130k demonstrations, 744 tasks, 13 robots. Discrete action tokens; the recipe VLA literature built on.
- **2023 — RT-2 (Google).** Co-fine-tune a VLM (PaLI-X / PaLM-E) on robot data; discretise actions as extra tokens. The result: a single network that answers "what action should the robot take?" as if it were another VQA question. Closed-source; the canonical reference the field reads.
- **2023 — Open X-Embodiment + RT-X (DeepMind + 21 institutions).** Pooled trajectory corpus across 22 embodiments; co-trained RT-1-X and RT-2-X showing positive transfer across embodiments. The dataset is this module's data substrate.
- **2024 — OpenVLA (Stanford + MIT).** Open-weights 7B-parameter Llama-2-based VLA fine-tuned on OXE; the community reference the rest of the module benchmarks against. SigLIP + DINOv2 visual tower.
- **2024 — Octo (Berkeley + Stanford).** Open-weights transformer-decoder generalist with a small-model deployment target (27 M / 93 M params). Multiple action-head options.
- **2024 — π₀ (Physical Intelligence).** Open-weights 3B-parameter VLA with a flow-matching action head on top of a PaliGemma VLM. Bimanual + mobile manipulation evidence. First strong non-Google VLA at scale.
- **2024 — RDT-1B (Tsinghua).** Open-weights 1B-parameter diffusion-head bimanual VLA. The diffusion-head reference on OXE-scale data.
- **2024–2026 — NVIDIA Isaac GR00T N1 (and N1.5).** Humanoid-focused VLA pretrained on synthetic data from Isaac Sim + real teleoperation data; the humanoid-surface reference the rubric defends.
- **2025 — π₀.₅ (Physical Intelligence).** The open-weights post-training update to π₀; the in-production-today reference for mobile-manipulation surfaces.

## The six module deliverables

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **VLA family comparison** — RT-1 / RT-2 / RT-X foundational read, plus the five open families (OpenVLA, Octo, π₀, GR00T N1, RDT-1B) | Ch 02–06 | Mod-109, mod-110, project-102, every VLA project |
| 2 | **The OpenVLA fine-tune recipe on a subset of OXE** that generalises to a new embodiment | Ch 03 | Project-102; every team adopting a VLA on a new arm |
| 3 | **Visual-encoder standard for VLA** — DINOv2 / SigLIP as general-purpose encoders; R3M / VIP / Voltron / MVP as robotics-specific pretrained representations; the defended choice per surface | Ch 07 | Mod-106's visual-encoder standard (co-authored with the CV peer); every VLA recipe |
| 4 | **Language-grounded planning composition** — SayCan, Code-as-Policies, ReKep keypoint-constraint planning, composed with a VLA policy as the low-level executor | Ch 08 | Mod-109 long-horizon tasks; `senior-agentic-ai-engineer` peer hand-off |
| 5 | **VLA evaluation plan + hallucination / grounding / constraint-violation reporting standard** | Ch 09 | Mod-111 deployment gate; mod-112 program leadership; `ai-eval-engineer` peer |
| 6 | **The VLA standard + four peer hand-offs** — the single-document version of (1)–(5) plus the contracts to the agentic-AI, fine-tuning, NLP, and AI-eval peers | Ch 10 | Mod-112; every VLA project |

The staff-level deliverable the module culminates in is **the VLA standard + the four peer hand-offs**, authored in chapter 10, defended at design review, versioned, and reviewed quarterly.

## The per-deployment-surface decision rubric

The rubric a staff engineer uses to pick a VLA family for a new deployment.

### Step 1 — Which deployment surface?

A deployment surface is not "a robot". It is **(embodiment class, task class, operational envelope)** — the three-tuple that determines what the VLA is actually asked to do in production. The four surfaces the rubric defends:

| Surface | Embodiment examples | Task class | Operational envelope |
|---|---|---|---|
| **Mobile manipulation** | Spot-with-arm, Stretch, mobile Franka, ARMAR, dual-arm wheeled bases | Pick-and-place, drawer-open, long-horizon household / warehouse | 30 cm/s base, 0.5 m/s arm tip, safety-rated bumpers / E-stops |
| **Humanoid** | Figure 01/02, Tesla Optimus, Unitree H1/G1, Agility Digit, Boston Dynamics Atlas Electric, NVIDIA GR00T reference humanoid | Whole-body manipulation + locomotion, bipedal workcell interaction | 1 m/s walking, whole-body contact, fall-recovery envelope |
| **Dexterous** | Shadow Dexterous Hand, Allegro, LEAP, Inspire | High-DoF in-hand manipulation, fine assembly | Fingertip-contact-rich, sub-mm accuracy, fast (10–100 Hz) control |
| **Surgical** | Intuitive da Vinci, Johnson & Johnson Ottava, STAR, MIT MIRA, raven research platforms | Suturing, resection, retraction; master-slave telemanipulation baseline | Sub-mm, latency-sensitive, safety-regulated (FDA class II/III) |

### Step 2 — Which VLA family?

| Surface | First-choice VLA | Fallback | Why |
|---|---|---|---|
| **Mobile manipulation** | **π₀.₅** (flow-matching, bimanual + base) | **OpenVLA** (if flow-matching tooling unavailable) | π₀.₅ is the strongest mobile-manipulation evidence in 2026; open-weights; flow-matching head cheaper than diffusion |
| **Humanoid** | **NVIDIA Isaac GR00T N1(.5)** | **π₀** | GR00T is humanoid-specific pretrained (synthetic + real teleop); the Isaac ecosystem simplifies sim-to-real |
| **Dexterous** | **RDT-1B** (diffusion head, bimanual pretrain) | **π₀** | Diffusion head is the dexterous-manipulation reference for multi-modal action distributions; OXE has bimanual-dexterous data |
| **Surgical** | **OpenVLA fine-tuned on in-house surgical corpus** + surgical-specific post-training by the fine-tuning peer | **π₀** fine-tuned on surgical corpus | No off-the-shelf VLA is surgical-ready; the surface requires fine-tune + certification work this module scopes but mod-111 ships |

This table is the staff-level deliverable the rubric produces. The chapters 03–06 fill in the rationale per row; chapter 10 writes the standard.

### Step 3 — Fine-tune or use as-is?

A pretrained VLA on OXE will perform at some non-zero level on your embodiment even with zero fine-tuning (the "zero-shot OXE" claim in every VLA paper). In practice:

- **Zero-shot** — only defensible for prototype demos, not deployments. The OXE pretraining distribution is wide but shallow; your embodiment and camera setup are almost certainly OOD.
- **Few-shot fine-tune (50–500 demos)** — the 2026 default for a new deployment. Chapter 03's OpenVLA fine-tune recipe is the canonical walk-through; it generalises to the five open families with recipe-specific adaptations in ch 04–06.
- **Full fine-tune (1000+ demos, multiple embodiments)** — when the deployment is at scale and the demo budget permits. Hand off the deep SFT / PEFT / LoRA / RLHF / DPO recipe to the `fine-tuning-engineer` peer; this module writes the robotics-specific reward and eval harness the peer runs against.

### Step 4 — Compose with a planner or run end-to-end?

A VLA is a *policy*, not a *planner*. Long-horizon tasks (clear the table; prepare breakfast; disassemble a device) require something above the VLA that decomposes the task into VLA-executable subtasks. Chapter 08 is the long version; the rubric is:

| Horizon | Composition | Chapter |
|---|---|---|
| ≤ 20 s, single phase | VLA end-to-end | — |
| 20 s – 3 min, few subtasks | **SayCan**-style value-grounded LLM plan → VLA subtask execution | Ch 08 |
| 3 min+, rich scene with geometric constraints | **Code-as-Policies** / **ReKep** keypoint-constraint planning → VLA execution | Ch 08 |
| Agent-loop with external tools, multi-turn language | Hand off to `senior-agentic-ai-engineer` peer's agent loop; VLA is a tool the agent calls | Ch 10 |

### Step 5 — What is the evaluation and reporting regime?

Every VLA promotion passes chapter 09's evaluation plan:

- **In-distribution eval** on the task-specific manipulation / mobile-manipulation benchmark suite — LIBERO, SimplerEnv, CALVIN, LangTable, RoboCasa, or the team's fine-tune eval set, chosen per surface.
- **Generalisation eval** on an OXE-held-out subset.
- **Grounding eval** — does the VLA execute the *instructed* task, not a visually-similar neighbour?
- **Constraint-violation eval** — does the VLA respect operational envelope limits (collision, speed, workspace)?
- **Hallucination eval** — does the VLA refuse tasks it cannot execute, or does it confabulate? The robotics-specific equivalent of the LLM hallucination reporting standard; chapter 09 writes it.

All of the above with ≥ 50 trials per condition, Wilson or Clopper-Pearson CIs, and a documented seed set (chapter 09 adopts mod-107's reporting discipline). The `ai-eval-engineer` peer's deeper statistical machinery and app-layer agent-loop eval sit downstream.

## Where the module meets the rest of the stack

```
   +-----------------+   +-----------------+   +-----------------+
   | Mod-106 (IL)   |   | Mod-107 (RL)    |   | Mod-105         |
   | - IL recipes   |   | - offline RL    |   | - sim-to-real   |
   | - LeRobot ds   |   | - reward eng.   |   | - training      |
   | - vis-encoder  |   | - reporting std |   |   harness       |
   +--------+-------+   +--------+--------+   +--------+--------+
            |                    |                     |
            v                    v                     v
   +----------------------------------------------------------+
   | Mod-108 — Robot foundation models + VLA (THIS MODULE)    |
   |                                                          |
   | - per-surface VLA rubric                                 |
   | - RT-1 / RT-2 / RT-X foundational read                   |
   | - OpenVLA fine-tune recipe on OXE                        |
   | - Octo / π₀ / GR00T / RDT-1B walkthroughs                |
   | - VLA visual-encoder standard                            |
   | - SayCan / CaP / ReKep composition                       |
   | - VLA eval plan + hallucination/grounding standard       |
   | - VLA standard + four peer hand-offs                     |
   +---------+---------------------------------+--------------+
             |                                 |
             v                                 v
   +----------------+      +-----------------+     +------------------+
   | Mod-109       |      | Mod-110         |     | Mod-111           |
   | Manipulation  |      | Locomotion /    |     | Deployment +      |
   | at depth      |      | whole-body      |     | safety            |
   +---------------+      +-----------------+     +-------------------+
             |                    |                      |
             +----------+---------+----------+-----------+
                        |         |          |
                        v         v          v
        +-------------------+  +----------+  +---------------------+
        | senior-agentic-ai |  | fine-    |  | nlp-engineer /      |
        | peer (L40)        |  | tuning   |  | ai-eval-engineer    |
        | agent orchestr'n  |  | peer     |  | peers (both L30)    |
        |                   |  | (L30)    |  |                     |
        +-------------------+  +----------+  +---------------------+
```

- **Upstream to mod-106.** IL recipes (BC, ACT, Diffusion Policy) are the policy-head substrate; the LeRobot dataset-versioning convention is the data substrate; the visual-encoder standard from mod-106 ch 08 is the input substrate chapter 07 of this module layers VLA-specific trade-offs on.
- **Upstream to mod-107.** Offline RL (chapter 05 of mod-107) is the value-pretraining recipe on logged corpora the VLA consumes when a value head is wanted. Reward engineering (chapter 07) governs any RL fine-tune of a VLA.
- **Upstream to mod-105.** The sim-to-real program and massively-parallel harness underpin synthetic-data scaling for VLA pretraining (GR00T especially leans on this).
- **Downstream to mod-109.** Long-horizon manipulation consumes this module's VLA + planner composition; the dexterous-surface VLA (RDT-1B / π₀) plugs directly into mod-109 recipes.
- **Downstream to mod-110.** The humanoid-surface VLA (GR00T N1) is a mod-110 input; mod-110's locomotion RL recipe composes with the VLA upper body.
- **Downstream to mod-111.** The VLA eval plan from chapter 09 feeds the mod-111 deployment eval-contract gate.
- **Sideways to `senior-agentic-ai-engineer`** (peer, level 40). Deep agent orchestration — multi-turn LLM-in-the-loop, tool use, long-horizon planning with external state — belongs to that peer. This module's chapter 08 scoping is deliberately shallow: enough to compose a VLA as a subtask-executor under SayCan / CaP / ReKep; not enough to re-author the peer's agent-loop work.
- **Sideways to `fine-tuning-engineer`** (peer, level 30). Deep post-training recipes (SFT / PEFT / LoRA / RLHF / DPO) applied to VLA corpora are the peer's authority. This module writes the robotics-specific input the peer consumes: data shape, reward, eval; the peer picks the recipe and runs it.
- **Sideways to `nlp-engineer`** (peer, level 30). The language-side of VLA — tokeniser choice, prompt formatting, instruction-tuning data, multilingual support, PII handling — is the peer's authority. This module writes the robotics-side language contract; the peer owns the NLP choices.
- **Sideways to `ai-eval-engineer`** (peer, level 30). App-layer agent-loop evaluation (multi-turn eval, LLM-as-judge, red-teaming) is the peer's authority. This module writes the VLA-level evaluation; agent-loop eval that composes multiple VLA calls through a planner belongs to the peer.

## Common bugs the engineer debugs quarterly

- **"OpenVLA zero-shots on our arm at 10 % success."** OXE pretraining is wide but shallow; your camera intrinsics, gripper geometry, or wrist placement are OOD. Chapter 03's fine-tune recipe starts with 50 demos and lifts to 70–90 % before plateauing; "zero-shot works" is a demo claim, not a production claim.
- **"The VLA executes a visually-similar but semantically-different task."** Grounding failure. The instruction said "pick up the red block"; the model picked up the red ball because the training distribution's "red" + "round-ish object" coupling dominates. Chapter 09's grounding eval catches this.
- **"The VLA refuses tasks it clearly can do when the phrasing shifts."** Language brittleness. The instruction-tuning distribution is narrower than production phrasing. Hand off to the `nlp-engineer` peer; co-author an instruction-augmentation pass.
- **"π₀ generalises on Franka in sim; regresses on real Franka."** Visual-encoder domain gap. Chapter 07's encoder standard pins the encoder choice per surface; the common fix is to switch from SigLIP-only to DINOv2 + SigLIP concatenation, or to add 10 real-robot demos per deployment pose.
- **"GR00T N1 works for upper-body manipulation on our humanoid; whole-body fails."** GR00T's whole-body story depends on the locomotion controller mod-110 ships separately; the VLA produces upper-body + base intent, not foot contacts. Compose with the mod-110 whole-body controller; do not expect the VLA to replace it.
- **"RT-2 reproduces at paper quality on our setup."** RT-2 is closed-source; nobody reproduces at paper quality without Google's PaLI-X backbone. Read RT-2 as the inspiration for RT-X / OpenVLA; do not budget for RT-2 reproduction.
- **"SayCan gave a 10-step plan; the VLA failed on step 3 and SayCan did not replan."** Chapter 08's composition requires replanning when the VLA signals failure; without it, long-horizon fails silently. The `senior-agentic-ai-engineer` peer owns the robust-replanning version.
- **"Our eval shows 85 % success; the deployment fails every third episode."** Eval distribution does not match deployment distribution. Chapter 09's evaluation plan requires a deployment-mirror eval slice updated per deployment pose; "eval on LIBERO" alone does not predict deployment.

## Summary

- **VLA earns its slot** where IL cannot — multi-task generalist policies, cross-embodiment transfer, and language-conditioned behaviour. Everywhere else, mod-106's IL program or mod-107's RL program is the default.
- The module ships a **comparison portfolio of five open VLA families** (OpenVLA, Octo, π₀, GR00T N1, RDT-1B) plus the **RT-1 / RT-2 / RT-X foundational read**. The per-surface rubric defends the family choice.
- The module ships **six deliverables**: VLA family comparison, OpenVLA fine-tune recipe on OXE, VLA visual-encoder standard, language-grounded planning composition, VLA eval + hallucination / grounding / constraint-violation reporting standard, and the VLA standard + four peer hand-offs.
- **Four peer hand-offs**: `senior-agentic-ai-engineer` (deep agent orchestration), `fine-tuning-engineer` (deep post-training), `nlp-engineer` (language-side of VLA), `ai-eval-engineer` (app-layer agent-loop evaluation). Chapter 10 writes the contracts.
- Boundaries: **mod-105 / 106 / 107** are upstream; **mod-109 / 110 / 111** are downstream; **mod-112** picks up the standard-maintenance cadence.

Chapter 02 reads RT-1, RT-2, and the Open X-Embodiment / RT-X paper at engineer depth — the three papers every chapter 03–06 recipe traces back to.
