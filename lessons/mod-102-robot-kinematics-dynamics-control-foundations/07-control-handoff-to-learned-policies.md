# The Control-Stack Hand-Off Contract to Learned Policies

## Motivation

The classical control stack this module just built — FK/IK, Jacobians, task-space / impedance, MPC, whole-body QP, Drake / MoveIt tooling — is the engineering substrate of the embodied-AI stack. It is **not the whole system**. For almost every production robotics task the role touches (dexterous manipulation under contact, bimanual assembly, humanoid locomotion across terrain, dynamic AV merges), classical control is composed with a **learned policy** that comes out of mod-106 (imitation), mod-107 (RL), or mod-108 (robot foundation models / VLA).

This chapter is the **hand-off contract**. It answers four questions every engineer on this track has to be able to answer in a design review:

1. *Where in the control stack does the learned policy sit?* — above the MPC, replacing the MPC, inside the whole-body QP as a cost term, as a residual on the task-space controller, or as a warm-start to the MPC solver.
2. *What does the policy consume and emit?* — torques, task-space wrenches, joint-velocity references, joint-position references, action chunks, discrete mode choices.
3. *Who guarantees safety?* — the classical layer below (watchdog, E-stop, torque limits, friction-cone constraints) or the policy itself (rare and risky).
4. *When is deeper classical-control engineering the right investment vs. when do you hand it off to learning?* — the deferral contract to the planned `robotics-controls-engineer` track.

Four patterns dominate today's literature, and each one is the right answer for a specific class of task. The engineer should know all four, know when each is appropriate, and know how to read a paper that announces a fifth.

## Learning objectives

- Name the four canonical hand-off patterns — **residual policy on classical controller**, **warm-start from classical controller**, **hybrid sampling-MPC + RL (Dial-MPC family)**, **policy-generated MPC references** — and know an example of each.
- Design the **interface** between the learned and classical layers: what the policy consumes (state, visual tokens, language), what it emits (action space), and what the classical layer does with that emission.
- Author the **safety responsibility split** at the interface — which guarantees the classical layer provides, which the policy owns, which get hoisted to the safety layer (mod-111).
- Understand where the **MPC warm-start ends and the RL takeover begins** — the horizon-and-budget trade-off that drives the Dial-MPC-style decision.
- Diagnose *failure signatures* in the hybrid stack — residual-policy drift, warm-start divergence under sim-to-real gap, friction-cone violations from an over-confident policy — and identify which layer is at fault.
- Articulate the **deferral contract to the `robotics-controls-engineer` track**: what engineering-depth-at-controls the role carries to make the hand-off work, and what deeper controls engineering (new nonlinear-MPC solvers, novel passivity proofs, custom WBQP priority algorithms, formal recursive feasibility) is out of scope.

## Reading pointers

- T. Johannink et al. *Residual reinforcement learning for robot control*. ICRA 2019. Canonical residual-policy paper.
- T. Silver et al. *Residual policy learning*. 2018. Formal statement of the residual-policy framework.
- S. Haarnoja et al. *Learning agile and safe locomotion skills through hybrid policy learning* and the follow-on **Walk These Ways** / **RMA** line (mod-110). RL + classical MPC composition in locomotion.
- T. Z. Zhao et al. *Learning fine-grained bimanual manipulation with low-cost hardware* (ACT, ALOHA). RSS 2023. IL trained on top of a carefully-tuned low-level controller.
- C. Chi et al. *Diffusion policy: visuomotor policy learning via action diffusion*. RSS 2023. The policy emits action-chunks the low-level controller executes.
- H. Wang et al. *Dial-MPC: Diffusion-inspired annealing for legged-locomotion model-predictive control*. CoRL 2024. The hybrid sampling-MPC + annealing-schedule family.
- G. Williams et al. *Information-theoretic model predictive control: Theory and applications to autonomous driving*. IEEE TRO 2017. MPPI foundation.
- H. He et al. *Learning model predictive controllers with real-time attention for real-world navigation*. 2023. Policy-as-MPC-reference pattern.
- A. Nagabandi et al. *Neural network dynamics for model-based deep reinforcement learning with model-free fine-tuning*. ICRA 2018. Learned dynamics + classical MPC as a hybrid.
- P. Florence et al. *Implicit behavioral cloning*. CoRL 2021. Policy-as-energy-field + classical optimisation.
- Sergey Levine's and Pieter Abbeel's robot-learning course notes (Berkeley CS-285 / CS-287) for the standard taxonomy of policy-and-controller composition.

