# NVIDIA Jetson Orin / Thor and DRIVE Thor / Orin Reference Platforms

## Motivation

Chapter 02 wrote the inference runtime. This chapter writes the **compute platform** that runtime lives on. The robotics-ML engineer does not pick a platform in the abstract — they pick a **module** (Jetson Orin NX 16 GB, Jetson AGX Orin 64 GB, Jetson AGX Thor), a **carrier board** (the developer kit or a custom PCB), a **power envelope** (15 W / 30 W / 50 W / 75 W), and either accept or exclude each of the module's accelerators (GPU, DLA, PVA, NVENC / NVDEC, VIC). Each decision shapes the ROS 2 node graph, the inference-engine build, the thermal budget, the enclosure design, and — critically — the safety case.

The second platform axis is DRIVE. **NVIDIA DRIVE Orin** and **DRIVE Thor** are automotive platforms built from the same SoC families as the corresponding Jetsons, but with a different **safety architecture**: an ASIL-D-rated **safety MCU** (Aurix TC4x on DRIVE Thor), hardware memory ECC, lockstep CPU clusters, and a validated driver / BSP stack that supports an ISO 26262 safety case. A Jetson is **not** ASIL-rated. If the vertical requires ASIL (low-speed AV / AV, chapter 08), the platform is DRIVE, not Jetson. The two platforms share tooling (CUDA, TensorRT, Triton, the ROS 2 Isaac packages) but the safety claim is fundamentally different.

## Learning objectives

- Name the **Jetson Orin module family** (Nano / NX / AGX) and the **Jetson AGX Thor** generation, with the per-module GPU / DLA / CPU / memory / power envelope.
- Name the **DRIVE Orin** and **DRIVE Thor** platforms and state **why** they are the correct choice for ASIL-rated verticals and Jetson is not.
- Pick a module for a given deployment from (policy TOPS budget, perception TOPS budget, concurrent-model count, power envelope, ambient-temperature range, enclosure).
- Know the role of the **Deep Learning Accelerator (DLA)** on Jetson Orin / Thor and when to use it versus the iGPU.
- Know what **JetPack** is, which kernel ships in which JetPack version, and when **PREEMPT_RT** is available on the chosen module.
- Know the Jetson **power mode** / `nvpmodel` matrix and its interaction with the thermal envelope.
- Know the platform constraints (unified memory, iGPU, CUDA capability) that distinguish the Jetson programming model from a discrete GPU.

## The Jetson Orin family

The **Jetson Orin** generation is NVIDIA's embedded AI module family built on the Ampere GPU architecture and up to 12 Arm Cortex-A78AE CPU cores. A Jetson Orin module is a System-on-Module (SoM) that plugs into a carrier board (either NVIDIA's developer kit or an OEM / in-house carrier). Published-spec summary (**consult the NVIDIA datasheet for the authoritative figures per SKU**):

| Module | AI compute (sparse INT8, published) | CUDA cores | Tensor cores | CPU | Memory | Power envelope |
|---|---|---|---|---|---|---|
| Jetson Orin Nano (8 GB) | ~ 40 TOPS | Ampere iGPU | Yes | 6-core Cortex-A78AE | 8 GB LPDDR5 | 7 – 15 W |
| Jetson Orin NX (8 / 16 GB) | ~ 70 – 100 TOPS | Ampere iGPU | Yes | 8-core Cortex-A78AE | 8 or 16 GB LPDDR5 | 10 – 25 W |
| Jetson AGX Orin (32 / 64 GB) | ~ 200 – 275 TOPS | Ampere iGPU + 2 DLAs | Yes | 12-core Cortex-A78AE | 32 or 64 GB LPDDR5 | 15 – 60 W |

<!-- needs-research: confirm the per-SKU TOPS and memory bandwidth on the current NVIDIA datasheet; the above are the typical published figures but SKUs evolve. -->

Key points for the robotics-ML engineer:

- **Unified memory.** Jetson modules have a **unified memory** architecture — CPU and GPU share a single LPDDR5 pool. There is no "device memory vs host memory"; there is one DRAM. This changes zero-copy patterns in ROS 2 (chapter 04) and in the TensorRT / Triton glue (chapter 02): a `cudaMallocManaged` buffer can be published through a ROS 2 topic with no copy.
- **iGPU vs dGPU.** The Jetson GPU is **integrated** — it shares memory and the SM count is fixed per module. Kernels written for a large discrete GPU (A100 / H100 / B100) may not match the iGPU's SM layout; perf-tuning is different.
- **Deep Learning Accelerator (DLA).** AGX Orin and AGX Thor include two DLAs — fixed-function neural-network accelerators that run a subset of layer types at very low power. For a safety-monitor model or a backup perception path, running on DLA frees the iGPU for the main policy. DLA has an INT8 / FP16 preference and a restricted op coverage; the robotics-ML engineer checks the DLA op-support matrix before planning on it.
- **Programmable Vision Accelerator (PVA).** A fixed-function accelerator for classical vision kernels (optical flow, stereo, feature detectors). Rarely used directly by the ML engineer; often used by Isaac ROS packages.
- **CPU architecture.** Cortex-A78AE — the "AE" means Automotive Enhanced, with lockstep and ECC support — but the Jetson *as configured* does not claim ASIL ratings. A78AE's presence does not make the Jetson an automotive-grade platform.

## The Jetson Thor generation

**Jetson AGX Thor** is NVIDIA's humanoid / mobile-robot platform built on the Blackwell GPU architecture and up to 14 Arm Neoverse-V3AE CPU cores. Thor is the successor to AGX Orin for compute-heavy robotics — VLA deployment, high-DOF humanoid control, multi-model Triton stacks. Published-spec summary (**consult the NVIDIA datasheet for the authoritative figures**):

| Module | AI compute (sparse FP8, published) | GPU arch | CPU | Memory | Power envelope |
|---|---|---|---|---|---|
| Jetson AGX Thor | ~ 2000 TFLOPS FP4 sparse | Blackwell iGPU | 14-core Neoverse-V3AE | 128 GB LPDDR5X | up to ~ 130 W |

<!-- needs-research: confirm the exact Thor datasheet figures (FP4/FP8 sparse TFLOPS, memory bandwidth, final max power, release JetPack version) on the current NVIDIA product page. -->

Thor's differentiators for a robotics-ML engineer:

- **Blackwell GPU with FP4 / FP8 support.** VLA transformer paths benefit directly from FP4 / FP8 precision.
- **Much larger memory (128 GB).** The whole VLA model fits in module memory; no swapping, no quantisation forced by memory capacity.
- **Higher power envelope.** Thor is for platforms that can carry the thermals — a full humanoid torso, a large AMR. Not for a handheld / wearable form factor.

The DLA generation on Thor and the PVA availability evolve between JetPack versions; the engineer checks the current product brief before planning on either.

## The DRIVE family

The **DRIVE Orin** and **DRIVE Thor** platforms are NVIDIA's automotive compute platforms. They use the same SoC families as the Jetson equivalents **plus** an ASIL-D-rated safety architecture:

- **Safety MCU.** DRIVE Thor includes an **Infineon AURIX TC4x** safety MCU running an AUTOSAR Classic / Adaptive stack. The ML inference happens on the iGPU; the safety-related monitoring and arbitration happens on the AURIX. The two are physically separate.
- **Lockstep CPU clusters.** Pairs of CPUs run in lockstep, with hardware comparison; any divergence triggers a safe-state transition on the safety MCU.
- **Memory with ECC.** EDAC / ECC on both DRAM and internal SRAMs.
- **Validated BSP and safety manual.** The platform is shipped with a **safety manual** that defines which fault-detection mechanisms the ML engineer can rely on and which they must implement at the application layer.

When the robotics-ML engineer needs an ASIL-D claim (chapter 08 — low-speed AV / AV), the platform is DRIVE. When the ML function is argued as **not** safety-related (chapters 06 industrial cell, 07 humanoid-in-consumer with a separate hardware safety loop) and the compute requirement is embedded, Jetson is correct. The **wrong** pattern is to deploy on a Jetson and claim an ASIL rating; that claim does not pass audit.

The DRIVE DriveWorks SDK + CUDA + TensorRT stack is the same programming model the robotics-ML engineer already knows; the difference is in the **safety contract**, not in the inference code.

## JetPack and the BSP

**JetPack** is NVIDIA's software stack for Jetson: Linux kernel, drivers, CUDA, cuDNN, TensorRT, DeepStream, Multimedia API, VPI, and the samples. Every Jetson-side decision begins with: *which JetPack version are we on?*

