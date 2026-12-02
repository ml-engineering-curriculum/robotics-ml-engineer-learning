# ROS 2 Real-Time Patterns — PREEMPT_RT, QoS, Isolated CPUs, Lock-Free IPC

## Motivation

Mod-104 taught the ROS 2 computation graph: nodes, topics, QoS, executors, lifecycle. That chapter is correct for the *functional* behaviour of a ROS 2 system. It is **not enough** to produce a deterministic control loop. A stock Ubuntu kernel with the stock `CFS` scheduler, the stock `jemalloc` default allocator, the stock DDS implementation, and the stock multi-threaded executor will happily produce a ROS 2 node that runs at 50 Hz with mean latency 2 ms and p99.9 of 40 ms — a tail that **will** trip a watchdog and drive the robot to a safe state. The real-time patterns in this chapter are what move the system from "works on average" to "bounded tail".

The patterns are not exotic; they are the standard Linux real-time toolkit (PREEMPT_RT, SCHED_FIFO, `isolcpus`, `nohz_full`, `mlockall`, CPU-pinned threads, pre-allocated memory) plus the ROS 2-specific pieces (realtime QoS profiles, the right executor and callback-group structure, intraprocess communication, loaned messages). This chapter writes the library of patterns and the composition rules.

## Learning objectives

- State what **PREEMPT_RT** is, what it changes about the Linux kernel, and what it costs.
- Apply the **real-time Linux checklist** — `SCHED_FIFO`, `mlockall(MCL_CURRENT | MCL_FUTURE)`, pre-allocated heap pools, CPU-pinned threads, `isolcpus` + `nohz_full` isolation.
- Pick the right **ROS 2 QoS profile** — `rclcpp::QoS` presets, `history`, `depth`, `reliability`, `durability`, `deadline`, `liveliness`, `lifespan` — for sensor, command, and heartbeat channels.
- Pick the right **ROS 2 executor** — single-threaded, multi-threaded, StaticSingleThreadedExecutor, and the EventsExecutor — and the right **callback group** structure.
- Use **intraprocess communication** and **loaned messages** to drop serialisation and host-side copies inside a composition.
- Compose the above with chapter 05's watchdog + E-stop structure so the safety-critical path is on its own isolated CPU and never shares an executor with the policy.

## PREEMPT_RT, in one page

A stock Linux kernel is **preemptible with limits**: a high-priority task can interrupt most of the kernel, but a long section of spin-held locks, softirqs, and threaded IRQs can delay preemption by tens of milliseconds under load. For a 50 Hz policy that is not fine.

**PREEMPT_RT** (upstream-merged into the mainline Linux kernel over the 5.x / 6.x cycle and historically distributed as the `PREEMPT_RT` patch set) changes:

- Most kernel spinlocks become **rtmutex**-based sleeping locks — preemptible.
- Interrupt handlers run as **threaded IRQs** by default; their priority is schedulable.
- The kernel preempts almost anywhere; the worst-case latency in a well-tuned PREEMPT_RT system is typically single-digit microseconds.

Cost:

- **Lower average throughput.** Single-threaded throughput drops 5 – 15 % on PREEMPT_RT because of the lock conversion.
- **Setup complexity.** Not every distro / BSP ships PREEMPT_RT; on Jetson, PREEMPT_RT availability depends on the JetPack version (chapter 03).
- **Driver quality matters.** A buggy driver that spins with interrupts disabled will undo PREEMPT_RT's benefit — a networking driver, a GPU driver, a USB driver can each be the culprit. Measure with `cyclictest`.

### `cyclictest`

```bash
# 60-second cyclictest run; prio 80 SCHED_FIFO; 1 ms period; histogram output.
sudo cyclictest --mlockall --smp --priority=80 --interval=1000 \
                --duration=60s --histogram=100
```

Report maximum latency across all CPUs. On a well-tuned Jetson Orin with PREEMPT_RT, a single-digit-microseconds to low-tens-of-microseconds max is realistic — but the exact number is platform-, JetPack-, and driver-dependent. Rely on **your** measurement on **your** platform, not a quoted number from a blog post. If max > 1 ms, **stop** and debug (usually an unthreaded IRQ, a disabled-interrupt driver section, or a thermal throttle).

## The real-time Linux checklist

The checklist a ROS 2 node that owns a hard-RT loop must apply at `main()`:

```cpp
#include <sys/mman.h>
#include <sched.h>
#include <pthread.h>
#include <errno.h>

int configure_realtime_thread(int cpu, int priority) {
  // 1. Lock all current and future memory allocations in RAM (no swap, no
  //    page-fault on first access).
  if (mlockall(MCL_CURRENT | MCL_FUTURE) != 0) {
    return -errno;
  }

  // 2. Set this thread to SCHED_FIFO at a chosen priority.
  struct sched_param param{};
  param.sched_priority = priority;   // 1-99; higher = higher priority
  if (pthread_setschedparam(pthread_self(), SCHED_FIFO, &param) != 0) {
    return -errno;
  }

  // 3. Pin this thread to a specific CPU core (ideally one isolated via
  //    isolcpus + nohz_full on the kernel command line).
  cpu_set_t set;
  CPU_ZERO(&set);
  CPU_SET(cpu, &set);
  if (pthread_setaffinity_np(pthread_self(), sizeof(set), &set) != 0) {
    return -errno;
  }
  return 0;
}
```

Composed with:

- **Pre-allocate memory before entering the hot path.** Every buffer the loop touches — sensor buffers, action buffers, serialisation scratch — is `reserve()`ed or arena-allocated before the first iteration. `malloc` in a SCHED_FIFO loop is the canonical latency bug.
- **Avoid `std::cout`, `printf`, and `RCLCPP_INFO` on the hot path.** stdout has an internal lock and talks to the file descriptor; both are jitter sources. Log to a lock-free ring buffer and flush from a lower-priority thread.
- **Don't malloc inside callbacks.** The ROS 2 serialisation layer will if you let it; use loaned messages and intraprocess (below).
- **Isolate the IRQ handling.** The NIC and storage IRQs should not land on the same CPU as the policy. `/proc/irq/<n>/smp_affinity` pins them to the "worker" CPUs; the policy's isolated CPU is left alone.

### `isolcpus` + `nohz_full`

Kernel command-line flags that take a set of CPUs out of the scheduler's rotation:

```
isolcpus=4,5,6,7 nohz_full=4,5,6,7 rcu_nocbs=4,5,6,7
```

- **`isolcpus`** removes the listed CPUs from the general scheduler; a thread will **not** land there unless explicitly pinned.
- **`nohz_full`** disables the periodic scheduler tick on those CPUs; eliminates the ~1 ms periodic interrupt the CFS uses to re-evaluate.
- **`rcu_nocbs`** moves the RCU callback processing off those CPUs; otherwise RCU grace-period work can still land on isolated cores.

On a 12-core AGX Orin, a typical split is:

```
CPU 0, 1       -> system (ROS 2 daemon, ssh, journald, nvargus)
CPU 2, 3       -> ROS 2 "slow" executor (planner, VLA, telemetry, logging)
CPU 4, 5       -> policy inference node (TensorRT engine thread)
CPU 6          -> safety watchdog (chapter 05)
CPU 7          -> IRQ affinity for the main sensor NIC / GMSL
CPU 8-11       -> workloads that can tolerate standard scheduling
```

## ROS 2 QoS — the realtime subset

ROS 2 QoS composes six independent axes (see mod-104 ch 01). For real-time ROS 2, the common profiles collapse to a short decision tree:

| Channel | `reliability` | `durability` | `history` / `depth` | `deadline` | Why |
|---|---|---|---|---|---|
| High-rate sensor (IMU, joint state) | **BEST_EFFORT** | VOLATILE | KEEP_LAST / 1 | set | Lose stale samples, don't wait for them |
| Control command (joint torques, Twist) | **RELIABLE** | VOLATILE | KEEP_LAST / 1 | set | Guarantee delivery of the latest action |
| Low-rate state transition (lifecycle, mode) | RELIABLE | **TRANSIENT_LOCAL** | KEEP_LAST / 10 | — | Late joiners get the current mode |
| Heartbeat / liveness | BEST_EFFORT | VOLATILE | KEEP_LAST / 1 | set | Decision is "did we hear it" |
| Logging / telemetry | BEST_EFFORT or RELIABLE | VOLATILE | KEEP_LAST / N | — | Off-RT path; tolerable to lose some |

**`deadline`** and **`liveliness`** are first-class QoS fields the production ROS 2 engineer uses:

- A **deadline** on a subscriber declares "I expect a message every ≤ D ms"; if a message arrives late, the QoS event `on_requested_deadline_missed` fires. This is a **ROS-layer signal** the watchdog (chapter 05) subscribes to.
- A **liveliness** of `AUTOMATIC` with a declared lease duration is a standard way to detect a dead publisher.

`rclcpp` sketch of a hard-RT control subscription:

```cpp
rclcpp::QoS qos(rclcpp::KeepLast(1));
qos.reliable();
qos.durability_volatile();
qos.deadline(std::chrono::milliseconds(20));  // 50 Hz
qos.liveliness(RMW_QOS_POLICY_LIVELINESS_AUTOMATIC);
qos.liveliness_lease_duration(std::chrono::milliseconds(50));

auto sub = create_subscription<sensor_msgs::msg::JointState>(
  "/joint_states", qos,
  [this](sensor_msgs::msg::JointState::ConstSharedPtr msg) {
    this->on_joint_state(msg);
  },
  rclcpp::SubscriptionOptions{}
    .callback_group = mutually_exclusive_group_);
```

### Picking the DDS vendor

ROS 2 supports multiple DDS implementations through the RMW abstraction (`rmw_fastrtps_cpp`, `rmw_cyclonedds_cpp`, etc.). For a production deployment, pick one and lock it down:

- **Cyclone DDS** is a common choice for determinism-first deployments; it has an opinionated, small codebase and is supported by Eclipse / ADLINK.
- **Fast DDS** is the historical ROS 2 default; broader feature coverage, including a few extensions Cyclone does not have.

The choice is driven by the realtime-profile support, the deployment's multi-machine discovery needs, and the shared-memory transport. **Benchmark on your platform**; do not pick on reputation alone. Lock the choice at the fleet level (chapter 13 standard).

## ROS 2 executors and callback groups

The executor decides which callback runs on which thread. Choices:

| Executor | Threads | Fit |
|---|---|---|
| `SingleThreadedExecutor` | 1 | Simple nodes; low-rate control |
| `MultiThreadedExecutor` | N | Mix of callback groups; most non-RT production work |
| `StaticSingleThreadedExecutor` | 1 | Pre-known set of callbacks; less memory thrash per spin |
| `EventsExecutor` (newer) | 1 / N | Event-driven dispatch; lower overhead for sparse callback sets |

For a hard-RT node:

- The policy-inference callback goes in a **mutually-exclusive callback group** and runs on a **single thread** pinned to an isolated CPU (via `rclcpp::ThreadAttributes` or the RT configure-thread pattern above).
- Sensor subscriptions share a **reentrant callback group** on a non-isolated CPU for the ROS 2 "slow" work.
- The **watchdog node is a completely separate node** on its own executor on its own isolated CPU (chapter 05). **Never** share the watchdog's executor with the policy's.

### Intraprocess communication and loaned messages

The standard ROS 2 publish path serialises the message to CDR, hands it to DDS, which copies it out to a subscription which deserialises back. For two nodes in the same process, that's five host-side memory copies the engineer does not want. Two mechanisms eliminate them:

1. **Intraprocess communication** (`rclcpp::Node::enable_intra_process_comms(true)` in `NodeOptions`). If publisher and subscriber are in the same process and the QoS is compatible, the message is passed as a `std::shared_ptr` with no serialisation.
2. **Loaned messages** (`rclcpp::LoanedMessage`). The publisher borrows a message buffer directly from the middleware's pool, fills it in place, and publishes without the copy from user buffer to middleware buffer.

Loaned-message sketch:

```cpp
auto pub = create_publisher<geometry_msgs::msg::WrenchStamped>(
  "/ft", qos, rclcpp::PublisherOptions{});

if (pub->can_loan_messages()) {
  auto loaned = pub->borrow_loaned_message();
  loaned.get().wrench.force.x = fx;
  loaned.get().wrench.force.y = fy;
  loaned.get().wrench.force.z = fz;
  pub->publish(std::move(loaned));
} else {
  // Fallback to standard publish.
  geometry_msgs::msg::WrenchStamped msg;
  msg.wrench.force.x = fx;
  pub->publish(msg);
}
```

On Jetson's unified memory, a loaned CUDA-unified-memory buffer round-trips through ROS 2 with no host copy — composed with chapter 02's TensorRT engine, the full policy path is a single memory region from sensor to action.

## Composition — the node graph of a hard-RT policy

