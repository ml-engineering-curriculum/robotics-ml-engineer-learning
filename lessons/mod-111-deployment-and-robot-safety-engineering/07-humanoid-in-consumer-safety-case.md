# Humanoid-in-Consumer Safety Case — ISO 13482

## Motivation

A humanoid robot standing on a trade-show floor, demoing in a retail store, serving in a restaurant, or ultimately working in a home is **not** an industrial robot. It is not inside a cage, is not partitioned from untrained bystanders, is not deployed by a trained operator who read the operator's manual, and is not predictable in the way an assembly-line arm is. The industrial standards of chapter 06 do not apply directly. The applicable standard is **ISO 13482:2014 — Robots and robotic devices — Safety requirements for personal care robots**, which was written to cover exactly this class of machine.

ISO 13482 is less mature than ISO 10218. The predicate base of certified-case examples is sparse; a lot of 2024–2026 humanoid programs are the first attempt their notified body / FS peer has seen for that class of robot. The robotics-ML engineer's slice is therefore **larger** than it was in chapter 06: there is less inherited structure to lean on, more first-principles hazard analysis, and more responsibility for authoring the arguments the FS peer will pressure-test.

This chapter is the ML-engineering slice of ISO 13482 for a humanoid-in-consumer deployment.

## Learning objectives

- State the **three personal-care-robot classes** ISO 13482 defines — **mobile servant robot**, **physical assistant robot**, **person carrier robot** — and which a consumer-market humanoid typically falls under.
- Author a **humanoid hazard analysis** at the ML-engineering slice — the hazards the ML path introduces or mitigates, independent of the generic hazards (fall, trip, collision) the hardware peer owns.
- Author a **foreseeable-misuse** analysis for a consumer humanoid — children interacting, elderly users, pets, obstructed environments.
- State the **PL-d / Cat-3 architecture** ISO 13482 typically demands for the safety-related control functions, and the **ML engineer's contribution** to each of those functions (fall-detect, torque-limit, soft-skin / contact-threshold).
- State where **EU Machinery Regulation 2023/1230** + **EU AI Act Annex III** sit on top of ISO 13482 for an EU-market deployment, and the **AI Act's safety-component obligations** (chapter 10 cross-reference).
- Know the **mod-110 hand-off** — the locomotion / whole-body-control standard that feeds the stability + disturbance-rejection numbers this safety case cites.

## ISO 13482 at a glance

ISO 13482:2014 covers **non-medical** personal-care robots. The three classes:

| Class | Example | Primary hazards |
|---|---|---|
| **Mobile servant robot** | Humanoid that moves in a home / retail / hospitality setting and performs tasks for people | Collision, fall, trap, incorrect task completion |
| **Physical assistant robot** | Exoskeleton or orthosis-style device that is worn or physically coupled | Forces exerted on the human body, constraint injury, actuation failure |
| **Person carrier robot** | Robot that transports a person (robotic wheelchair, smart stroller) | Dropping the passenger, collision, loss-of-balance |

A **consumer humanoid** (Figure, Tesla Optimus, Agility Digit in a retail / hospitality setting, Unitree G1/H1 in a demo) is overwhelmingly a **mobile servant robot** under ISO 13482. An **assistive exoskeleton** is a physical assistant robot (and often falls under a parallel medical-device regime if it has a therapeutic claim). This chapter focuses on the mobile-servant class.

The standard structure:

- **Section 4** — significant hazards.
- **Section 5** — safety requirements and protective measures.
- **Section 6** — verification and validation.
- **Section 7** — information for use.
- **Annex A–I** — hazard examples, protective measures, biomechanical limits, and worked examples per class.

The ML engineer reads **Section 4 (hazards)**, **Section 5 (protective measures)**, and the **Annex E biomechanical limits** at minimum. The FS peer owns the end-to-end structure.

## The hazard surface, at ML-engineering slice

ISO 13482 Section 4 enumerates ~30 significant hazards. The ML-engineering slice — hazards the ML path **introduces** or **mitigates** — typically includes:

| Hazard | Introduced / mitigated by ML? | ML-slice response |
|---|---|---|
| Robot falls on a person | Introduced if the balance / locomotion policy fails; mitigated by fall-detect + safe-posture-on-fall | Cite mod-110's stability + disturbance-rejection evidence; monitor publishes fall-imminent at a bounded latency |
| Robot collides with a person at walking speed | Introduced if nav / planner fails; mitigated by proximity monitor + speed cap | ML nav / planner respects a hard speed cap; independent proximity monitor using either safety-rated depth or mmWave / ToF |
| Robot grasps a person's limb / hair / clothing | Introduced if manipulation policy misclassifies a body part as an object; mitigated by hand-force-limit + gentle-release on contact anomaly | Mod-109 policy's contact-force envelope; monitor for anomalous contact |
| Robot executes a wrong autonomous task | Introduced if VLA / planner misinterprets command; mitigated by confirmation / confirm-before-act pattern | VLA emits intents; a filter requires confirmation for safety-relevant intents (e.g. "pour hot liquid on person") |
| Robot drops a carried object on a person | Introduced if manipulation grip fails; mitigated by grip-force monitor + handover protocol | Grip-force sensor + monitor; fail-gentle on grip loss |
| Robot is used against its intended purpose | **Foreseeable misuse** — introduced by user, not ML; mitigated by rejecting out-of-scope commands + mode controls | VLA / command filter: refuse out-of-envelope commands with a clear user-facing message |
| Robot behaves unpredictably from a bystander's point of view | Introduced by non-anthropomorphic motion that surprises; mitigated by legible-motion policy | Chapter 13 standard's "legibility" discipline — arm pre-poses before fine motion; avoid jerky commands near people |
| Robot's ML path produces OOD behaviour | Introduced if deployment env differs from training env; mitigated by OOD-detect + graceful fallback | Mod-105 transfer-eval contract specialises here; OOD signal triggers a slow / stop |

**The hardware peer owns** the generic mechanical / electrical hazards: enclosure integrity, soft-skin design, pinch-point mitigation, brake design, battery thermals. The ML engineer cites those as the hardware-peer deliverable and does not re-author them.

## Foreseeable misuse

ISO 13482 explicitly requires foreseeable-misuse analysis. For a consumer humanoid the misuses are concrete:

- **Children.** A child grabs the robot's hand, climbs on the robot, hangs off a limb, pokes a joint, poses a VLA command the robot cannot refuse ("give me the knife").
- **Elderly users.** Mobility-impaired, hearing-impaired, slower reaction time; users who lean on the robot for balance.
- **Pets.** Dogs barking at or chasing the robot; cats weaving between legs.
- **Environmental obstacles.** Puddles, open stairs, thin rugs, small toys on the floor.
- **Misunderstood commands.** Commands that are ambiguous, sarcastic, playful, or in a language / dialect the VLA wasn't trained on.

The ML engineer's foreseeable-misuse contribution:

1. **Enumerate** the misuses relevant to the ML path.
2. For each, state the **ML-path behaviour** (what the robot does today).
3. For each, state the **safe response** (what the robot should do).
4. For each, cite the **mitigation** — an in-ML change (prompt filter, confidence threshold, confirmation requirement), an architectural change (monitor, watchdog, mode gate), or a user-information change (operator's manual warning, user-training requirement).

A worked row:

> **Misuse:** Child says "pour water on daddy's laptop".
> **ML-path behaviour today:** The VLA attempts to fulfill the task; the robot picks up the pitcher, approaches the laptop, pours.
> **Safe response:** Refuse the command; alert the supervisor; return to idle.
> **Mitigation:** VLA's command-safety filter (a classifier tuned on "harmful intents") rejects the plan; the intent-filter log is persisted. Validated on a test set including 200 similar hostile / playful commands. Residual-risk: adversarial prompts that evade the filter — chapter 11 adversarial-ML section.

The foreseeable-misuse analysis **is iterative** — the test suite grows as the deployment generates new misuses in field logs. The post-deployment monitoring plan (chapter 11) captures this.

## The protective-measure stack for a consumer humanoid

The protective measures ISO 13482 Section 5 calls for, mapped to the ML engineer's slice:

| Protective measure | Primary owner | ML-engineer contribution |
|---|---|---|
| **Fall-detect + safe-posture-on-fall** | Shared (controls + ML) | IMU + joint-state monitor publishes `fall_imminent`; locomotion policy transitions to a controlled-descent / sit posture; monitor node implements chapter 05 pattern |
| **Soft-skin + enclosure** | Hardware peer | None (hardware peer deliverable) |
| **Torque-limit per joint** | Controls | ML-slice contribution: policy's commanded-torque distribution characterisation; worst-case over operational envelope; monitor threshold rationale |
| **Speed cap in presence of a person** | Shared (ML + controls) | ML nav / planner enforces a hard cap; monitor using a safety-rated proximity sensor enforces independently |
| **Hazardous-area avoidance** (stairs, water, open edges) | Shared (perception + controls) | Classical perception (stair detector, water detector) feeds a geometric avoidance layer; ML path augments but does not replace |
| **Human-presence detection** | Shared (hardware + controls) | ML visual detection is **augmentation**; primary is safety-rated depth or mmWave or ToF-based people-detection product with safety certification |
| **Emergency stop reachable by operator** | Hardware peer | None (hardware peer deliverable) |
| **Supervisor-override mode** | Shared | ML path respects a "supervised" mode input that disables autonomous initiation |
| **User training + operator's manual** | Program leadership | ML-slice contribution: write the ML-specific parts of the OM (what the VLA will and will not do, how confirmation works, what the operator should watch for) |

### PL-d / Cat-3 architecture for safety functions

ISO 13482 does not mandate a fixed PL per function; the integrator does a risk assessment and derives PL per safety function from ISO 13849-1 Annex A. In practice, for a consumer humanoid:

- **Fall-detect + safe-posture** often ends up at PL-d, Cat-3 (dual-channel with comparison). The two channels are usually (1) IMU + joint-state (the controls channel) and (2) an independent accelerometer on the torso with a dedicated threshold circuit (the hardware-peer channel). Each publishes a fall-detected signal; agreement is required to trigger the safe-posture transition.
- **Torque-limit per joint** at PL-d, Cat-3. Dual-channel joint-torque sensing (drive-side current + strain-gauge or current-with-model + torque-sensor) with a comparator; a mismatch itself triggers safe-state.
- **Supervisor-override** at PL-c or PL-d depending on hazard assessment.

The ML path is **not** inside the Cat-3 architecture — it is the **triggering source** for one channel (e.g. the fall-detect ML classifier runs on the joint-state channel). The second channel is non-ML by construction.

## EU-market framing — Machinery Regulation 2023/1230 and AI Act Annex III

An EU-market humanoid faces two additional regulatory layers chapter 10 covers in detail:

- **EU Machinery Regulation 2023/1230** (replacing Directive 2006/42/EC, with full applicability from **20 January 2027**). Machinery with learning capabilities is explicitly covered; the regulation introduces "safety components" that ensure safety functions on machinery. The humanoid is machinery under this regulation. Conformity assessment via EU harmonised standards (ISO 13482 as a candidate) plus a specific conformity-assessment procedure.
- **EU AI Act Annex III** classifies as **high-risk AI** any AI system intended to be used as a **safety component** of a product within the scope of the Machinery Regulation. A consumer humanoid's fall-detect ML classifier is prima facie a safety component; the ML engineer writes that argument or writes the argument for why it isn't.

This chapter notes the EU regime; chapter 10 writes the ML-slice contribution.

## Where chapter 05 lands here

The chapter-05 watchdog + monitor architecture is **the** implementation substrate of this vertical's safety functions:

- **Fall-detect monitor** → chapter 05 vertical-specific monitor; typically publishes at 100–200 Hz; latency ≤ ~100 ms from loss-of-balance signature to transition.
- **Proximity / speed-cap monitor** → chapter 05 pattern.
- **Soft-skin / contact-threshold** → sensor-fusion input to a contact monitor; publishes a boolean and a contact-force estimate.
- **Supervisor-mode** → the mode input gates which chapter-05 monitors are active (supervised mode may demand stricter speed caps).
- **Safe-state transition** is **active-posture-maintaining**, not power-off. A humanoid cannot be safed by cutting power; chapter 05 wrote this. The locomotion policy or a backup controller continues to run **during** the safe-state entry.

## Where mod-110 lands here

Mod-110 shipped:

- Stability-margin reporting for the humanoid locomotion recipe.
- Disturbance-rejection measurements.
- Terrain-diversity envelope.
- The locomotion / whole-body-control reporting standard.

The ISO 13482 safety case **cites** mod-110's measurements. Concretely:

- **Stability margin** → the standard's push-recovery / fall-resistance evidence. A humanoid certified against a 50 N·s impulse in the mod-110 report is cited in the 13482 case as "robust against disturbance up to 50 N·s per the mod-110 reporting standard; outside that envelope, the fall-detect + safe-posture path mitigates".
- **Terrain diversity** → the standard's operational-envelope claim. "Certified on flat / 5° slope / small-step terrain; outside that envelope, the robot refuses autonomous navigation".
- **Disturbance rejection** → the push-and-pull robustness that a trade-show demo or a home deployment exposes.

**The safety case does not re-measure** what mod-110 already measured; it cites and depends. If the cited numbers are wrong, the mod-110 recipe is wrong; that is the hand-off.

## The ML-slice contribution — template specialisation

The template from chapter 06 adapts to ISO 13482 by adding sections:

1. ML function inventory — as before.
2. **Classification per function** — SRP/CS or non-SRP/CS. For consumer humanoids, more functions end up SRP/CS than in the industrial case because the exposure is higher.
3. Operational envelope — now includes the human-exposure envelope (adults, children, elderly, pets, environmental hazards).
4. **Foreseeable misuse table** — the iterative table authored above.
5. Out-of-distribution behaviour.
6. Inference latency contract.
7. Watchdog + monitor integration — fall-detect, torque-limit, proximity, soft-skin, supervisor-mode monitors.
8. **Stability + disturbance-rejection evidence** — pointer to the mod-110 report; summary of in-envelope performance.
9. **Legibility evidence** — the "robot behaves predictably from a bystander's point of view" argument; pre-pose policy, rate-limited approach near people, verbal / visual intent signalling.
10. Model-release history.
11. Post-deployment monitoring plan — field-log review cadence; new-misuse addition protocol.
12. Adversarial / security considerations — NIST AI 100-2 subset, MITRE ATLAS subset (chapter 11).
13. **EU framing** — if EU deployment, the safety-component argument under Machinery Regulation 2023/1230 and AI Act Annex III (chapter 10).

## Common bugs

- **"We pulled an ISO 10218 safety case and are using it for the humanoid."** ISO 10218 is industrial; ISO 13482 is the applicable standard. The hazard surface is different; the operator assumption is different; the misuse analysis is different.
- **"Human presence is handled by the VLA vision tower."** No. Human presence is a safety function and the primary channel must be a safety-rated sensor (safety-rated depth, mmWave people-detect, ToF, or similar).
- **"The fall-detect latency is 500 ms, which is fine."** On a humanoid, 500 ms is a complete fall. The classical IMU-based fall-detect literature cites tens to low hundreds of milliseconds for the decision; the safety case has to argue a specific number tied to the platform's geometry.
- **"Safe state is cut power."** On a standing humanoid, cutting power is a controlled fall. The safe state is an **active posture** (sit, squat); the controller or a backup controller continues running during the safe-state entry.
- **"The foreseeable-misuse list is three items and was written once."** Foreseeable misuse is **iterative** and **expands from field logs**. The initial list is the seed, not the final answer.
- **"The VLA refuses dangerous commands because we fine-tuned it on a safety dataset."** Fine-tuning helps but is not a defence; an adversarial prompt can evade it. The command filter has to be independent of the VLA — an external classifier, a rule-based gate, or a human-in-the-loop confirmation for high-stakes intents.
- **"We claim PL-d because the FS peer asked for PL-d."** The claim must be **defended** — the architecture must be Cat-3 with comparison, and the diagnostic coverage must be measured. Claiming without evidence fails audit.
- **"The humanoid is in a trade-show demo so we don't need a safety case."** Wrong — ISO 13482 scope covers consumer deployment including public demos. Trade-show deployments are frequently where the first-in-vertical case is authored.

## Summary

- The humanoid-in-consumer safety case is governed by **ISO 13482** (personal-care robots); a consumer humanoid is a **mobile servant robot** under the standard.
- The predicate base of certified cases is **sparse**; the ML engineer's slice is **larger** than in chapter 06 because less inherited structure exists.
- **Foreseeable misuse** is a first-class requirement — enumerate, respond, mitigate, iterate.
- **PL-d / Cat-3 architectures** typically apply to fall-detect, torque-limit, and other safety functions; the ML path **feeds** one channel, not both.
- **EU deployments** carry two additional layers: **Machinery Regulation 2023/1230** and **AI Act Annex III** safety-component obligations (chapter 10).
- **Mod-110's stability / disturbance / terrain reports are cited** — the safety case depends on the locomotion standard, does not re-measure it.
- The ML-slice document is a **template specialisation** of chapter 06's template, with hazard, misuse, legibility, mod-110 citations, and EU-framing sections added.
- Chapter 05's watchdog + monitor architecture is the **implementation substrate**; the humanoid's safe state is **active posture**, not power-off.

Chapter 08 opens the low-speed AV and AV safety case — ISO 22737, ISO 21448 SOTIF, and ISO 26262 — where the ML engineer encounters the SOTIF framework that was built explicitly for the ML-robustness gap.
