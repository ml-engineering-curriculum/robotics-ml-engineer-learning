# ROS 2 Architecture — Nodes, DDS Middleware, and QoS

## Motivation

ROS 2 is the middleware the robotics-ML engineer actually ships on. The policies of mod-106 / mod-107 / mod-108 become real-robot behaviour only once they publish to the controller topics, subscribe to the perception topics, and sit inside the ROS 2 lifecycle choreography that bringup and shutdown rely on. Everything in this chapter — the computation graph, the DDS middleware under it, the QoS profiles that decide what the wire guarantees, and the executors that decide what runs on which thread — is the vocabulary on which the next six chapters build.

ROS 1 was built around a central `rosmaster` node that owned the name graph; it was, famously, a research-grade bus. ROS 2 was redesigned around the **Object Management Group's Data Distribution Service (DDS)** — a publish-subscribe middleware with a mature standard (OMG DDS 1.4), real-time-friendly QoS primitives, and no central broker. That change is the reason the robot-learning community standardised on ROS 2 as the production path: it is the first middleware with a clean story for multi-machine, deadline-aware, lifecycle-managed robot software. This chapter opens the engineering of that middleware.

## Learning objectives

- Describe the ROS 2 **computation graph** in its concrete pieces — nodes, topics, services, actions, parameters — and the rclcpp / rclpy client library layer.
- State what **DDS** is, why ROS 2 sits on top of it through an **RMW** (ros-middleware) abstraction layer, and which RMW implementations ship today.
- Choose a **QoS profile** — reliability, durability, history, depth, deadline, liveliness, lifespan — for sensor streams, control commands, state transitions, and latched parameters, and know which profiles are *compatible* on the wire.
- Choose an **executor** (single-threaded, multi-threaded, static-single-threaded) and **callback group** (mutually exclusive vs reentrant) that matches the deadline and concurrency needs of each node.
- Know where ROS 2 discovery lives, how `ROS_DOMAIN_ID` partitions it, and how Discovery Server scales it on a large multi-machine fleet.

## Reading pointers

