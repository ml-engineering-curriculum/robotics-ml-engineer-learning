# exercise-01: TensorRT + torch.export Policy Deploy on Jetson

**Estimated effort:** 3 hours

## Objective

Take a small locomotion-style policy (a 3-layer MLP) through both the **ONNX → TensorRT** and the **torch.export + AOTInductor** paths on a Jetson Orin developer kit (or an Orin emulator / JetPack-compatible dev environment), measure the **latency + determinism contract** from chapter 02 under the real-time profile from chapter 04, and defend the choice between the two paths with a procurement-grade report.

The exercise is a **recipe reproduction + measurement drill**. You do not train a new policy; you deploy an existing one and characterise it.

## Prerequisites

- Chapters 02 (inference runtimes), 03 (Jetson / DRIVE), 04 (ROS 2 real-time patterns).
- A Jetson Orin Nano or Orin NX developer kit **or** access to a JetPack-compatible development environment with a CUDA-capable GPU.
- A current JetPack install (document the version); TensorRT ≥ 8.x (document the version); PyTorch ≥ 2.4 with torch.export; ONNX ≥ 1.14; Python 3.10+.
- Working C++ toolchain on the Jetson (the TensorRT inference is in C++; the AOTInductor runtime is in C++).
- ROS 2 Humble or Jazzy (document the version); a working colcon workspace.
- Weights & Biases project `robotics-ml-mod-111-ex01`.

## Problem statement

### Part A — The reference policy

Author a 3-layer MLP policy in PyTorch with 48 input dimensions (joint-state 24 + IMU 6 + prev-action 12 + 6 pad) and 12 output dimensions (joint commands). Use ELU activations; initialise with the standard PyTorch defaults; save as `policy.pt`. Do **not** train — zeros are fine for inference measurement.

### Part B — ONNX → TensorRT path

1. Export the policy to ONNX at opset 17; static shapes (batch 1).
2. On the Jetson, build the TensorRT engine with `trtexec`:
   - FP16 precision.
   - `--useCudaGraph` for CUDA graph capture.
   - Save to `policy_fp16.plan`.
3. Author a C++ `rclcpp` node that loads the engine and runs it on each incoming `/obs` message. The node:
   - Allocates device buffers once at startup.
   - Uses `enqueueV3` with a persistent CUDA stream.
   - Subscribes to `/obs` and publishes to `/act` with realtime QoS (chapter 04).
   - Emits a heartbeat on `/policy_heartbeat` once per inference.

### Part C — torch.export + AOTInductor path

1. Apply `torch.export.export` to the policy with the same example inputs.
2. Use `torch._inductor.aoti_compile_and_package` to produce a `.pt2` package.
3. Load the package in C++ via the AOTInductor runtime.
4. Author a parallel `rclcpp` node as in Part B but backed by the AOTInductor runtime.

### Part D — Real-time profile and measurement

1. Apply the chapter-04 recipe on the Jetson:
   - PREEMPT_RT if available on your JetPack; document the kernel version and whether PREEMPT_RT is active.
   - `mlockall(MCL_CURRENT | MCL_FUTURE)` on the policy thread.
   - Pin the policy thread to an isolated CPU (`isolcpus` kernel command-line).
   - SCHED_FIFO priority 80 on the policy thread.
   - Pin `nvpmodel` and run `jetson_clocks`.
2. For each path (TensorRT and AOTI), publish a test `/obs` at 50 Hz for 10 minutes while recording inference wall-clock per call (via steady_clock around `enqueueV3` / AOTI call).
3. Report p50 / p95 / p99 / p99.9 / max over the ≥ 30 000 samples per path.
4. Report `cyclictest` max over a 10-minute parallel run under the same conditions.
5. Report the thermal state (temperature of the AO zone, CPU zone, GPU zone) at start and end; note any throttle events.

### Part E — Procurement-grade report

In `deploy-report.md`, author the comparison:

| Axis | TensorRT path | AOTI path |
|---|---|---|
| Build time (ONNX export + engine build vs export + AOTI compile) | | |
| Artefact size (`.plan` vs `.pt2` + runtime .so) | | |
| Cold-load time | | |
| p50 latency | | |
| p99.9 latency | | |
| Max latency | | |
| Thermal steady-state temp | | |
| Deadline misses (over a 50-Hz-with-20-ms-deadline run) | | |

