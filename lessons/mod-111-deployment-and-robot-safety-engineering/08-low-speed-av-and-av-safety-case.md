# Low-Speed AV and AV Safety Case — ISO 22737, ISO 21448 SOTIF, ISO 26262

## Motivation

Automotive is the vertical with the **most developed** functional-safety framework. ISO 26262 (classical functional safety for road vehicles) has been in production use since 2011 / revised in 2018; the industry has hundreds of certified E/E projects behind it. The new piece — the piece this chapter is primarily about — is **ISO 21448 SOTIF (Safety Of The Intended Functionality)**, which was created specifically to address the gap ISO 26262 does not cover: *unsafe behaviour of a system operating as intended, caused by performance limitations or triggering conditions*. SOTIF is **the** standard written for the ML-robustness problem.

The third standard in scope — **ISO 22737** for low-speed automated driving — is the one that defines the safety requirements for the growing low-speed AV class (delivery pods, sidewalk robots, low-speed shuttles) that a robotics-ML engineer at staff altitude is realistically going to ship into.

This chapter is the ML-engineering slice of those three standards for a low-speed AV (primary focus) or a full-speed AV (reference). The robotics-ML engineer at this level is contributing to a safety case led by an automotive-FS peer and a regulatory-affairs peer; the slice is what they ingest.

## Learning objectives

- Distinguish **ISO 26262** (classical functional safety, applies to failures of the E/E system), **ISO 21448 SOTIF** (safety of the intended functionality, applies to performance limitations without fault), and **ISO 22737** (low-speed AV safety requirements).
- State the **ASIL** rating system (QM, A, B, C, D) at the level needed to converse with an automotive-FS peer.
- Author an **ODD (Operational Design Domain)** definition at the ML-engineering slice — what the ML stack is designed to handle and where the safe-state transition lies.
- Author a **SOTIF triggering-condition analysis** — the "known-safe / known-unsafe / unknown-safe / unknown-unsafe" quadrants — and the test-strategy that moves classes between quadrants.
- State **UL 4600** (Standard for Safety for the Evaluation of Autonomous Products) as a goal-based complement and know when a program voluntarily claims it.
- State the **mod-105 transfer-eval contract's role** in the SOTIF evidence — it is the primary "performance under triggering conditions" dataset.
- Know the **boundary between this module and the automotive-FS lead**: the ML engineer writes the ML slice; the lead integrates with the safety concept, allocates SIL / ASIL, and runs the certification campaign.

## The three standards

