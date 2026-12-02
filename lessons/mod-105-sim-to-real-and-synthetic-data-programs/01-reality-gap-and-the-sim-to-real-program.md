# The Reality Gap and the Sim-to-Real Program

## Motivation

A policy trained in simulation is cheap: millions of episodes, instantaneous resets, full state access, no fried motors. A policy run on a real robot is expensive: kilowatts, wear, humans in the workcell, latency, miscalibration, lighting that was not in the training set. The gap between the two is the single most expensive failure mode on a robotics-ML team. Close it well and the organisation gets to amortise training across every unit it ships. Close it badly and every new deployment turns into a six-month hand-tuning project.

Robotics ML Engineers at level 40 do not *debug* the reality gap case-by-case — they **author the program** that closes it across every policy the organisation ships. That is this module. This chapter frames the gap, names the four engineering techniques that compose into a working program, lists the five deliverables the module ships, and draws the boundaries to the rest of the curriculum.

## Learning objectives

- Describe the **four components of the reality gap** — visual, dynamics, sensor, task-distribution — and recognise each one in a failed transfer.
- Name the **four engineering techniques** that compose into a sim-to-real program: domain randomisation, system identification, residual policies, and adaptive methods (closed-loop DR / RMA).
- State the **five deliverables** this module produces and how they are consumed downstream (mod-106 / mod-107 / mod-108 / mod-111 and the integration projects).
- Position the module against the **Zhao et al. survey** and the **Tobin et al. domain-randomisation paper** as the shared literature every member of the team reads before contributing.
- Pin the **boundary to the computer-vision peer** (level 40, owns portfolio-scope synthetic data) and to the **mod-104 simulator stack** (owns the simulators themselves).

## Reading pointers

