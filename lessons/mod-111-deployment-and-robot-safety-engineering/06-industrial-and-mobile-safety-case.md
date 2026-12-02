# Industrial + Mobile Safety Case — ISO 10218, ISO/TS 15066, ANSI/RIA R15.06, ANSI R15.08

## Motivation

Industrial robots were the first vertical to work out "how do we ship a machine that can hurt someone and still get a factory floor to accept it?" The answer the industrial community converged on, over the last four decades, is a stack of standards: ISO 10218 for industrial robots (the "machine" side), ISO/TS 15066 for human-robot collaboration, and ANSI/RIA R15.06 + ANSI R15.08 as the North American equivalents. These standards are the predicate base every other vertical (humanoid-in-consumer, AV, surgical) differs from. Reading them in sequence is how an engineer learns the shape of a robot safety case.

This chapter is the ML-engineering slice of those standards. The robotics-ML engineer is not writing the ISO 10218-2 integrator's safety-case document from scratch; a plant FS engineer or a system-integrator safety engineer is. The ML engineer is writing **the evidence that lets the FS engineer finish their case** — the ML function characterisation, the dataset-coverage statement, the OOD behaviour story, the watchdog metrics, the monitor-threshold rationale. This chapter says what that evidence looks like per standard.

## Learning objectives

- Name the **ISO 10218 part structure** (-1 for the robot manufacturer, -2 for the integrator) and the applicable sections for ML-driven motion-planning functions.
- Name the **four ISO/TS 15066 collaborative operating modes** — **Safety-Rated Monitored Stop (SMS)**, **Hand Guiding (HG)**, **Speed and Separation Monitoring (SSM)**, **Power and Force Limiting (PFL)** — and state the ML-engineering slice for each.
- Name **ANSI/RIA R15.06** (the North American industrial-robot standard) and **ANSI R15.08** (the North American industrial mobile-robot standard), with the key US-market differences.
- Argue when the **ML path is not SRP/CS** — the typical caged-cell argument — and when it **is**.
- Write a **ML-slice contribution to an industrial robot safety case**: ML function characterisation, dataset-coverage statement, inference latency contract, watchdog integration, post-deployment monitoring plan.
- Know where the **ISO 3691-4** (industrial trucks, including AMRs) and **ISO 10218:2025** (the recent revision scope) boundaries sit.

## The standards in scope

| Standard | Scope | Publisher | Role in this vertical |
|---|---|---|---|
| **ISO 10218-1** | Safety requirements for industrial robots — the robot itself | ISO | Primary machine-level standard; robot manufacturer's responsibility |
| **ISO 10218-2** | Safety requirements for industrial robot systems and integration — the cell | ISO | Primary integrator-level standard; integrator's responsibility |
| **ISO/TS 15066** | Collaborative robots — requirements for the four collaborative modes and PFL biomechanical limits | ISO Technical Specification | Mandatory read for any cobot deployment; the only standard with published biomechanical pain-threshold tables |
| **ANSI/RIA R15.06** | American adoption of ISO 10218 with national-deviation modifications | ANSI / Robotic Industries Association (now A3) | US market — binds OSHA-compatibility arguments |
| **ANSI R15.08** | Industrial mobile robots (IMR) — a US-first standard; -1 (manufacturer) and -2 (user) | ANSI / A3 | US market for mobile robots in industrial settings |
| **ISO 3691-4** | Driverless industrial trucks | ISO | European mobile-industrial-truck standard; overlaps with R15.08 for AMRs |
| **ISO 13849-1** | Safety-related parts of control systems (horizontal) | ISO | Applies to the SRP/CS inside every industrial system; chapter 05 reference |
| **ISO 13850** | Emergency-stop function (horizontal) | ISO | Applies to the E-stop circuit; chapter 05 reference |

The engineer does not memorise clause numbers; the engineer **knows the standard's structure** well enough to find the applicable clause with the standard's text in hand. The ML slice is bounded; see "What the ML engineer owns vs cites" below.

## ISO 10218 — the machine- and system-level standard

ISO 10218 is in two parts:

- **ISO 10218-1** is for the **robot manufacturer** (FANUC, ABB, Universal Robots, Doosan). It specifies what the robot itself must do — safety-rated stops, speed limits, operational-space limits, teach-pendant ergonomics, enabling devices, labelling.
- **ISO 10218-2** is for the **system integrator** (the engineer who takes the robot and builds a cell around it). It specifies hazard identification, risk assessment, SRP/CS design, verification, validation, user information.

