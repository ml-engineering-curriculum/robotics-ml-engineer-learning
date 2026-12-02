# MLPerf Inference Benchmarking and the Performance Boundary

## Motivation

Chapters 02–05 wrote the deployment stack. Chapter 11 wrote the packaging. One question those chapters do **not** answer on their own is: *is the chosen platform the right one?* A TensorRT engine that runs at p99 = 8 ms on a Jetson Orin NX is not yet a procurement defence; the procurement decision wants to know "what else is out there?" — a cross-vendor, apples-to-apples comparison of inference performance per class of model, per platform, with rules strict enough that the comparison is actually fair. The community artefact for that comparison is **MLPerf Inference** (Edge and Datacenter divisions), maintained by **MLCommons**.

The second question this chapter closes is: *how deep do we go into performance work at this role?* The robotics-ML engineer's working depth is "pick a published architecture, compile with TensorRT / AOTI, measure p99.9, meet the deadline". The **deeper** work — writing a custom TensorRT plugin, hand-tuning a CUDA kernel, authoring a graph-compiler pass, extending an inference backend — belongs to the `ai-infra-performance` peer (level 30). Chapter 12 writes that boundary so the staff-level robotics-ML engineer knows where to **consume** the peer's work and where to **do** it themselves.

## Learning objectives

- Name the **MLPerf Inference** benchmark suite (Edge + Datacenter divisions) and its scenarios (**SingleStream**, **MultiStream**, **Server**, **Offline**).
- Understand the **Closed** vs **Open** division rules and why the closed-division numbers are the only ones used for strict cross-vendor comparison.
- Use MLPerf Inference numbers as **one** input to a procurement decision alongside thermal / power / safety-architecture / supply constraints — **never** as the sole input.
- Run a **working-depth MLPerf Inference** submission equivalent on your platform — the scenario harness, the latency / throughput measurement, the accuracy constraint.
- Author a **performance report** that composes MLPerf-style latency numbers with the robotics-deployment-specific jitter, thermal envelope, and real-time profile.
- State the **boundary to `ai-infra-performance`** — what work is in-scope for the robotics-ML engineer and what work is delegated.
- Know **when to call** the performance peer — specific signals that indicate the robotics-ML engineer's working-depth optimisation is not enough.

## MLPerf Inference, in one page

**MLPerf Inference** is a benchmark suite from MLCommons that measures inference performance across a defined set of reference models on a defined set of tasks (image classification, object detection, medical imaging, LLM, speech-to-text, recommendation, etc.), with strict rules on accuracy, loading, and result validation. It is updated roughly twice per year; each round has an Edge submission (embedded / edge-class systems) and a Datacenter submission (server-class systems).

The suite is **model-neutral in interface**: submitters provide a system-under-test (SUT) that implements a `LoadGen`-compatible interface, LoadGen drives the SUT at a defined request pattern, the SUT returns outputs, LoadGen scores accuracy against the reference and reports performance. The strict version is the **Closed** division — same model, same calibration dataset, same preprocessing, same accuracy threshold. The **Open** division allows model substitution for latency / efficiency gains.

For a robotics-ML engineer, the relevance is:

- **Closed-division Edge results** tell you where your platform ranks on standard vision / language / speech workloads versus other vendors. If a competitor's module runs ResNet-50 at 2× the queries-per-second / watt that your Jetson does, that is a real procurement signal.
- **Open-division results** tell you what the best engineering achievable on the platform is — a signal that someone on the market has invested in deep optimisation.
- **Reproducibility.** MLPerf submissions include the engine, the harness, and the hardware configuration. A submission is reproducible on the same platform.

The suite does **not** measure what a robotics deployment really needs — tail latency under the deployment's actual QoS pattern, jitter under PREEMPT_RT, thermal-steady-state performance, p99.9 for a specific policy architecture. MLPerf is a **procurement-grade cross-vendor baseline**; it is one input, not the whole measurement.

### MLPerf Inference scenarios

MLPerf Inference supports four scenarios:

| Scenario | Pattern | Metric | Robotics analogue |
|---|---|---|---|
| **SingleStream** | One request at a time; measure 90th-percentile latency | 90th percentile latency (ms) | A single-policy control loop |
| **MultiStream** | Multiple concurrent streams submitted at a fixed interval | Streams × (90th-percentile latency ≤ threshold) | A multi-robot shared inferencing server |
| **Server** | Poisson-arrival request pattern | Queries per second at a target 99th-percentile latency | A VLA inference server for a fleet |
| **Offline** | Batch-mode; all queries available up front | Queries per second | Offline evaluation / data processing |

For robotics deployments, **SingleStream** is the most directly comparable scenario to a hard-RT single-policy control loop; **Server** is the most comparable to a VLA / Triton-backed fleet-inference service. The engineer uses the scenarios' numbers as a relative ordering of platforms for the target workload.