## Core concepts

### The four hand-off patterns

**Pattern 1 — Residual policy.** The classical controller produces a nominal action `u_classical(x)`; the policy outputs a small residual `Δu_policy(x, o)` using the same state plus additional observations (visual / tactile / language); the actuator applies `u = u_classical + Δu`. The classical controller carries the heavy lifting (dynamics, contact constraints, safety); the policy learns to correct the residual error the classical model cannot capture.

```
observation ──► policy ──► Δu_policy
                              │
state ──► classical ──► u_classical ──► Σ ──► u_cmd ──► robot
```

When this works:
- Classical controller is stable and "mostly right" — small residual lives in a bounded action space.
- The residual axes are physically-interpretable (contact-force correction, trajectory-tracking error compensation).
- Safety limits on `Δu_policy` (clipping, torque-rate limiting) are cheap.

When this fails:
- Large sim-to-real gap means the classical controller is not "mostly right" — the residual is doing all the work and the classical layer is noise.
- Task has discrete modes (grasp, re-grasp, regrasp-with-tilt) the classical controller cannot represent.

**Pattern 2 — Warm-start from classical controller.** The classical controller — typically an MPC — is used to generate a nominal trajectory, which then **initialises** the policy's optimisation / rollout / search. The policy does the "hard part" (searching around the warm-start in the modes the classical formulation cannot represent); the MPC does the "easy part" (producing a feasible starting point that respects dynamics and smooth constraints).

Two representative sub-patterns:

- **Warm-start RL exploration.** During on-policy RL training, the initial action distribution is centred on `u_mpc(x)`. The policy then explores around that. Dramatically speeds up training because the random-exploration-at-start-of-RL-run is replaced by MPC-informed exploration.
- **Warm-start trajectory-optimisation search.** The MPC's solved trajectory becomes the initial guess for a sampling-based optimiser (CMA-ES, MPPI) or a learned diffusion model (Dial-MPC).

```
state ──► MPC ──► u_mpc_init ──► policy optimiser (RL / sampling / diffusion) ──► u_cmd
```

**Pattern 3 — Hybrid sampling-MPC + RL (Dial-MPC family).** The controller is a **sampling-based MPC** (MPPI or a diffusion-like annealing variant), and the policy's role is to **shape the sampling distribution** — either as an explicit proposal distribution, as a reward / cost signal, or as an iterative annealing schedule that collapses the sampled distribution around a solution. Dial-MPC (Wang et al., CoRL 2024) is the archetypal example for legged locomotion: MPPI-style sampling with a diffusion-inspired cosine-annealing schedule on the noise, producing a sampling MPC that gets near-RL-quality behaviour without RL training.

```
state + learned proposal ──► sampling MPC ──► u_cmd
                       ↑                         ↓
                       └── RL training updates ──┘
```

Dial-MPC-family approaches are the current CoRL / ICRA frontier for hard-contact, non-smooth problems where differentiable MPC struggles. GPU-parallel simulation (Isaac Lab, MuJoCo MJX) is what makes them real-time feasible.

**Pattern 4 — Policy-generated MPC references.** The MPC / whole-body-QP keeps producing the low-level torques, but the **reference trajectory** the MPC tracks is generated by a learned policy. The policy sees the full observation (images, language) and emits a plan the controller can execute; the controller is the safety net and the dynamics-aware tracker.