- Open Robotics. [*ROS 2 Concepts*](https://docs.ros.org/en/jazzy/Concepts.html) — the canonical overview; sections on nodes, topics, services, actions, parameters, discovery, DDS, and QoS are each short and worth reading end-to-end.
- Open Robotics. [*About Quality of Service Settings*](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) and the matching [QoS Compatibility Table](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html#qos-compatibilities).
- Dirk Thomas, William Woodall, Esteve Fernandez. *Next-generation ROS: Building on DDS*. ROSCon 2014 — the design-rationale talk.
- Gerth et al. *Robot Operating System 2: Design, Architecture, and Uses In The Wild*. Science Robotics 7(66), 2022.
- OMG. [*Data Distribution Service (DDS) 1.4 specification*](https://www.omg.org/spec/DDS/1.4/) and [*DDS Interoperability Wire Protocol (RTPS) 2.5*](https://www.omg.org/spec/DDSI-RTPS/2.5/).

## The computation graph

A ROS 2 system is a bag of **nodes**, each a logical unit of computation that owns some set of:

- **Publishers** / **subscriptions** on **topics** — asynchronous, one-to-many, strongly-typed message streams. Topics carry sensor data (`sensor_msgs/Image`, `sensor_msgs/LaserScan`, `sensor_msgs/Imu`), state (`geometry_msgs/PoseWithCovarianceStamped`, `nav_msgs/Odometry`), and commands (`geometry_msgs/Twist`, `trajectory_msgs/JointTrajectory`).
- **Service clients** / **service servers** — synchronous request/reply, one-to-one. Services are for *queries* and *short, idempotent actions*: `GetMap`, `ListParameters`, `LoadController`.
- **Action clients** / **action servers** — asynchronous goal / feedback / result over a cancelable long-running operation. Nav2's `NavigateToPose`, MoveIt 2's `MoveGroup`, and `JointTrajectoryController`'s `FollowJointTrajectory` are all actions.
- **Parameters** — strongly-typed per-node key / value configuration, with declarations, validators, and change callbacks.
- **Timers** — periodic callbacks.

Nodes are the unit of *addressing*; they are **not** the unit of OS process. Multiple nodes can live inside one process via the **composition** / component API — a win for latency when two co-designed nodes share large messages. `rclcpp::Node` in C++ and `rclpy.node.Node` in Python are the two client-library front-ends, both backed by the same C-level `rcl` layer which in turn calls through `rmw` into DDS.

```
+-------------+       +----------------+
|  user code  | --->  | rclcpp / rclpy |  (C++ / Python client lib)
+-------------+       +--------+-------+
                               |
                          +----v----+
                          |  rcl    |   (C API, lifecycle-aware)
                          +----+----+
                               |
                          +----v----+
                          |  rmw    |   (ros middleware abstraction)
                          +----+----+
                               |
                 +-------------v---------------+
                 |   DDS: Fast DDS / Cyclone   |   (OMG DDS / RTPS on the wire)
                 |   DDS / RTI Connext / ...   |
                 +-----------------------------+
```

A **minimal rclcpp publisher**:

```cpp
#include <rclcpp/rclcpp.hpp>
#include <std_msgs/msg/string.hpp>

class Talker : public rclcpp::Node {
 public:
  Talker() : Node("talker") {
    pub_ = create_publisher<std_msgs::msg::String>("chatter", rclcpp::QoS(10).reliable());
    timer_ = create_wall_timer(std::chrono::milliseconds(100), [this] {
      std_msgs::msg::String msg;
      msg.data = "hello";
      pub_->publish(msg);
    });
  }
 private:
  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr pub_;
  rclcpp::TimerBase::SharedPtr timer_;
};
int main(int argc, char **argv) {
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<Talker>());
  rclcpp::shutdown();
}
```

The same shape in rclpy:

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy
from std_msgs.msg import String

class Talker(Node):
    def __init__(self):
        super().__init__("talker")
        qos = QoSProfile(depth=10, reliability=ReliabilityPolicy.RELIABLE)
        self.pub = self.create_publisher(String, "chatter", qos)
        self.create_timer(0.1, self._tick)

    def _tick(self):
        self.pub.publish(String(data="hello"))

def main():
    rclpy.init()
    rclpy.spin(Talker())
    rclpy.shutdown()
```

The two are isomorphic; `rclcpp` buys you deterministic allocation and the inter-process-communication fast path. `rclpy` buys you a fast iteration loop and seamless NumPy / PyTorch handoff. A production robot usually has both — perception + control in C++, policy orchestration + bringup in Python.

## DDS and the RMW abstraction

DDS is the publish-subscribe middleware ROS 2 is built on. The ROS 2 project does not ship a DDS implementation of its own — it ships an **RMW** (ros-middleware) abstraction layer with multiple DDS back-ends behind it:

| RMW | DDS implementation | Vendor | Notes |
| --- | --- | --- | --- |
| `rmw_fastrtps_cpp` | Fast DDS | eProsima | Default RMW shipped with Jazzy / Humble / Iron. |
| `rmw_cyclonedds_cpp` | Cyclone DDS | Eclipse / ZettaScale | Popular on fleets; strong latency profile; was the default in ROS 2 Galactic. |
| `rmw_connextdds` | RTI Connext DDS | RTI (commercial) | Certified builds available; strong real-time and safety-critical story. |
| `rmw_zenoh_cpp` | Zenoh (not DDS) | ZettaScale | Alternative Zenoh-backed RMW; useful across constrained / high-latency links. |

The RMW is selected at runtime by the `RMW_IMPLEMENTATION` environment variable:

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
ros2 run demo_nodes_cpp talker
```

**Interoperability note.** DDS-based RMWs interoperate through the RTPS wire protocol (OMG DDSI-RTPS). Cross-vendor interop works in practice but is sensitive to QoS and transport details. Zenoh is a different protocol; you cannot mix a Zenoh RMW with a DDS RMW on the same bus.

**Discovery.** DDS does peer discovery over UDP multicast by default. A `ROS_DOMAIN_ID` (a 16-bit integer, default `0`) partitions the bus into non-overlapping virtual networks — two processes on the same host with different domain IDs will not see each other. For fleets, environments where multicast is blocked, or installs with more than ~120 nodes, Fast DDS and Cyclone DDS both support a **Discovery Server** (centralised participant discovery) that scales better and crosses NATs. Discovery Server is the standard pattern for multi-robot deployments and for CI runners.

## QoS profiles — the knobs that matter

DDS lets a publisher and a subscription negotiate a **QoS contract** at discovery. The contract is a tuple of policies; for ROS 2 the ones you actually tune are:

- **Reliability.** `RELIABLE` (TCP-like: resend lost samples) vs `BEST_EFFORT` (UDP-like: drop lost samples).
- **Durability.** `VOLATILE` (new subscribers do not see pre-existing samples) vs `TRANSIENT_LOCAL` (the publisher keeps a cache; new subscribers get the last-known value — ROS 1's "latched topics").
- **History.** `KEEP_LAST(depth=N)` (bounded queue) vs `KEEP_ALL` (unbounded, back-pressured).
- **Deadline.** The maximum inter-sample period the publisher promises. Missing it fires a `on_offered_deadline_missed` callback on the publisher and `on_requested_deadline_missed` on the subscriber.
- **Liveliness.** `AUTOMATIC` (RMW asserts liveness) vs `MANUAL_BY_TOPIC` (publisher must assert) plus a `lease_duration`. Missing it fires liveness-lost callbacks.
- **Lifespan.** Maximum age a sample is valid for; stale samples are dropped before delivery.

ROS 2 ships several **named profiles** you compose from (`rclcpp::QoS`, `rclcpp::SensorDataQoS`, `rclcpp::ServicesQoS`, `rclcpp::ParametersQoS`, `rclcpp::SystemDefaultsQoS`); use these as the starting point and override individual policies:

```cpp
auto qos = rclcpp::SensorDataQoS();        // BEST_EFFORT, VOLATILE, KEEP_LAST(5)
qos.keep_last(10).deadline(50ms);          // tighten depth and add a deadline
```

### Picking QoS — the rules you actually use

The patterns the engineer reaches for 90 % of the time:

| Topic type | Reliability | Durability | History | Why |
| --- | --- | --- | --- | --- |
| High-rate sensor stream (IMU, LiDAR scan, raw image, point cloud) | `BEST_EFFORT` | `VOLATILE` | `KEEP_LAST(5)` | A dropped IMU sample is cheaper than the queue bloat retransmits create. |
| Control command (`cmd_vel`, joint command) | `RELIABLE` | `VOLATILE` | `KEEP_LAST(1)` | You want the command to arrive, you only care about the newest one. |
| State/status with stepwise updates (map, costmap, TF static) | `RELIABLE` | `TRANSIENT_LOCAL` | `KEEP_LAST(1)` | A late-joiner needs the latest value, not the stream. |
| Planning output (trajectory, goal pose) | `RELIABLE` | `VOLATILE` | `KEEP_LAST(1)` | Must arrive; next replan will overwrite. |
| Diagnostics / logs | `RELIABLE` | `VOLATILE` | `KEEP_LAST(100)` | Humans read these; dropping silently is worse than a buffer. |

### QoS compatibility

A publisher and a subscription can only communicate if their QoS is compatible. The rules worth memorising:

- **Reliability.** `RELIABLE` publisher ↔ `RELIABLE` or `BEST_EFFORT` subscriber works; `BEST_EFFORT` publisher ↔ `RELIABLE` subscriber does **not** (the subscriber asks for a guarantee the publisher refuses to make).
- **Durability.** `TRANSIENT_LOCAL` publisher ↔ `TRANSIENT_LOCAL` or `VOLATILE` subscriber works; `VOLATILE` publisher ↔ `TRANSIENT_LOCAL` subscriber does **not** (the subscriber asks for history the publisher has no obligation to keep).
- **Deadline / liveliness.** Subscriber's requested period / lease must be *at least as lenient* as the publisher's offered value.

Incompatibilities are silent — they show up as "no subscribers received this message" — and are the number-one QoS bug. `ros2 topic info <topic> --verbose` dumps the actual negotiated profile per endpoint; make it the first thing you reach for when a publisher and a subscription seem to not be talking.

## Executors and callback groups

Nodes are *data structures*; something has to call their callbacks. That something is an **executor**. ROS 2 ships three in rclcpp:

- `SingleThreadedExecutor` — one thread runs all callbacks for all attached nodes, serialised. The default, and usually correct.
- `MultiThreadedExecutor` — a pool of threads pulls work from the ready set. Enables parallelism across callbacks, with its interaction with callback groups below.
- `StaticSingleThreadedExecutor` — a performance-optimised single-threaded executor that caches the entity set once at startup and skips per-spin discovery; useful on microcontrollers (micro-ROS) and in low-latency control loops.

**Callback groups** decide which callbacks can run concurrently inside a multi-threaded executor:

- `MutuallyExclusive` (default) — only one callback from the group runs at a time. Safe default; mimics single-threaded semantics within the group.
- `Reentrant` — multiple callbacks from the group may run concurrently on different threads. Required for a service callback that calls another service (otherwise it deadlocks) and for high-throughput subscription fan-in.

A concrete pattern — a planner whose expensive callback should not block its goal-pose subscription:

```cpp
auto reentrant_group =
    create_callback_group(rclcpp::CallbackGroupType::Reentrant);

auto sub_opts = rclcpp::SubscriptionOptions();
sub_opts.callback_group = reentrant_group;
auto pose_sub = create_subscription<PoseStamped>("goal_pose", 10, cb, sub_opts);

auto timer_opts = rclcpp::PublisherOptions();  // unused, example only
auto plan_timer = create_wall_timer(100ms, expensive_planner, reentrant_group);

rclcpp::executors::MultiThreadedExecutor exec;
exec.add_node(shared_from_this());
exec.spin();
```

The **deadlock pattern** to internalise: a service callback that calls another service on the *same node* under the *same* mutually-exclusive callback group will block forever — the outer callback holds the group's sole slot while waiting for the inner callback, which cannot run until the slot is released. Put the client in a reentrant group, or move it to a different group, or use a separate executor thread for it. The ROS 2 `rclcpp` executor docs have the full story.

## Intra-process and composition

A single process can host multiple nodes and skip the serialise / deserialise + DDS transport cost for messages between them. Two patterns:

- **Composable nodes** — classes derived from `rclcpp::Node` with the `RCLCPP_COMPONENTS_REGISTER_NODE` macro; loaded into a `component_container` or `component_container_mt` process at runtime via `ros2 component load` or a composable-node description in a launch file. This is how Nav2 and MoveIt 2 ship their performance-critical pieces — the costmap, the controller, the planner are each a composable node and run in one process to share pointers.
- **Intra-process communication** — set `use_intra_process_comms: true` on the node and the message handoff between publisher and subscription in the same process becomes a `std::shared_ptr` move, not a copy. Works for unique-ownership subscriptions only (one subscription takes the pointer; the rest get copies).

If you are moving an HD image or a dense point cloud between two nodes in the same process, intra-process comms are the difference between a 4 ms copy and a pointer move. The Isaac ROS NITROS adapter (chapter 07) takes this further with a GPU-shared-memory type adapter.

## Discovery, namespaces, and remapping at launch

- **Namespaces.** A node can live inside a namespace (e.g. `/arm_left/`) so its topics become `/arm_left/joint_states`. The same node binary can be launched twice, into `/arm_left` and `/arm_right`, and the two instances will not collide.
- **Remapping.** At launch, `ros2 run my_pkg my_node --ros-args --remap chatter:=my_topic` swaps a topic name without recompiling.
- **Parameters.** `--ros-args --params-file config.yaml` loads a YAML file of parameters. Prefer this to command-line overrides for anything beyond a one-off.
- **Launch files** — Python, XML, or YAML. Python (`launch` + `launch_ros`) is the canonical form for complex choreography; XML and YAML are terser for simple bringup. Chapter 02 picks up lifecycle-aware launch choreography.

## Observability — the tools you reach for

- `ros2 node list`, `ros2 node info <node>` — enumerate the graph.
- `ros2 topic list`, `ros2 topic info <topic> --verbose`, `ros2 topic echo <topic>`, `ros2 topic hz <topic>`, `ros2 topic delay <topic>`.
- `ros2 service list`, `ros2 service type`, `ros2 action list`.
- `ros2 bag record -o run_001 /scan /tf /tf_static /odom …` and `ros2 bag play run_001` — the first thing to set up on any new robot; chapter 05 ties digital-twin validation back to replayed bags.
- `ros2 doctor` — static system check for RMW mismatch, missing env vars, clock source confusion.
- `rqt_graph`, `rqt_plot`, `rqt_console`, `rqt_tf_tree`.

## Common bugs the engineer debugs quarterly

- **QoS mismatch.** Publisher is `BEST_EFFORT`, subscriber is `RELIABLE`; the subscriber silently receives nothing. Always pass the same `rclcpp::SensorDataQoS()` on both ends for sensor streams.
- **Discovery blackouts.** Two hosts on the same LAN but different `ROS_DOMAIN_ID`, or multicast disabled by the switch, or a VPN swallowing UDP. `ros2 doctor` plus `tcpdump -i eth0 udp port 7400` is the usual recipe; move to Discovery Server once the fleet exceeds a handful of hosts.
- **Deadlock on same-node service-to-service calls.** Fixed by reentrant callback groups (section above).
- **Latent tier-0 bug: mixing RMW implementations across hosts.** The bus "works" but one vendor's optional QoS extension (e.g. Fast DDS SHM transport) causes silent drops for the other vendor's subscribers. Pin one RMW across the fleet.
- **Executor starvation.** A 100 ms callback and a 5 ms callback share a mutually-exclusive callback group; the 5 ms callback's deadline is routinely missed. Split callback groups or move to a multi-threaded executor.
- **Clock-source confusion.** A node uses `rclcpp::Clock(RCL_SYSTEM_TIME)` for a time-stamped message while another uses `RCL_ROS_TIME`; the two disagree under `use_sim_time:=true`. Pin `use_sim_time` across the launch tree.

## Summary

- ROS 2 is a DDS-backed publish-subscribe middleware with an `rmw` abstraction layer; you write against `rclcpp` / `rclpy`, and Fast DDS, Cyclone DDS, Connext, or Zenoh handle the wire.
- The **computation graph** is nodes, topics, services, actions, parameters, and timers; nodes are not processes, which lets composition eliminate copy cost.
- **QoS profiles** — reliability, durability, history, deadline, liveliness, lifespan — govern what the wire guarantees; the reliability / durability combinations have hard compatibility rules.
- **Executors and callback groups** decide what runs where; multi-threaded executors plus reentrant callback groups are the standard fix for same-node service re-entry and mixed-deadline fan-in.
- **Intra-process comms and composable nodes** are the standard performance pattern for co-located producer / consumer pipelines; Nav2, MoveIt 2, and Isaac ROS all exploit them.

Chapter 02 picks up **lifecycle nodes, services, actions, parameters, and launch choreography** — the pieces you compose on top of this chapter to get a deterministic bring-up and a safe shutdown.
