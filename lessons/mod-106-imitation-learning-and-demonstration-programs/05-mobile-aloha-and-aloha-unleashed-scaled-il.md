# Mobile ALOHA and ALOHA Unleashed — the Scaled-IL Extensions

## Motivation

ACT + ALOHA (chapter 03) is a bimanual, fixed-base recipe at ~50 demos per task. Real deployments outgrow both boundaries fast. **Mobile ALOHA** (Fu, Zhao, Finn — CoRL 2024) extends the ALOHA rig with a mobile base and a whole-body teleoperation interface, enabling IL on tasks that require coupled base-and-arm motion (loading a dishwasher, cooking, riding an elevator). **ALOHA Unleashed** (Zhao, Tompson, Driess, Florence et al. — CoRL 2024) pushes the same hardware class into the *scaled-IL* regime — tens of thousands of demonstrations per task, a diffusion-transformer head, and dexterous tasks (shoe-tying, shirt-hanging, gear-meshing) that the base ACT recipe cannot solve.

Neither variant changes the underlying principles from chapters 03 and 04. They are the staff-level recipes to reach for when (a) the task needs a mobile base, or (b) the team can afford a 10–30× larger demonstration budget to push past the dexterity ceiling of small-dataset IL.

## Learning objectives

- Describe the **Mobile ALOHA** hardware extension — mobile base on top of ALOHA 2, whole-body teleoperation, 16-DoF action space (14 arm + 2 base), and the **co-training** trick that stabilises mobile-manipulation demos with a fixed-base dataset.
- Describe the **ALOHA Unleashed** scaled-IL recipe — ~26 k demonstrations per task, a transformer-based diffusion head over 50-step action chunks, and the *data-first* engineering posture that replaces hyper-parameter tuning.
- Author the **demo-budget × recipe matrix** — map (fixed vs mobile, demo count, dexterity) to one of {ACT, Mobile-ALOHA-ACT, ALOHA-Unleashed, Diffusion Policy}.
- Pin the **boundary to mod-108** — at the scaled-IL frontier (100k+ demos, cross-embodiment, language-conditioned), the recipe shifts from "scale ALOHA-family IL" to "fine-tune a VLA." That handoff is chapter 09 and mod-108.
- Diagnose the **four scaled-IL failure modes** — base-drift bias in mobile demos, operator fatigue at 10k+ demonstrations, data-management failures at the scaled-IL frontier, and the "diffusion-head-undertrained-on-small-slice" sampling bug.

## Reading pointers

