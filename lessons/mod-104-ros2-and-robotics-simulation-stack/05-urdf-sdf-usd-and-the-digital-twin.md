# URDF, SDF, USD, and the Parameterised Digital Twin

## Motivation

Every ROS node that looks up a transform, every controller that reads a Jacobian, every simulator that steps physics, every Isaac Lab RL env that resets 4096 parallel copies of your robot — all of them start with the same thing: a *machine-readable model* of the robot. In ROS 2 that model is a **URDF** (Unified Robot Description Format). In Gazebo it is an **SDF** (Simulation Description Format). In NVIDIA Isaac Sim it is a **USD** (Universal Scene Description) layered scene. The robotics-ML engineer is on the hook for authoring a **single parameterised digital twin** of each real robot the team touches, and exporting it to each of these formats without silently diverging kinematics, inertias, or sensor extrinsics.

This chapter opens that engineering. The twin is the single source of truth for mass properties, friction, sensor placement, joint limits, and the self-collision allowed-matrix that MoveIt 2 (chapter 04) consumes. Every mass you fudge ("I'll sort out the inertia later") is a sim-to-real debt (mod-105) you are committing to pay. Every sensor extrinsic that disagrees between URDF and USD is a perception bug (mod-103 ch. 05) you are postponing.

## Learning objectives

- Author a **URDF** with correct `link`, `joint`, `inertial`, `visual`, and `collision` elements; validate it with `check_urdf`.
- Use **xacro** to parameterise the URDF, factor out per-arm macros, and generate variants.
- Describe **SDF** — Gazebo's native format — and how `urdf_to_sdf` / the Gazebo URDF importer convert between the two; know which Gazebo-specific tags (`<gazebo>` blocks) you must add after the import.
- Describe **USD** — Pixar / NVIDIA's layered scene format — and use Isaac Sim's **URDF Importer** to convert a URDF to an Isaac-Sim-compatible USD stage.
- Set up a **parameterised digital twin** covering (a) kinematics (link geometries, joint types, limits), (b) dynamics (mass, centre-of-mass, inertia tensor), (c) contact properties (friction, restitution, soft-contact stiffness / damping), (d) sensor models (RGB-D intrinsics, LiDAR beam model, IMU noise, F/T bias).

## Reading pointers