| Standard | What it covers | What it does not cover |
|---|---|---|
| **ISO 26262** (2018, parts 1–12) | Functional safety of road-vehicle E/E systems — hazards from **faults** in the system | Hazards caused by performance limitations of a correctly-functioning system |
| **ISO 21448 SOTIF** (2022) | Hazards from **performance limitations or triggering conditions** of a correctly-functioning system | Fault-based hazards (26262's scope) |
| **ISO 22737** (2021) | Low-speed automated driving systems (LSADS) up to 32 km/h in a defined ODD | Higher-speed AV (26262 + 21448 suffice); non-automotive mobile robots (ISO 3691-4 / R15.08 — chapter 06) |

ISO 26262 and ISO 21448 are **complementary**. Every safety case for a modern AV uses **both**. A camera that physically fails (obstructed, power lost, data corrupt) is 26262's fault-based scope; a camera that **works as specified** but was never trained on heavy rain-at-night and misclassifies a pedestrian is 21448's performance-limitation scope. The ML engineer's slice lives primarily in 21448; the FS-peer slice spans both.

## ASIL — the automotive rating

**ASIL** (Automotive Safety Integrity Level) rates the required rigour of a safety function. Derived at hazard-identification time from three axes:

- **Exposure (E)** — how likely is the operating scenario (E0 incredible, E4 high probability)
- **Controllability (C)** — how easily can the driver / vehicle respond (C0 simply controllable, C3 difficult to control)
- **Severity (S)** — the harm from the hazard (S0 no injury, S3 life-threatening / fatal)

The three axes combine to pick **QM** (quality-managed, no 26262 requirements), **ASIL A** (lowest), **B**, **C**, or **D** (highest). ASIL-D safety functions carry the strictest architectural, verification, and process requirements — redundancy, independence, systematic-capability processes, hardware-metric targets (SPFM / LFM).

For a low-speed AV, the primary hazards usually rate at **ASIL-B** or **ASIL-C** because the exposure is lower (constrained ODD), severity may be lower (low speed, kerbside), and controllability by surrounding traffic is higher. A highway-speed AV's primary hazards often rate at **ASIL-D**.

**The ML engineer does not assign ASIL.** The FS peer does, from the hazard analysis. The ML engineer **contributes** the performance-limitation analysis (SOTIF) and the ML-stack description to the hazard assessment.

## ISO 21448 SOTIF — the standard for the ML-robustness problem

SOTIF was developed over 2016–2022 (PAS 21448 published 2019; full ISO 21448 published 2022) specifically because the automotive community recognised that **a perfect implementation of the intended functionality can still be unsafe** when the functionality itself is insufficient under certain conditions. The classical example: a lane-keeping system that works perfectly as designed but was never characterised for heavy rain in low-angle sun.

### The four-quadrant framework

SOTIF structures the operational space as:

```
                  |  SAFE                     |   UNSAFE
     ------------+---------------------------+----------------------
       KNOWN     |  Area 1:                   |  Area 2:
                 |  Known-safe scenarios.     |  Known triggering
                 |  Validated behaviour.      |  conditions that
                 |                            |  cause unsafe behaviour.
                 |                            |  MITIGATE OR EXCLUDE
                 |                            |  FROM ODD.
     ------------+---------------------------+----------------------
       UNKNOWN   |  Area 3:                   |  Area 4:
                 |  Unknown-safe scenarios.   |  Unknown-unsafe:
                 |  Behaviour expected safe   |  the THING the SOTIF
                 |  by extrapolation or       |  process is designed to
                 |  by robustness argument.   |  SHRINK over time.
```

The engineering process is:

1. **Identify Area 2** — known triggering conditions that cause unsafe behaviour. Fix (reduce performance limitation, exclude from ODD, add mitigation).
2. **Characterise Area 1 and Area 3** — enough to argue that the deployed system has sufficient safe-area coverage.
3. **Shrink Area 4** — through structured testing, field-operational-testing (FOT), synthetic-data augmentation, and distribution-shift monitoring, move scenarios from "unknown" to "known".

The process is iterative. The safety case states the **evidence** that Area 4 is small enough that residual-risk is acceptable; this is the quantitatively-hardest-to-defend part of any ML safety case.

### ML-engineer deliverables under SOTIF

The ML engineer's deliverables for the SOTIF side of the case:

1. **ODD definition** — see below.
2. **Triggering-condition analysis** — the Area-2 list.
3. **Dataset coverage statement** — the dataset slices against the ODD axes, with explicit coverage gaps.
4. **Performance evaluation per triggering condition** — measured on a held-out set per condition; reported with CIs.
5. **OOD-detection evidence** — how the stack detects when it is outside Area 1/3, and what safe-state transition triggers.
6. **Mod-105 transfer-eval citation** — the primary "performance under triggering conditions" dataset is the mod-105 transfer-eval contract specialised to the AV ODD.
7. **Field-operational-testing plan** — how Area 4 is shrunk in production, including a shadow-mode / disengagement-metric plan.

## The ODD (Operational Design Domain)

The ODD is the **formal statement of what the system is designed to handle**. For a low-speed delivery pod, a worked ODD looks like:

```
ODD for Delivery Pod v1.0

Road class              : Pedestrian walkway, sidewalk, dedicated bike lane; no vehicular road
Speed range             : 0 – 6 km/h operational; 0 km/h stationary; design speed 10 km/h
Time of day             : Civil twilight to civil dusk (daytime illumination ≥ 100 lux at ground)
Weather                 : Dry; precipitation ≤ 0.5 mm/hr; visibility ≥ 1 km
Precipitation           : No active rain / snow
Road surface            : Dry, non-reflective asphalt / concrete / pavers; grade ≤ 5%
Traffic density         : Pedestrian density ≤ 1 person / m² (crowd limit); one cyclist / 10 m acceptable
Other actors            : Pedestrians (adult, child, mobility-impaired, pet-accompanied)
                          Cyclists (upright, not high-speed)
                          Dogs on leash
                          Low-clearance objects (strollers, hand-trucks)
Geographic coverage     : Map-defined polygons in municipality X
Communications          : LTE 4G signal ≥ -100 dBm; remote-supervisor response SLA 30 s
Software version        : v1.0 (model-ID pinned in the OTA manifest)
```

**Outside the ODD, the system transitions to safe state**: roll to kerb, hazard lights, brakes engaged, supervisor alerted. The ODD definition is a safety-case input; the **ODD boundary monitor** (chapter 05) implements it.

A low-speed AV ODD is usually small. A full-speed AV ODD is large, geographic, and more difficult to formalise; UL 4600 and the AV FS peer's framework own the formalism.

## The triggering-condition analysis

Triggering conditions are the scenarios that cause SOTIF-relevant performance limitations. For a sidewalk delivery pod's perception stack, a worked list might include:

| Triggering condition | Why it is a concern | ML-stack response |
|---|---|---|
| Strong back-light at low sun angle | Cameras saturate; ML detector drops recall | ODD excludes; ODD monitor transitions to safe state |
| Pedestrian in a wheelchair seen from behind | Training distribution under-represented | Dataset augmentation + evaluation on a specific held-out slice |
| Child running out from behind a parked car | Combination of occlusion + low-stature + fast motion | Specific scenario test; speed cap under occlusion |
| Snow or wet-road reflections | Sensor-level distortion; ML detector degrades | ODD excludes active precipitation |
| Transparent / glass obstacles (automatic doors) | Lidar / depth may not register | Not in current ODD; future-expansion note |
| Group of pedestrians crossing the pod's path | Multiple moving actors with intent ambiguity | Explicit multi-actor scenario test; intent-prediction evaluated on this slice |
| Novel object on the walkway (e.g. a scooter lying on side) | Not in training distribution | OOD detector triggers slow / stop; supervisor alert |
| mmWave / ToF sensor returns empty (sensor fault) | 26262 fault, not SOTIF — included here as a cross-reference | Perception-health monitor triggers safe-state (26262's scope) |

Each triggering condition has:

- A **test scenario** (synthetic or logged).
- A **performance metric** on that scenario (precision / recall / IOU with CI).
- A **safe-response argument** (ODD exclude, ML-robustness claim, or a mitigation path).
- A **residual-risk statement** (chapter 11) that quantifies what the open question is.

## ISO 22737 — the low-speed AV standard

ISO 22737 is specifically for **Low-Speed Automated Driving** (LSAD) in a predefined environment at speeds ≤ 32 km/h. It overlays on top of 26262 + 21448 for this class and defines the operational model (geo-fenced, route-constrained, remote-supervised). The structure covers:

- System definition and ODD specification.
- Hazard identification (collision, loss-of-propulsion, departure-from-route, unintended-motion).
- Risk-reduction strategy (speed cap, operational-design-domain enforcement, remote supervision).
- Verification (simulation + closed-course + public-road testing).
- Validation (field-operational-testing programme).
- Human-machine interface (remote supervisor).

The ML engineer's slice:

1. Implement the **ODD monitor** — the system must detect ODD boundary and respond.
2. Characterise the **ML-driven perception / prediction / planning** at each ODD state.
3. Contribute the **field-operational-testing dataset** with disengagement classification (intervention-reason coding).
4. Contribute the **remote-supervision context** — what the supervisor sees, what the supervisor can request the pod to do.

## UL 4600 — the goal-based evaluation complement

**UL 4600** is a US standard (Underwriters Laboratories) for "the evaluation of autonomous products" — not just vehicles. It is **goal-based**: instead of prescribing a process, it structures the safety argument as a **safety case** (Goal / Argument / Evidence) and lets the integrator defend the goals with whatever evidence they can produce.

Programs often use UL 4600 as a **complementary** claim to the ISO stack because its structure is closer to what an ML-first system actually looks like. Chapter 11 writes the GSN (Goal Structuring Notation) packaging that UL 4600 draws on.

## Cross-references

- **Mod-103 (perception + state estimation)** — the perception stack's measurement outputs are the primary ML slice here.
- **Mod-105 (sim-to-real + DR + transfer-eval contract)** — the AV ODD is a specialised transfer-eval contract; the chapter-11 dataset-coverage statement is mod-105's transfer-eval doc specialised to the AV deployment.
- **Chapter 03** — DRIVE Thor / DRIVE Orin are the platforms; the safety-island architecture is cited.
- **Chapter 05** — the ODD boundary monitor and the perception-health monitor are chapter-05 vertical-specific monitors for this vertical.
- **Chapter 10** — EU Machinery Regulation 2023/1230 does **not** apply to road vehicles (which are covered by EU vehicle-type-approval); but the EU AI Act does classify high-risk AI used in AVs. Low-speed non-road AVs may fall under Machinery; check the specific product's classification.
- **Chapter 11** — NIST AI 100-2 adversarial taxonomy is especially relevant to AV perception (physical-world adversarial attacks).

## The ML-slice contribution — template specialisation

The template adapts to AV by adding:

1. **ODD definition** — the formal document above.
2. **Hazard analysis + ASIL allocation** — authored by the FS peer; the ML engineer contributes the hazards introduced / mitigated by the ML path.
3. **SOTIF triggering-condition analysis** — the Area-2 list and the shrinkage plan for Area 4.
4. **Dataset coverage statement** — slices against ODD axes with measured performance per slice and CIs.
5. **OOD-detection evidence** — the mechanism and its measured ROC.
6. **Mod-105 transfer-eval citation** — the primary experimental evidence.
7. **Platform-safety-island citation** — chapter 03's DRIVE Thor / AURIX architecture.
8. **ODD boundary monitor** — chapter 05's pattern specialised to the ODD definition.
9. **Minimum-risk manoeuvre specification** — the specific MRM the pod executes on ODD exit (kerbside stop, hazards on, supervisor alert).
10. **Field-operational-testing plan** — disengagement classification, coverage targets, review cadence.
11. **Supervisor protocol** — what the supervisor sees, when they are allowed to resume operation.
12. **Adversarial-ML section** — NIST AI 100-2 subset, with physical-world adversarial-patch robustness evidence.
13. **Model-change-control plan** — any ML model update is a **safety-relevant change**; the plan specifies impact assessment, revalidation, and OTA rollout per 21448 clause 10 (operational phase).

## Common bugs

- **"We built an ISO 26262 case; SOTIF is covered by the same evidence."** No. 26262 covers faults; SOTIF covers performance limitations. The evidence is largely non-overlapping.
- **"The ODD is 'the real world'."** Not an ODD. An ODD is bounded and explicit; otherwise it is not falsifiable and the SOTIF case has nothing to defend.
- **"We ship a software update by OTA with no revalidation."** Safety-relevant change requires impact assessment and revalidation. The OTA pipeline must gate on it.
- **"Our dataset covers daytime, so we are fine during daytime."** "Daytime" is not a slice. Slice the dataset by illumination, weather, geography, actor density, actor type. Measure per slice.
- **"OOD detection is a sigmoid on the perception backbone feature norm."** OOD detection is a measured thing with an operating point; feature-norm heuristics are a baseline, not a defence. Evaluate on a canonical OOD benchmark + the field-logged OOD examples.
- **"We claimed ASIL-D without ECC memory on the compute module."** Can't. ASIL-D hardware-metric targets require specific SPFM / LFM numbers; non-ECC compute will not meet them. Platform matters; Jetson is not ASIL; DRIVE Thor is.
- **"We trained the lane-keeping on 10 M miles of logged data; that's the SOTIF evidence."** 10 M miles is a count, not a coverage. The evidence is the coverage **analysis** on the ODD axes plus the measured performance per slice. Raw mileage is a correlate, not a claim.
- **"The minimum-risk manoeuvre is 'brake to zero'."** For a low-speed AV on a sidewalk, that may be fine. For a higher-speed vehicle, an instant hard-brake is itself a hazard (rear-end collision risk). The MRM is scenario-specific; the FS peer signs it off.
- **"Adversarial robustness is covered because we used adversarial training."** Adversarial training trains against a specific threat model. Characterise the threat model, measure robustness against it, cite the residual risk. Chapter 11 adversarial section.

## Summary

- Three standards: **ISO 26262** (faults), **ISO 21448 SOTIF** (performance limitations — the ML-robustness standard), **ISO 22737** (low-speed AV specifics). All three may apply.
- **ASIL** (QM / A / B / C / D) is derived from E × C × S by the FS peer; the ML engineer contributes the hazard and performance-limitation analysis, not the rating.
- The **ODD** is the formal statement of what the ML stack is designed to handle. Outside the ODD, the system **transitions to the minimum-risk manoeuvre**. The ODD boundary monitor (chapter 05) enforces it.
- **SOTIF's four-quadrant framework** structures the ML-engineer slice: shrink Area 4 (unknown-unsafe); mitigate or exclude Area 2 (known-unsafe); characterise Area 1 and Area 3.
- **UL 4600** is a goal-based complement adopted voluntarily.
- The **mod-105 transfer-eval contract** is the primary experimental evidence for SOTIF Area-1 / Area-3 claims.
- The platform is **DRIVE** (not Jetson) when the vertical requires an ASIL claim; chapter 03 contract.
- The **ML engineer does not assign ASIL** and does not own the full case; the automotive-FS peer does, and the ML engineer delivers the slice.

Chapter 09 opens the surgical-robot safety case — FDA Robotically-Assisted Surgical Devices guidance and its PCCP mechanism for AI/ML-enabled devices — where the regulatory-affairs peer becomes the dominant partner.
