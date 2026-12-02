# The Imitation-Learning Program and the Per-Task Decision Rubric

## Motivation

Mod-105 shipped the sim-to-real program: domain randomisation, system identification, residual policies, the massively-parallel RL training recipe, and the transfer-eval contract. Those deliverables tell a policy how to *transfer*. They do not tell the organisation *where the policy's behaviour comes from*. For most real-world manipulation tasks the organisation ships, the answer is neither "from an RL reward written by an engineer" nor "from a scripted controller." The answer is **from a demonstration** — a human teleoperator, a kinesthetic lead-through, or a procedurally generated expert trace that was good enough to imitate.

Imitation learning (IL) is the engineering discipline that turns demonstrations into policies. At the staff level, the robotics-ML engineer does not pick an IL algorithm per project — they **author the IL recipe standard** the organisation applies across task families, and defend the standard when peer teams want to deviate. This chapter frames the program, catalogues the five recipes the rest of the module ships, and writes the decision rubric that maps a task family to a recipe.

## Learning objectives

- Describe why **imitation learning**, not reinforcement learning, is the default policy-training paradigm for real-world manipulation under 2026 hardware and demonstration budgets.
- Name the **five IL recipes** this module ships — behavioral cloning (BC), DAgger, Action Chunking Transformer (ACT) + ALOHA, Diffusion Policy, hybrid BC + residual RL — and the task family each one earns.
- State the **six deliverables** the module produces and how they flow into mod-108 (VLA), mod-109 (manipulation at depth), mod-111 (deployment), and the `fine-tuning-engineer` peer's post-training work.
- Author a **per-task decision rubric** mapping *(bimanual / unimanual, mobile / fixed-base, dexterity, horizon, demonstration budget, visuomotor / state-only)* to a recipe.
- Pin the boundaries to the rest of the curriculum — **mod-107** (RL), **mod-108** (VLA / robot foundation models), **mod-109** (manipulation at production depth), and the **computer-vision peer** (visual-encoder choice) — so the IL recipe plugs in cleanly without re-authoring neighbours' work.

## Reading pointers