- Open Robotics. [*URDF tutorials and spec*](https://wiki.ros.org/urdf) and the [URDF XML reference](https://wiki.ros.org/urdf/XML).
- Open Robotics. [*xacro*](https://github.com/ros/xacro/wiki).
- Gazebo project. [*SDFormat specification*](https://sdformat.org/spec) (current spec version at time of writing: 1.11).
- NVIDIA. [*Isaac Sim URDF Importer*](https://docs.isaacsim.omniverse.nvidia.com/latest/robot_setup/import_urdf.html).
- Pixar. [*Universal Scene Description (USD) documentation*](https://openusd.org/release/intro.html) — the schema and composition-arcs reference.
- Josh Whitley, Steve Peters et al. [*URDF → SDF discussion*](https://gazebosim.org/docs/harmonic/sdformat_urdf_conversion/) in the Gazebo docs.

## URDF — the ROS robot description

A URDF is an XML document that describes the robot as a **tree of rigid links connected by joints**. Note "tree" — URDF cannot represent closed kinematic loops without workarounds (section below).

### Minimum viable URDF

```xml
<?xml version="1.0"?>
<robot name="two_link">
  <link name="base_link">
    <inertial>
      <origin xyz="0 0 0.05" rpy="0 0 0"/>
      <mass value="1.0"/>
      <inertia ixx="0.001" iyy="0.001" izz="0.001"
               ixy="0" ixz="0" iyz="0"/>
    </inertial>
    <visual>
      <origin xyz="0 0 0.05"/>
      <geometry><box size="0.1 0.1 0.1"/></geometry>
      <material name="grey"><color rgba="0.5 0.5 0.5 1"/></material>
    </visual>
    <collision>
      <origin xyz="0 0 0.05"/>
      <geometry><box size="0.1 0.1 0.1"/></geometry>
    </collision>
  </link>

  <joint name="shoulder" type="revolute">
    <parent link="base_link"/>
    <child  link="upper_arm"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-1.57" upper="1.57" effort="30" velocity="2.0"/>
    <dynamics damping="0.1" friction="0.01"/>
  </joint>

  <link name="upper_arm"><!-- inertial, visual, collision --></link>
</robot>
```

Elements worth internalising:

- **`<inertial>`** — every link that moves needs one. `<mass>` in kg, `<inertia>` is the inertia tensor in the link frame (symmetric, so six scalars). An inertia of `diag(ε, ε, ε)` is a classic "I'll fix it later" placeholder that silently corrupts dynamics-based controllers (mod-102 ch. 03) and makes legged-robot RL diverge (mod-107).
- **`<visual>`** and **`<collision>`** — the first is for rendering, the second for physics. They are usually different: visuals are polygon-dense meshes, collisions are low-poly or primitive. Keep collision geometry simple — every pair of links in contact is a contact query per step.
- **`<joint>` types** — `revolute` (hinge with limits), `continuous` (hinge without limits), `prismatic` (slider), `fixed` (no motion, baked into the tree), `floating` (6-DoF free-base; the floating-base is usually represented via the TF tree and the controller, not as a URDF joint), `planar` (2-DoF slider in a plane).
- **`<axis>`** — the joint axis is expressed in the *child* link's frame, not the parent's.
- **`<limit>`** — `effort` and `velocity` limits are consumed by `ros2_control`'s saturation; `lower`/`upper` by the planner and the controller. Setting them too loose is how a planner outputs an infeasible trajectory.
- **`<dynamics>`** — `damping` and `friction` are used by simulators; irrelevant for `urdf-only` consumers (TF, MoveIt kinematics).

### Collision properties

Collision geometry is where the bulk of the simulation realism / performance trade-off lives:

- **Primitives** (`box`, `cylinder`, `sphere`, `capsule`) — fastest, 10–100× over meshes. Prefer.
- **Convex meshes** — tens of microseconds per pair; convex-decompose non-convex meshes (V-HACD) during import.
- **Non-convex triangle meshes** — milliseconds per pair; avoid.

Rule of thumb: approximate every link with the tightest *convex hull of primitives* you can get away with. Fine-detail collision (fingers of a gripper, belt teeth) lives in a dedicated collision mesh.

### Self-collision and the ACM

MoveIt 2's **Allowed Collision Matrix** (chapter 04) is computed by sampling random joint configurations and marking link pairs that are either (a) *always* in contact (adjacent links), (b) *never* in contact (physically impossible), or (c) default-disabled (because they fail at the zero configuration). The ACM is stored in the MoveIt config package's SRDF (Semantic Robot Description Format) — a sibling XML next to the URDF.

The SRDF carries three things the URDF cannot:

- **Planning groups** (which joints belong to `arm`, `gripper`, `manipulator`).
- **Named poses** (`home`, `ready`, `handover`).
- **Disable-collisions** entries.

The MoveIt Setup Assistant generates the SRDF; the engineer reviews it against the URDF.

### Closed kinematic loops

URDF is a tree. Closed-loop mechanisms (parallel grippers, four-bar linkages, closed-chain exoskeletons) need a workaround:

1. Model as a tree, add a `<mimic joint="other_joint" multiplier="1" offset="0"/>` tag for the second joint. Not all simulators honour mimic joints the same way — Gazebo supports them in SDF, Isaac Sim requires the `mimicJoint` schema in USD.
2. Switch to SDF, which supports loops natively through `<joint>` elements that connect any two bodies.
3. Use USD with Isaac Sim's `PhysicsJoint` hierarchy, which again supports general graphs.

If your robot is heavily parallel (a Delta robot, a Stewart platform), SDF or USD is the right starting point and you export to URDF only for tools that cannot read anything else.

## xacro — the parameterised URDF

Hand-writing a URDF for a 7-DoF arm with 100 lines of boilerplate per joint is a bug factory. **xacro** is a macro language that compiles to URDF at build time (usually invoked by the launch system).

```xml
<?xml version="1.0"?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="arm">

  <xacro:property name="arm_length" value="0.3"/>
  <xacro:property name="arm_radius" value="0.04"/>

  <xacro:macro name="arm_link" params="name prefix color">
    <link name="${prefix}_${name}">
      <inertial>
        <origin xyz="0 0 ${arm_length/2}"/>
        <mass value="${arm_length * arm_radius * arm_radius * 7850 * 3.1415}"/>
        <inertia ixx="0.01" iyy="0.01" izz="0.001"
                 ixy="0" ixz="0" iyz="0"/>
      </inertial>
      <visual>
        <origin xyz="0 0 ${arm_length/2}"/>
        <geometry><cylinder length="${arm_length}" radius="${arm_radius}"/></geometry>
        <material name="${color}"><color rgba="${color} 1"/></material>
      </visual>
      <collision>
        <origin xyz="0 0 ${arm_length/2}"/>
        <geometry><cylinder length="${arm_length}" radius="${arm_radius}"/></geometry>
      </collision>
    </link>
  </xacro:macro>

  <xacro:arm_link name="upper" prefix="left"  color="0.2 0.6 0.8"/>
  <xacro:arm_link name="upper" prefix="right" color="0.8 0.3 0.2"/>

</robot>
```

Three patterns you will reuse:

- **Property blocks** for the dimensions, masses, limits, and sensor extrinsics. Changing a leg length is a one-line edit.
- **Macros** for repeated structure — per-leg on a quadruped, per-finger on a hand, per-arm on a bimanual torso.
- **Property files** (`<xacro:property name="..." value="${load_yaml('params.yaml')}"/>`) to keep calibrated values in version-control-friendly YAML.

Build it with:

```bash
xacro arm.xacro > arm.urdf
```

Or inline in a launch file via `xacro.process_file("arm.xacro").toxml()` or the `robot_state_publisher` + `Command(["xacro ", path])` pattern.

## SDF — Gazebo's native format

SDF (Simulation Description Format) is Gazebo's native model description. It covers the same ground as URDF plus:

- **World elements** — lighting, physics engine choice, atmosphere, sky.
- **Sensor plugins** — camera, LiDAR, IMU, contact, force-torque defined inline with noise models.
- **Plugins per link / joint / model / world** — the extension point for `gz_ros2_control`, visual-marker plugins, friction-model plugins.
- **Closed-loop joints** — a joint can connect any two bodies, not just parent-child in a tree.

A typical workflow:

1. Author the robot in URDF / xacro (the ROS ecosystem is URDF-centric).
2. Convert to SDF on the fly when Gazebo loads it (Gazebo does this automatically through `sdformat_urdf`), or export once via `gz sdf -p robot.urdf`.
3. Add Gazebo-specific extensions inside `<gazebo>` blocks in the URDF — these pass through into the generated SDF:

```xml
<gazebo reference="hand_camera_link">
  <sensor type="camera" name="hand_camera">
    <update_rate>30</update_rate>
    <camera>
      <horizontal_fov>1.047</horizontal_fov>
      <image><width>640</width><height>480</height><format>R8G8B8</format></image>
      <clip><near>0.05</near><far>5.0</far></clip>
      <noise>
        <type>gaussian</type>
        <mean>0.0</mean><stddev>0.007</stddev>
      </noise>
    </camera>
    <plugin name="camera_ros" filename="libgazebo_ros_camera.so">
      <ros><namespace>/hand_camera</namespace></ros>
      <camera_name>hand_camera</camera_name>
      <frame_name>hand_camera_optical_frame</frame_name>
    </plugin>
  </sensor>
</gazebo>
```

SDF version compatibility bites — SDF 1.11 is current with Gazebo Harmonic / Ionic / Jetty; older SDF files may need a `--migrate` pass.

## USD — Isaac Sim's native format

USD (Universal Scene Description) is Pixar's open scene description, adopted by NVIDIA as the native representation for Omniverse and Isaac Sim. The important ideas:

- **Composition arcs.** A USD stage composes multiple *layers* (think: Git-style overlays). Robot geometry sits in one layer; the physics schema in another; the sensor extrinsics in a third. You can override one layer without touching the rest.
- **Prims and schemas.** The scene is a tree of **prims** (primitives). Each prim carries typed **schemas** that are plugged in (`UsdGeomXform`, `UsdPhysicsRigidBody`, `UsdPhysicsArticulationRoot`, `UsdPhysicsJoint`, `OmniGraph` node graphs).
- **Referencing and payloads.** One asset can `reference` another (like a C `#include`); large meshes can be `payload`s loaded on demand.

### Isaac Sim URDF Importer

Isaac Sim ships a URDF Importer that converts a URDF (plus linked meshes) to a `.usd` file with the correct schemas:

- `UsdPhysicsRigidBody` + `UsdPhysicsMassAPI` per link (mass, COM, inertia).
- `UsdPhysicsJoint` + joint-type-specific schema per joint.
- `UsdPhysicsArticulationRoot` on the base link — the articulation is what Isaac Sim's PhysX back-end treats as a single fast-math body.
- `PhysicsCollisionAPI` + mesh-approximation strategy per collision geometry (`convexHull`, `convexDecomposition`, `triangleMesh`, `sphereFill`).

Workflow in the Isaac Sim UI:

1. File → Import → URDF. Select the URDF.
2. Choose default drives (position / velocity / effort) — these create `PhysicsDriveAPI` schemas that Isaac Lab's actuators (chapter 06) wrap.
3. Choose collision-approximation strategy per geometry.
4. Save as `robot.usd` in the asset pack.

Programmatic import (scriptable, reproducible):

```python
from omni.isaac.urdf import _urdf
import_config = _urdf.ImportConfig()
import_config.merge_fixed_joints = False
import_config.convex_decomp      = True
import_config.import_inertia_tensor = True
import_config.default_drive_strength = 1000.0

_, robot_prim = _urdf.acquire_urdf_interface().parse_urdf(
    urdf_path="/tmp/robot.urdf", import_config=import_config)
```

### Post-import fixes you will always do

Two things the URDF Importer cannot guess, and that you fix by hand in USD:

- **Articulation root placement.** Default is the first rigid-body prim; move it to the floating-base link on legged / mobile robots.
- **Joint drive stiffness / damping.** The URDF `<dynamics>` tag is advisory; the USD `PhysicsDriveAPI` carries the simulated motor. Tune `stiffness` and `damping` to match the real controller's gains.

## The parameterised digital twin — the four pillars

A **digital twin** is a model whose state tracks the real robot closely enough that a controller / policy developed against the twin transfers. The four areas you have to get right:

### 1. Kinematics

- **Zero / home configuration** matches the real robot's measured one.
- **Joint axes** agree with the vendor's reference (right-hand rule, axis direction).
- **Link offsets** come from the vendor's CAD; small mismatches here compound into end-effector errors in the centimetres.
- **TF tree validation** — `ros2 run tf2_ros tf2_echo base_link tool0` in sim vs the real robot should agree to within encoder precision.

### 2. Dynamics

- **Mass** from the vendor's data sheet or a scale-measured validation; off by 5 % breaks model-predictive control.
- **Centre-of-mass** position relative to the link frame.
- **Inertia tensor** — the diagonal is often reasonable from CAD; the off-diagonals matter for quick-moving links.
- **Motor model** — the `<ros2_control>` drive gains in Gazebo / Isaac Sim should bracket the real servo's bandwidth.

System-identification routines (mod-102 chapter on inverse dynamics) plus logged `/joint_states` + `/joint_commands` from the real robot are the standard tuning loop.

### 3. Contact properties

- **Friction coefficients** — surface-to-surface static and dynamic friction. Isaac Sim uses `PhysicsMaterialAPI` with `dynamicFriction`, `staticFriction`, `restitution`; Gazebo uses `<ode>`/`<bullet>` friction blocks.
- **Soft contact** — stiff rigid-body contact is numerically brittle; soft-contact models (e.g. Isaac Sim's compliant-contact) let you tune penetration depth vs stability. Critical for grasping.
- **Rolling friction** for wheeled bases — wheels that slip too much in sim make trained policies brittle in reality.

### 4. Sensor models

For each sensor on the real robot, define the twin version:

- **Pinhole RGB** — intrinsics `K`, distortion `d`, image size, frame rate, Gaussian pixel noise. Isaac Sim's RTX-based camera gives physically-based rendering; Gazebo's camera plugin uses OpenGL.
- **Depth / RGB-D** — baseline, depth-noise model (Kinect-style or realistic), max range, min range.
- **LiDAR** — number of beams, FOV, angular resolution, max range, Gaussian / mixture noise. Isaac Sim's `RTX Lidar` gives physically-based returns via raytracing on the GPU; Gazebo's `gpu_lidar` is less realistic but faster.
- **IMU** — accelerometer and gyroscope bias, random walk, scale factor, saturation. Allan-variance-calibrated noise parameters (mod-103 ch. 05).
- **Force-torque** — scale, bias, noise, bandwidth.
- **Joint encoder** — position / velocity quantisation and noise.

Every sensor's **frame_id** must match between URDF (and therefore TF) and the simulator's sensor plugin. Do not hand-type extrinsics into the sensor plugin; derive them from the TF tree.

## Keeping URDF, SDF, and USD aligned

The engineering pattern that scales: **URDF + xacro as the source of truth, SDF and USD as derived artefacts, with automated round-trip validation in CI**.

- **Checksum the generated artefacts.** CI generates the SDF and USD on every URDF change; diffing them catches silent regressions.
- **Validate kinematics against a reference program.** A tiny script loads the URDF with `pinocchio` or `kdl_parser` and the USD with Isaac Sim; samples 1000 random joint configs; prints the max end-effector-pose disagreement. Target < 1 mm / 0.1°.
- **Validate dynamics.** A free-fall of a known mass over a fixed horizon should land at the same place in URDF→Gazebo and USD→Isaac Sim within a tolerance; divergence is a mass / inertia / integrator mismatch.
- **Validate the sensor extrinsics.** A known-pose world point projected through the URDF-derived camera pose and the USD-derived camera pose should land at the same pixel.

Mod-105 opens the sim-to-real program these simulators feed; the digital-twin fidelity here directly determines how far the domain-randomisation sweep can take you.

## Common bugs the engineer debugs quarterly

- **Zero inertia.** `<inertia ixx="0" iyy="0" izz="0"/>` makes the simulator's dynamics ill-conditioned; Gazebo silently sets it to a small non-zero value, Isaac Sim refuses to simulate. Compute it from the mesh in `trimesh` or your CAD tool.
- **Mesh in link but not in `collision`.** The robot renders but is invisible to the physics engine, so it falls through the floor.
- **Joint axis in the wrong frame.** The arm bends the wrong way in sim. URDF axis is in the *child* link frame; swap the sign or rotate the child-frame origin.
- **URDF `mimic` ignored.** Gazebo's old classic release silently dropped mimic joints; the gripper opens one finger. Verify in `gz topic -l` that both finger joint states are published.
- **USD articulation root on the wrong link.** Isaac Sim's PhysX fails with "no articulation root found" or treats the robot as a tree of free bodies. Set it explicitly after import.
- **Collision mesh too dense.** 50 k-triangle visual used for collision; physics step time jumps 10×. Use a convex decomposition.
- **Sensor frame disagreement.** Camera extrinsic hard-coded in the simulator plugin; TF from URDF publishes a different one; perception registers against a wrong extrinsic. Derive from URDF.

## Summary

- **URDF** is the ROS-native robot description — links, joints, inertials, visuals, collisions. Tree-only; use `mimic` or move to SDF / USD for loops.
- **xacro** parameterises the URDF so one source compiles to multiple variants and per-robot calibration lives in YAML.
- **SDF** is Gazebo's native format — richer (worlds, sensors, plugins, closed loops) and the target of the URDF → SDF conversion that happens automatically at Gazebo load time.
- **USD** is Isaac Sim's native format — a layered scene with typed schemas; the URDF Importer converts URDF + meshes into a USD stage with the right physics / articulation / collision APIs.
- The **parameterised digital twin** covers kinematics, dynamics, contact, and sensor models; every disagreement between twin and reality becomes a sim-to-real debt. Keep URDF as truth; derive SDF and USD; validate the round-trip in CI.

Chapter 06 picks up **Gazebo Sim, Isaac Sim, and Isaac Lab** — the simulators that consume this model and the training-time / validation-time loop they anchor.
