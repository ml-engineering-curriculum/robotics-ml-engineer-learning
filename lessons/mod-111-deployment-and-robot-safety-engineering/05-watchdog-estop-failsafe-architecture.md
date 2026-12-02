# Watchdog, Emergency-Stop, and Fail-Safe Architecture

## Motivation

Every production robot has a story the operator can tell in one sentence: *"when something goes wrong, this is what the robot does"*. That sentence is backed by a concrete architecture — a hardware emergency-stop wired to the actuator power rail, a software watchdog that detects hangs and missed deadlines, a safety monitor that enforces the vertical-specific contract (power-and-force limits for a cobot, fall-detect for a humanoid, speed-and-separation for a mobile base, constraint-envelope for a surgical teleoperator), and the choreography between them that drives the robot to a defined **safe state**.

The robotics-ML engineer does not design the hardware safety loop alone; that is a shared surface with controls, electrical, and the FS practitioner. But the engineer **does** own the software side — the watchdog node, the deadline-miss handlers, the policy's behaviour on a brownout, the fail-safe action the controller executes when the policy stops publishing. That slice of the architecture is this chapter.

## Learning objectives

- Distinguish **emergency stop** (triggered by a human or a monitoring function), **safe state** (the defined posture the robot moves into), **fail-safe** (behaviour when a component fails), and **fail-operational** (behaviour when a component fails and the mission must continue), and know when each applies.
- Name the **ISO 13849** performance levels (PL-a through PL-e) and categories (Cat B, 1, 2, 3, 4) at the level needed to converse with an FS practitioner — not to assign them.
- Author a **software watchdog node** with three signal sources: policy heartbeat, inference-deadline-missed event, external I/O (hardware E-stop GPIO).
- Choose a **safe-state** for each vertical — stop-and-hold, controlled-stop, retract, brake-and-hold.
- Compose the watchdog with chapter 04's real-time ROS 2 recipe, specifically: dedicated process, isolated CPU, higher SCHED_FIFO priority than the policy, independent power rail if hardware is involved.
- State the **fail-safe vs fail-operational** decision per vertical — which failures the robot can continue through and which it cannot.
- Understand the role of **safety PLCs**, **FSoE / PROFIsafe** fieldbus safety, and **safety-rated inputs** (E-stop, light curtain, laser scanner), at the level the engineer interfaces with them.

## The decomposition

A production robot has three independent layers of protection. Each is designed to work when the others have failed.

```
  Layer 3 — Operator / supervisor
    - trained operator with a visible, reachable, red-mushroom hardware E-stop
    - supervisor-accessible mode selector (manual / teach / auto)

  Layer 2 — Hardware safety loop                                 (OWNED BY: controls / electrical / FS peer)
    - Category-3 or Category-4 SRP/CS per ISO 13849
    - Safety-rated inputs: E-stop button, enabling device, light curtain, laser scanner
    - Safety-rated outputs: contactor on the motor-drive power rail
    - Safety PLC or safety MCU (DRIVE's AURIX on an AV); FSoE / PROFIsafe on the fieldbus
    - Acts independently of the ML / ROS 2 stack

  Layer 1 — Software safety monitor + watchdog                    (OWNED BY: robotics-ML engineer + controls peer)
    - Heartbeat watchdog on the policy node
    - Deadline-missed subscribers on the command topics
    - Vertical-specific safety monitor (PFL, fall-detect, SSM, constraint-envelope)
    - Sends software E-stop request + safe-state transition to the controller
```

The robotics-ML engineer owns Layer 1. Layer 2 is the FS / controls / electrical peer's surface, which the ML engineer **interfaces with** (receives the hardware E-stop signal as a ROS 2 topic or a GPIO; drives the safety input back to the PLC on a software E-stop). Layer 3 is the operator / supervisor regime from the OM, which the safety case must reflect.

## Emergency-stop, safe-state, fail-safe, fail-operational

Four words, four meanings.

