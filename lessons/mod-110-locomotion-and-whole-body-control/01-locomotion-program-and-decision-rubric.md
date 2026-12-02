# The Locomotion and Whole-Body Control Program and the Per-Platform Decision Rubric

## Motivation

Mod-106 trains imitation policies, mod-107 trains reinforcement-learning policies, mod-108 trains vision-language-action models, and mod-109 composes those policies into a manipulation stack. Those modules all assume the robot's **base** is stationary or fully controllable — a fixed-base arm, a mobile base you can decouple, or an upper body whose feet are on the ground. This module drops that assumption. Locomotion and whole-body control is where the robot has to *not fall over* at every timestep while simultaneously doing the thing it was commanded to do.

At staff altitude the robotics-ML engineer is not re-inventing locomotion. The quadruped recipe (RMA, Walk These Ways, Isaac Gym legged-gym), the bipedal recipe (Cassie, Berkeley Humanoid), and the humanoid whole-body recipe (H2O, OmniH2O, Expressive Whole-Body Control) are published and reproducible. The staff deliverable is the **per-platform program**: the decision rubric that picks a locomotion family per platform and terrain envelope, the hybrid composition with classical MPC that defends choice to a controls audience, the benchmark portfolio that gates promotion, the reporting standard the organisation adopts, and the vertical boundaries to mod-111 (humanoid safety) and the hardware peer track (SEA / torque-control bringup).

This chapter writes the program, the per-platform rubric, and the module's boundaries to mod-102 (kinematics / dynamics / control — the base controller every locomotion policy writes to), mod-105 (sim-to-real — the transfer-eval contract locomotion policies must pass), mod-107 (RL — the massively-parallel training harness the recipes run on), mod-108 (VLA — the upper-body policy a humanoid whole-body controller carries), mod-109 (manipulation — the upper-body primitives the whole-body controller composes), mod-111 (deployment and safety — the ISO 13482 and public-space gate), and the peer tracks this module explicitly hands off to.

## Learning objectives

- Name the **three platform classes** the rubric defends choice against — **quadruped**, **bipedal (humanoid-shaped legs, no upper body expressivity)**, **full humanoid (bipedal + expressive upper body)** — and the per-class policy-architecture trade-offs.
- Name the **six module deliverables** and how they flow into mod-111, mod-112, project-101, project-103, and the peer tracks.
- Pin the **two peer hand-offs** — mod-111 for humanoid-in-public safety case authoring, the future `robotics-hardware-engineer` track for actuator / SEA / torque-control bringup.
- Author a **per-platform decision rubric** mapping (platform class, terrain envelope, perception budget, hybrid-MPC appetite, safety envelope) to a locomotion recipe + whole-body recipe + MPC composition.
- State the **three scope boundaries** this module explicitly does not own — actuator / SEA / torque-control hardware bringup, humanoid-in-public safety case (ISO 13482), legged mobile-manipulation integration at a warehouse / factory scale.

## The locomotion stack, at engineer depth

A production legged-robot task runs through five layers. This module lives in layers 2 and 3 and composes with layer 1.

```
  Layer 5 — Planner / Language        : locomotion-language intent, waypoint planner, operator UI
  Layer 4 — Manipulation / Upper body : mod-109 primitives, mod-108 VLA policies
  Layer 3 — Whole-body policy / MPC   : RL locomotion policy (this module),
                                        whole-body controller (this module),
                                        classical MPC baseline (this module)
  Layer 2 — Base locomotion primitive : gait generator, foot-step planner,
                                        contact-schedule-driven policy (this module)
  Layer 1 — Controller                : impedance / joint-torque / task-space (mod-102)
  Layer 0 — Hardware                  : actuators (SEA, QDD, hydraulic), IMU, F/T, encoders
                                        (hardware peer owns this layer)
```

Mod-109 owns the upper-body primitive layer; mod-110 owns the base-locomotion and whole-body policy layers. The two meet in chapter 04, where a humanoid's whole-body controller carries a mod-109 manipulation policy on top of a mod-110 bipedal gait, and in chapter 05, where a classical MPC baseline from the robotics-controls tradition composes with a learned policy from the robotics-ML tradition.

### Why "learn the whole policy end-to-end" is not the default

A new engineer reading the 2022–2026 locomotion literature will see claims like "we train a neural-network policy on 10,000 parallel sim environments and it walks on real hardware with no MPC in the loop". That is often true for **quadrupeds on moderate terrain**. It is often *not* true, or not yet true, for **humanoids on adversarial terrain** or for deployments where a controls organisation requires a model-based certificate of behaviour. The staff-level posture is:

1. **Quadrupeds on moderate terrain** — end-to-end RL (RMA / Walk These Ways / legged-gym) is the state of the art and usually the right choice.
2. **Bipeds and small humanoids** — end-to-end RL (Cassie sim-to-real RL, Berkeley Humanoid) is working as of 2026 and is the right choice for many scopes, but the controls organisation often retains a classical whole-body QP + MPC fallback.
3. **Full humanoids with expressive upper bodies** — H2O / OmniH2O and Expressive WBC are the state of the art for whole-body motion tracking; the composition with a residual policy or a sampling-MPC hybrid (Dial-MPC) is often the right production choice, not pure end-to-end RL.

Chapter 05 writes the hybrid composition in detail; this chapter writes the rubric.

### Why staff-altitude locomotion is **composition + defence**, not training

Almost every claim of "we trained a new locomotion policy" in the 2022–2026 literature decomposes into one of:

1. **Trained a new domain-adaptation module on top of an existing gait** — the RMA lineage.
2. **Trained a new command-conditioned policy with an improved reward shaping or curriculum** — the Walk These Ways lineage.
3. **Trained a new sim-to-real pipeline for a specific platform** — the Cassie / Berkeley Humanoid lineage.
4. **Trained a whole-body motion-tracking policy from retargeted human data** — the H2O / OmniH2O / Expressive WBC lineage.
5. **Composed a classical MPC with a learned residual or warm-start** — the hybrid lineage, culminating in Dial-MPC.

The staff robotics-ML engineer rarely trains a new one of (1)–(5) from scratch. They pick one from each category per deployment, defend the choice, and compose with mod-102's classical controllers and with the mod-109 upper-body stack. The module is organised around that composition.

## The six module deliverables

| # | Deliverable | Shipped by chapter | Consumed by |
|---|-------------|-------------------|-------------|
| 1 | **Locomotion decision rubric** — per-platform map to locomotion family + whole-body recipe + MPC composition | Ch 01 | Every legged-robot project; mod-111 humanoid-in-public scope; hardware peer |
| 2 | **Quadruped locomotion recipe** — RMA, Walk These Ways, Isaac Gym legged-gym, with sim-to-real anchored to mod-105 | Ch 02 | Project-101 sim-trained stack; every quadruped deployment |
| 3 | **Bipedal locomotion recipe** — Cassie sim-to-real RL, Berkeley Humanoid, blind + perceptive variants | Ch 03 | Project-103 end-to-end vertical; every bipedal / small-humanoid deployment |
| 4 | **Humanoid whole-body recipe** — H2O / OmniH2O motion retargeting, Expressive WBC, HumanoidBench coverage | Ch 04 | Project-103; every full-humanoid deployment; mod-108 VLA composition |
| 5 | **Classical-MPC + learned-policy composition** — OCS2 / Crocoddyl + whole-body QP, residual-policy, Dial-MPC hybrids | Ch 05 | Every production legged deployment where a controls audience must be defended to |
| 6 | **Locomotion benchmark + reporting portfolio** — HumanoidBench, LocoMuJoCo, dm_control locomotion with energy / stability / disturbance-rejection / terrain-diversity reporting | Ch 06–07 | Mod-111 deployment gate; mod-112 program leadership |

The staff-level deliverable the module culminates in is **the locomotion / whole-body-control standard**, authored in chapter 08 alongside the vertical-boundary citations, defended at design review, versioned, and reviewed quarterly as the hardware fleet and the policy portfolio change.

## The per-platform decision rubric

### Step 1 — What platform class?

A **platform class** is the tuple **(leg count, base topology, upper-body expressivity, actuator class)** that determines the layer-2 and layer-3 choice. The three classes the rubric defends:

| Platform class | Leg count | Base topology | Upper-body expressivity | Actuator class | Examples |
|---|---|---|---|---|---|
| **Quadruped** | 4 | Centre-of-mass well-inside support polygon at most contact schedules | None, or a fixed-base arm bolted on top | QDD (quasi-direct-drive) brushless, usually | Unitree Go1 / Go2 / H1-legs, ANYmal, Spot, Boston Dynamics Spot, Mini Cheetah lineage |
| **Bipedal (humanoid legs, limited upper body)** | 2 | Narrow support polygon; needs active balance at every timestep | None, or fixed | Series-elastic actuators (SEA), QDD, or hydraulic | Cassie, Digit (legs-only reasoning), Berkeley Humanoid, HRP lineage |
| **Full humanoid** | 2 | Narrow support polygon; needs active balance; upper body must coordinate | High (10+ DoF upper body including hands) | SEA, QDD, or hybrid | Unitree H1 / H2 / G1, Fourier GR-1, Boston Dynamics Atlas, Figure 01/02, Tesla Optimus, Agility Digit (full) |

