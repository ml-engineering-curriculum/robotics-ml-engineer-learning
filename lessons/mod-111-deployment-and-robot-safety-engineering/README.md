# mod-111-deployment-and-robot-safety-engineering: Deployment to Robot Hardware and the Robot Safety Case

**Estimated effort:** 16 hours

## What this module does

Mod-101–mod-110 build the portfolio: perception, control, sim-to-real, imitation learning, reinforcement learning, VLAs, manipulation, locomotion. Every one of those modules produces a **policy or model that runs in sim or on a lab tabletop**. This module is where those policies meet the real-robot deployment surface — the ONNX / TensorRT / Triton / torch.export runtime stack, the NVIDIA Jetson Orin / Thor and DRIVE Thor / Orin reference platforms, the ROS 2 real-time patterns, the watchdog + emergency-stop + fail-safe architecture, and the per-vertical safety case (industrial / mobile / humanoid-in-public / low-speed AV / AV / surgical) that a functional-safety practitioner and a regulatory-affairs lead can consume.

The robotics-ML engineer at staff altitude does **not** own the certification program. ISO 10218 safety-case authoring, IEC 61508 SIL assessment, FDA 510(k) submission writing, and EU Machinery Regulation conformity-assessment management belong to the functional-safety-practitioner and regulatory-affairs leadership tracks (linked out in [`PREREQUISITES.md`](../../PREREQUISITES.md)). This module authors **the ML-engineering slice** of those cases — the slice the FS / RA lead ingests, not the whole case.

The module ships six deliverables the organisation adopts:

1. The **deployment and safety program** — the per-vertical decision rubric mapping (platform, vertical, operating envelope) to inference runtime + compute platform + ROS 2 RT profile + watchdog + applicable standards.
2. The **control-loop-safe inference recipe** — ONNX Runtime, TensorRT, Triton Inference Server, torch.export + AOTInductor on Jetson Orin / Thor and DRIVE Thor / Orin, with the latency + determinism budget defended per policy / VLA target.
3. The **ROS 2 real-time pattern library** — PREEMPT_RT kernel, realtime QoS profiles, isolated CPUs, lock-free IPC, deterministic scheduling — composed with the watchdog + emergency-stop + fail-safe architecture every production robot runs behind.
4. The **per-vertical safety-case slice** — the ML-engineering evidence a FS / RA lead consumes for ISO 10218-1/2 + ISO/TS 15066 + ANSI/RIA R15.06 + ANSI R15.08 (industrial + mobile), ISO 13482 (personal-care / humanoid-in-consumer), ISO 22737 + ISO 21448 + ISO 26262 (low-speed AV + AV), FDA Robotically-Assisted Surgical Devices guidance (surgical), IEC 61508 + IEC 62443 (programmable-safety + industrial-network security), and EU Machinery Regulation 2023/1230 + EU AI Act Annex III (EU umbrella).
5. The **safety-case packaging** — risk register, fault-tree analysis, hazard analysis, residual-risk statement, model card, runbook — grounded in NIST AI RMF, NIST AI 100-2 (adversarial-ML taxonomy), and MITRE ATLAS.
6. The **MLPerf Inference benchmark plug-in** — Edge + Datacenter divisions as the cross-vendor comparison used to defend the compute choice; the coordination boundary to `ai-infra-performance` (peer, level 30) for deep kernel-authoring beyond working depth.

The staff-level deliverable the module culminates in is **the deployment and robot-safety-engineering standard**, authored in chapter 13 alongside the vertical-boundary citations, defended at design review, versioned, and reviewed quarterly as the hardware fleet, the policy portfolio, and the regulatory surface change.

## Learning objectives

