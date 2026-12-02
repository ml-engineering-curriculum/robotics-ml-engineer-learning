# Control-Loop-Safe Inference — ONNX Runtime, TensorRT, Triton, torch.export + AOTInductor

## Motivation

A PyTorch training checkpoint is not a deployable artefact. It is a Python-pickled graph that depends on `torch.autograd`, Python's garbage collector, CUDA stream state that PyTorch owns opaquely, and a `forward()` function whose dispatch latency depends on which op implementations happen to be loaded. On a workstation during research, none of that matters. On a Jetson Orin inside a humanoid torso running a 50 Hz locomotion policy, every one of those things is a jitter source, and every jitter source eventually becomes a watchdog trip.

Control-loop-safe inference is the engineering discipline that moves the model from the training artefact to a deterministic runtime: one that produces the same output for the same input, in a bounded and reportable wall-clock, with no Python-GC-driven tail latencies, with explicit CUDA-stream ownership, and with an explicit memory lifetime the robotics-ML engineer controls. The four runtimes in scope are the ones a robotics-ML engineer at staff altitude actually picks between: **ONNX Runtime**, **NVIDIA TensorRT**, **NVIDIA Triton Inference Server**, and **torch.export + AOTInductor**. This chapter writes the decision rubric and the latency / determinism contract each runtime defends.

## Learning objectives

- Name the **four inference runtimes** in scope and the policy-architecture class each is a first-choice fit for.
- State what **ONNX** is, what its **opset** versioning means, why the robotics-ML engineer treats ONNX as a **portable export format** and not necessarily the runtime, and when **ONNX Runtime** itself is the right deploy-time choice.
- Build a **TensorRT engine** from a PyTorch model via the ONNX path, profile it with `trtexec`, and defend its latency against the policy's deadline.
- Export a PyTorch model through **`torch.export`** and compile it with **AOTInductor** to a standalone shared library, understanding where that pipeline wins over ONNX + TensorRT and where it loses.
- Deploy a multi-model inference stack behind **Triton Inference Server** with concurrent model execution, dynamic batching, and the model-repository layout.
- Measure the **latency + determinism contract** — p50 / p95 / p99 / p99.9 / max — across at least 10 000 inference calls under load and defend it against the policy's deadline budget.
- Name the **three determinism anti-patterns** every runtime bug-list starts with: Python-GC pauses, non-deterministic cuDNN convolutions, and dynamic memory allocation on the hot path.

## The four runtimes, at first-glance depth

### ONNX Runtime (ORT)

**What it is.** Microsoft's cross-platform inference runtime that executes models in the ONNX graph format. ORT supports CPU, CUDA, TensorRT (as an execution provider), DirectML, CoreML, OpenVINO, QNN, and a handful of others; the execution-provider abstraction is its differentiator.

**Why it exists for robotics.** Some policy architectures export cleanly to ONNX; some teams need to deploy the same policy on Jetson (CUDA EP), on a CPU-only industrial PC (default EP), and on a Qualcomm QCS platform (QNN EP) without maintaining three separate graphs. ORT is the portability substrate.

**When it is first-choice.**
- Mixed-vendor fleet where portability matters more than peak throughput.
- Single-model, low-complexity policy (small CNN perception head, small MLP policy).
- A CPU-only industrial PC without a GPU — ONNX Runtime on CPU is the most mature CPU-inference runtime available.
- A pipeline where the development-time export to ONNX is already happening and ORT is the "just run the graph" default before considering TensorRT.