- The JetPack version pins a **Linux kernel version** (typically 5.10 / 5.15 / 6.x depending on JetPack generation).
- Each JetPack version supports a specific **TensorRT version**. A TensorRT engine built with version X is **not** guaranteed to load in version Y; the `.plan` file is bound to the TensorRT major version.
- **PREEMPT_RT** availability (chapter 04) depends on the JetPack version. Some JetPack versions ship an "RT-capable" kernel option; others require a custom kernel build. Verify on the current JetPack release notes — treat PREEMPT_RT availability as a capability to **verify per JetPack version**, not as a default.
- **Flashing** a Jetson is a destructive operation; the module's QSPI + eMMC / NVMe are reprovisioned. Production build pipelines use the SDK Manager flash or a pre-built BSP image with **secure boot** + **disk encryption** (LUKS) configured — chapter 11 writes the security-case contribution.

## The `nvpmodel` power matrix

Jetson modules ship with a set of **power modes** that cap SoC-wide power. Modes are picked with `nvpmodel -m <id>` and inspected with `nvpmodel -q`. Each mode caps:

- Online CPU cores
- Max CPU clock per cluster
- Max GPU clock
- Max DLA / PVA clocks
- Total SoC power

For a control-loop deployment, pin the power mode at bringup. **Never** let the mode change dynamically — the frequency change introduces jitter that will destroy the p99.9 latency contract. The pattern:

```bash
# Pin max-power mode at system boot via systemd unit.
sudo nvpmodel -m 0           # the highest power mode for your module
sudo jetson_clocks            # pin clocks to max within the current mode
```

Then **measure** p99.9 in that locked mode (chapter 02). The watchdog threshold (chapter 05) is calibrated against that distribution. If the operator switches to a lower-power mode later, the watchdog threshold must be re-calibrated — this is a documented part of the deployment runbook.

The thermal envelope matters as much as the power cap. If the enclosure's heatsink cannot sustain the peak power, the SoC will throttle, and throttling is another p99.9 killer. The thermal design is a hardware-peer activity (chapter 01 boundary); the robotics-ML engineer specifies the **thermal budget** (e.g. "sustained 40 W at Ta = 40 °C, Tjmax = 90 °C") and the hardware peer closes it.

## Jetson and the ROS 2 node graph

Three Jetson-specific patterns that reshape chapter 04's ROS 2 recipe:

1. **Unified memory and zero-copy ROS 2.** With a unified memory architecture, there is no CPU / GPU copy; a buffer allocated with `cudaMallocManaged` is directly addressable from a ROS 2 publisher that uses `rclcpp::LoanedMessage`. Chapter 04 writes the pattern.
2. **CPU core isolation on 8-core / 12-core / 14-core modules.** You **can** afford to isolate 2–3 cores for the policy + watchdog and leave the rest for the standard ROS 2 executor. Chapter 04 writes the `isolcpus` + `taskset` recipe.
3. **Isaac ROS and the GXF underlay.** NVIDIA's Isaac ROS packages (Isaac ROS DNN Inference, Isaac ROS Visual SLAM, Isaac ROS Nvblox) are built on the GXF (Graph eXecution Framework) runtime and expose themselves as ROS 2 nodes with CUDA-aware memory. The robotics-ML engineer uses Isaac ROS where it matches the need (Isaac ROS DNN Inference is a TensorRT-backed ROS 2 node); not every pipeline is a fit. The Isaac ROS map lives in [mod-104 ch 07](../mod-104-ros2-and-robotics-simulation-stack/07-isaac-ros-and-module-boundaries.md).

## The platform decision rubric

| Vertical | Default Jetson module | Default DRIVE module | Why |
|---|---|---|---|
| Industrial fixed / caged cell | Orin NX 16 GB (if on robot); server GPU (if in cabinet) | — | Cell power is not constrained; ML is usually not SRP/CS |
| Industrial collaborative (cobot) | Orin NX 16 GB or AGX Orin 32 GB | — | PFL monitor is latency-critical; AGX Orin for higher-complexity policies |
| Industrial / warehouse mobile | AGX Orin 64 GB or AGX Thor | — | Perception + nav + manip concurrently; higher memory + compute |
| Humanoid in consumer (small humanoid) | AGX Orin 64 GB | — | Fits whole-body policy + perception + planner tier |
| Humanoid in consumer (full humanoid + VLA) | **AGX Thor** | — | VLA memory and FP4 / FP8 support; whole-body control concurrent with planner |
| Low-speed AV | — | **DRIVE Orin** or **DRIVE Thor** | ASIL rating + safety MCU + lockstep |
| AV | — | **DRIVE Thor** | ASIL-D; chapter 08 contract |
| Surgical / medical | Validated workstation GPU in cart; Jetson only for a non-sterile accessory | — | 60601-1 enclosure constraints + regulatory-submission continuity |