- Dean A. Pomerleau. *ALVINN: An Autonomous Land Vehicle in a Neural Network*. NIPS 1988. The origin paper for behavioral cloning on a robot.
- Stéphane Ross, Geoffrey J. Gordon, J. Andrew Bagnell. *A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning* (**DAgger**). AISTATS 2011. [arXiv:1011.0686](https://arxiv.org/abs/1011.0686). The covariate-shift fix that every IL-literate engineer cites in review.
- Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn. *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (**ACT + ALOHA**). RSS 2023. [arXiv:2304.13705](https://arxiv.org/abs/2304.13705). The recipe behind every bimanual teleop deployment this module touches.
- Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song. *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*. RSS 2023 / IJRR 2024. [arXiv:2303.04137](https://arxiv.org/abs/2303.04137). The current staff-level default for single-arm dexterous visuomotor tasks.
- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117).
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126).
- Cheng Chi, Zhenjia Xu, Chuer Pan, Eric Cousineau, Benjamin Burchfiel, Siyuan Feng, Russ Tedrake, Shuran Song. *Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots* (**UMI**). RSS 2024. [arXiv:2402.10329](https://arxiv.org/abs/2402.10329).
- Alexander Khazatsky, Karl Pertsch, et al. *DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset*. RSS 2024. [arXiv:2403.12945](https://arxiv.org/abs/2403.12945).
- HuggingFace. [`lerobot`](https://github.com/huggingface/lerobot) — the dataset + policy framework this module adopts as the reference substrate.
- Rhys Johannink, Shikhar Bahl, et al. *Residual Reinforcement Learning for Robot Control*. ICRA 2019. [arXiv:1812.03201](https://arxiv.org/abs/1812.03201). The reference for the **hybrid BC + residual RL** recipe.

## Why imitation learning, not RL, is the default

Reinforcement learning is the paradigm every curriculum opens with. In practice, for the manipulation and whole-body-control tasks real robotics teams ship in 2026, IL is the default and RL is the exception. The reason is a budget argument.

### The three budgets an IL program trades against

1. **Demonstration budget.** How many teleoperated episodes can you collect per task? A 2-operator rig running 8 hours a day collects ~300–800 episodes/day. A 10-rig scaled operation is ~15,000 episodes/week before adjudication rejects. That number is finite and expensive, and it caps what IL alone can do.
2. **Reward-design budget.** How much engineering time can go into writing reward functions, shaping terms, curriculum, and termination predicates per task? For deformable, contact-rich, or long-horizon tasks this is high (the Rubik's cube dexterous-hand reward in OpenAI 2019 took months of tuning). For "pick object, place in bin" demonstrated 50 times, it is roughly zero — the demonstrator *was* the reward signal.
3. **Deployment budget.** How many real-robot hours can you spend training in the loop (RL) vs. collecting demos offline (IL)? Real-robot RL at the hardware available to most teams is still 10–100× slower per task than offline IL on human demos.

IL wins the trade the moment the task is (a) **demonstrable by a human operator**, (b) **short enough per episode that the demo budget is tractable**, and (c) **not well-specified by a shaped reward**. That covers almost every manipulation task the industry ships today — unload a dishwasher, fold laundry, insert a connector, pour from one container to another, open a drawer, pack a box.

RL remains the right tool when the task *is* well-specified by a reward (locomotion, athletic maneuvers, long-horizon exploration) or when human teleoperation is dominated by control latency / dimensionality (very dexterous in-hand reorientation, extremely fast motion). Mod-107 takes up those cases.

### The historical curve

- **1988 — ALVINN** (Pomerleau). Behavioral cloning on a NavLab from a single front-camera view and a human-steered dataset. The first working IL policy on a real robot.
- **2011 — DAgger** (Ross, Gordon, Bagnell). Formalised the *covariate-shift* failure of BC and gave the on-policy data-aggregation loop that fixes it. Still cited in every IL design review.
- **2018 — Energy-based / GAN IL** (Ho, Ermon *GAIL*; Finn, Levine *GCL*). An intellectual plateau: adversarial IL on simulated continuous-control tasks. Low adoption on physical robots.
- **2023 — ACT + ALOHA** (Zhao, Kumar, Levine, Finn). Action-chunking and the CVAE transformer head collapsed the compounding-error problem on bimanual teleop. Reproducible at a graduate-student budget; the first IL recipe many teams deployed in production.
- **2023 — Diffusion Policy** (Chi, Feng, Du, Xu, et al.). The denoising diffusion head, borrowed from generative imaging, modelled multi-modal action distributions BC could not. State-of-the-art on single-arm dexterous visuomotor tasks across LIBERO, Push-T, and real-world benchmarks.
- **2024 — Mobile ALOHA; UMI; DROID; ALOHA Unleashed; RoboSet**. Scaled demonstration programs: mobile manipulation; in-the-wild stick-gripper demonstrations that bypass the robot; the first open 500-hour / 85 k-episode manipulation corpus; the scaled-IL recipe for dexterous bimanual tasks; India-centric household task corpus.
- **2024–2026 — IL as the base of VLA** (mod-108). RT-2, OpenVLA, Octo, π0, GR00T all put a diffusion or transformer IL head on top of a vision-language backbone. IL is now the policy-head substrate for every robot foundation model worth shipping, which is why this module ships *before* mod-108.

## The five IL recipes this module ships

Each recipe gets one chapter (or more). The decision rubric later in this chapter ties them together.

| # | Recipe | One-line summary | Chapter | Earns |
|---|-------|-------|---------|-------|
| 1 | **Behavioral cloning (BC)** | Supervised regression from `obs → action` on demonstration data | Ch 02 | Baselines; short-horizon tasks with large demo budgets |
| 2 | **DAgger** | BC + on-policy data aggregation; expert labels the policy's own trajectories | Ch 02 | Tasks where the expert is still queryable and covariate shift is the bottleneck |
| 3 | **ACT + ALOHA** | Action-chunking transformer with a CVAE head; bimanual teleop recipe | Ch 03 | Bimanual, short-to-medium horizon; the ALOHA-family rig |
| 4 | **Diffusion Policy** | Denoising-diffusion visuomotor head; receding-horizon control | Ch 04 | Single-arm dexterous visuomotor tasks; multi-modal action distributions |
| 5 | **Hybrid BC + residual RL** | BC-trained base policy, residual network trained with on-robot RL | Ch 09 | Contact-rich tasks where BC alone is close but not precise enough |

**ACT + ALOHA, Diffusion Policy, and Hybrid BC + residual RL** are the three recipes a staff engineer defends by name. BC and DAgger are the floor — every engineer on the team must know them, but they are rarely the end state.

## The six deliverables the module produces

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **IL-recipe decision rubric** — the per-task-family map from task shape to recipe | Ch 01 (this chapter) + Ch 09 | Every new policy project |
| 2 | **ACT + ALOHA recipe** — bimanual teleop training template, with Mobile ALOHA / ALOHA Unleashed extensions | Ch 03, Ch 05 | Every bimanual deployment |
| 3 | **Diffusion Policy recipe** — visuomotor diffusion-head training template | Ch 04 | Every single-arm dexterous visuomotor deployment |
| 4 | **Teleoperation + demonstration-collection program** — rig standards, IOA, adjudication, failure-mode-catalog loop | Ch 06 | Every demonstration-driven project; mod-112 program leadership |
| 5 | **Demonstration-dataset-versioning convention** — LeRobot + HF Hub reference, DVC-equivalent for private corpora, Datasheets for Datasets | Ch 07 | Every policy that cites a dataset; mod-108 VLA fine-tune |
| 6 | **Robotics visual-encoder standard** — DINOv2 / SigLIP / R3M / VIP / Voltron / MVP decision grid, co-authored with the CV peer | Ch 08 | Every visuomotor policy; mod-108 |

Two cultural pieces travel with these deliverables:

- **A Datasheet-for-Datasets template.** Gebru et al. (CACM 2021). Every production demonstration corpus ships with a datasheet filled in.
- **A hand-off contract to the `fine-tuning-engineer` peer (level 30).** Deep post-training recipes — RLHF on preference pairs, DPO, large-scale PEFT (LoRA / QLoRA / IA3) of IL heads — are *their* portfolio scope. This module owns the pre-training IL recipe; they own the fine-tune. Chapter 09 pins the handshake.

## The decision rubric

A staff engineer facing a new task family asks five questions, in this order.

### Question 1 — Is the task demonstrable by a human teleoperator in under a minute per episode?

- **Yes** → IL is on the table. Continue.
- **No** → either break the task into shorter primitives (and apply IL per primitive) or push to RL (mod-107). *Example:* standing from a prone position for a humanoid is RL-shaped; folding a shirt is IL-shaped.

### Question 2 — Bimanual or unimanual? Mobile or fixed-base?

| Form factor | First-choice recipe |
|---|---|
| Fixed-base, 1 arm, visuomotor | **Diffusion Policy** (chapter 04) |
| Fixed-base, 2 arms (ALOHA-class) | **ACT + ALOHA** (chapter 03) |
| Mobile base + 2 arms | **Mobile ALOHA** extension (chapter 05) |
| Fixed-base, 1 arm, state-only (no camera) | **BC** or **ACT state-only variant** (chapter 02 / 03) |
| Dexterous hand (5+ fingers) with high-quality demos | **ACT** or **ALOHA Unleashed scaled-IL** (chapter 05) |

### Question 3 — How multi-modal is the action distribution given the observation?

If two expert demonstrations from the same initial state follow *different* action trajectories (e.g. "pick the cup from the left or from the right"), the action distribution is multi-modal. A unimodal regression head (vanilla BC MLP, L2-regressed ACT) averages the modes and produces a policy that does the wrong thing.

- **Unimodal** (deterministic tasks): BC or ACT with L1 loss is fine.
- **Mildly multi-modal**: ACT with its CVAE latent handles it well.
- **Strongly multi-modal** (two or more plausible modes from the same observation): **Diffusion Policy** — it is designed for exactly this case. The IJRR 2024 paper's Push-T ablation is the canonical demonstration.

### Question 4 — What is the demonstration budget?

| Episodes per task | Default recipe choice |
|---|---|
| 10–50 | **BC** or **ACT** (small demo set; keep model capacity low) |
| 50–500 | **ACT** or **Diffusion Policy**; IOA / adjudication starts to matter |
| 500–5000 | **Diffusion Policy** or **ALOHA Unleashed scaled-IL**; dataset-versioning becomes critical |
| 5000+ | **ALOHA Unleashed scaled-IL** as a base; consider a VLA fine-tune (mod-108) |

The numbers are soft; the point is that demo-budget drives model capacity. A 30-episode dataset on a 300-M-parameter diffusion head overfits; 10000 episodes on a 10-M-parameter BC MLP underfits.

### Question 5 — Is the task contact-rich in a way that visual-only IL will miss?

Contact-rich tasks (connector insertion, peg-in-hole, screwing, sliding under load) have *force-level* feedback the camera cannot see. Options:

- Add **F/T** or **tactile** observations to the IL input (preferred when the rig can produce them).
- Train a **BC / Diffusion Policy base**, then add an **on-robot residual RL** correction (hybrid, chapter 09) that learns the contact-level fix the IL base missed.
- Accept that this task family may need RL-first (mod-107).

The rubric is iterative — the answer at the start of a project is rarely the final one. The IL recipe standard (chapter 09) says: *choose the recipe, write it down with the reasoning, and version the choice. The next review cycle (mod-112) revisits it.*

## Where the module meets the rest of the stack

```
                     +-----------------------------+
                     | Mod-104 — simulators        |
                     | Mod-105 — sim-to-real       |
                     | (training-distribution + DR)|
                     +--------------+--------------+
                                    | consumed
                                    v
    +---------------+   +-------------------------------+   +----------------+
    | CV peer       |-->| Mod-106 — IL + demos          |<--| Mod-102/103    |
    | visual-encoder|   | (THIS MODULE)                 |   | dynamics +     |
    | portfolio     |   |                               |   | state est.     |
    +---------------+   | • IL decision rubric          |   +----------------+
                        | • ACT + ALOHA recipe          |
                        | • Diffusion Policy recipe     |
                        | • teleop + demo program       |
                        | • LeRobot dataset standard    |
                        | • visual-encoder standard     |
                        +---------+---------------------+
                                  | consumed by
     +----------------------------+---------------------+
     v                            v                     v
+-----------+   +----------------+   +----------------+   +----------------+
| Mod-108   |   | Mod-109        |   | Mod-110        |   | fine-tuning-   |
| VLA       |   | Manipulation   |   | Locomotion /   |   | engineer peer  |
| foundation|   | at depth       |   | whole-body     |   | (RLHF / DPO /  |
| models    |   |                |   | control        |   | PEFT of IL     |
+-----+-----+   +--------+-------+   +--------+-------+   | heads)         |
      |                  |                    |           +--------+-------+
      +------------------+--------------------+--------------------+
                                  |
                                  v
                 +------------------------------+
                 | Mod-111 — deployment + safety|
                 | (consumes the eval-contract  |
                 | from mod-105 ch 07)          |
                 +------------------------------+
```

- **Upstream to mod-105.** The sim-to-real program's training-distribution and transfer-eval contract still apply to IL. An IL policy is evaluated under the same three regimes (in-distribution sim, in-distribution real, OOD real); the DR config travels with every IL-trained checkpoint.
- **Sideways to the CV peer (level 40).** Visuomotor policies consume a visual encoder — DINOv2, SigLIP, R3M, VIP, Voltron, or MVP. The CV peer owns the backbone portfolio at the *organisation* scope; this module authors the **robotics-specific** decision grid (ch 08), because the trade-offs (frozen vs fine-tuned, pretext-objective fit for manipulation) are robotics-shaped.
- **Downstream to mod-108.** Robot foundation models (VLA) put an IL head (diffusion or transformer) on a VLM backbone. Mod-108 consumes this module's recipes as the policy-head substrate and adds the vision-language conditioning.
- **Downstream to mod-109 / mod-110.** Manipulation-at-depth and whole-body-control pick up the IL recipe for their specific task families (long-horizon manipulation; locomotion gait demonstrations).
- **Downstream to mod-111.** The IL-trained policy ships under the same eval contract from mod-105 chapter 07. Nothing changes about the deployment gate.
- **Hand-off to `fine-tuning-engineer` (peer, level 30).** Deep post-training — RLHF on preference pairs, DPO, large-scale PEFT — is that peer's deliverable. This module stops at the pre-trained IL head; they take it through alignment and LoRA / QLoRA fine-tune. Chapter 09 pins the handshake.

## Common bugs the engineer debugs quarterly

- **"BC baseline works in sim, diverges after a few seconds on-robot."** Covariate shift. Fix with DAgger or action-chunking (chapter 03 explains why a single-step MLP is the single most common source of this bug).
- **"Diffusion Policy outperforms ACT on the benchmark but is slower to deploy."** Receding-horizon inference at 10 denoising steps × 16-step action chunk at ~100 Hz is tight; the IJRR 2024 paper's DDIM-step ablation is the canonical reference for shaving steps without losing performance (chapter 04).
- **"IL policy trained on 200 demos fails on day 2 of deployment."** Operator drift. A new operator was logged in on day 2; their demonstrations fall outside the IOA envelope. Fix: enforce the IOA + adjudication loop from chapter 06; never trust a dataset without an operator-level tag.
- **"Two engineers on the same team trained 'the same' model and got different numbers."** No dataset version pin. Chapter 07 enforces LeRobot's `repo_id + revision` convention; the training config loads the dataset at a specific revision hash, not a branch pointer.
- **"VLA fine-tune regressed on an in-distribution task that IL alone passed."** The fine-tune (PEFT or full) destabilised the IL head's calibration. Mod-108 territory; chapter 09's hand-off to `fine-tuning-engineer` explicitly calls this out as a boundary bug.

## Summary

- **IL, not RL, is the default** for the manipulation and bimanual tasks the industry ships today — because the demonstration budget is tractable, the reward-design budget is high, and the deployment budget is bounded.
- The module ships **five recipes**: BC, DAgger, ACT + ALOHA, Diffusion Policy, hybrid BC + residual RL. ACT, Diffusion Policy, and hybrid are the three a staff engineer defends by name.
- The **decision rubric** walks five questions — demonstrability, form factor, action-distribution multimodality, demo budget, contact-richness — to a recipe. Chapter 09 formalises the rubric as a shippable standard.
- **Six deliverables** travel out of the module: decision rubric, ACT + ALOHA recipe, Diffusion Policy recipe, teleop + demo-collection program, LeRobot-based dataset-versioning convention, and the robotics visual-encoder standard.
- Boundaries: **mod-105** is upstream (training-distribution + eval contract); **mod-108 / mod-109 / mod-110 / mod-111** are downstream; the **CV peer** co-authors the visual-encoder choice; the **`fine-tuning-engineer` peer** owns deep post-training.

Chapter 02 opens the first two recipes — **behavioral cloning and DAgger** — and the covariate-shift problem every subsequent chapter is engineered around.