### Closed vs Open division

- **Closed.** Fixed model, fixed accuracy threshold (usually within a tolerance of the reference), fixed calibration dataset, fixed preprocessing. The numbers are **strictly comparable** across submitters.
- **Open.** Allows model substitution, pruning, distillation — anything that meets the accuracy constraint. Open-division numbers are **not** cross-comparable by model; they measure the submitter's optimisation effort.

For procurement, cite Closed-division numbers. For "what is the best achievable on this platform?", cite Open-division or similar deep-optimisation work.

## Running a working-depth MLPerf-equivalent measurement

The full MLPerf Inference workflow is non-trivial; a working-depth equivalent for a robotics-ML engineer looks like:

1. **Pick a reference model** that is representative of your deployed architecture. A small CNN control policy maps roughly to ResNet-50 / MobileNet; a VLA vision tower maps roughly to ViT-B; a VLA action head is architecture-specific. **Do not** benchmark your actual policy for cross-vendor comparison — the vendor will not have a published number for it; use a reference.
2. **Build the engine with the same precision and calibration** across each platform you compare. FP16 versus INT8 is not a fair comparison; same precision across all SUTs.
3. **Run SingleStream** latency measurement under the MLPerf harness (or a documented clone) for ≥ 10 000 queries with an accuracy check. Report p90.
4. **Run Server** at a target p99 latency and measure the sustainable QPS. Report QPS at the target latency.
5. **Compose with the robotics-specific measurements**:
   - p99.9 under the deployed PREEMPT_RT / isolated-CPU / RT profile (chapter 04).
   - p99.9 under sustained thermal load for ≥ 30 minutes (chapter 03).
   - Watchdog deadline-miss counter under the same conditions (chapter 05).

The robotics-specific measurements are **not** in MLPerf. The procurement decision composes both.

### The procurement report

A short worked procurement report:

> **Workload:** VLA vision-tower deployment, ViT-B-equivalent.
> **Candidates:** Jetson AGX Orin 64 GB vs Jetson AGX Thor 128 GB vs Vendor-X equivalent.
> **MLPerf-style measurement (SingleStream, FP16, ImageNet-calibrated, 10 000 queries):**
>   Jetson AGX Orin 64 GB — p90 = 9.4 ms, p99 = 11.2 ms, p99.9 = 14.8 ms.
>   Jetson AGX Thor 128 GB — p90 = 4.1 ms, p99 = 4.7 ms, p99.9 = 6.1 ms.
>   Vendor-X — [numbers from their Closed-division submission, cited].
> **Robotics-specific overlay (same workload, PREEMPT_RT, SCHED_FIFO 80, isolated CPU, 30-min sustained load):**
>   AGX Orin — p99.9 = 16.5 ms (thermal throttle after 18 min at 40 °C ambient).
>   AGX Thor — p99.9 = 6.4 ms (steady-state under spec).
> **Thermal / power envelope (sustained, 40 °C ambient):** [table].
> **Safety-architecture:** Neither Jetson is ASIL; if deployment requires ASIL, consider DRIVE Thor.
> **Supply / lifecycle:** [vendor's published support dates].
> **Recommendation:** AGX Thor for this workload at this ambient; cite the data.

The ML engineer owns the data; the procurement decision is a program-level decision, not an ML-only decision.

<!-- needs-research: cite the specific MLPerf Inference round's Edge / Datacenter results for ResNet-50 / ViT-B / Llama-70B on Jetson Orin, Jetson Thor, and DRIVE platforms once the current round is published at mlcommons.org. -->

## The composition with chapters 02 and 03

- Chapter 02's p99.9 contract is the **inference-only** latency distribution, measured in isolation.
- Chapter 03's `nvpmodel`, thermal-envelope, and JetPack-version pins are the **platform configuration** under which that measurement is taken.
- Chapter 04's PREEMPT_RT + isolated-CPU profile is the **real-time configuration** that drives the system-level tail.
- MLPerf-style measurement is a **cross-vendor** overlay on the per-platform measurement — it tells you whether your platform choice is competitive, not whether your deployment meets its deadline.
- The **safety case** cites the per-platform measurement; MLPerf is cited as procurement evidence, not as safety evidence.

## The boundary to `ai-infra-performance`

The robotics-ML engineer's **working depth** at inference performance:

- Build and benchmark TensorRT engines (chapter 02).
- Pick FP16 / BF16 / INT8 / FP8 with calibration (chapter 02).
- Deploy with Triton for multi-model serving (chapter 02).
- Use `torch.export + AOTInductor` for bleeding-edge architectures (chapter 02).
- Measure p99.9 under PREEMPT_RT + isolated CPU (chapter 04).
- Run working-depth MLPerf-style measurement (this chapter).

The **`ai-infra-performance` peer (level 30)** owns deeper work:

- **Custom TensorRT plugins** for architectures without an off-the-shelf implementation.
- **Hand-tuned CUDA kernels** (fused attention, custom scan, fast softmax variants) when TensorRT's tactic search does not produce a competitive kernel.
- **Graph-compiler extensions** — new fusion passes, new op legalisations, new codegen targets.
- **AOTInductor extensions** — new op support, new precision support, new target support.
- **Triton-server backend authoring** — custom C++ or Python backends with CUDA-aware memory management.
- **MLPerf submission authorship** — a full Closed-division submission is a dedicated engineering effort; the robotics-ML engineer consumes a submission, does not author one.

### When to call the performance peer

Specific signals that indicate the robotics-ML engineer's working-depth optimisation has run out of room and the peer should be engaged:

1. **The policy architecture does not export cleanly to ONNX / torch.export.** A custom op, a Python-side loop, an op TensorRT does not have a kernel for.
2. **The TensorRT engine runs materially slower than expected** from the architecture's FLOP count and the platform's peak TOPS. More than ~2–3× off peak is a performance gap that peer work can usually close.
3. **A specific sub-graph dominates the latency** and TensorRT's layer-fusion has not fused it. The peer's custom-plugin or custom-kernel work targets this.
4. **The deployment workload has a request pattern Triton's scheduler does not handle well.** The peer writes a custom scheduler or a Triton backend.
5. **The TensorRT engine is built for one architecture and the fleet has three** — the peer can advise on multi-arch engine management.
6. **MLPerf Open-division numbers for your workload are materially better than your Closed-equivalent numbers** — someone has invested in optimisation your stack is leaving on the table; the peer can bring that in.

### What stays with the robotics-ML engineer

- Picking the platform and the runtime (the composition).
- The safety-case latency / determinism contract (because it ties to the vertical and the monitor architecture).
- The real-time profile (because it is a system engineering decision tied to the specific deployment).
- The procurement comparison (because it composes MLPerf with robotics-specific measurements and the safety-architecture requirements).
- The deployment runbook (because it ties to operations, not kernels).

## Common bugs

- **"We cited an Open-division MLPerf number for procurement."** Open-division numbers allow model substitution; the comparison is not fair across vendors who submitted different models. Use Closed for procurement comparisons.
- **"We cited a MLPerf number but forgot the thermal envelope."** MLPerf is measured in the submitter's environment; a platform's sustained performance under the deployment's thermal / power envelope may be lower. Always overlay the robotics-specific measurement.
- **"We built the engine for FP16 and compared to a competitor's INT8 number."** Not a fair comparison. Standardise the precision.
- **"The p99.9 tail is terrible but MLPerf SingleStream says p90 is fine."** MLPerf SingleStream measures p90; the robotics-RT deployment cares about p99.9. The MLPerf number is a baseline, not a ceiling for the tail.
- **"We ran MLPerf-equivalent on our policy, not a reference model."** Fine for your own absolute deadline check, useless for cross-vendor comparison. Use a reference model for cross-vendor; use your policy for deadline check.
- **"We called ai-infra-performance to port the ONNX export."** That's working-depth ML-engineer work, not performance-peer work. Ask your own stack-overflow / docs first; if the gap is a kernel / fusion / graph-compiler issue, then call the peer.
- **"The peer is going to rewrite our runtime stack."** No — the peer extends the stack within the chosen architecture; the robotics-ML engineer still owns the composition and the safety-case ties.

## Summary

- **MLPerf Inference** (Edge + Datacenter divisions, Closed + Open) is the community cross-vendor baseline. Use Closed numbers for procurement comparisons.
- MLPerf's four scenarios (**SingleStream**, **MultiStream**, **Server**, **Offline**) map imperfectly to robotics deployments; SingleStream and Server are the most-relevant.
- **Procurement decisions compose MLPerf numbers with robotics-specific overlays**: sustained p99.9 under PREEMPT_RT + isolated CPU + thermal envelope. MLPerf is one input, not the whole measurement.
- Working-depth optimisation **stays** with the robotics-ML engineer: platform / runtime choice, precision / quantisation decision, RT profile, p99.9 measurement, procurement composition.
- Deeper optimisation **goes** to `ai-infra-performance` (level 30): TensorRT plugins, custom CUDA kernels, graph-compiler extensions, AOTI extensions, Triton backends, MLPerf submission authorship.
- **Call the peer** when the architecture does not export, when the engine is off peak by > 2–3×, when a sub-graph dominates, when the request pattern needs a custom scheduler, when Open-division numbers are materially better than your Closed-equivalent.

Chapter 13 closes the module by writing the vertical-boundary citations and the deployment / robot-safety-engineering standard that the organisation adopts, versioning, and quarterly review cadence.