## Thermal, power, and enclosure constraints for the safety case

The safety case (chapters 06–09) cites platform-level evidence that the robotics-ML engineer provides. The platform contributions:

- **Thermal certification.** Max operating temperature the module is rated at (per datasheet) and the enclosure's thermal design margin. "We tested at 40 °C ambient for 8 hours continuous and the module did not throttle" is a measurable claim.
- **Memory-integrity story.** On Jetson, LPDDR5 does not have ECC by default; the safety case either argues the ML path is not SRP/CS or documents a runtime integrity check (periodic model-weights CRC, input-range monitor). On DRIVE, the ECC claim is first-class.
- **Boot integrity.** Secure boot + signed BSP + signed application chain. The robotics-ML engineer's model-weights artefact is signed and the hash is logged.
- **Power-loss behaviour.** What happens when power is cut — does the robot go to a safe state? The platform contribution is the brownout-detection + fast-off pattern; the ML side contributes the "policy emits a brake command immediately on controlled shutdown" guarantee (chapter 05).

## Common bugs

- **"Our Jetson is 'ASIL-B capable' per the datasheet so we claimed ASIL-B."** The Cortex-A78AE in the Jetson is capable; the Jetson *as shipped* is not certified ASIL. The claim has to hold in audit, which means DRIVE or a dedicated safety architecture, not Jetson + A78AE hand-waving.
- **"TensorRT engine built in CI loads but runs at half speed on the deployed Jetson."** The CI machine's GPU SM and the Jetson's SM do not match. Build the engine on the target (or a Jetson of the same SM capability); never ship a `.plan` built elsewhere.
- **"We switched `nvpmodel` to save power and the policy deadline started missing."** The policy was calibrated at full power; a power-mode change is a latency-contract change. Pin `nvpmodel` at boot and lock the operator out of changing it; update the watchdog threshold if the mode has to change.
- **"The Jetson is thermal-throttling at 35 °C ambient."** Enclosure thermal design is wrong. The hardware peer closes this — but the robotics-ML engineer catches it by running a sustained p99.9 measurement for ≥ 30 minutes under load, not a one-shot benchmark.
- **"PREEMPT_RT isn't on this JetPack version."** Verify the current JetPack release notes before planning; some versions require a kernel re-build and others ship an RT variant. Treat PREEMPT_RT availability as a capability to verify, not a default.
- **"DLA inference is slower than iGPU for my policy."** DLA is faster for a narrow set of ops at very low power; for arbitrary architectures it is not. Benchmark both before committing.
- **"Secure boot fails after flashing a new JetPack."** Fuse-level signing keys mismatch. Secure boot is a hardware-peer + security-peer activity (chapter 01 boundary); the robotics-ML engineer does not fix it alone.

## Summary

- **Jetson** modules (Orin Nano / Orin NX / AGX Orin / AGX Thor) are the default compute surface for industrial / collaborative / mobile / humanoid-in-consumer verticals. Pick by TOPS budget, memory, power envelope, and concurrent-model count.
- **DRIVE** (Orin / Thor) is the mandatory platform for ASIL-rated verticals (low-speed AV / AV); Jetson is not ASIL-rated.
- **JetPack** version pins kernel + CUDA + TensorRT + PREEMPT_RT availability. Verify per deployment; a TensorRT `.plan` is bound to the TensorRT major version.
- **Unified memory** on Jetson enables zero-copy ROS 2 patterns the discrete-GPU world does not have.
- **nvpmodel** power modes and thermal envelope **are** part of the latency / determinism contract — pin at boot, measure under sustained load, re-calibrate the watchdog if the mode changes.
- The platform contribution to the safety case is **thermal certification, memory-integrity story, boot integrity, and power-loss behaviour** — written down in the deployment runbook (chapter 11).

Chapter 04 opens the ROS 2 real-time pattern library — PREEMPT_RT, realtime QoS, isolated CPUs, lock-free intraprocess, deterministic scheduling — that the inference stack runs inside.