A 2025 revision consolidates and modernises parts of the structure. For the module's timeline, treat the **2011 revision plus the 2025 updates** as the operative version; **cite the exact ISO revision date** in any safety-case contribution you author.

The ML engineer most often sits inside an ISO 10218-2 project — the robot comes as an ISO 10218-1 compliant product, and the ML-augmented cell is the integrator's project. The integrator is building a safety case per ISO 10218-2 (clauses 5–7 cover risk assessment, the safety-related control system, and verification / validation).

### Where ML enters the risk assessment

The risk-assessment step (ISO 10218-2, clause 5) enumerates hazards; the ML engineer's contribution is identifying which hazards are either introduced by or mitigated by the ML path. Typical examples:

- A **vision-based grasp-pose predictor** that outputs an SE(3) target for the robot. Hazard: the predictor produces an out-of-workspace pose; robot moves unexpectedly. Mitigation: a **workspace monitor** (a geometric envelope check) between predictor and controller; a **confidence-threshold reject** that falls back to a manual mode.
- A **learned motion planner** that selects a trajectory. Hazard: the planner emits a trajectory that violates the cell's clearance envelope. Mitigation: a **collision checker** between planner and controller, independent of the ML path; a **trajectory filter** that enforces joint-speed / jerk limits.
- A **perception model** (object detection / segmentation) used for part localisation. Hazard: the perception model misses a part / misidentifies a part / misses a human presence. Mitigation: for human presence, do **not** rely on the ML model — use a **safety-rated laser scanner** (SRP/CS); for part localisation, add a **confidence-threshold** reject and a **manual override**.

The pattern is: **ML functions are not safety-related control system (SRP/CS) components by default; they are supervised by independent SRP/CS components that are**. This is the usual argument the ML engineer writes to the FS peer. See the "ML not SRP/CS" argument below.

## ISO/TS 15066 and the four collaborative modes

ISO/TS 15066:2016 refines ISO 10218 for **collaborative** operation — human and robot in the same workspace without a cage. Four modes are defined, and only one of them can be active on a given cobot at a given time.

| Mode | How the hazard is reduced | ML-slice |
|---|---|---|
| **Safety-Rated Monitored Stop (SMS)** | Robot stops when a human enters the collaborative workspace; resumes automatically when the human leaves | ML can run during motion; must respect the SMS envelope. ML does **not** detect the human entry; a safety-rated laser scanner or light curtain does |
| **Hand Guiding (HG)** | Operator physically guides the robot using an enabling device + reduced speed | ML motion-planning function must honour HG mode's speed cap and must release control to the operator; ML is suppressed in HG |
| **Speed and Separation Monitoring (SSM)** | Robot slows / stops as a function of operator proximity; separation calculated from a safety-rated perception | ML perception is **not** the separation input (use safety-rated 2D scanner); ML planner must honour the separation-induced speed cap |
| **Power and Force Limiting (PFL)** | Contact with an operator is permitted but bounded by force / pressure thresholds per body region | ML trajectory / motion plan must stay within PFL-compatible joint-torque / TCP-force envelope; monitor (chapter 05) trips on PFL violation |

### The PFL biomechanical table

ISO/TS 15066 Annex A publishes biomechanical pain-threshold values per body region (forehead, upper arm, hand, abdomen, etc.) in both **quasi-static** (clamping) and **transient** (impact) conditions. These tables are **the** unique contribution of ISO/TS 15066 — they're why industrial safety can argue a quantitative PFL contract.

The ML engineer's contribution to a PFL-mode case:

1. Characterise the policy's **worst-case commanded joint-torque** over the operational workspace.
2. Translate joint-torque to **TCP force** via the robot's Jacobian (mod-102 contribution).
3. Argue that **under all commanded torques, the TCP force stays below the ISO/TS 15066 Annex A quasi-static threshold for the applicable body region** (usually the hand or forearm for a cobot).
4. Argue that the **transient** case (an inadvertent impact) is bounded by a **chapter 05 PFL monitor** that trips the robot on force threshold exceedance within the ISO/TS 15066 impact-duration window.
5. Measure the monitor's performance — false-negative rate on a representative impact scenario, trip latency distribution, sensor drift over temperature.

The output is a document section the FS engineer drops into the integrator's ISO 10218-2 clause-5 risk assessment and clause-6 SRP/CS design. The ML contribution is the **upstream policy behaviour** (worst-case torque, workspace envelope) and the **monitor's measured performance**.