- Ship control-loop-safe inference — **ONNX Runtime**, **TensorRT**, **Triton Inference Server**, **torch.export + AOTInductor** — on **NVIDIA Jetson Orin / Thor** and **NVIDIA DRIVE Thor / Orin** reference platforms; defend the latency + determinism budget against each policy / VLA target.
- Ship ROS 2 real-time patterns — **PREEMPT_RT** kernel, **realtime QoS profiles**, **isolated CPUs**, **lock-free communication**, **deterministic scheduling** — and author the **watchdog + emergency-stop + fail-safe architecture** every production robot runs behind.
- Author the robot safety case per vertical — **ISO 10218-1/2** + **ISO/TS 15066** + **ANSI/RIA R15.06** + **ANSI R15.08** for industrial + mobile robots, **ISO 13482** for personal-care / humanoid-in-consumer settings, **IEC 61508** + **IEC 62443** for programmable-safety and industrial-network security, **EU Machinery Regulation 2023/1230** + **EU AI Act Annex III** safety-component obligations, **ISO 22737** + **ISO 21448** + **ISO 26262** for low-speed AV + AV, **FDA Robotically-Assisted Surgical Devices** guidance for surgical robots — authored at the ML-engineering slice a FS / RA lead can consume.
- Package the safety case — **risk register**, **fault-tree analysis**, **hazard analysis**, **residual-risk statement**, **model card**, **runbook** — grounded in **NIST AI RMF** + the adversarial-ML taxonomies (**NIST AI 100-2**, **MITRE ATLAS**).
- Benchmark against **MLPerf Inference** (Edge + Datacenter) for cross-vendor comparison; coordinate with [`ai-infra-performance`](../../../ai-infra-performance-learning) (peer, level 30) on deep kernel-authoring beyond working depth.
- Cite the boundary to functional-safety-practitioner leadership (full ISO 10218 / IEC 61508 safety-case authoring) and to regulatory-affairs leadership (FDA 510(k) / PMA submission, EU-Machinery conformity assessment) — this role authors the ML-engineering slice, not the certification program.

## Lecture chapters

1. [01 — The deployment and safety program and the per-vertical decision rubric](01-deployment-and-safety-program-and-rubric.md)
2. [02 — Control-loop-safe inference — ONNX Runtime, TensorRT, Triton, torch.export + AOTInductor](02-control-loop-safe-inference-runtimes.md)
3. [03 — NVIDIA Jetson Orin / Thor and DRIVE Thor / Orin reference platforms](03-jetson-and-drive-reference-platforms.md)
4. [04 — ROS 2 real-time patterns — PREEMPT_RT, QoS, isolated CPUs, lock-free IPC](04-ros2-realtime-patterns.md)
5. [05 — Watchdog, emergency-stop, and fail-safe architecture](05-watchdog-estop-failsafe-architecture.md)
6. [06 — Industrial + mobile safety case — ISO 10218, ISO/TS 15066, ANSI/RIA R15.06, ANSI R15.08](06-industrial-and-mobile-safety-case.md)
7. [07 — Humanoid-in-consumer safety case — ISO 13482](07-humanoid-in-consumer-safety-case.md)
8. [08 — Low-speed AV and AV safety case — ISO 22737, ISO 21448 SOTIF, ISO 26262](08-low-speed-av-and-av-safety-case.md)
9. [09 — Surgical robot safety case — FDA Robotically-Assisted Surgical Devices guidance](09-surgical-robot-fda-rasd-safety-case.md)
10. [10 — Programmable safety and the EU umbrella — IEC 61508, IEC 62443, EU Machinery Regulation 2023/1230, EU AI Act Annex III](10-programmable-safety-and-eu-umbrella.md)
11. [11 — Packaging the safety case — NIST AI RMF, NIST AI 100-2, MITRE ATLAS](11-packaging-the-safety-case.md)
12. [12 — MLPerf Inference benchmarking and the performance boundary](12-mlperf-inference-and-performance-boundary.md)
13. [13 — Vertical boundaries and the deployment / safety standard](13-vertical-boundaries-and-standard.md)

## Exercises