- Josh Tobin, Rachel Fong, Alex Ray, Jonas Schneider, Wojciech Zaremba, Pieter Abbeel. *Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World*. IROS 2017. [arXiv:1703.06907](https://arxiv.org/abs/1703.06907). The foundational "randomise what the policy is not supposed to care about" paper — read before every DR design review.
- Wenshuai Zhao, Jorge Peña Queralta, Tomi Westerlund. *Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey*. SSCI 2020. [arXiv:2009.13303](https://arxiv.org/abs/2009.13303). The reference taxonomy the rest of this module uses.
- Sadeghi, Levine. *CAD2RL: Real Single-Image Flight without a Single Real Image*. RSS 2017. [arXiv:1611.04201](https://arxiv.org/abs/1611.04201). The complementary early DR paper (randomised 3D environments for drone navigation).
- OpenAI, Marcin Andrychowicz, Bowen Baker, Maciek Chociej, Rafal Jozefowicz, Bob McGrew, Jakub Pachocki, et al. *Learning Dexterous In-Hand Manipulation*. International Journal of Robotics Research 39(1), 2020. [arXiv:1808.00177](https://arxiv.org/abs/1808.00177). The dexterous-hand result that validated DR at production scale and introduced **Automatic Domain Randomisation (ADR)**.
- OpenAI, Ilge Akkaya, Marcin Andrychowicz, Maciek Chociej, et al. *Solving Rubik's Cube with a Robot Hand*. 2019. [arXiv:1910.07113](https://arxiv.org/abs/1910.07113). Extended ADR; the paper's ablation table is the canonical "what happens as you narrow / widen the DR schedule" reference.

## The reality gap, decomposed

The gap is not one thing. Four components matter for engineering decisions, and the technique that closes each one is different.

### 1. Visual gap

The appearance of the real world differs from the simulator — textures are not tiled in the same way, specular highlights move, shadows have different softness, the robot's own paint is scuffed, backgrounds change with the shift. Any policy that consumes pixels is exposed. The engineering fix is **visual domain randomisation** (chapter 02) and, where photorealism is affordable, **physically-based path-traced rendering** (Isaac Sim RTX, Habitat 3.0).

Smell tests for a visual gap:

- Policy succeeds on the sim's rendering but fails under real cameras with the identical scene geometry.
- Policy succeeds on daylight-looking real scenes and collapses at dusk.
- Policy succeeds on the bench but fails in the warehouse with the same object.

### 2. Dynamics gap

The simulator's physics is not the real physics. Links are not perfectly rigid, actuators have friction / stiction / backlash / delay the ideal-torque-source does not model, contacts are compliant in ways PhysX only approximates, and the real mass / inertia of a payload is not what the CAD file says. The engineering fix is **dynamics domain randomisation** plus **system identification** (chapters 02 and 03).

Smell tests:

- Policy's trajectory matches sim perfectly until first contact, then drifts.
- Policy behaves on the arm it was trained on and fails on a seemingly identical second arm.
- Changing the gripper torque constant by 10 % flips a fine-manipulation task from succeed to fail.

### 3. Sensor gap

Sensors in simulation are too clean. Real IMUs have bias, drift, saturation, and temperature dependence. Real LiDARs drop points, mirror off wet floors, and have per-beam calibration offsets. Real cameras have rolling shutter, motion blur, and exposure lag. The engineering fix is **sensor-model DR** (chapter 02) — noise, dropout, latency, calibration offset — plus, in some systems, pre-integration or fixed-lag smoothing in the state estimator (mod-103).

### 4. Task-distribution gap

The things the policy encounters at deployment are not drawn from the training distribution. The warehouse ships a new SKU every quarter; the kitchen has a different layout on each run; the quadruped walks on gravel it never trained on. The engineering fix is **behavioural / task-level synthetic data** (chapter 08) — procedural scene variation, object catalogue growth, long-horizon task chaining — combined with **held-out evaluation sets** that measure OOD (chapter 07).

## The four techniques of a sim-to-real program

A sim-to-real program composes four engineering techniques. Each technique closes one or more gap components, and the trade-offs between them are the decisions this module asks you to defend.

### Technique 1 — Domain randomisation (DR)

Randomise the parameters the policy is **not** supposed to be sensitive to (textures, lighting, mass, friction, motor delay, sensor noise). The policy learns to be invariant to that axis instead of overfitting to a single value. Tobin et al. (2017) introduced visual DR; the Chebotar et al. **SimOpt** paper (ICRA 2019) added closed-loop DR; OpenAI's dexterous-hand paper introduced **Automatic DR (ADR)** that widens the schedule as the policy improves.

Trade-off: **range too narrow → no transfer; range too wide → the task becomes unsolvable or the policy becomes conservative.** Chapter 02 opens the recipe; exercise 01 asks you to tune the range and report the gen-gap curve.

### Technique 2 — System identification (sysID)

Rather than randomising a parameter, *measure* it on the real robot and *set it* in simulation. Fit the actuator transfer function on an excitation trajectory. Compute mass / inertia from CAD and refine with a swing-test. Calibrate contact friction by sliding a known object. This narrows the DR range you need, making the task easier to learn and the policy sharper. Chapter 03 opens the recipe.

Trade-off: sysID is expensive (you need real-robot time and clean traces) and goes stale (temperature, wear, swap-in parts). The engineering move is **sysID for the things that matter and DR for the rest** — explicitly budget which axes get each treatment.

### Technique 3 — Residual policies

Train a base policy in sim. Freeze it. At deployment, train a **small residual network** on real-robot data that adds a correction to the base action. The residual learns the dynamics-gap signature your DR / sysID missed. Johannink et al. (ICRA 2019) is the reference; Silver et al. (2018) and Alakuijala et al. (2021) are useful extensions. Chapter 03 opens the recipe.

Trade-off: residuals can learn unsafe corrections if the real-robot data is thin — you must bound the residual's output magnitude and include it in the safety case (mod-111).

### Technique 4 — Adaptive methods

The policy adapts to the deployed system online. Two dominant patterns:

- **RMA — Rapid Motor Adaptation** (Kumar et al., RSS 2021). Train a privileged policy that can see true dynamics parameters; distil into a *history-conditioned* deployable policy that infers them from recent observations. Standard for legged locomotion; chapter 03 covers the pattern.
- **Closed-loop DR / SimOpt** (Chebotar et al., ICRA 2019). Use real-robot rollouts to update the sim parameter distribution, so training shifts over time toward the true one.

These are more powerful and more complex than the first three; add them when fixed DR + sysID cannot hit the transfer target.

## What a sim-to-real program *is*

A **program**, not a one-off engineering effort. The five deliverables this module ships, each of which outlives any single policy:

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **Simulator-choice matrix** — a documented table of which sim earns which task, with the rationale | Ch 04 | Every training project |
| 2 | **DR recipe** — versioned randomisation config + sweep procedure | Ch 02, ex 01 | Every policy-training run |
| 3 | **sysID + residual-policy recipe** — real-robot excitation protocol + residual-training template | Ch 03, ex 02 | Every policy transferring to a new robot / fleet |
| 4 | **Massively-parallel RL training recipe** — MJX / Isaac Lab harness + W&B telemetry schema | Ch 05, ex 03, ex 04 | Mod-107 (RL), mod-108 (VLA fine-tune) |
| 5 | **Sim-to-real transfer-eval contract** — held-out real tasks, perturbation-robustness, gen-gap report | Ch 07, ex 06 | Mod-111 (deployment gate), mod-112 (program leadership) |

Two cultural pieces travel with these:

- **A W&B tracking convention** — every run tags the DR config hash, the sim version, the digital-twin hash, and the eval-contract version. The convention lets the organisation trace any deployed policy back to the exact training distribution it came from. Chapter 05 pins it.
- **A shared reading list** — the Tobin paper and the Zhao survey are the floor; the rest of this module's `resources.md` is the shelf. Mod-112 operationalises the reading cadence.

## Where the program meets the rest of the stack

```
                   +---------------------------+
                   | Mod-104 — simulators      |
                   | (MuJoCo / Isaac / Gazebo) |
                   +-------------+-------------+
                                 | consumed by
                                 v
+--------------+     +---------------------------+     +----------------+
| Mod-102/103  |     | Mod-105 — sim-to-real     |     | CV peer        |
| dynamics +   |---> | program (THIS MODULE)     | <-- | synthetic-data |
| state est.   |     |                           |     | portfolio      |
+--------------+     | • sim-choice matrix       |     +----------------+
                     | • DR recipe               |
                     | • sysID + residual        |
                     | • parallel-RL training    |
                     | • transfer-eval contract  |
                     +---------+-----------------+
                               | consumed by
         +---------------------+-------------------+
         v                     v                   v
+---------------+   +----------------+   +-----------------+
| Mod-106 IL    |   | Mod-107 RL     |   | Mod-108 VLA FT  |
+-------+-------+   +--------+-------+   +--------+--------+
        |                    |                    |
        +--------------------+--------------------+
                             |
                             v
            +----------------------------------+
            | Mod-111 — deployment + safety    |
            | consumes the transfer-eval       |
            | contract as the deployment gate  |
            +----------------------------------+
```

- **Upstream to mod-104.** The simulators themselves (Gazebo / Isaac Sim / Isaac Lab setup, URDF / USD authoring, Isaac Replicator) are mod-104's scope. This module *consumes* them and layers the transfer program on top. If you need to go back and tune a USD inertia or add a sensor plugin, that is a mod-104 change.
- **Upstream to mod-102 / mod-103.** The base controllers and the state estimator define what policies observe and what actions mean. The sysID recipe in chapter 03 targets the actuator model of mod-102; the sensor-DR recipe in chapter 02 respects the noise model of mod-103.
- **Downstream to mod-106 / mod-107 / mod-108.** Those modules ship policy training recipes (IL / RL / VLA fine-tune). Every one of them plugs into **this module's DR config, this module's training harness, and this module's eval contract**. The shape does not change — only the policy class does.
- **Downstream to mod-111.** The sim-to-real transfer-eval contract is the **deployment gate**. Mod-111's safety case cites it. A policy that cannot produce a valid eval report cannot ship.
- **Sideways to the CV peer (level 40).** The computer-vision engineer owns photoreal synthetic-data pipelines at portfolio scope — pixel-level dataset generation, labelled tasks, domain adaptation for vision models. The robotics-ML engineer owns the **behaviour-level** synthetic-data extensions: task-variety generation, counterfactual-dynamics data, long-horizon task chaining. Chapter 08 pins the contract between the two.

## Common bugs the engineer will debug quarterly

- **"Transfers in sim, dies on real."** The policy's held-out sim eval score is high and the real-robot score is near-zero. Four suspects in order: (1) DR range too narrow → widen a specific axis; (2) sysID missed on a specific parameter (friction, motor delay) → measure; (3) observation normalisation is applied in training but not inference; (4) action clamp disagrees between train and inference.
- **"DR made the task unsolvable."** Reward collapses to the floor during training. DR sweep too wide. Narrow the worst-offender axis (usually motor delay, mass, or friction) and re-run.
- **"Policy works on arm A, fails on arm B."** Even with identical CAD, tolerance stack-up produces per-unit dynamics drift. Fix with a per-unit sysID plus a residual policy, not with more sim training.
- **"Sim training throughput is way below quoted numbers."** Almost always Python side-effects inside the parallel env (mod-104 chapter 06 gotchas apply here too), or a misconfigured MJX pmap, or an Isaac Lab reset that walks the Python side of the scene graph per env.
- **"Eval report is ambiguous."** Multiple people run the "same" eval and get different numbers. The contract is not pinned — version it, hash it, and require the eval binary to log the contract version alongside the run ID.

## Summary

- The **reality gap** has four components — visual, dynamics, sensor, task-distribution. Each component needs a different engineering technique.
- The **four techniques** that compose a sim-to-real program are **DR**, **sysID**, **residual policies**, and **adaptive methods**. DR is the default; sysID narrows what DR must cover; residuals correct what DR + sysID miss; adaptive methods generalise when the drift is online.
- The module ships five deliverables: **simulator-choice matrix, DR recipe, sysID + residual-policy recipe, parallel-RL training recipe, transfer-eval contract**. Each outlives any single policy and is consumed by mod-106 / mod-107 / mod-108 / mod-111.
- **Tobin et al.** and the **Zhao et al. survey** are the shared reading; chapter 02 opens DR in detail.
- Boundaries: **mod-104** owns the simulators; this module layers transfer on top. The **CV peer** owns photoreal pixel-level synthetic data; the robotics side owns behaviour-level extensions (chapter 08). **Mod-111** owns deployment; its gate is this module's eval contract.

Chapter 02 opens the first technique end-to-end — visual, dynamics, and sensor domain randomisation at production scale.
