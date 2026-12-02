# Vertical Breadth and Regulatory Shape

## Motivation

The same nine-layer stack (chapter 02) ships into very different products: a humanoid in a home, a self-driving taxi, a surgical system in an operating theatre, an industrial cobot on a factory floor, an AMR in a warehouse, a sprayer in a field, a quadrotor on a construction site. The *stack vocabulary* is constant. What is not constant is the **regulatory shape**: which standards and regulators bind the deployment, which failure modes cost somebody their life, which failure modes cost the company its market access. A policy that is deployable in a warehouse is not deployable in an OR without an entirely different evidence package.

This chapter maps the vertical breadth the role is hired across and names the regulatory anchors that materially bend the engineering per vertical. Mod-111 is where this role authors the ML-engineering slice of the actual safety case; this chapter sets the breadth so the engineer walks into a job interview or a product-planning meeting with the right prior.

A standing warning before the map: **regulations change.** Cite the standard and consult the current version before writing anything binding. Where a date or version is load-bearing in this chapter, verify it against the issuing body's current page.

## The eight vertical families

The role is hired across (at minimum) eight vertical families. The companies named below are **examples, not an exhaustive list**, and the regulatory anchors are **families, not substitutes for the actual safety-case work** in mod-111.

### 1. Humanoid robotics

- **Examples.** Figure, Apptronik (Apollo), Agility Robotics (Digit), Tesla Optimus, 1X, NEURA Robotics, Persona AI, Boston Dynamics (Atlas), Unitree (H1, G1).
- **Engineering shape.** Bipedal locomotion, whole-body control (mod-110), bimanual manipulation (mod-109), VLA policies (mod-108), teleoperation data programs (mod-106) at scale, humanoid foundation-model training (NVIDIA GR00T), hard real-time locomotion control under contact.
- **Regulatory anchor families.**
  - **ISO 13482** — safety of personal-care robots. The standard explicitly covers mobile servant, physical-assistant, and person-carrier types; a humanoid-in-home is the archetype. [Verify scope against the current version of ISO 13482.]
  - **EU Machinery Regulation 2023/1230** — replaces the Machinery Directive 2006/42/EC in the EU; general machinery safety under the New Legislative Framework, with specific obligations on machinery incorporating AI systems. [Verify the current enforcement date and the Annex structure.]
  - **EU AI Act** — AI systems used as safety components of products covered by Union harmonisation legislation (which includes the Machinery Regulation) are generally classified high-risk under Annex III-adjacent provisions. [Verify the applicable Annex and the exact classification rule; the Act was published in the Official Journal and has a staggered applicability timeline.]
  - **IEC 61508 / ISO 13849** — functional-safety generics the controller and safety layer are evaluated against.
  - **Collaborative-ops (ISO/TS 15066)** — speed and force limits for human-interaction cases.
- **What bends the engineering.** Fall-detection and fall-arrest, biomechanical force limits on human contact, hands-free teleoperation and fall-back, power-off safe-state, visible E-stop requirements, worst-case lithium-battery containment. The ML evidence the role authors is in-distribution evaluation + distribution-shift monitoring + residual-risk arguments that the locomotion and manipulation policies cannot produce the forces / velocities / postures that ISO 13482 prohibits.

### 2. Robot foundation-model labs

- **Examples.** Physical Intelligence (π₀, π-0.5), Skild AI, NVIDIA Isaac GR00T N1 (and the Isaac Lab ecosystem), Scaled Foundations, Google DeepMind (RT-X, RT-2, Gemini Robotics), Toyota Research Institute.
- **Engineering shape.** Large-scale cross-embodiment training (Open X-Embodiment family), VLA architectures (chapter 02 layer 5, mod-108), pretrained visual-encoder standards (DINOv2, SigLIP, R3M, VIP, Voltron, MVP), flow-matching and diffusion-policy heads, massively-parallel RL (Isaac Lab, MuJoCo MJX), teleoperation at fleet scale.
- **Regulatory anchor families.** Model-release-level obligations are evolving; the deployment-vertical obligations (below) still apply when the foundation model is fielded in a product. Data-provenance, licensing, and model-card obligations are becoming load-bearing.
- **What bends the engineering.** The engineering centre-of-gravity is on **training, evaluation, and release** rather than on-robot deployment; mod-108 goes deep. Vertical-specific deployment is typically done through partner integrators; the role defers the deployment-side safety case to the integrator unless the lab also ships a robot.