Pick a path. Defend the choice. Discuss when the other path would be preferred (bleeding-edge arch for AOTI; mature-stack production for TensorRT, as chapter 02 wrote).

### Part F — Model card contribution

Author a short model card (chapter 11 template) with at minimum: name, version, intended use, deployment platform (your Jetson + JetPack + TensorRT / PyTorch versions), inference-runtime config, measured p99.9 under the RT profile. This is the artefact the chapter-11 packaging would ingest.

## Requirements

- Working TensorRT and AOTI engines on the Jetson, with reproducible build commands captured in a `Makefile` or `README.md`.
- `rclcpp` nodes for both paths, with clean subscribe-infer-publish loops.
- Measurement harness that logs per-inference latencies to a file; `deploy-report.md` summarises.
- `cyclictest` output included.
- Model card contribution authored.
- All versions (JetPack, TensorRT, PyTorch, CUDA, ROS 2) documented.

## Starter guidance

- **Use `trtexec` to build the engine, not the TensorRT Python API.** `trtexec --onnx=policy.onnx --saveEngine=policy_fp16.plan --fp16 --useCudaGraph` is the canonical command. Keep the ONNX export path simple.
- **Preallocate input and output device buffers.** The policy's input and output dimensions are fixed; the buffers are allocated once at node construction and reused every inference. `cudaMalloc` inside the hot loop is the canonical latency bug chapter 02 warned about.
- **Use `enqueueV3` not `enqueueV2`.** V3 uses setTensorAddress and is the current TensorRT API; V2 is deprecated.
- **For AOTInductor loading in C++**, see the PyTorch headers under `torch/csrc/inductor/aoti_runner/` for the `AOTIModelContainerRunnerCuda` class. This is the C++ entry point the AOTI-emitted library is loaded through.
- **If `cyclictest` max > 1 ms**, the RT profile is wrong. Inspect `/proc/interrupts` and `/proc/irq/*/smp_affinity` — a chatty IRQ landing on the isolated CPU is the common cause.
- **Record the environment per measurement.** JetPack version, kernel version, `nvpmodel` mode, `jetson_clocks` state, ambient temperature, cooler state. Chapter 03 makes these part of the determinism contract.
- **Do not bench the Python (`rclpy`) version.** The hot loop must be C++ for this exercise.

## Acceptance criteria

- [ ] Reference policy authored and ONNX-exported.
- [ ] TensorRT engine built with CUDA graphs on the Jetson; `rclcpp` node runs end-to-end.
- [ ] torch.export + AOTInductor artefact built on the Jetson; `rclcpp` node runs end-to-end.
- [ ] RT profile applied (`mlockall`, SCHED_FIFO, CPU pinning, isolated CPU where available).
- [ ] p50 / p95 / p99 / p99.9 / max reported for both paths over ≥ 30 000 samples.
- [ ] `cyclictest` max reported over ≥ 10-minute run.
- [ ] Thermal state reported at start and end.
- [ ] `deploy-report.md` compares the two paths and defends a choice.
- [ ] Model card contribution authored.
- [ ] All versions documented.

## Stretch goals

- **Add INT8 PTQ.** Calibrate TensorRT INT8 against a small input dataset (zeros + random). Measure the latency delta and the action-KL divergence vs FP16; discuss whether INT8 is safe to deploy under the chapter 02 quantisation discipline.
- **Add a VLA vision-tower-sized model** (e.g. ViT-B or ResNet-50 as a proxy) and repeat Parts B through E. Compare the latency ratio Thor-vs-Orin (if you have both) or against published MLPerf numbers for the class.
- **Add a Triton Inference Server deployment** of the same policy and compare the latency / jitter against the direct TensorRT path. Demonstrate the Triton overhead on a single-model deployment.
- **Add a watchdog** (chapter 05) that trips on a 20-ms deadline miss. Simulate a slow inference (`sleep(50ms)` inside one `enqueue` call) and verify the watchdog fires and the safe-state transition happens.
- **Add a `torch.compile` reference** on the same policy for comparison against AOTI; measure the overhead of the Python / JIT path versus the compiled-ahead-of-time path.