## ANSI/RIA R15.06 and ANSI R15.08

**ANSI/RIA R15.06** is the American adoption of ISO 10218 with national deviations. For the ML engineer, the key difference from ISO 10218 is terminology and OSHA-reference alignment, not the structural approach. If the deployment is in the United States, R15.06 is the applicable version; the content is close enough to ISO 10218 that an ML slice written for ISO 10218-2 maps cleanly.

**ANSI R15.08** is a **US-first** standard for industrial mobile robots (IMRs) — mobile robots in an industrial setting (warehouses, factories) that do navigation. It is published in parts (-1 manufacturer, -2 user, with later parts for integration), and it is the applicable standard for an AMR arm in the US market.

The ML engineer's contribution to a mobile-robot case is different from the arm case:

- **Nav stack behaviour.** The AMR's nav stack (ROS 2 Nav2, a vendor nav, or custom) must not drive the robot into a human. Safety-rated 2D laser scanners enforce the obstacle-avoidance envelope at the **SRP/CS** layer; the ML path can augment (semantic understanding of the scene) but not replace.
- **Localisation uncertainty.** The ML / probabilistic-localisation stack produces a pose with uncertainty. The safety case cites a maximum tolerated localisation error; when the stack reports uncertainty exceeding that, the robot slows / stops.
- **OOD behaviour.** The AMR must behave safely when the environment is out-of-distribution (unusual lighting, a construction barrier, a spilled liquid). The safety case cites the OOD-detection mechanism and the safe-state transition.

**ISO 3691-4** is the European equivalent for driverless industrial trucks; a cross-market AMR deployment usually maps the safety case across R15.08 and 3691-4 because the two are structurally aligned but cite different type-C machine safety standards.

## The "ML is not SRP/CS" argument

The dominant pattern in an industrial robot safety case for an ML-augmented cell is to argue that **the ML path is not a safety-related part of the control system (SRP/CS)**. If that argument holds, the ML path is a **quality-managed** (QM) function — it must work, but it does not carry a PL rating.

The argument has three required structural elements:

1. **Independence.** There is a safety function that is independent of the ML path and is itself SRP/CS. For a caged cell: safety-rated light curtains + safety PLC + Cat-0/Cat-1 contactor on the drive power. For a cobot: the safety-rated force/torque monitor + speed-limit monitor on the controller.
2. **Diagnostic coverage.** The independent safety function detects a sufficient fraction of dangerous failures.
3. **Exposure.** The ML path's failure does not itself cause a hazard that the independent safety function cannot prevent. "The ML grasp pose predictor emits a bad pose, the robot moves 30 mm in a wrong direction, the light curtain is unbroken, the servo torque is within envelope, nothing happens" — the hazard is not realised.

If any of those three fails, the ML path **is** SRP/CS and must be designed as such — Cat-3 / Cat-4 architecture, PL-rated, redundant channels with comparison. Robotics-ML engineers routinely encounter this in **collaborative** PFL applications, where the ML planner commands joint torques directly and there is no independent monitor; in that case the FS peer will reject the "ML is not SRP/CS" argument and demand either (a) a redundant PFL monitor (chapter 05) or (b) a redesign that puts the ML behind a safe joint-torque filter.

## The ML-slice contribution — template

The ML engineer's deliverable is a document section titled something like "ML Function Characterisation" or "Safety Argument Contribution — ML Stack" that the FS peer drops into the integrator's safety case. A minimum template:

1. **ML function inventory.** Each ML model and ML-driven function used in the cell. Inputs, outputs, model class, training dataset, inference runtime, deployment target.
2. **Classification per function.** For each, state SRP/CS or QM, and cite the "ML is not SRP/CS" argument or the redundant SRP/CS architecture.
3. **Operational envelope.** The in-distribution envelope — workspace, speed cap, payload, part geometry, lighting, operator proximity. Cite the transfer-eval contract from mod-105.
4. **Out-of-distribution behaviour.** What happens at the envelope boundary — the OOD-detection mechanism (uncertainty, confidence, reconstruction error), the fallback (manual, stop, slow), and the measured false-positive / false-negative rate.
5. **Inference latency contract.** The p50 / p95 / p99.9 / max distribution from chapter 02, measured on the deployed platform (chapter 03) under the deployed RT profile (chapter 04).
6. **Watchdog integration.** The chapter-05 watchdog / monitor architecture, with the specific deadlines and monitor thresholds tied to this cell.
7. **Model-release history.** How the model was validated before release, the change-control process, and the quarterly revalidation cadence (chapter 11 contribution, chapter 13 standard).
8. **Post-deployment monitoring plan.** What will be observed in production (false-positive / false-negative rates, inference-latency drift, watchdog trip counter), and the response procedure.
9. **Adversarial / security considerations.** The subset of NIST AI 100-2 + MITRE ATLAS threats that apply at this deployment surface (chapter 11).

