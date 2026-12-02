# Vertical Boundaries and the Locomotion / Whole-Body-Control Standard

## Motivation

The seven preceding chapters write the locomotion program at engineer depth. This chapter writes the **standard** — the versioned organisational artefact that pins the decisions the engineer has to defend at design review, at deployment review, and at quarterly review — and the **vertical boundaries** to the two surfaces this module explicitly does not own: mod-111 for humanoid-in-public safety (ISO 13482, operator supervision, deployment envelope), and the future `robotics-hardware-engineer` track for actuator / series-elastic-actuator / torque-control bringup.

The chapter closes the module. After this the reader is expected to defend a per-platform locomotion stack at a design review, interface it with the mod-108 / mod-109 upper-body and mod-111 safety organisations, and maintain the standard quarterly.

## Learning objectives

- Author the **locomotion / whole-body-control standard** — a versioned document with per-platform recipe choice, hybrid-architecture choice, benchmark portfolio, reporting template, and the four-axis thresholds.
- Pin the **boundary into mod-111** — what this module hands to mod-111 for the ISO 13482 safety case and what mod-111 returns.
- Pin the **boundary into the hardware peer track** — what actuator / SEA / torque-control bringup responsibilities are not this engineer's.
- Author the **quarterly review cadence** — how the standard is maintained as hardware and policies change.

## Vertical boundary 1 — into mod-111 (deployment and safety engineering)

### What mod-111 owns that this module does not

Mod-111 writes the **deployment and safety engineering** chapter for the track. For the locomotion / whole-body-control platforms this module produces, mod-111 owns:

1. **ISO 13482 (personal-care robots) safety case authoring.** ISO 13482 (2014) is the international standard for personal-care robots — servant, restraint, and mobility-assistance subcategories. A humanoid deployed near non-trained humans in a public space is a personal-care robot; the safety case is required. Mod-111 writes the case authoring; this module provides the **evidence** the case draws on (the chapter 07 reporting standard's disturbance-rejection, stability, and terrain coverage numbers are the technical substrate the ISO 13482 risk analysis consumes).
2. **Operator supervision regimes.** Teleoperation fallback, operator-monitored deployment, remote-stop interface, deadman switches, and the human-factors contract. This module's whole-body controller interfaces with the operator-stop by **halting in a stable pose**; mod-111 writes the interface spec.
3. **Foreseeable-misuse analysis.** The mod-111 safety-case authoring includes "what if the operator commands a motion the policy was not trained for?" — the answer is partly the saturation layer (chapter 04's interface contract), partly the operator-supervision regime, partly the deployment envelope. Mod-111 synthesises; this module provides the saturation layer.
4. **Deployment envelope sign-off.** The deployment envelope — where in the physical world the robot is allowed to operate and under what conditions — is mod-111's sign-off. This module's terrain-diversity axis (chapter 07) is the input to the envelope definition.

### What this module hands to mod-111

The **hand-off artefact** is a chapter-07-templated one-page report per policy, plus:

- The policy's **terrain envelope** (per chapter 07's axis 4) as the certified operating region.
- The policy's **disturbance-rejection spectrum** as evidence for the impulse-class the operator-safe deployment can tolerate.
- The policy's **stability margins** at the 5th-percentile tail as evidence for the near-fall behaviour.
- The policy's **saturation behaviour** — what happens when the upper-body policy commands something the whole-body controller cannot carry — as a foreseeable-misuse artefact.
- The policy's **failure modes** (the common-bugs sections across chapters 02–07) as a known-failure catalogue.

### What mod-111 returns

Mod-111 returns:

- The **deployment envelope sign-off** — the specific physical spaces and conditions the policy is approved for.
- The **operator-interface specification** — the stop-behaviour, the teleoperation fallback, the remote-stop latency budget.
- The **incident-response contract** — what the policy does when a safety event is detected.

## Vertical boundary 2 — into the future `robotics-hardware-engineer` track

### What the hardware peer owns

The `robotics-hardware-engineer` track (planned; not yet written) owns:

1. **Actuator selection and specification.** Choice between SEA, QDD (quasi-direct-drive), harmonic-drive, cycloidal-drive, hydraulic — per platform, per joint. Thermal envelope. Reflected-inertia characterisation. Gearbox backlash. Encoder resolution.
2. **Series-elastic-actuator mechanical co-design.** The spring stiffness, the serial-to-parallel compliance split, the compliance identification. Load cells and torque measurement integration.
3. **Torque-control bringup.** Low-level torque control loop on the actuator-driver board — current loop → torque loop → joint loop. Gain tuning. Thermal rolloff. Current limiting.
4. **Identification data acquisition.** The chirp / sine-wave / random-pulse datasets that feed mod-105's actuator-identification pipeline.
5. **Mechanical safety.** Mechanical end-stops, over-travel protection, over-current protection, emergency-stop wiring.

### What this module hands to the hardware peer

- The **actuator envelope the policy relies on** — the torque / velocity / position ranges and the latency budget the policy's training assumed.
- The **identification-data request** — the chirp / sine / random pulse sweeps mod-105's identification needs, specified per joint.
- The **thermal duty cycle** — the continuous-operation torque demand per joint the policy generates, as a request to the hardware peer for a thermal budget.

### What the hardware peer returns

- The **certified actuator model** — a validated per-joint motor model that goes into the Isaac Lab / MuJoCo / Isaac Sim training substrate.
- The **thermal envelope** — the continuous-operation torque limit per joint under representative duty cycle.
- The **latency and jitter budget** — the measured observation latency, command latency, and jitter on the deployed platform.

## The locomotion / whole-body-control standard

### What the standard is

A versioned document — typically `docs/standards/locomotion-standard.md` in the organisation's monorepo — that pins:

1. **Per-platform recipe choice.** For each platform in the organisation's fleet, the certified locomotion recipe (chapter 02 / 03 / 04) and the hybrid-architecture choice (chapter 05).
2. **Benchmark portfolio and thresholds.** The primary + cross-check benchmark per platform (chapter 06), and the pass thresholds per task.
3. **Four-axis reporting template.** The chapter 07 template, with per-platform threshold pins (e.g. "for Unitree H1 the CoT at 1 m/s must be < 2.0 to promote").
4. **Interface contracts.** The whole-body controller ↔ upper-body policy contract (chapter 04), the controls-team ↔ ML-team ownership for hybrid architectures (chapter 05), the hand-off to mod-111 (section above).
5. **Known failure modes.** The chapter-wise common-bugs sections collated into a catalogue.
6. **Versioning.** The standard is versioned; each promotion-review decision lives in a dated appendix.

### A sketch of the standard

```markdown
# Locomotion / Whole-Body-Control Standard — v2.1 (2026-Q3)

## Platforms in the fleet
- Unitree Go2            (quadruped)
- Unitree H1 (legs)      (biped)
- Unitree H1 (full)      (full humanoid)
- Berkeley Humanoid      (biped, research)

## Per-platform recipe choice
| Platform         | Base recipe (ch 02/03/04) | Hybrid (ch 05)               | Benchmark primary |
|------------------|---------------------------|------------------------------|---|
| Unitree Go2      | Walk These Ways           | Pure RL (no MPC)             | LocoMuJoCo A1 analog |
| Unitree H1 legs  | Cassie / Berkeley recipe  | Residual over whole-body QP  | LocoMuJoCo + own eval |
| Unitree H1 full  | EWBC                      | Residual over whole-body QP  | HumanoidBench primary |
| Berkeley Humanoid| Berkeley Humanoid         | None (research only)         | LocoMuJoCo |

## Four-axis thresholds (chapter 07 template, platform-specific pins)
- Unitree Go2:  CoT_1m/s < 1.5;  ZMP margin > 5 cm;  survive 15 N·s;  envelope slopes ±15°, steps ≤ 10 cm.
- Unitree H1:   CoT_1m/s < 2.0;  ZMP margin > 2 cm;  CP margin > 5 cm;  survive 10 N·s lateral; envelope slopes ±10°, steps ≤ 8 cm.

## Interface contracts
- Whole-body ↔ upper-body: chapter 04 sec X; interpolation = linear; saturation = X; failure handover = Y.
- Controls-team ↔ ML-team: chapter 05 sec X; residual norm cap = 30% nominal torque.
- To mod-111: chapter 07 report + envelope + impulse spectrum + saturation spec.

## Known failure modes
(collated from chapters 02–07's common-bugs sections; each entry has a reproduction-recipe pointer)

## Quarterly review cadence
- Re-run the benchmark portfolio at Q + 1.
- Re-evaluate any policy whose training substrate (Isaac Lab version, MuJoCo version) has advanced.
- Rerun identification on any actuator whose maintenance event re-fit gains.
- Update per-platform threshold pins when the fleet mix changes.
```

### Who defends the standard

- The **staff robotics-ML engineer** is the author and the single point of accountability.
- The **controls team** co-signs the hybrid-architecture section.
- **Mod-111** signs the deployment-envelope and safety-case hand-off section.
- The **hardware peer** signs the actuator-envelope and identification section.

Co-signatures are not optional — the standard is the artefact that defends the engineer's decisions when something fails in production.

## The quarterly review

The standard is reviewed quarterly. The review includes:

1. **Re-run the benchmark portfolio** on every deployed policy against the current frozen benchmark versions. Drift beyond the chapter-07 CI is a flag.
2. **Re-run the four-axis report** on every deployed policy. Drift is a flag.
3. **Audit the identification data.** If any actuator has been re-tuned, repaired, or replaced, the identification data is re-fit and the sim model updated.
4. **Rerun the sim-to-sim gap** between training substrate and benchmark substrate. Advancing simulator versions sometimes shift the gap.
5. **Review new published recipes.** If a 2026-Q4 paper publishes a Cassie / Berkeley Humanoid / EWBC successor with a credible improvement, the standard's per-platform choice is reviewed.

## Common bugs in the standard itself

- **"The standard was written once and never updated."** The field moves; the standard rots in ~6 months without quarterly review.
- **"The standard is a single engineer's document."** Without co-signature from controls / mod-111 / hardware, the standard does not defend the engineer at an incident review.
- **"Per-platform thresholds are not pinned."** The thresholds generalised in chapter 07 are organisation-level; platform-specific pins must be in the standard.
- **"Known-failure catalogue is missing."** The catalogue is how new engineers learn the module without re-living every bug. Collate it.
- **"No version numbers."** Standards are versioned documents. Each promotion-review decision cites the version.

## Summary

- The module culminates in the **locomotion / whole-body-control standard** — a versioned, co-signed document pinning per-platform recipe choice, hybrid-architecture choice, benchmark portfolio, four-axis thresholds, interface contracts, and known failure modes.
- **Vertical boundary to mod-111** — ISO 13482, operator supervision, deployment envelope sign-off, foreseeable-misuse analysis. This module provides evidence (the chapter 07 report); mod-111 authors the safety case.
- **Vertical boundary to the future `robotics-hardware-engineer` track** — actuator / SEA / torque-control bringup, identification-data acquisition, mechanical safety. This module specifies the actuator envelope it depends on; the hardware peer returns the certified actuator model.
- **Quarterly review** keeps the standard from rotting. Re-run the benchmark portfolio, re-run the four-axis report, re-audit identification data, re-check the sim-to-sim gap, review new published recipes.
- The **staff engineer owns** the standard, with co-signatures from controls (hybrid architecture), mod-111 (safety case), and the hardware peer (actuator envelope).

With chapter 08 the module is complete. The reader can pick a locomotion recipe per platform, compose with classical MPC where the controls audience requires it, defend the choice with the chapter 06 benchmark portfolio and the chapter 07 reporting standard, and interface with mod-111 for deployment and the hardware peer for actuator bringup. The exercises in `exercises/` are the hands-on half of the module; the solutions live in the paired solutions repo.