- **Emergency stop (E-stop).** The deliberate act of bringing the robot to a stopped condition, usually triggered by a human pressing a button or by a monitoring function (light curtain broken, deadline missed). Under ISO 13850 and ISO 10218, an E-stop is a **complementary protective measure** — not a primary safety function, but a mandated backup. E-stop categories (from IEC 60204-1):
  - **Category 0** — immediate removal of power to actuators (coast to stop).
  - **Category 1** — controlled stop (deceleration profile) then removal of power.
  - **Category 2** — controlled stop with power retained (the motion stops; the drive stays enabled).
- **Safe state.** The defined posture / mode the robot moves into following an E-stop or a monitoring-function trip. The safe state is vertical-specific: a cobot's safe state is "stopped, brakes engaged"; a humanoid's safe state might be "squat to a stable posture, brakes engaged"; a sidewalk delivery pod's safe state is "roll to kerb, hazard lights, brake engaged"; a surgical teleoperator's safe state is "instrument tip motion ≤ a threshold, no new motion accepted, surgeon alerted".
- **Fail-safe.** When a component fails, the system moves to the safe state automatically. Default behaviour for most robotics verticals.
- **Fail-operational.** When a component fails, the system continues the mission at reduced capability. Reserved for cases where stopping is **itself unsafe** — a highway-speed AV cannot simply brake to a stop; it must complete a minimum-risk manoeuvre. Fail-operational designs are the domain of ISO 26262 and are rare outside AV.

For a robotics-ML engineer at staff altitude, the posture is:

- Default to **fail-safe**. Every one of this module's verticals except full-speed AV defaults to fail-safe.
- The **safe state** is written down per robot in the deployment runbook and reviewed with FS, controls, and the OEM.
- The **transition** from operational to safe state is bounded in time (chapter 06 — ISO 10218 cites "Protective Stop Time"; chapter 08 — ISO 21448 cites the SOTIF transition time).

## ISO 13849 performance levels, in two paragraphs

ISO 13849-1 defines **Performance Levels** (PL-a, b, c, d, e) that quantify the required average frequency of dangerous failures per hour for a **safety function**. An industrial-cobot force-monitoring function typically needs PL-d; a humanoid mobile-base brake-release function also typically needs PL-d. A simple E-stop button typically needs PL-c or PL-d depending on the application.

The **category** (Cat B, 1, 2, 3, 4) describes the structural architecture of the safety function — single-channel vs dual-channel with comparison, with or without diagnostic coverage. Cat 3 is dual-channel with comparison; Cat 4 adds high diagnostic coverage. The FS peer maps required PL to required Cat using ISO 13849-1's Annex K tables.

**The robotics-ML engineer does not assign PLs.** The engineer **converses** about them, contributes evidence (deadline-missed metrics, inference-tail distributions), and maintains the software side of a Cat-3 / Cat-4 architecture (two redundant channels, diagnostic comparison between them) when the FS peer requests it.

## Authoring the software watchdog

A production watchdog subscribes to multiple signal sources and arbitrates a single decision: either "healthy, do nothing" or "unhealthy, trigger safe-state transition".

### Signal sources