Chapter 02 serves the first; chapter 03 serves the second; chapter 04 serves the third. The classification is not about anthropomorphism — a quadruped with a fixed arm bolted on top is **still** a quadruped for this rubric, because the locomotion layer plans against a wide support polygon and the arm is an upper-body perturbation, not a whole-body coordination requirement.

### Step 2 — Which locomotion training recipe?

| Platform class | Terrain | First-choice recipe | Fallback | Why |
|---|---|---|---|---|
| **Quadruped** | Flat + mild terrain, no vision needed | **Walk These Ways** (command-conditioned, no proprioceptive history needed) | **legged-gym blind baseline** | Walk These Ways generalises across gaits and velocity commands from a single checkpoint; is the most-reproduced 2022 recipe |
| **Quadruped** | Unstructured terrain, no camera | **RMA** (Rapid Motor Adaptation; teacher–student with privileged env encoder) | **legged-gym blind + terrain curriculum** | RMA infers terrain / contact context from proprioception history alone; the canonical blind-unstructured recipe |
| **Quadruped** | Perceptive, camera / lidar available | **RMA + exteroceptive encoder** or **extreme parkour lineage** | Walk These Ways + depth | Extreme parkour / Anymal-perceptive adds an exteroceptive encoder to the student policy; still teacher-student |
| **Bipedal** | Flat + mild terrain, blind | **Cassie sim-to-real RL** recipe (Oregon State / Agility lineage) | **Berkeley Humanoid blind baseline** | Cassie recipe is the most-published bipedal RL sim-to-real pipeline; Berkeley Humanoid extends it to a cheaper platform |
| **Bipedal** | Unstructured, blind | Cassie or Berkeley Humanoid **with terrain curriculum + RMA-style adaptation** | — | 2026-era bipedal unstructured-terrain recipe is still an active-research stack; expect residual MPC in the loop |
| **Bipedal** | Perceptive | **Berkeley Humanoid perceptive variant** or elevation-map + policy | — | Published perceptive-biped recipes are 2023–2026; cite the specific paper used |
| **Full humanoid** | Standing / walking + arm motion | **Expressive Whole-Body Control** or **OmniH2O** retargeting | **H2O retargeting + MPC residual** | EWBC/OmniH2O track AMASS retargeted motions; H2O is the 2024 reference; OmniH2O (2024) adds universal-skeleton retargeting |
| **Full humanoid** | Agile / locomotion-intensive | **HumanoidBench-trained policy** composed with MPC | **Dial-MPC** | Dial-MPC (sampling-MPC + RL) is the 2024 hybrid for agile humanoid behaviour when pure RL does not converge |

Chapter 02 is the long version for quadrupeds; chapter 03 for bipeds; chapter 04 for humanoid whole-body. Chapter 05 is the hybrid with classical MPC the controls audience often requires.

### Step 3 — Which whole-body / MPC composition?

The hybrid axis is orthogonal to the training recipe. Every row above can be deployed **as the pure learned policy** or **composed with a classical MPC**. The rubric:

| Deployment context | Composition | Why |
|---|---|---|
| Research / demo / published-recipe reproduction | **Pure learned policy** (no MPC in the loop) | Simplicity; matches the recipe's published setup |
| Production where the controls team requires a model-based certificate | **Classical MPC warm-start** for the learned policy | Policy acts, MPC provides the Lyapunov-like certificate; chapter 05 writes it |
| Hardware where the learned policy is close but not quite safe | **Residual-policy over MPC** (learned ∆ on top of classical whole-body QP) | Keeps the model-based safety layer; the learned policy only adds on top |
| Platforms where pure RL does not converge (agile humanoid) | **Sampling-MPC + RL (Dial-MPC)** | The hybrid that the 2024 Dial-MPC paper defends for agile behaviour |
| Platforms with a mature OCS2 / Crocoddyl deployment the team does not want to throw away | **Learned warm-start for the MPC** (seed the trajectory optimiser) | Keeps the deployed MPC; the ML side only speeds convergence |

Chapter 05 writes the hybrid in full; this chapter is the rubric.

### Step 4 — What benchmark and reporting regime?

Every locomotion promotion passes chapter 06's benchmark portfolio:

- **HumanoidBench** (full-humanoid benchmark, 27+ whole-body tasks, Isaac-Lab compatible) — the 2024 generalist humanoid benchmark.
- **LocoMuJoCo** — the quadruped + biped locomotion benchmark with multiple platforms and terrain envelopes in MuJoCo.
- **dm_control locomotion suite** — the DeepMind locomotion baselines (humanoid, quadruped, bipedal) that most research baselines compare against.

With explicit **four-axis reporting** chapter 07 writes:

- **Energy efficiency** — cost of transport (CoT) and mechanical-work-per-step.
- **Stability margins** — perturbation force the policy survives, time-to-fall under a disturbance, reduced-order-model margins.
- **Disturbance rejection** — a formal push-recovery protocol with a specified impulse spectrum.
- **Terrain diversity** — the terrain envelope the policy is certified on (slopes, steps, gaps, compliance, rubble).

The single-number "walked at 1 m/s" claim is insufficient for a production deployment; chapter 07 writes the reporting standard the organisation adopts.

## Where the module meets the rest of the stack

```
   +-----------------+   +-----------------+   +-----------------+
   | Mod-102         |   | Mod-105         |   | Mod-107         |
   | Kinematics /    |   | Sim-to-real +   |   | RL training —   |
   | dynamics /      |   | DR + transfer   |   | massively par.  |
   | control         |   | eval contract   |   | harness         |
   +--------+--------+   +--------+--------+   +--------+--------+
            |                     |                     |
            v                     v                     v
   +------------------------------------------------------------+
   | Mod-110 — Locomotion & whole-body control (THIS MODULE)    |
   |                                                            |
   | - per-platform rubric (ch 01)                              |
   | - quadruped recipe (RMA / WTW / legged-gym) (ch 02)        |
   | - bipedal recipe (Cassie / Berkeley Humanoid) (ch 03)      |
   | - humanoid whole-body (H2O / OmniH2O / EWBC) (ch 04)       |
   | - MPC + learned hybrids (ch 05)                            |
   | - benchmarks (HumanoidBench / LocoMuJoCo / dm_control)(ch 6)
   | - locomotion reporting standard (ch 07)                    |
   | - vertical boundaries + standard (ch 08)                   |
   +---------+---------------------------------+----------------+
             |                                 |
             v                                 v
   +-----------------+   +-----------------+   +------------------+
   | Mod-108 /       |   | Mod-111         |   | Hardware peer    |
   | mod-109         |   | Deployment /    |   | track (future)   |
   | upper-body      |   | ISO 13482       |   | actuator / SEA / |
   | policies carry  |   | humanoid safety |   | torque control   |
   +-----------------+   +-----------------+   +------------------+
```

- **Upstream to mod-102.** The joint-impedance, task-space, and whole-body QP background chapter 02 and chapter 05 compose on top of comes from mod-102. If the reader does not have mod-102's QP intuition, chapter 05 will not land.
- **Upstream to mod-105.** The domain-randomisation program and the transfer-evaluation contract chapter 02 and chapter 03 demand come from mod-105. The CoT + stability + disturbance numbers chapter 07 writes **are** mod-105's transfer-eval contract specialised to legged locomotion.
- **Upstream to mod-107.** The massively-parallel Isaac Gym / Isaac Lab harness every recipe in this module runs on is the one mod-107 writes. The reporting discipline (seeds, IQM, confidence intervals) chapter 07 extends is the one mod-107 ch 08 writes.
- **Composes with mod-108 and mod-109.** A humanoid whole-body controller from this module carries a mod-109 manipulation policy on top of a mod-108 VLA; chapter 04 writes the composition contract.
- **Downstream to mod-111.** Humanoid-in-public safety, ISO 13482, operator supervision, and the deployment envelope all consume this module's standard; chapter 08 writes the hand-off. **ISO 13482 safety-case authoring is mod-111 work, not this module's.**
- **Sideways to the future `robotics-hardware-engineer` track.** Actuator selection, series-elastic-actuator (SEA) co-design, torque-control bringup, thermal and inertia characterisation, and reflected-inertia estimation are the hardware peer's authority. Chapter 08 writes the hand-off.

## What this module explicitly does not own