The document is **cited** (every claim has a source) and **versioned** (every change produces a new revision in the configuration-management system). The FS peer does the integration into the full case; the ML engineer delivers the slice.

## Where this chapter meets chapter 05

- Chapter 05's watchdog is the **implementation substrate** of ISO 10218 / ISO/TS 15066 **monitoring functions**.
- The vertical-specific monitor named in chapter 05 maps 1:1 here:
  - PFL monitor → ISO/TS 15066 PFL.
  - SSM monitor → ISO/TS 15066 SSM.
  - SMS monitor → ISO/TS 15066 SMS.
  - Safety-rated laser-scanner envelope → ISO 10218-2 / ISO 13849 safety function.
- The **deadlines** cited in the latency contract (chapter 02) feed the **protective-stop time** cited in ISO 10218-1 and the **minimum separation distance** formula in ISO/TS 15066 (for SSM, which multiplies separation = `v_robot · T_stop + v_human · T_reaction + S_safety`).

## Common bugs

- **"We treated ML as SRP/CS and now the FS engineer wants a PL rating we can't argue."** Most ML stacks cannot defend a PL-d / Cat-3 architecture without an independent monitor channel; the usual fix is to **re-architect** so the ML function is QM behind an SRP/CS monitor, not to try to argue the ML is itself Cat-3.
- **"We treated ML as not SRP/CS and the FS engineer disagrees."** The independence / diagnostic / exposure argument has a gap — most commonly the exposure one. Fix: either the monitor really does cover the exposure (prove it with a test suite) or the ML is SRP/CS and must be architected accordingly.
- **"PFL biomechanical values from a blog post."** The values must be from **ISO/TS 15066 Annex A**, not a secondary source. The biomechanical thresholds are the only part of the standard where quantitative pain tolerances are published; cite the original table.
- **"The SSM separation formula was coded with a stop-time number from a datasheet."** The stop time in SSM must be **measured** on the installed system (loaded, deployed, representative payloads). Datasheet numbers are nominal; the safety case uses a measured upper bound.
- **"The safety case relies on the ML perception for human detection."** No. Human detection is safety-rated — laser scanner, light curtain, or a dedicated safety-vision product with a safety certification. ML perception is not a substitute.
- **"Our cell is 'collaborative' because we don't have a cage."** Collaborative means ISO/TS 15066 compliance in one of the four modes, not just "absence of a cage". A no-cage cell without 15066 compliance is **non-compliant**, not "collaborative".
- **"We're in the US so we only need R15.06."** If the cell is exported to Europe or sold to a customer with a global standard, ISO 10218 is required. Scope the market up front.
- **"The AMR's nav safety is handled by the ML stack."** No. The safety-rated 2D laser scanner handles it per R15.08 / ISO 3691-4; the ML stack augments.

## Summary

- **ISO 10218-1 / -2** is the industrial-robot machine + system standard; **ISO/TS 15066** refines it for collaborative operation with the four modes (SMS / HG / SSM / PFL) and the biomechanical pain-threshold tables.
- **ANSI/RIA R15.06** is the US adoption; **ANSI R15.08** is the US-first mobile-industrial-robot standard; **ISO 3691-4** is the European mobile equivalent.
- The dominant ML pattern is **"ML is not SRP/CS"** — defend with independence, diagnostic coverage, and exposure. When the argument fails, the ML path is SRP/CS and must be designed as such.
- The ML-slice contribution is a **document section** (function inventory, classification, operational envelope, OOD behaviour, latency contract, watchdog integration, release history, monitoring plan, adversarial considerations) the FS peer drops into the integrator's case.
- Chapter 05's watchdog + monitor architecture **implements** the ISO/TS 15066 PFL / SSM / SMS monitors; latency contracts from chapter 02 feed the ISO 10218 protective-stop time and the ISO/TS 15066 separation formula.
- **Human detection is never the ML stack's responsibility** — safety-rated laser scanner / light curtain owns it.

Chapter 07 opens the humanoid-in-consumer safety case — ISO 13482 — where the ML engineer's slice gets larger because the predicate base of cases is sparser and the hazard surface is less bounded.