- Zipeng Fu, Tony Z. Zhao, Chelsea Finn. *Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation*. CoRL 2024. [arXiv:2401.02117](https://arxiv.org/abs/2401.02117). [mobile-aloha.github.io](https://mobile-aloha.github.io/).
- Tony Z. Zhao, Jonathan Tompson, Danny Driess, Pete Florence, Jacky Liang, Chris Harada, Deepali Jain, Krzysztof Choromanski, Pannag Sanketi, Quan Vuong, Vincent Vanhoucke, Nicolas Heess, Montse Gonzalez Arenas, Travis Armstrong, Ryan Julian, Fei Xia, et al. *ALOHA Unleashed: A Simple Recipe for Robot Dexterity*. CoRL 2024. [arXiv:2410.13126](https://arxiv.org/abs/2410.13126). [aloha-unleashed.github.io](https://aloha-unleashed.github.io/).
- Chi et al. Diffusion Policy (chapter 04) — the head ALOHA Unleashed adopts.
- Robotic Agents team. *Open X-Embodiment Collaboration*. 2023. [arXiv:2310.08864](https://arxiv.org/abs/2310.08864). The cross-embodiment reference that sits between ALOHA Unleashed and mod-108's VLA recipes.
- HuggingFace. [`lerobot`](https://github.com/huggingface/lerobot) — reference implementation of the ACT and Diffusion heads used here.

## Mobile ALOHA — adding a base to the ALOHA recipe

### What changes vs ALOHA

| Piece | ALOHA | Mobile ALOHA |
|---|---|---|
| Base | Fixed workbench | Mobile base with 2-DoF velocity control (linear + yaw) |
| Arms | 2× follower + 2× leader (ALOHA 2) | Same |
| Operator stance | Seated | Operator seated *on the base* (whole-body teleop) |
| Cameras | 2 overhead + 2 wrist | 2 wrist + ego-centric (mounted on operator rig) |
| Action space | 14-DoF (arms + grippers) | 16-DoF (arms + grippers + base-vel) |
| Observation state | 14-DoF joints | 14-DoF joints + 2-DoF base-vel + base-pose (optional) |
| Control rate | 50 Hz | 50 Hz |

The mobile base is a differential-drive platform; the two base DoFs are forward velocity and yaw rate. The operator sits on the base; moving the base *moves the operator with it*, which keeps the operator's spatial reference stable during coupled base-arm motion. This is the single counter-intuitive design detail in the paper — most mobile-manipulation teleop systems have the operator stationary and the base remote-controlled.

### The co-training trick

Fu et al. observed that training ACT **only** on mobile-ALOHA data on tasks the fixed-base ALOHA could also do produces a *worse* arm policy than a fixed-base ACT. Mobile demos have more noise on the arm actions (because the base is moving) and smaller dataset sizes (because the recording rig is new). Their fix:

- **Co-training** — train on a mixture of the mobile-ALOHA dataset *and* a larger fixed-base ALOHA dataset on the same task class.
- The base-action loss is masked for fixed-base demos (the base-action channel is zero); the arm-action loss is applied to both.
- Result: the arm policy improves by double-digit pp on the test tasks, and the base policy still learns from the mobile demos.

This is the **IL analogue of mod-105's "sysID + DR"** pattern — cheap data (fixed-base) narrows what the expensive data (mobile) has to cover, so the expensive dataset can be smaller.

### The whole-body teleop puppeteering rig

The paper's hardware is a bike-trailer-shaped frame that:

- The operator sits on.
- Carries two ALOHA leader arms at natural reach.
- Uses the operator's **legs** to drive two wheeled caster inputs that map to the mobile base's velocity.

The design keeps the operator's ergonomic cost low enough to collect 100+ episodes per day per operator — the critical property for a scaled IL budget.

### Mobile-ALOHA training recipe (summary)

- **Policy class.** Standard ACT (chapter 03), with the action-space expanded to 16-DoF.
- **Chunk size `k`.** Paper default: 50 at 50 Hz = 1 s. Smaller than fixed-base ALOHA's 100, because base motion changes observation state faster.
- **Training steps.** ~100k; 50–100 demos per task on the mobile side, 100–200 co-training demos on the fixed-base side where possible.
- **Deployment.** The paper deploys on seven tasks: cook shrimp, wipe wine, ride elevator, use a cabinet, push chairs, call-and-receive from a human, high-five. Success rates ~60–80 % on most tasks after co-training.

### What Mobile ALOHA is and is not

- **Is.** The recipe for coupled-base-and-arm tasks on an ALOHA-class rig. Mobile teleop that doesn't require a pre-built navigation stack.
- **Is not.** A long-horizon navigation recipe. The base's 2 DoFs cover short local motion; room-to-room navigation is a mod-104 / mod-110 problem, not an IL problem at the ALOHA scale.
- **Is not.** A substitute for a mobile manipulator with reactive navigation (Stretch, Spot-arm). The ALOHA mobile base is deliberately dumb; complex navigation goes to a separate stack.

## ALOHA Unleashed — scaled-IL for dexterous tasks

Base ACT (chapter 03) on 50 demos solves tabletop pick-and-place. It does **not** solve shoe-tying, shirt-hanging, gear-meshing, or arranging 50 objects in a box. ALOHA Unleashed (Zhao et al., CoRL 2024) is the Google DeepMind paper that pushed the demo budget to ~26 k per task (two orders of magnitude up) and the model size up, and solved those dexterous tasks on the same hardware class.

### What changes vs ACT

| Piece | ACT (2023) | ALOHA Unleashed (2024) |
|---|---|---|
| Rig | ALOHA v1 (~$20 k) | ALOHA 2 (commercial grade) |
| Demos per task | 50–200 | ~26 000 (median; paper reports per-task counts) |
| Policy head | CVAE + transformer decoder | **Transformer-based Diffusion Policy** (chapter 04) |
| Chunk | 100 steps | 50 steps, receding-horizon `T_a = 25` |
| Training budget | 1 A100 × ~10 h per task | 8× A100 or H100 × multi-day per task |
| Operator pool | 1–2 per task | 20+ operators per task, rotated |
| Evaluation | 25 episodes on 1–2 initial conditions | 100+ episodes across many initial conditions |
| Tasks demonstrated | Peel, slot, cup, tape, insert, candy | Shoe-tie, shirt-hang, gear-mesh, pants-hang, ~5 others |

The paper's thesis is engineering: **the recipe is simple, the budget is the scarce resource**. Three design choices follow from "data is the right investment":

1. **Transformer-based diffusion head.** The CVAE in base ACT runs out of expressiveness at the dexterous-task action distributions; a diffusion head (chapter 04) handles it. The transformer-based variant (not the CNN U-Net) wins on long chunks.
2. **A deliberate operator-rotation program.** 20+ operators per task. Operator-specific drift is diluted by the pool; the Datasheet (chapter 07) tracks which operator contributed which demos.
3. **Aggressive evaluation over *initial-condition* variety.** Base ACT evaluated on the initial poses the demos covered; Unleashed evaluated on initial conditions drawn from a wider set, which is the real test for IL generalisation.

### The ALOHA Unleashed recipe

- **Policy class.** Transformer-based diffusion head (chapter 04 variant).
- **Chunk `T_p`.** 50 steps; execute `T_a = 25`.
- **Observation stack.** 4 cameras (as ALOHA) + 14-DoF state; optional language instruction token (not the paper's focus but a natural extension).
- **Noise schedule.** Squared-cosine, `K = 100` training, DDIM-10 inference.
- **Optimiser.** AdamW, lr `1e-4`, EMA `0.9999`.
- **Training budget.** Multi-day on 8 H100s per task; shared encoder across tasks for data efficiency in the multi-task runs.
- **Evaluation.** Report per-task success over 100+ rollouts with varied initial conditions. The paper's headline numbers: shoe-tying ~70 %; shirt-hanging ~90 %; gear-meshing ~90 %. Use as sanity references; your numbers will differ with dataset and operator pool.

### Why not just train a bigger ACT

The paper's ablation addresses this. With 26 k demos:

- CVAE-head ACT plateaus well below diffusion-head performance on the dexterous tasks — the head is the bottleneck, not the data.
- With 50 demos (base ACT regime), the diffusion head is **worse** than the CVAE — the diffusion head overfits on small data.

Which is why the recipe is **data budget and policy head co-selected**. The demo-budget × recipe matrix below pins the choice.

## The demo-budget × recipe matrix

This is the artefact the staff engineer ships. It maps task shape to recipe without hand-waving.

| Task shape | Demo count | First-choice recipe |
|---|---|---|
| Fixed-base single-arm state-only | < 100 | BC baseline → consider ACT state-only |
| Fixed-base single-arm visuomotor | 50–500 | **Diffusion Policy (CNN-based)**, chapter 04 |
| Fixed-base bimanual | 50–500 | **ACT**, chapter 03 |
| Fixed-base bimanual, strongly multi-modal | 50–500 | **Diffusion Policy** (consider transformer variant) |
| Mobile bimanual | 50–200 | **Mobile ALOHA ACT with co-training**, chapter 05 |
| Fixed-base bimanual, dexterous | 5 000–30 000 | **ALOHA Unleashed scaled-IL** (transformer diffusion), chapter 05 |
| Any, cross-embodiment or language-conditioned at scale | 100 000+ | Mod-108 — fine-tune a VLA |

The 100 000+ regime is the handoff: when the dataset outgrows what a single-task IL recipe can absorb, the recipe shifts to **fine-tuning a vision-language-action (VLA) model** (mod-108), which absorbs cross-task and cross-embodiment structure from a pre-trained backbone. Chapter 09 pins the staff-level standard; mod-108 picks up the fine-tune.

## Scaled-IL engineering realities

Scaling from 50 demos to 25 000 is not "run the same recipe for longer." It is a different engineering problem.

### Dataset management at 25 000+ episodes

- **Chapter 07's LeRobot + HF Hub convention is not optional.** Hand-rolled dataset directories do not survive the operator-count × task-count product.
- **Per-operator tagging.** Every demo has an operator ID; the dataset has an operator-by-task matrix; drift on a specific operator is a filterable query.
- **Automatic failure-mode catalogue (chapter 06).** 25 000 episodes contain hundreds of near-failures; the catalogue cluster-labels them so the adjudication queue is bounded.

### Operator pool management

- **Rotation.** No operator records more than X % of a dataset (paper's rule of thumb: ≤ 20 %). Prevents one operator's idiosyncrasies dominating the policy.
- **Inter-operator agreement (IOA).** Chapter 06; a quarterly quality metric.
- **Fatigue budget.** The Mobile ALOHA paper notes that operator fatigue caps daily demos per operator at ~100; scaled-IL projects need a pool large enough to amortise across teams.

### Training infrastructure

- **Multi-node training.** 8× H100 per task is the paper's budget; mod-107 and the ML-platform peer own the Slurm / Kubernetes details.
- **Dataset streaming.** 25 000 episodes × 4 cameras × 50 Hz × minutes-per-episode does not fit in RAM. LeRobot's dataset streamer and chapter 07's parquet-on-object-store convention is required.
- **Checkpoint cadence.** EMA checkpoints every 5 k steps; evaluate every 10 k; stop when the eval curve plateaus on a held-out initial-condition set.

## Common bugs the engineer debugs quarterly

- **"Mobile ALOHA policy drifts into walls."** Base-action signal in the demos is biased — operator always drifts left slightly. The fix is co-training (above) plus a base-action-norm regulariser in the loss.
- **"ALOHA Unleashed training plateaus at ~50 % on shoe-tying after 500 k steps."** Operator pool is too small (one operator's demos dominate). Expand the pool or down-sample the dominant operator to 20 % of the dataset.
- **"Diffusion-head policy trained on a 500-demo subset is worse than ACT on the same subset."** The demo-budget × recipe matrix is violated — diffusion head needs more data. Fall back to ACT until the data budget catches up.
- **"Scaled-IL run keeps crashing on dataset loading."** Hand-rolled dataset directory at 25 000+ episodes. Migrate to LeRobot (chapter 07) and object storage; crashes typically go away.
- **"Mobile ALOHA observation-stack mismatch at deployment."** The ego-centric camera used in training is not mounted at the deployment rig. Re-record a calibration set or add the camera back; the Datasheet (chapter 07) should flag the hardware config.
- **"Scaled-IL success on new initial conditions is 0 %."** Evaluation set is a slice of the training distribution. The ALOHA Unleashed paper's lesson: evaluation must draw *outside* the training initial conditions, or the reported number is a lie.

## When to stop scaling IL and move to VLA fine-tune

The ALOHA-family scaled-IL recipe has a ceiling. The signs it is hit:

- Adding more demos stops improving eval success.
- Cross-task transfer within the task family is not happening (each new task needs its own 25 k demos).
- Language-conditioning would be natural for the deployment but has no path in the current recipe.
- The organisation is accumulating multi-embodiment demos (Franka + ALOHA + Stretch) that the per-task recipe cannot absorb jointly.

At this point, **fine-tune a VLA** (mod-108). The IL head you trained in this chapter becomes the policy-head substrate on a vision-language backbone; the cross-task knowledge comes from the backbone's pretraining. Chapter 09 pins the staff-level standard for this transition.

## Summary

- **Mobile ALOHA** extends the ALOHA rig with a mobile base and whole-body teleop. 16-DoF action space (14 arm + 2 base). The **co-training** trick — mix mobile demos with fixed-base demos on the same task class — is load-bearing; masking the base-action loss on fixed-base samples is the implementation detail.
- **ALOHA Unleashed** is the scaled-IL recipe for dexterous tasks: ~26 k demos per task, a transformer-based Diffusion Policy head (chapter 04), 50-step chunks with `T_a = 25`, aggressive initial-condition variety at eval. The thesis is engineering: "simple recipe, data is the investment."
- The **demo-budget × recipe matrix** maps (fixed/mobile, demo count, dexterity, multi-modality) to {BC, ACT, Mobile-ALOHA-ACT, Diffusion Policy, ALOHA-Unleashed}. Beyond ~100 k demos the recipe shifts to **fine-tuning a VLA** (mod-108).
- Scaled-IL is not "same recipe for longer" — dataset management, operator-pool rotation, failure-mode-catalog loops, and multi-node training are all load-bearing.
- Common bugs are **operator-dominant drift**, **demo-budget × recipe-head mismatch**, **evaluation-set leakage**, and **mobile-base bias**.

Chapter 06 opens the piece that makes any of the above possible — the **teleoperation-rig and demonstration-collection program**: rig standards, inter-operator agreement, adjudication, and the failure-mode-catalog loop.