1. **Policy heartbeat.** The policy node publishes a `std_msgs/Header` (or a custom heartbeat message) on `/policy_heartbeat` every N ms. The watchdog subscribes with a `deadline` QoS of 1.5 × N; the QoS fires `on_requested_deadline_missed` if the heartbeat stops.
2. **Command-topic deadline.** The command topic (`/joint_cmd` or `/cmd_vel`) has a `deadline` QoS. The watchdog subscribes to the same topic with the same deadline and fires on a missed deadline (an independent observation from the controller's own subscription).
3. **External safety I/O.** A GPIO or a serial line from the safety PLC reports hardware E-stop state. The watchdog reads this; in a Linux user-space node, use `libgpiod` or a dedicated driver node. The read loop is on a dedicated thread; the watchdog is **not** polling it inside a ROS 2 callback.
4. **Vertical-specific monitor.** PFL force threshold (cobot), fall-detect (humanoid), SSM violation (mobile), constraint-envelope (surgical). Each is a monitor node that publishes a `std_msgs/Bool` on `/safety_monitor_ok`.

### Arbitration

```cpp
// Watchdog node (sketch). Runs on an isolated CPU, SCHED_FIFO priority higher
// than the policy. Separate process from the control container.

class Watchdog : public rclcpp::Node {
 public:
  Watchdog() : Node("safety_watchdog") {
    heartbeat_sub_ = create_subscription<std_msgs::msg::Header>(
      "/policy_heartbeat", rclcpp::QoS(1).best_effort()
        .deadline(std::chrono::milliseconds(50))
        .liveliness_lease_duration(std::chrono::milliseconds(100)),
      [this](std_msgs::msg::Header::ConstSharedPtr msg) {
        last_heartbeat_ = now();
      },
      make_sub_options_on_deadline_miss());

    monitor_sub_ = create_subscription<std_msgs::msg::Bool>(
      "/safety_monitor_ok", rclcpp::QoS(1).reliable(),
      [this](std_msgs::msg::Bool::ConstSharedPtr msg) {
        monitor_ok_ = msg->data;
      });

    estop_sub_ = create_subscription<std_msgs::msg::Bool>(
      "/estop_hw", rclcpp::QoS(1).reliable()
        .transient_local(),
      [this](std_msgs::msg::Bool::ConstSharedPtr msg) {
        estop_pressed_ = msg->data;
      });

    // 100 Hz arbitration timer.
    timer_ = create_wall_timer(std::chrono::milliseconds(10),
                               std::bind(&Watchdog::tick, this));
    safe_state_pub_ = create_publisher<std_msgs::msg::Bool>(
      "/safe_state_request", rclcpp::QoS(10).reliable().transient_local());
  }

 private:
  void tick() {
    const bool heartbeat_live = (now() - last_heartbeat_)
                                < std::chrono::milliseconds(75);
    const bool healthy = heartbeat_live && monitor_ok_ && !estop_pressed_;
    if (!healthy && !safe_state_active_) {
      trigger_safe_state();
    }
  }
  void trigger_safe_state() {
    std_msgs::msg::Bool req; req.data = true;
    safe_state_pub_->publish(req);
    // Also drive a hardware safety line via libgpiod if available.
    gpio_safe_output_.set(true);
    safe_state_active_ = true;
    RCLCPP_WARN(get_logger(), "Safe-state requested: heartbeat_live=%d "
                              "monitor_ok=%d estop=%d",
                heartbeat_live_, monitor_ok_, estop_pressed_.load());
  }
  // ...
};
```

Note the shape:

- Arbitration is **periodic** at 100 Hz (10 ms tick), **not** callback-driven, so a missing input is observable as a timeout.
- The three signal sources are independent; a failure in any one triggers safe-state.
- The **hardware safety line** is driven as well as the ROS 2 topic — the controller listens to both, and the primary safety loop can also honour the hardware line directly if the controller has hung.
- `transient_local` on the `/estop_hw` subscription so a late-joining watchdog still gets the latest state.
- `safe_state_active_` is latched; once the robot has entered safe state, it does not automatically recover. Re-arming is an explicit operator action (ISO 13849 "stop and reset").

### Latching, re-arming, and acknowledgement

The safe-state transition is **latching**. Once triggered:

1. The policy node stops publishing commands.
2. The controller engages the safe-state behaviour (brakes, retract, controlled stop) and refuses new commands until explicitly re-armed.
3. The operator physically acknowledges — reset button, mode-switch cycle, or recovery procedure per the OM.
4. The watchdog un-latches only on a known-good configuration.

**Never** auto-recover a safe-state transition from the software side. "The watchdog tripped, but it looks fine now, so we unlatched" is the shape of bug that ends careers.

## Per-vertical safe-state and monitor patterns

| Vertical | Safe state | Vertical-specific monitor |
|---|---|---|
| Industrial fixed (caged) | Cat-0 stop (contactor opens, servos coast) or Cat-1 (decel then contactor opens) | Door-interlock, light curtain |
| Industrial collaborative (cobot) | Cat-2 stop (motors enabled, zero commanded velocity) within protective-stop time | **PFL monitor** (ISO/TS 15066) — joint torques, TCP force, or contact-force threshold |
| Industrial / warehouse mobile (AMR) | Controlled decel to stop, brakes engaged | **SSM monitor** (ISO 10218, ISO 3691-4) — safety-rated 2D laser-scanner envelope |
| Humanoid in consumer | Squat-to-stable or sit-down posture; brakes engaged on hip / knee | **Fall-detect** (IMU-based, latency ≤ ~100 ms); **soft-skin / tactile contact threshold**; **joint-torque limit** |
| Low-speed AV | Minimum-risk manoeuvre: roll to kerb, hazards on, brake engaged | **Perception-health monitor**; **ODD boundary monitor**; **safety-island arbitration** |
| Surgical teleoperator | Instrument tip motion ≤ a slow-cap threshold; no autonomous motion commanded | **Constraint-envelope monitor** (geometric no-fly zones), **command-filter**, **surgeon-grip-detect** |

Each monitor is its own ROS 2 node. Each publishes a boolean (`monitor_ok = false` means "dangerous condition detected"). The watchdog arbitrates all of them. In a Cat-3 / Cat-4 architecture, the same function is implemented **twice** in independent channels (e.g. PFL on the robot controller and PFL as an external torque monitor) with a comparison; a mismatch between the two channels itself triggers the safe state.

## Interface to the hardware safety loop

The hardware safety loop is the thing that is *actually* guaranteed to stop the robot. It usually consists of:

- A **safety PLC** (Pilz, Sick, Phoenix, Siemens F-series, or an equivalent integrated into the robot controller) running IEC 61131-3 safety code.
- **FSoE (FailSafe over EtherCAT)**, **PROFIsafe**, or **CIP Safety** on the fieldbus — the safety protocol that carries certified-reliable signals between the PLC and the drives, the robot controller, and the safety-rated inputs.
- **Safety-rated inputs**: E-stop button, enabling device, light curtain, safety-rated 2D laser scanner, safety mat.
- **Safety-rated outputs**: contactor on the motor-drive power rail.

The robotics-ML engineer's interface to this loop is the **software safety output** (the `/estop_hw` and `/safe_state_request` topics backed by GPIO / a dedicated serial / a dedicated safety-rated digital I/O card). When the software watchdog drives the safety line, the safety PLC sees it; the PLC can also trip the safety line based on its own inputs. **Both sides can trip the loop**; neither side alone can un-trip it.

For a DRIVE Thor-based AV, the equivalent is the **AURIX safety MCU** and the **safety island** described in chapter 03. The ML inference runs on the iGPU; the safety-related monitoring and arbitration runs on the AURIX; the two are physically isolated and communicate over defined, deterministic channels.

## Fail-safe vs fail-operational, per vertical

| Vertical | Default | Reason |
|---|---|---|
| Industrial fixed | Fail-safe (Cat-0 / Cat-1 stop) | Stopping is always safe in a caged cell |
| Industrial collaborative | Fail-safe (Cat-2 protective stop) | Stopping is safe; motors held active for retract |
| Industrial / warehouse mobile | Fail-safe (controlled stop) | Stopping is safe; AMR obstacle-avoidance already keeps a clear envelope |
| Humanoid in consumer | Fail-safe **with posture control** (not just "cut power") — a humanoid that coasts to a stop falls | Stopping must leave the robot in a stable posture; cutting power on a standing humanoid is itself a hazard |
| Low-speed AV | Fail-safe (MRM — minimum-risk manoeuvre to a kerb-side stop) | Low-speed AV can stop safely in its ODD |
| AV (high speed) | **Fail-operational** then safe-stop | Instantaneous stop on a highway is itself unsafe; architecture must continue the manoeuvre and brake over distance |
| Surgical | Fail-safe (motion-rate cap + no new commands; surgeon takes over) | Surgeon is in the loop; the robot defers to them |

The humanoid case is instructive. A naive "fail-safe = cut power" design on a bipedal humanoid results in a controlled fall — which is **not** safe. The safe state has to be an active **stable posture**, which means the control loop (or a backup controller) has to continue running during the safe-state entry. Chapter 07 writes this in detail for ISO 13482.

## Composition with chapters 02–04

- The **TensorRT engine** (chapter 02) emits a heartbeat on `/policy_heartbeat` once per inference. The heartbeat payload includes the inference wall-clock; the watchdog can detect "engine is still running but tail latency has blown the budget".
- The **PREEMPT_RT + isolated-CPU** layout (chapter 04) assigns the watchdog its own isolated CPU and its own SCHED_FIFO priority (higher than the policy, higher than the controller). The watchdog is in a **separate process** from the control container — a policy segfault leaves the watchdog running.
- The **QoS deadline + liveliness** events (chapter 04) feed the watchdog directly. A `on_requested_deadline_missed` event on the command topic triggers the safe-state transition in <= 1 tick of the watchdog's timer (< 20 ms).

## Common bugs

- **"The watchdog and the policy share an executor."** Policy hang hangs the watchdog. Always two processes.
- **"The watchdog's SCHED priority equals the policy's."** The scheduler can leave the policy running indefinitely at the same priority. Watchdog priority must be strictly higher.
- **"Auto-recovery from safe-state."** Never. The operator re-arms.
- **"The software watchdog drives a non-safety-rated GPIO."** The GPIO is correct for the software side, but the actual contactor trip must come from a safety-rated output on a safety PLC or safety MCU. The software side is a request, not a guarantee.
- **"Humanoid safe state is 'cut power'."** That's a fall. The humanoid safe state is an active stable posture; chapter 07 writes it.
- **"Latching counter isn't persistent across reboot."** Operator cycles power, counter resets, same bug happens again, no record. Persist the safe-state trip in a journal with timestamps and the trip reason; chapter 11 writes the runbook contribution.
- **"The monitor publishes `monitor_ok = true` once and then stops."** Watchdog with only a `transient_local` subscription sees "healthy" forever. Monitor publishes at a rate; QoS has a `deadline`; a missed deadline is itself an unhealthy state.
- **"The hardware E-stop is wired to a GPIO that the Jetson reads in a Python script."** The hardware loop must not depend on user-space. The hardware E-stop goes to the safety PLC / drive-controller directly, independent of Linux.

## Summary

- Three layers: **operator / supervisor**, **hardware safety loop** (FS peer's authority), **software safety monitor + watchdog** (this module's authority).
- **E-stop** (categories 0 / 1 / 2) triggers transition to a vertical-specific **safe state**. The transition is latching; re-arming is an explicit operator action.
- The **software watchdog** subscribes to policy heartbeat + command-topic deadline + external E-stop I/O + vertical-specific monitors, arbitrates at 100 Hz on its own isolated CPU in its own process at a higher SCHED_FIFO priority than the policy.
- The watchdog **requests** safe-state; the hardware safety loop **guarantees** it. The software side can trigger, but cannot un-trigger.
- **Fail-safe is the default**; **fail-operational** is reserved for cases where stopping is itself unsafe (highway-speed AV).
- Every vertical gets its own safe-state definition + vertical-specific monitor; chapters 06–09 write the per-vertical contract.

Chapter 06 opens the industrial + mobile safety case — ISO 10218-1/-2, ISO/TS 15066, ANSI/RIA R15.06, ANSI R15.08 — that the watchdog + monitor architecture serves.