**Where it loses.** TensorRT (either standalone or via ORT's TensorRT EP) is usually faster on NVIDIA GPUs because TensorRT can fuse operations ONNX Runtime's generic CUDA EP cannot. On Jetson at the latency budgets this module cares about, pure ORT is a baseline, not the final answer.

### NVIDIA TensorRT

**What it is.** NVIDIA's inference compiler and runtime for NVIDIA GPUs. Given an ONNX graph (or a PyTorch graph via Torch-TensorRT), TensorRT searches for fused kernel implementations ("tactics"), picks per-layer precisions (FP32 / FP16 / BF16 / INT8 / FP8), builds a device-specific "engine" (a serialised plan tied to the GPU SM architecture and CUDA version), and executes with explicit CUDA-stream control.

**Why it exists for robotics.** TensorRT is the fastest and most deterministic NVIDIA-GPU inference path. On Jetson Orin / Thor and DRIVE Thor / Orin, the TensorRT engine is the default control-loop deployment artefact. The "deterministic" part matters: TensorRT engines are built once, loaded, and executed with no graph-level search at run-time, so the tail latency is bounded.

**When it is first-choice.**
- Any single-policy deployment on a Jetson or DRIVE platform where latency is the primary budget.
- Transformer-heavy or large-CNN policy where kernel fusion is worth material throughput (perception encoders, VLA vision towers).
- Any case where the policy's inference deadline is < 10 ms and jitter > 1 ms is a watchdog trip.

**Where it loses.**
- Dynamic control flow (custom RNN-like policies with data-dependent loop counts). TensorRT handles static shapes and a limited form of dynamic shape; arbitrary Python control flow does not round-trip.
- Any policy that uses an op without an ONNX / TensorRT implementation. Custom ops require a **TensorRT plugin**, and plugin authoring is `ai-infra-performance` peer work, not this module's scope.
- Multi-model inference (a pipeline of three models that share a GPU) — Triton is a better fit.

### NVIDIA Triton Inference Server

**What it is.** A model-serving system that loads one or many models (across frameworks: TensorRT, ONNX, TensorFlow, PyTorch via LibTorch, custom Python and C++ backends), schedules inference requests across them, supports dynamic batching, model ensembles, business-logic scripting (BLS), and per-model concurrency.

**Why it exists for robotics.** A production humanoid often runs a perception model, a VLA token generator, a classical object detector, a safety-monitor model, and a motion-planning helper concurrently on the same Jetson Thor. Triton is the production runtime for that *multi-model* case. The alternative — hand-rolling the scheduling across CUDA streams — is error-prone and loses the per-model observability Triton gives for free.

**When it is first-choice.**
- Multi-model inference on a single accelerator.
- A request-driven stack where some inferences come from a ROS 2 subscriber (continuous) and others come from a planner-level RPC (sporadic, large).
- A stack that benefits from Triton's ensemble / BLS / model-pipeline composition.

**Where it loses.**
- Pure single-model, hard-real-time, lowest-latency control loops. The Triton gRPC / HTTP (or even C-API) call adds latency a direct TensorRT engine does not.
- Deployments where the Triton memory footprint (the server binary + per-model backends) does not fit the Jetson module. Triton on Jetson is supported but is not the right choice on a Jetson Orin Nano.

### torch.export + AOTInductor

**What it is.** The PyTorch 2.x native export + AOT-compilation path. `torch.export` captures a traced `ExportedProgram` (a strict, side-effect-free graph with explicit guards on input shapes / dtypes). **AOTInductor** compiles that program to a standalone shared library (`.so`) that can be loaded without Python and without the full PyTorch runtime — specifically for deployment.

**Why it exists for robotics.** The ONNX / TensorRT pipeline has a long history of op-coverage gaps — every new transformer variant, every new activation function, every new custom op from a fresh CoRL / RSS paper takes weeks / months to land in ONNX and TensorRT. `torch.export + AOTInductor` keeps the PyTorch op surface available all the way to the deployment artefact, with no round-trip through ONNX. For a VLA or diffusion-policy architecture that is six months ahead of the ONNX / TensorRT support curve, this path is now the production choice.

**When it is first-choice.**
- Bleeding-edge policy architectures that do not export cleanly to ONNX (diffusion heads, recent VLA variants, custom scan / attention ops).
- Teams already deep in PyTorch 2.x tooling (`torch.compile`, `torch._dynamo`) that prefer to stay in the PyTorch export path end-to-end.
- Jetson Thor / DRIVE Thor deployments where the CUDA / SM capability is supported by AOTInductor.

**Where it loses.**
- Maturity. ONNX + TensorRT has a decade of production hardening; AOTInductor is newer and the robotics track record is shorter. Expect edge cases.
- Multi-backend portability (ONNX / ORT wins the "run the same graph on CPU and on DSP" case).
- Peak perf on long-lived transformer deployments where TensorRT's tactic search is specifically tuned for that workload.

### The decision rubric

| Policy class | Typical deadline | First-choice runtime | Fallback | Why |
|---|---|---|---|---|
| Small MLP / small CNN control policy | < 5 ms | TensorRT (ONNX path) | torch.export + AOTInductor | TensorRT is the mature, lowest-latency path for small-graph deployment |
| Classical perception model (YOLO / segmentation / depth) | < 20 ms | TensorRT | ONNX Runtime (CUDA EP) | TensorRT's kernel fusion wins on CNN-heavy workloads |
| Transformer-heavy VLA vision tower | < 50 ms | TensorRT | torch.export + AOTInductor; Triton if multi-model | TensorRT has attention-fusion tactics; AOTI wins on bleeding-edge arch |
| VLA action head (diffusion / flow / autoregressive) | < 100 ms | torch.export + AOTInductor | Triton + TensorRT per sub-head | Diffusion / flow heads are ONNX-unfriendly; AOTI keeps the PyTorch surface |
| Multi-model stack (perception + planner + VLA + monitor) | mixed | Triton Inference Server | Separate TensorRT engines + ROS 2 topic glue | Triton handles the scheduling and observability for free |
| Portability-first across NVIDIA + non-NVIDIA | n/a | ONNX Runtime | TensorRT where available | Only runtime with first-class non-NVIDIA EPs |

The rubric is the rubric. The *measurement* is in the latency + determinism contract later in this chapter.

## The latency + determinism budget

A policy deadline isn't a single number. A **50 Hz locomotion policy** has a 20 ms period, but the inference budget inside that period is maybe 10 ms — the rest is sensor pre-processing, ROS 2 serialisation, controller dispatch, and jitter headroom. Writing the budget down looks like:

```
   period                      = 20.0 ms   (50 Hz)
   sensor preprocess           =  2.0 ms   (IMU + joint-state + prev-action concat)
   ROS 2 subscription latency  =  0.5 ms   (realtime QoS, intraprocess)
   policy inference            = 10.0 ms   <-- the TensorRT engine
   action postprocess + clamp  =  1.0 ms
   ROS 2 publish latency       =  0.5 ms
   controller jitter headroom  =  6.0 ms
                               =========
                                 20.0 ms
```

The **latency contract** fixes the inference to a budget — say 10 ms. The **determinism contract** adds the distribution to that budget — say "p99.9 ≤ 10 ms, max ≤ 12 ms over any 10-second window". The two together are what the watchdog (chapter 05) is calibrated against.

### Measuring p99.9, not the mean

A naive "my engine runs at 5 ms on average" claim fails at audit. The deployed loop sees the **tail**. Standard measurement pattern:

```cpp
// Minimal measurement harness (C++), warm-up excluded, 10000 iters logged.
#include <chrono>
#include <vector>
#include <algorithm>

std::vector<double> latencies_ms;
latencies_ms.reserve(10000);

// Warm-up: run 100 iters with no measurement.
for (int i = 0; i < 100; ++i) engine->infer(input);

for (int i = 0; i < 10000; ++i) {
  auto t0 = std::chrono::steady_clock::now();
  engine->infer(input);
  auto t1 = std::chrono::steady_clock::now();
  latencies_ms.push_back(
    std::chrono::duration<double, std::milli>(t1 - t0).count());
}

std::sort(latencies_ms.begin(), latencies_ms.end());
auto pct = [&](double p) {
  return latencies_ms[static_cast<size_t>(p * latencies_ms.size())];
};
// Report p50, p95, p99, p99.9, max.
```

On a Jetson Orin AGX running a small-policy TensorRT engine, typical numbers are p50 ~2 ms, p99 ~3 ms, p99.9 ~5 ms. If p99.9 is much larger than p99, **something is wrong** — most commonly Python GC (if there is any Python in the hot path), a thermal throttle, or a memory allocator churning on the CUDA side.

### Three determinism anti-patterns to kill

1. **Python in the hot path.** Any call that goes through the Python interpreter — a Triton Python backend, a `rclpy`-based subscription that owns the policy node, a `torch.Tensor.cpu().numpy()` round-trip — exposes the hot path to Python GC pauses. Fix: push the hot path to C++ (`rclcpp`, TensorRT C++ API, LibTorch, AOTInductor-emitted `.so`).
2. **Non-deterministic cuDNN convolutions.** cuDNN picks a conv algorithm per call based on heuristics. Different calls can take different kernels and have different timings. Fix: use TensorRT (which locks the per-layer algorithm at build time) or set `torch.backends.cudnn.deterministic = True` before export.
3. **Dynamic allocation on the hot path.** `cudaMalloc` is a global stream synchronisation in some driver versions. Any op that reshapes an output and triggers a reallocation costs you jitter. Fix: in TensorRT, use the IExecutionContext's explicit tensor-memory API with preallocated buffers; in AOTInductor, allocate output buffers once at engine-load time.

## A worked example — TensorRT engine for a small policy

The pipeline from PyTorch to a deployable TensorRT engine for a small locomotion policy:

```python
# 1. Train in PyTorch (mod-107).
import torch, torch.nn as nn

class LocomotionPolicy(nn.Module):
    def __init__(self, obs_dim=48, act_dim=12):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(obs_dim, 256), nn.ELU(),
            nn.Linear(256, 128), nn.ELU(),
            nn.Linear(128, act_dim),
        )
    def forward(self, obs):
        return self.net(obs)

policy = LocomotionPolicy().cuda().eval()

# 2. Export to ONNX (static shapes).
dummy = torch.zeros(1, 48, device='cuda')
torch.onnx.export(
    policy, dummy, 'policy.onnx',
    input_names=['obs'], output_names=['act'],
    opset_version=17,
    dynamic_axes=None,  # static shape: 1 x 48 -> 1 x 12
)
```

```bash
# 3. Build a TensorRT engine with trtexec on the Jetson.
trtexec --onnx=policy.onnx \
        --saveEngine=policy.plan \
        --fp16 \
        --useCudaGraph \
        --iterations=1000 \
        --warmUp=200 \
        --duration=10 \
        --dumpProfile
```

```cpp
// 4. Deploy the engine inside a rclcpp node (sketch).
#include <NvInfer.h>
#include <rclcpp/rclcpp.hpp>

class PolicyNode : public rclcpp::Node {
 public:
  PolicyNode() : Node("locomotion_policy") {
    // Load engine once at construction.
    auto runtime = nvinfer1::createInferRuntime(logger_);
    engine_ = runtime->deserializeCudaEngine(/* load bytes from policy.plan */);
    context_ = engine_->createExecutionContext();
    // Preallocate device buffers; set tensor addresses once.
    cudaMallocAsync(&d_obs_, sizeof(float) * 48, stream_);
    cudaMallocAsync(&d_act_, sizeof(float) * 12, stream_);
    context_->setTensorAddress("obs", d_obs_);
    context_->setTensorAddress("act", d_act_);
    // Subscribe to observation; publish action; see ch 04 for QoS + executor.
  }
  void on_observation(const ObsMsg::ConstSharedPtr msg) {
    cudaMemcpyAsync(d_obs_, msg->data.data(), sizeof(float) * 48,
                    cudaMemcpyHostToDevice, stream_);
    context_->enqueueV3(stream_);
    cudaMemcpyAsync(host_act_, d_act_, sizeof(float) * 12,
                    cudaMemcpyDeviceToHost, stream_);
    cudaStreamSynchronize(stream_);
    // publish host_act_ ...
  }
 private:
  nvinfer1::ICudaEngine* engine_{};
  nvinfer1::IExecutionContext* context_{};
  cudaStream_t stream_{};
  void* d_obs_{};
  void* d_act_{};
  float host_act_[12]{};
  TRTLogger logger_{};
};
```

`--useCudaGraph` in `trtexec` tells the engine to capture a **CUDA graph** at build time, which cuts per-inference launch overhead material to tail-latency. On a small policy the CUDA-graph capture is worth ~0.3 – 0.8 ms at p99.

## A worked example — Triton Inference Server for a multi-model stack

Triton's model repository is a directory per model:

```
/models/
  perception/
    config.pbtxt        # backend: tensorrt, instance_group, dynamic_batching
    1/model.plan        # the TensorRT engine
  vla_vision_tower/
    config.pbtxt        # backend: tensorrt
    1/model.plan
  vla_action_head/
    config.pbtxt        # backend: pytorch (LibTorch) or python
    1/model.pt
  safety_monitor/
    config.pbtxt        # backend: onnxruntime
    1/model.onnx
```

A **minimal** `config.pbtxt` for the perception TensorRT model:

```protobuf
name: "perception"
backend: "tensorrt"
max_batch_size: 4
input [
  { name: "image" data_type: TYPE_FP16 dims: [ 3, 240, 320 ] }
]
output [
  { name: "features" data_type: TYPE_FP16 dims: [ 512 ] }
]
instance_group [
  { count: 1 kind: KIND_GPU }
]
dynamic_batching {
  preferred_batch_size: [ 2, 4 ]
  max_queue_delay_microseconds: 2000
}
```

Launching Triton on a Jetson:

```bash
tritonserver --model-repository=/models \
             --backend-config=tensorrt,coalesce-request-input=true \
             --exit-on-error=true \
             --log-verbose=1
```

The ROS 2 node calls Triton over the C API (`triton-inference-server/client` C++ library) or over gRPC with the `shared-memory` protocol for zero-copy. For hard-RT paths, use the C API and allocate the input / output buffers once in shared memory (`cuda-shared-memory`) — chapter 03 writes the Jetson shared-memory recipe.

## A worked example — torch.export + AOTInductor

```python
import torch

class DiffusionActionHead(torch.nn.Module):
    """Placeholder diffusion-head sketch; architecture is immaterial here."""
    def __init__(self): ...
    def forward(self, cond, noise): ...

model = DiffusionActionHead().cuda().eval()

# 1. Export to a side-effect-free graph with explicit shape guards.
example_inputs = (
    torch.zeros(1, 512, device='cuda'),    # cond
    torch.zeros(1, 32, device='cuda'),     # noise
)
exported = torch.export.export(model, example_inputs)

# 2. Compile to a standalone shared library.
import torch._inductor as inductor
so_path = inductor.aoti_compile_and_package(
    exported,
    package_path="diffusion_action.pt2",
    inductor_configs={"max_autotune": True},
)

# 3. Load in C++ via the AOTInductor runtime (torch/csrc/inductor/aoti_runner.h)
#    without a full LibTorch dependency. The emitted .so contains the compiled
#    kernels and a C ABI entry point.
```

The AOTInductor runtime in C++ is a thin wrapper around `AOTIModelContainerRunnerCuda`, which owns the compiled kernels and executes them on a user-supplied CUDA stream. It is the path that stays closest to the PyTorch op surface while still giving the deployment-time no-Python guarantee.

## Latency budget worked through — a locomotion policy

A 50 Hz quadruped locomotion policy on a Jetson Orin NX:

| Stage | Pattern | Measured on Orin NX 16GB (typical) |
|---|---|---|
| Sensor concat (joint state + IMU) | Arena-allocated `std::array<float, 48>` | ~0.1 ms |
| ROS 2 subscription dispatch (intraprocess + realtime QoS) | ch 04 pattern | ~0.3 ms |
| H2D memcpy of 48 floats | `cudaMemcpyAsync` on a persistent stream | ~0.1 ms |
| TensorRT engine `enqueueV3` of small MLP + CUDA graph | `trtexec --useCudaGraph` | ~1.5 ms |
| D2H memcpy of 12 floats | `cudaMemcpyAsync` + explicit sync | ~0.1 ms |
| Action clamp + torque scale | Pure C++ | ~0.05 ms |
| ROS 2 publish (intraprocess, realtime QoS) | ch 04 pattern | ~0.2 ms |
| **p99.9 total** | | **~4 ms** |

The 20 ms period budgets ~16 ms of jitter headroom, which is deliberately conservative. The watchdog deadline (chapter 05) is calibrated to ~18 ms — if the pipeline misses that twice in a row, the robot is driven to a safe state.

For a VLA on a Jetson Thor the numbers scale up, and the tail is usually dominated by the vision-tower attention rather than the action head.

## FP16 / INT8 / FP8 — precision for inference

TensorRT builds an engine at a declared precision. The usual rubric:

| Precision | Supported on | Typical speedup over FP32 | When to use |
|---|---|---|---|
| FP32 | All | 1× (baseline) | Correctness debug only; never ship |
| FP16 | All Jetson Orin / Thor, DRIVE Orin / Thor | 2 – 3× | Default on Jetson; near-lossless on standard policy / perception architectures |
| BF16 | Thor; DRIVE Thor | 2 – 3× | Same as FP16 but wider dynamic range; preferred over FP16 where supported |
| INT8 (PTQ) | All | 3 – 5× | After post-training quantisation + a calibration dataset; expect small accuracy drop |
| INT8 (QAT) | All | 3 – 5× | Quantisation-aware training; accuracy preserved |
| FP8 | Thor / Hopper + | 4 – 5× | Emerging on Thor; VLA transformer paths benefit; bring a calibration dataset |

INT8 quantisation is a measurable change in policy output. For a safety-related policy, the quantisation delta has to be **measured** against the FP32 reference, **reported** in the model card (chapter 11), and **argued** in the safety case (chapters 06–09). "We quantised to INT8 for perf and it is fine" is not acceptable at audit; "we measured the quantised-vs-FP32 action KL divergence on the transfer-eval set and it is 0.003 ± 0.001 which is below our 0.01 release threshold" is.

## Common bugs

- **"My TensorRT engine is slower than my ONNX Runtime baseline."** Almost always one of: (1) the engine was built on a different GPU than it runs on and TensorRT fell back to generic kernels; (2) CUDA graphs are off; (3) the batch size is 1 but the engine was built optimised for a different batch size; (4) a profiling-overhead flag is on in production.
- **"TensorRT output doesn't match PyTorch output."** FP16 rounding; different conv algorithms; a cast that changed layout. Compare at FP32 first; iff that matches, re-build at FP16 and measure the delta.
- **"My AOTInductor .so crashes at load time on Jetson."** The SM architecture the `.so` was built for does not match the Jetson's. Build on the Jetson (or cross-compile for the Jetson's SM) — AOTInductor does not do run-time retargeting.
- **"Triton reports latency > 100 ms for a model that TensorRT-standalone runs in 2 ms."** Usually gRPC transport + JSON serialisation. Switch to Triton's `cuda-shared-memory` protocol and use the C API client.
- **"My `rclpy`-based inference node has 15 ms p99.9 jitter even on a 2 ms policy."** Python GC pause. Fix is to push the policy into a `rclcpp` C++ node or into a Triton-backed server, and leave `rclpy` only for the non-RT configuration + telemetry surface.
- **"TensorRT engine rebuild takes 20 minutes on every container start."** Engine building is a search; cache the serialised engine (`.plan`) as a build-time artefact, ship the `.plan`, and load it in O(ms). Never build in production hot-path.

## Summary

- The four inference runtimes in scope: **ONNX Runtime** (portability substrate), **TensorRT** (fastest and most deterministic on NVIDIA), **Triton Inference Server** (multi-model production serving), **torch.export + AOTInductor** (bleeding-edge PyTorch-native path).
- The engineer picks per **policy architecture** (small MLP → TRT; VLA with diffusion head → AOTI; multi-model stack → Triton) and per **portability requirement** (cross-vendor → ORT).
- The **latency + determinism contract** is p50 / p95 / p99 / p99.9 / max over ≥ 10 000 iters under load, tied to the policy deadline and the watchdog threshold of chapter 05.
- Three determinism anti-patterns to kill at design review: **Python in the hot path**, **non-deterministic cuDNN**, **dynamic allocation on the hot path**.
- **Quantisation is a safety-case input**, not a perf-only knob. Any ≤ FP16 deploy is measured against FP32, reported in the model card, and argued in the vertical safety case.

Chapter 03 opens the compute-platform landscape — NVIDIA Jetson Orin / Thor and DRIVE Thor / Orin — and the per-platform constraints (power, thermal, memory, DLA, safety island) that bound the runtime choice.