1. [exercise-01 — TensorRT + torch.export policy deploy on Jetson](exercises/exercise-01-tensorrt-torch-export-policy-deploy-on-jetson.md)
2. [exercise-02 — ROS 2 realtime and PREEMPT_RT recipe](exercises/exercise-02-ros2-realtime-and-preempt-rt-recipe.md)
3. [exercise-03 — Watchdog, E-stop, and fail-safe architecture](exercises/exercise-03-watchdog-estop-failsafe-architecture.md)
4. [exercise-04 — ISO 10218 + ISO/TS 15066 industrial-robot ML-slice](exercises/exercise-04-iso-10218-ts-15066-industrial-robot-safety-slice.md)
5. [exercise-05 — ISO 13482 humanoid-in-consumer ML-slice](exercises/exercise-05-iso-13482-humanoid-in-consumer-safety-slice.md)
6. [exercise-06 — ISO 22737 + ISO 21448 low-speed AV ML-slice](exercises/exercise-06-iso-22737-iso-21448-low-speed-av-safety-slice.md)
7. [exercise-07 — FDA RASD surgical-robot ML-slice](exercises/exercise-07-fda-rasd-surgical-robot-ml-slice.md)
8. [exercise-08 — EU Machinery + AI Act conformity mapping](exercises/exercise-08-eu-machinery-and-ai-act-conformity-mapping.md)

## Prerequisites

- The track-level [`PREREQUISITES.md`](../../PREREQUISITES.md).
- **Mod-101** (role positioning, embodied-AI stack vocabulary) — this module writes the deployment / safety slice the mod-101 rubric previews.
- **Mod-102** (control foundations) — the joint-torque / impedance / task-space loop every inference runtime writes into.
- **Mod-103** (perception + state estimation) — the sensor pipeline that sits upstream of the policy inference.
- **Mod-104** (ROS 2, lifecycle, QoS, executors) — the middleware this module profiles for real-time behaviour.
- **Mod-105** (sim-to-real, DR, transfer-eval contract) — the evidence the safety case cites for distribution-shift robustness.
- **Mod-106** / **mod-107** / **mod-108** / **mod-109** / **mod-110** — the policies and VLAs this module deploys.
- A Linux workstation with a CUDA-capable NVIDIA GPU (≥ 8 GB VRAM) and either an NVIDIA Jetson Orin developer kit **or** a Jetson emulator / JetPack-compatible VM. The Jetson Thor and DRIVE Thor platforms are production targets; the Orin family is the accessible development substrate.
- A Weights & Biases or MLflow project `robotics-ml-mod-111`.

## Structure

- `01-…md` … `13-…md` — lecture chapters.
- `exercises/` — per-exercise prompts (solutions live in the paired [`robotics-ml-engineer-solutions`](../../README.md) repo, generated separately).
- `labs/` — reserved for long-form labs; the integrated deployment + safety case lands in **project-102** and **project-103**, not here.
- `quizzes/` — reserved for knowledge checks; self-assessment lives inside the exercises here.
- [`resources.md`](resources.md) — primary references per chapter.

## What's next

- **Mod-112** — Staff-Scope Program Leadership. Picks up the quarterly-review cadence, hiring / mentoring the ML-slice of a safety organisation, and the roadmap-level framing this module's standard writes.
- **Project-102** — VLA fine-tune and safe deploy. The capstone that composes mod-108's VLA fine-tune with this module's safety-case authoring on a reference humanoid or arm.
- **Project-103** — End-to-end vertical robotics system. The portfolio-scale capstone that composes IL + RL + VLA + manipulation + locomotion + deployment + safety.
- **Functional-safety-practitioner track** (external). Owns the end-to-end ISO 10218 / IEC 61508 safety case — this module's chapters 06–10 write the ML-engineering slice the FS lead ingests.
- **Regulatory-affairs track** (external). Owns FDA 510(k) / PMA submissions and EU Machinery conformity assessment — this module's chapters 09–10 write the ML-engineering slice the RA lead ingests.
- **`ai-infra-performance` peer** (level 30). Owns deep CUDA-kernel, TensorRT-plugin, and fused-op authoring — chapter 12 writes the hand-off this peer consumes.
- **`ai-infra-security` peer** (level 35). Owns deep ML-security engineering at platform scale (model-extraction defence at the edge, telemetry integrity, MLSecOps on a fleet) — chapter 11 writes the hand-off this peer consumes.