1. **Actuator and SEA / torque-control hardware bringup.** Series-elastic-actuator mechanical co-design, torque-control gain tuning on the specific hardware, QDD actuator thermal modelling, encoder calibration, and gearbox backlash characterisation are the `robotics-hardware-engineer` peer track's authority (track to be written). This module teaches the engineer to **command** joint torques on an already-brought-up platform; it does not teach them to bring up the actuator.
2. **Humanoid-in-public safety-case engineering.** ISO 13482 (personal-care robots), operator-supervision regimes, foreseeable-misuse analysis, and the humanoid-public-space deployment envelope are **mod-111** work. This module teaches enough disturbance-rejection and stability depth to interface with the safety case, but the case itself belongs to mod-111.
3. **Warehouse / factory legged mobile-manipulation integration.** PLC integration, fieldbus (EtherCAT) safety, warehouse execution system interfaces, and warehouse-scale legged fleet orchestration are the `industrial-robotics-integration-engineer` peer's authority (introduced in mod-109).

## Common bugs the engineer debugs quarterly

- **"Our quadruped walks beautifully in Isaac Sim at 1 m/s and refuses to stand on hardware."** Almost always a motor-model / actuator-gain mismatch, not a policy bug. The fix is mod-105's actuator-identification plus a domain-randomisation sweep on the motor parameters, not more training. Chapter 02 writes the actuator-ID requirement.
- **"RMA's student policy is fine on moderate terrain but falls on rubble."** RMA infers env context from proprioception only. On rubble the proprioception is dominated by impact transients whose frequency content the training distribution did not cover. The fix is terrain curriculum + more aggressive DR on contact dynamics, not a bigger network.
- **"Walk These Ways is drifting velocity-commanded gaits."** Walk These Ways commands a *gait shape* alongside the velocity; if the gait command is held constant but the terrain changes, the policy will prefer its preferred gait. The fix is training-distribution-matched gait commands at deployment time, not re-training.
- **"Our Cassie-trained policy is unstable above 2 m/s."** Cassie sim-to-real recipes are typically published at < 2 m/s; past that the published distribution and the published hardware thermals do not hold. Treat 2 m/s as a certified ceiling unless your own evaluation shows otherwise.
- **"Berkeley Humanoid policy tracks reference motions in sim but the hardware joint tracking is off by 50 ms."** Hardware latency the sim did not model. Either match the sim latency to hardware (mod-105's latency randomisation) or deploy an MPC residual (chapter 05).
- **"H2O / OmniH2O policy executes the retargeted AMASS motion but the balance oscillates."** The retargeting is not kinematic-feasibility-constrained; AMASS motions include behaviours no humanoid can balance through. The fix is retargeting-time feasibility filtering plus chapter 04's reference-sanitisation step, not policy-side tricks.
- **"Expressive WBC works on seen motions but not on a new motion."** EWBC's reference encoder generalises to motions near the training distribution but not arbitrary novel ones. The scope of the published recipe is well-known; do not promise more.
- **"Our MPC + residual policy hybrid oscillates at the hand-off frequency."** The learned residual and the MPC are running at different loop rates and both commanding torque. Chapter 05 writes the hand-off contract (rate matching, action-space partitioning, saturation handling).
- **"HumanoidBench score looks good; hardware is bad."** HumanoidBench is a specific MuJoCo-based substrate with its own actuator model. The sim-to-real gap for full humanoids in 2026 is still large. Chapter 06 writes the contract.
- **"LocoMuJoCo performance does not predict Isaac Lab performance."** The two substrates use different simulators with different contact models. Pick one as the primary reference per platform, report the other as a cross-check, and do not conflate the numbers.

## Summary

- **Locomotion at staff altitude is composition + defence**, not training a new model. The engineer picks a recipe from the quadruped / bipedal / humanoid portfolio, decides whether to compose with classical MPC, and defends the choice per platform, terrain envelope, and safety-envelope context.
- The module ships **six deliverables**: the per-platform decision rubric, the quadruped recipe, the bipedal recipe, the humanoid whole-body recipe, the MPC-hybrid composition, and the locomotion benchmark + reporting portfolio.
- **Two peer hand-offs**: `robotics-hardware-engineer` for actuator / SEA / torque-control bringup, mod-111 for humanoid-in-public safety case and ISO 13482.
- **Three scope boundaries**: hardware bringup (hardware peer), humanoid-in-public safety case (mod-111), warehouse legged mobile-manipulation integration (integration peer introduced in mod-109).
- Boundaries: **mod-102 / 105 / 107** are upstream; **mod-108 / 109** are composition partners for whole-body-plus-upper-body; **mod-111 / 112** are downstream.

Chapter 02 opens the quadruped locomotion recipe — RMA, Walk These Ways, Isaac Gym legged-gym — and the defended sim-to-real anchor to mod-105.