```
+--------------------------------------------------------------------+
|  Process: control_container (composed, intraprocess enabled)       |
|                                                                    |
|  + Sensor driver node (CPU 7, SCHED_OTHER)                         |
|    publishes /joint_states (BEST_EFFORT, depth 1)                  |
|                                                                    |
|  + Policy inference node (CPU 4-5, SCHED_FIFO 80)                  |
|    subscribes /joint_states                                        |
|    publishes  /joint_cmd (RELIABLE, depth 1, deadline=20ms)        |
|                                                                    |
|  + Controller bridge node (CPU 5, SCHED_FIFO 85)                   |
|    subscribes /joint_cmd                                           |
|    publishes  to the hardware via a C++ driver                     |
+--------------------------------------------------------------------+

+--------------------------------------------------------------------+
|  Process: safety_container (NOT composed with control)             |
|                                                                    |
|  + Watchdog node (CPU 6, SCHED_FIFO 90) — chapter 05               |
|    subscribes /joint_cmd + /joint_states                           |
|    subscribes QoS deadline-missed and liveliness events            |
|    publishes  /safe_state_request                                  |
|    writes     hardware safety line on deadline miss                |
|                                                                    |
|  + E-stop input node (CPU 6)                                       |
|    reads GPIO / safety I/O                                         |
|    publishes /estop                                                |
+--------------------------------------------------------------------+
```

Three constraints the design review checks:

1. The **watchdog is a separate process** from the control container. A segfault in the policy must not take the watchdog with it.
2. The **watchdog runs on a different isolated CPU** from the policy. A policy infinite loop must not starve the watchdog.
3. The **watchdog's priority is higher** than the policy's. If both are hot, the watchdog still gets to run.

## Verifying the real-time profile

The deployed recipe is **measured**, not asserted. The verification suite:

- **`cyclictest`** under load (the robot executing a representative mission) for ≥ 1 hour. Max latency reported.
- **`rclcpp` latency harness** — a publisher on CPU `A`, a subscriber on CPU `B`, same process, intraprocess on, loaned message on, measure end-to-end latency for 100 000 messages. Report p50 / p99 / p99.9 / max.
- **Full inference loop** — the actual policy node under the actual sensor load for ≥ 30 minutes. Report p50 / p99 / p99.9 / max.
- **Deadline-missed event counter** — zero deadline misses over the 30-minute run. One miss is one too many if the watchdog is calibrated to trip on it.

The results are cited in the model card (chapter 11) and ingested by the FS practitioner (chapters 06–09).

## Common bugs

- **"I added PREEMPT_RT and the max latency got worse."** A specific driver is spinning with interrupts disabled. Isolate per-driver with `ftrace` or `perf`.
- **"Loaned messages not available."** The RMW implementation or the message type doesn't support them. Fast DDS supports loaned messages for fixed-size types only; Cyclone DDS has similar constraints. Use intraprocess instead if the publisher and subscriber are co-hosted.
- **"Intraprocess is on but the copy is still happening."** The subscriber's QoS doesn't match the publisher's; intraprocess requires compatible QoS. Fix by making both sides use the same QoS profile.
- **"My multi-threaded executor's p99.9 is huge."** Callbacks sharing a reentrant callback group are stomping on each other, or an unbounded-length callback is blocking the thread pool. Split into mutually-exclusive groups and move long callbacks to their own thread.
- **"The watchdog fires randomly."** Priority inversion — the watchdog is SCHED_OTHER and the policy is SCHED_FIFO. The watchdog must be SCHED_FIFO at a *higher* priority than the policy.
- **"`mlockall` fails with `EPERM`."** The process is missing `CAP_IPC_LOCK` capability (or the user's rtprio / memlock limits). Set them in `/etc/security/limits.d/` or grant the capability via systemd.
- **"`RCLCPP_INFO` in the hot loop seemed fine during dev; p99.9 is now 30 ms."** `RCLCPP_INFO` flushes to stdout, which has a lock and a syscall. Replace with an async telemetry publisher.

## Summary

- Real-time ROS 2 is composed from standard Linux RT (`PREEMPT_RT`, `SCHED_FIFO`, `mlockall`, `isolcpus`, `nohz_full`, CPU pinning, pre-allocated memory) plus the ROS 2 pieces (realtime QoS, mutually-exclusive callback groups, intraprocess comms, loaned messages, the right executor).
- **QoS** is set per channel — `BEST_EFFORT` for sensors, `RELIABLE` for commands, `TRANSIENT_LOCAL` for state, `deadline` and `liveliness` wired into the watchdog.
- **The watchdog is a separate process on a separate isolated CPU at a higher SCHED_FIFO priority** than the policy. Never share.
- **Measure, don't assert.** `cyclictest` max, end-to-end subscription p99.9, full inference-loop p99.9, zero deadline misses in the measurement window. Cite in the model card.
- The platform-locked choices (JetPack version, DDS vendor, PREEMPT_RT availability, `nvpmodel` mode) are pinned at the fleet level in chapter 13's standard; the measurement is **re-run** whenever any of them changes.

Chapter 05 opens the watchdog + emergency-stop + fail-safe architecture that lives on top of this real-time ROS 2 substrate.