```
observation (image / language) ──► policy ──► reference trajectory
                                                       │
state ──► MPC / WBQP ──► u_cmd
```

This is how most VLAs (mod-108) actually deploy: the VLA emits an end-effector pose trajectory or an action chunk; a low-level controller tracks it with chapter-03 impedance behaviour. ACT and Diffusion Policy ship this pattern on ALOHA out of the box.

### The interface specification

Every hand-off needs an explicit **interface**:

- **State / observation the policy sees.** `(q, v)` + visual tokens + (optional) language instruction + (optional) proprioceptive history. Explicit: what is in world frame, what in body frame, what is normalised, what time-horizon of history.
- **Action the policy emits.** One of:
  - **Torque residual `Δτ`** — adds to classical torque. Small per-step, high rate (1 kHz on Franka).
  - **Task-space wrench residual `ΔF`** — adds to a classical impedance controller's commanded wrench.
  - **Task-space pose reference `T_ref`** — sent to a chapter-3 impedance tracker.
  - **Action chunk** (ACT, diffusion policy) — a sequence `[u_t, u_{t+1}, ..., u_{t+H}]` of future actions, executed at policy frequency before the next policy inference.
  - **Discrete mode choice** — "grasp", "re-grasp", "release" — triggering different controller sub-plans.
- **Rate.** Policy inference rate (typically 10–30 Hz for diffusion / VLA, 50–200 Hz for RL MLP policies); controller rate (500–1000 Hz). The gap between the two is bridged by the action-chunk mechanism or by zero-order-hold interpolation.
- **Safety filter.** What constrains the output *before* it reaches the actuator — torque clip, torque-rate limit, task-space workspace bounds, contact-force cap, Cartesian velocity cap.

Documenting this interface explicitly — not as prose but as a *schema* at the top of the policy and at the bottom of the controller — is the single most important discipline the engineer brings to the hand-off. Mod-108 and mod-111 return to this discipline from the VLA and deployment sides.

### Where safety lives

The classical controller **always owns** the "last meter" of safety:

- **Torque / velocity / position limits** at the actuator interface — clipping anything the policy emits that would exceed hardware limits.
- **Friction-cone and contact constraints** on the WBQP — physically-infeasible contact wrenches are projected out.
- **E-stop and watchdog** at the ROS 2 / real-time layer — mod-111.
- **Workspace bounds** — Cartesian limits outside of which no motion is executed.

What the **policy owns**:

- **Task competence** — accomplishing the task in the normal-operating envelope.
- **Mode decisions** that cannot be predicted by the classical layer (when to regrasp, when to re-plan).
- **Perceptual robustness** — handling the sensory variation the classical state estimator was not explicitly designed for.

**What the policy must not own:**

- **Guaranteeing the robot does not break itself** — the torque-limit clip is in the classical layer.
- **Guaranteeing the robot does not break its surroundings** — the force-cap is in the classical layer.
- **Guaranteeing recoverable fallback** — the watchdog is in the real-time layer (mod-111).

A policy that is *also* a safety-case argument is a research prototype, not a deployed system. This is the default position until a formal method (reachable-set analysis, control-barrier-function proofs, learned control-Lyapunov functions with formal guarantees) demonstrates otherwise — all of which live further up-stack from this track.

### The MPC-warm-start-to-RL-takeover trade-off

Two axes drive the decision of how much classical and how much learning:

- **Can the model be written down?** If you have a good analytical dynamics (manipulation in free space, locomotion on rigid terrain with known friction) classical MPC is strong. If the dynamics is non-smooth, high-dimensional, hard to model (dexterous contact with soft objects, cloth, granular media) learning wins.
- **How much data can you afford?** Residual policy on top of a classical MPC trains on the order of 10³–10⁴ episodes; a from-scratch RL policy needs 10⁶–10⁸. Both are cheap in GPU-parallel simulation and expensive in real-world experience.

The empirical shape the field has settled on (RSS / CoRL 2023–2024):