### 3. Mobile manipulation

- **Examples.** Hello Robot (Stretch), Covariant (warehouse pick), Dexterity.
- **Engineering shape.** Base pose in `SE(2)` or `SE(3)` + arm in joint space, Nav2 for the base, MoveIt 2 for the arm, perception stack for in-the-wild objects, IL / RL policies conditioned on scene representation.
- **Regulatory anchor families.** Depends on the deployment:
  - In an industrial setting: **ANSI R15.06 / ISO 10218-1/-2** (industrial robots), **ISO/TS 15066** (collaborative ops), **ANSI R15.08** (industrial mobile robots).
  - In a home / consumer setting: ISO 13482 / EU Machinery / EU AI Act (same as humanoid).
- **What bends the engineering.** Workspace envelopes are variable (the robot is moving); the perception stack has to carry unknown-object handling; the safety layer needs collision / proximity sensing (laser scanners, depth cameras in the safety loop) in addition to force / torque at the wrist.

### 4. Autonomous vehicles

- **Examples.** Waymo, Zoox, Aurora, Nuro.
- **Engineering shape.** `SE(2)` planning + time, multi-agent prediction and interaction, LiDAR + camera + radar fusion, `preempt_rt` compute stack (typically on NVIDIA DRIVE or equivalent), fleet operations at city scale, remote-assistance / remote-operation pattern.
- **Regulatory anchor families.**
  - **ISO 26262** — functional safety for road vehicles (electrical / electronic systems); the ASIL-decomposition framework the perception + planning stack is argued against.
  - **ISO 21448 (SOTIF)** — Safety Of The Intended Functionality, the standard that scopes "hazardous behaviour without a system fault" — the exact regime ML policies live in.
  - **ISO 22737** — low-speed automated driving systems (LSADSs) for predefined routes, the standard that most low-speed-AV products reference.
  - **UNECE WP.29** regulations (R155 cybersecurity management, R156 software updates, plus the AD-specific regulations). [Verify which R# apply to the target vehicle class and region.]
  - **US NHTSA** — federal vehicle-safety authority; FMVSS self-certification regime for driving automation in the US.
- **What bends the engineering.** Tail-risk evaluation at long-tail miles, real-world-performance evidence (crash and near-miss rates benchmarked against human driving), remote-assist / remote-operation safety case, over-the-air update discipline, data-recorder obligations.

### 5. Surgical robotics

- **Examples.** Intuitive Surgical (da Vinci), Medtronic (Hugo RAS), CMR Surgical (Versius).
- **Engineering shape.** Teleoperation + master-slave control with high-rigidity, remote-centre-of-motion kinematic constraints, high-fidelity force reflection, strict sterilisation and single-use-instrument constraints, video pipelines bound by surgeon latency tolerance.
- **Regulatory anchor families.**
  - **FDA Robotically Assisted Surgical Devices (RASD)** guidance and the general **510(k) / PMA** pathway depending on predicate status.
  - **FDA Pre-Cert / predetermined change control plans (PCCP)** for AI/ML-enabled device modifications. [Verify current FDA guidance on AI/ML device software; this area is active.]
  - **IEC 60601 series** — general safety of medical electrical equipment and the particular standards.
  - **ISO 13485** — medical-device quality management.
  - **EU Medical Device Regulation 2017/745 (MDR)** for European placement.
- **What bends the engineering.** Every failure is a patient-safety failure; "model updated in the cloud and pushed to the robot" is not acceptable without a PCCP in the submission; logging and traceability are first-class engineering obligations; the role authors ML-engineering evidence into a submission authored by a regulatory-affairs peer (out-of-scope leadership).

### 6. Industrial automation

- **Examples.** ABB, KUKA, FANUC, Yaskawa, Stäubli; collaborative-robot vendors (Universal Robots, Techman).
- **Engineering shape.** Serial manipulators with well-characterised DH / URDF, repeatable high-throughput cells, vision-guided pick / place, force-controlled assembly, rolling introduction of learned policies alongside classical motion planning.
- **Regulatory anchor families.**
  - **ISO 10218-1 / ISO 10218-2** — safety requirements for industrial robots (robot and integration respectively). ISO 10218 was substantially revised; verify the current edition and the transition timeline.
  - **ISO/TS 15066** — collaborative robot operations; the quantitative biomechanical limits for human-robot contact.
  - **ANSI R15.06** — the US adoption of ISO 10218.
  - **IEC 61508 / ISO 13849** — functional-safety PL / SIL arguments for the safety-layer logic.
  - **CE** under the EU Machinery Regulation / Machinery Directive (depending on transition state).
- **What bends the engineering.** Protective-stop / safeguarded-stop semantics defined by the standard; speed-and-separation monitoring vs. power-and-force limiting as the two ISO/TS 15066 operational modes; rated performance on safety functions evaluated against ISO 13849 performance levels.

### 7. Warehouse robotics

- **Examples.** Amazon Robotics, Symbotic, Covariant (overlap with mobile manipulation), AutoStore.
- **Engineering shape.** Autonomous mobile robots (AMRs) at fleet scale, pick / place with tight cycle times, sortation, large-scale fleet coordination, human-robot coexistence on a warehouse floor.
- **Regulatory anchor families.**
  - **ANSI R15.08** — safety requirements for industrial mobile robots (IMRs); a US-adopted ISO 3691-4 companion. [Verify the current R15.08-1 / R15.08-2 / R15.08-3 scope.]
  - **ISO 3691-4** — driverless industrial trucks and their systems.
  - **ISO 10218 + ISO/TS 15066** where arms interact with humans.
  - **OSHA** general-duty workplace-safety obligations in the US; **Machinery Regulation** obligations in the EU.
- **What bends the engineering.** Fleet-level coordination (traffic management, deadlock avoidance), proximity / safety-scanner integration into the safety layer, human-presence detection, floor-marking / zoning compliance.

### 8. Agricultural / construction / aerial / defense

- **Examples.** Blue River Technology (See-and-Spray), John Deere autonomy, Carbon Robotics, Monarch Tractor; Built Robotics, SafeAI (construction autonomy); Skydio (aerial); Shield AI, Anduril (defense).
- **Engineering shape.** Outdoor operation with poor GNSS / lighting / weather, long-duration autonomy, large-area coverage planning, aerial / ground / amphibious platforms.
- **Regulatory anchor families.**
  - **FAA Part 107** — small unmanned aircraft systems operations in US civil airspace; **EASA** rules in Europe; variable BVLOS / night-ops waivers.
  - **DoD** — for defense deployments, acquisition-specific requirements (DoD 5000-series), export controls (ITAR / EAR), and the DoD AI Ethical Principles / Responsible AI framework.
  - **EPA / state pesticide regulation** for agricultural applicators.
  - **OSHA** for construction sites.
  - **UN Convention on Certain Conventional Weapons (CCW)** / Group of Governmental Experts (GGE) work on autonomous weapons — the ethical and policy frame for lethal autonomy, independent of any national procurement rule.
- **What bends the engineering.** Environmental robustness (dust, mud, water, temperature extremes), long-duration autonomy and energy management, communications-denied operation, the ethical-and-policy frame on lethal autonomy (which sits above the engineer and is a career-level decision the engineer should make with their eyes open).

## What stays constant across verticals

The constants are what this role is paid to have internalised:

- **The nine-layer stack** (chapter 02) — every vertical has sensors, state estimation, perception, planner, policy, controller, safety layer, deployment surface, fleet-ops. The boxes are the same.
- **The classical vocabulary** (chapter 03) — `SE(3)`, twists, Jacobians, IK, trajectory continuity apply in all eight verticals.
- **The sim-to-real program** (mod-105) — every vertical uses simulators and has to argue transfer.
- **The IL / RL / VLA toolbox** (mod-106 / 107 / 108) — the methods are shared; the domain data differs.
- **The release / canary / rollback contract** (mod-112) — every vertical ships a fleet and runs canaries; only the acceptance criteria vary.

## What bends per vertical

The differentiators are what the engineer learns per vertical:

- **The safety-case artefacts** — ISO 10218 PL/SIL vs. FDA submission vs. ISO 22737 operational-design-domain argument are very different documents.
- **The quantitative safety limits** — ISO/TS 15066 biomechanical thresholds vs. ISO 26262 ASIL-decomposition arguments vs. IEC 60601 leakage / isolation vs. FAA operating limits.
- **The cost of a failure** — a humanoid dropping a plate, an AV hitting a pedestrian, a surgical robot slipping, an industrial arm failing a safety-rated-stop, and a quadrotor falling out of the sky are not the same event. The acceptable false-positive / false-negative rates on the safety monitor vary by orders of magnitude.
- **The data regime** — teleoperation is the norm in humanoid / surgical; demonstration is the norm in industrial pick; fleet logs are the norm in AV / warehouse. Mod-106 goes deep.
- **The on-board compute budget** — Jetson Orin / Thor for humanoid; NVIDIA DRIVE for AV; embedded SoC + external GPU for warehouse / industrial; constrained SWaP for aerial / defense.
- **The release cadence** — AVs and medical devices have formal PCCP-style update regimes; industrial and warehouse are closer to classical SaaS cadences; humanoid is still finding its feet.

## How this chapter maps to mod-111

Mod-111 — *Deployment to Robot Hardware and the Robot Safety Case* — is where the engineer actually authors the per-vertical evidence:

- The **ML-engineering slice** of ISO 10218 + ISO/TS 15066 + ANSI R15.06 / R15.08 for industrial / warehouse / mobile-manipulation deployments.
- The **ML-engineering slice** of ISO 13482 + EU Machinery Regulation + EU AI Act for humanoid / personal-care deployments.
- The **ML-engineering slice** of ISO 26262 + ISO 21448 + ISO 22737 for AV.
- The **ML-engineering slice** of FDA RASD guidance + IEC 60601 + ISO 13485 + MDR for surgical.
- The **operational-safety** / **cyber** anchors (IEC 62443, UNECE R155/R156, etc.) that cross verticals.

This chapter (101-04) is the breadth map; mod-111 is the depth per vertical. The engineer should be able to answer "**which standards apply, and at what engineering altitude do I touch each one?**" at the end of this chapter; mod-111 teaches the actual authorship.

## A reading note on regulations

Three habits the engineer should cultivate from day one on this track:

1. **Cite the standard by number and edition.** "ISO 10218" is three different documents across three decades; version matters.
2. **Read the primary source, not a summary.** ISO documents are not free, which is a real obstacle; the engineer's employer should subscribe through ANSI, BSI, or an equivalent. EU regulations are free on EUR-Lex. FDA guidance is free on the FDA site. Verify.
3. **Treat regulatory-affairs peers as peers, not adversaries.** The role authors evidence into a program a regulatory-affairs / FS-practitioner peer leads; the collaboration is what gets the product out the door.

## Summary

- The role is hired across at least eight vertical families — humanoid, robot-FM labs, mobile manipulation, AV, surgical, industrial, warehouse, and ag / construction / aerial / defense. The stack and the classical vocabulary are the same; the regulatory shape is not.
- Each vertical has an **anchor family** of standards: ISO 10218 + ISO/TS 15066 + ANSI R15.06 / R15.08 (industrial / warehouse / mobile), ISO 13482 + EU Machinery + EU AI Act (humanoid / personal-care), ISO 26262 + ISO 21448 + ISO 22737 (AV), FDA RASD + IEC 60601 + ISO 13485 + MDR (surgical), FAA Part 107 / DoD policy (aerial / defense).
- The **ML-engineering slice** of the safety case is what this role authors (mod-111); the program leadership belongs to a regulatory-affairs / FS-practitioner peer and is out-of-scope here.
- **Cite the standard by number and edition** and verify against the primary source — this chapter's map is a breadth-prior, not a safety case.

Chapter 05 — the paper-reading cadence — closes the module and hands off to mod-112 for the ongoing staff-altitude program leadership.