- **Locomotion on structured terrain** — RL in sim (Isaac Lab / MuJoCo MJX) with the classical MPC either absent or as a warm-start for exploration. Dial-MPC family for hard-contact / non-smooth terrain.
- **Dexterous manipulation under contact** — residual policy on top of a Cartesian impedance controller, OR a diffusion policy / ACT emitting task-space action chunks that the controller tracks. The classical layer carries contact stability; the policy carries task-level planning.
- **Industrial manipulation** — MoveIt-planned trajectories with learned perception on top; policy rarely bypasses the classical motion planner (reliability trumps dexterity here).
- **Bimanual assembly with tight tolerances** — ACT or Diffusion Policy emitting bimanual action chunks; low-level Cartesian impedance tracker on each arm.
- **Autonomous vehicles** — classical MPC for planning + learned perception + (increasingly) learned prediction + learned trajectory-sampling for behavior planning. The low-level control remains classical for safety-case reasons.

### What this role carries vs. what links out

**In scope for this role (mod-102):**

- Working-depth implementation of the classical controllers above.
- Ability to design and articulate the hand-off interface for any of the four patterns.
- Diagnosing failure modes in the hybrid stack — knowing which layer is at fault.
- Build-vs-adopt decisions at staff altitude (mod-112): "use an off-the-shelf WBQP + residual policy" vs. "write a novel whole-body controller" are the role's calls.

**Out of scope (linked to `robotics-controls-engineer` track and research literature):**

- Novel nonlinear MPC formulations and solver algorithms.
- Custom hierarchical-QP priority algorithms with recursive feasibility proofs.
- Passivity-preserving impedance controllers with formal stability margins.
- Control-barrier-function synthesis for safety.
- Deep formal analysis of sim-to-real transfer bounds.

If a project requires these, the right move is to **staff a `robotics-controls-engineer`** (future track; currently links to the research literature) and **own the interface** between their deliverable and the policy. The role is not expected to *write* a novel passivity-based WBQP; it is expected to **evaluate, compose, and validate** one against a learned policy in the production stack.

## Concrete examples

### Example — residual policy on a Cartesian impedance controller for peg-in-hole

Baseline: a Franka Cartesian impedance controller (chapter 03) with `K_d = diag(400, 400, 400, 40, 40, 40)` and a nominal pose trajectory drives the peg to the hole. Insertion fails ~20% of the time on a 0.2 mm tolerance due to residual friction and the fact that the hole axis is slightly non-vertical.

**Residual policy construction:**

- **Observation**: `(q, v, F_wrist_sensor, image_crop_near_hole)`.
- **Action**: `Δx ∈ ℝ³` — a residual position command in world frame, clipped to `±2 mm` per step.
- **Trained on**: 1000 episodes in Drake sim with randomised hole axis (`±5°`), randomised friction (`μ ∈ [0.1, 0.5]`), randomised camera pose (`±5 mm, ±2°`).
- **Policy class**: a small MLP (3 layers, 256 units) producing a deterministic `Δx`, trained with behavior cloning on 200 human-teleoperated episodes, then fine-tuned with RL (PPO) in sim.

Result (hypothetical pattern): insertion rate jumps from 80% to 99%; the policy learns to add a small `+x` nudge that corrects for the systematic misalignment and a small circular search when contact is detected.

The engineer owns the hand-off:

- Interface schema committed next to the policy and next to the controller.
- Residual-clip of `±2 mm` in the controller, not the policy — so a model error cannot drive the arm into the wall.
- Monitoring of `‖Δx‖` over a deployment window; if the policy is consistently saturating, the classical nominal is wrong and should be re-tuned.

### Example — Dial-MPC family for quadruped trotting

ANYmal trotting across uneven terrain:

- **Classical baseline**: Crocoddyl / OCS2 MPC on centroidal dynamics at 100 Hz + WBQP at 500 Hz (chapter 05).
- **Dial-MPC variant**: replace the Crocoddyl MPC with an MPPI sampler running 10⁴ rollouts in MuJoCo MJX per control cycle; add a **diffusion-inspired cosine annealing** on the sampling noise so the distribution narrows over iterations. The WBQP remains classical.
- **Where RL / learning enters** (if at all in Dial-MPC proper): the sampling proposal is shaped by a small learned proposal network trained on past successful trajectories. In the pure Dial-MPC paper, no RL is strictly required — the diffusion annealing on physics-based rollouts is enough.

The engineer evaluates: on smooth terrain, classical MPC wins (lower energy, deterministic). On hard-contact / slippery / irregular terrain, Dial-MPC wins on robustness at the cost of a 10× compute budget. The deployment decision balances per-task value against hardware power budget (mod-111).

### Example — ACT on ALOHA for bimanual folding

ALOHA cell with two Franka-like arms teleoperated bimanually. The classical layer is a joint-impedance controller on each arm at 500 Hz. The learned layer is **ACT** (Zhao et al., RSS 2023) — a Transformer-based policy that consumes `(images from 4 cameras, joint positions)` and emits an **action chunk** of 100 joint-position targets at 50 Hz that the controller interpolates between.

- The policy owns task-level planning (which arm picks up which corner, how to coordinate folds).
- The controller owns dynamics-aware execution (impedance behaviour on contact with the cloth or the table, torque-safe tracking).
- The ALOHA safety layer caps joint velocity below a human-safe threshold; policy actions that exceed the cap are clipped.

This pattern is the mod-109 / mod-106 production pattern for bimanual manipulation. The engineer carries the interface contract at both ends and the monitoring that catches the classical layer saturating the policy's action.

## Where this chapter ends and the rest of the track picks up

- **Mod-106** builds the imitation-learning side of these hand-offs — ACT, Diffusion Policy, LeRobot, demonstration programs on ALOHA / UMI.
- **Mod-107** builds the RL side — PPO / SAC / offline RL, massive-parallel training, residual-policy training recipes.
- **Mod-108** builds the VLA side — RT-X / OpenVLA / Octo / π₀ / GR00T, language-conditioned policies, planners above the controller.
- **Mod-109** picks up manipulation-specific composition — grasp networks, tactile-guided control, bimanual.
- **Mod-110** picks up locomotion-specific composition — RMA, Walk These Ways, Dial-MPC, whole-body for humanoids.
- **Mod-111** picks up the deployment / safety side — real-time wrapping of this composite stack, watchdog + E-stop + fail-safe, the regulatory safety case.
- **Mod-112** picks up the leadership side — the build-vs-adopt call across these patterns, the roadmap, the deferral contract with the (future) `robotics-controls-engineer` team.

By the end of this chapter the engineer has a **working vocabulary of hand-off patterns** that will anchor the rest of the track. Every subsequent module will name which hand-off pattern it uses and where the safety split lives.

## Summary

- Classical control is the foundation, not the whole system. Learned policies compose with it in four canonical patterns: **residual policy**, **warm-start from classical**, **hybrid sampling-MPC + RL (Dial-MPC family)**, **policy-generated MPC reference**.
- Every hand-off needs an explicit **interface specification** — state in / action out, rate, safety filter — committed next to both the policy and the controller.
- **Safety's last meter stays classical**: torque / velocity / position / force limits, friction cones, E-stop, workspace bounds. Policies own task competence and mode decisions.
- The **MPC-warm-start-to-RL-takeover trade-off** is driven by (a) can the model be written down, (b) how much data can you afford. The field's empirical shape: structured terrain → RL in sim; dexterous contact → residual or action-chunk; industrial → classical planning + learned perception; AV → classical control + learned planning & prediction.
- Deeper classical-controls engineering is **out of scope** for this role and links to the planned `robotics-controls-engineer` track. The staff-altitude call is to compose, validate, and own the interface — not to re-author the controllers.

This closes the classical-control module. Mod-103 picks up the perception and state-estimation layer the controllers you just learned consume as input.
