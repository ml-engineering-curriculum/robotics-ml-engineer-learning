# exercise-04: URDF / USD Digital-Twin Authoring

**Estimated effort:** 3 hours

## Objective

Author the **parameterised digital twin** of a single real (or published) robot — URDF + xacro + SRDF as the source of truth, SDF and USD as derived artefacts, kinematics / dynamics / contact / sensors all accounted for — and set up a CI job that validates the round-trip. After this exercise, you own a clean asset pack that mod-105 (sim-to-real), mod-107 (RL), and mod-111 (deployment) can consume without surprise.

## Prerequisites

- Chapter 05.
- A URDF source — pick one of: a published vendor URDF (Franka Panda, Universal Robots UR10e, Boston Dynamics Spot via public packages, Turtlebot 4, Fetch) or a robot of your own if you have one. You will **modify** the URDF, so expect to work in a fork.
- `apt install ros-jazzy-xacro ros-jazzy-urdfdom ros-jazzy-kdl-parser ros-jazzy-moveit-setup-assistant`.
- `trimesh`, `pinocchio` (`apt install ros-jazzy-pinocchio` or pip), `numpy` for validation scripts.
- For the USD leg: an Isaac Sim 4.x install with the URDF Importer extension available.

## Problem statement

Build `my_robot_description` as a well-structured asset pack.

### Part A — Layout

1. Create the package with the canonical layout:

   ```
   my_robot_description/
   ├── CMakeLists.txt
   ├── package.xml
   ├── urdf/
   │   ├── robot.urdf.xacro         # top-level
   │   ├── macros/
   │   │   └── arm_link.urdf.xacro  # reusable macro
   │   └── params/
   │       └── calibration.yaml     # per-robot calibration
   ├── meshes/
   │   ├── visual/
   │   └── collision/
   ├── srdf/
   │   └── robot.srdf.xacro
   ├── usd/                         # generated; .gitignore except the latest tag
   ├── sdf/                         # generated
   └── test/
       ├── test_kinematics.py
       └── test_round_trip.py
   ```

### Part B — Author the URDF + xacro

2. Translate the chosen source URDF into xacro. Factor out:
   - Link dimensions (extracted into `params/dimensions.yaml`).
   - Link masses + inertia (extracted into `params/inertia.yaml`; keep a comment on where each value came from — vendor datasheet, measured on scale, CAD-computed with `trimesh`).
   - Joint limits (`params/limits.yaml`).
   - Joint axes and origins.
3. Add missing `<inertial>` on any link that was placeholder-zero in the source. Use `trimesh` to compute inertia from the collision mesh when the vendor does not provide it:

   ```python
   import trimesh
   mesh = trimesh.load("meshes/collision/upper_arm.stl")
   mesh.density = steel_density  # kg/m^3
   mass = mesh.mass
   I = mesh.moment_inertia        # 3x3, in the mesh-local frame
   ```
4. Replace any high-poly meshes used as collision geometry with primitives or convex hulls. Keep the visual meshes as-is.

### Part C — Author the SRDF

5. Run the MoveIt Setup Assistant to produce an initial SRDF.
6. Review the ACM table. For each disabled pair, confirm it is genuinely always-in-contact or geometrically impossible; document the exceptions in `srdf/README.md`.
7. Define at least three named poses (`home`, `ready`, `handover`) and at least one planning group.

### Part D — Export the SDF (Gazebo)

8. Add Gazebo-specific `<gazebo>` blocks to the URDF for every sensor on the robot:
   - Each camera: intrinsics, FOV, Gaussian pixel noise, update rate.
   - Each LiDAR: beams, FOV, angular resolution, max range, noise.
   - Each IMU: accel / gyro bias, random walk.
   - Each F/T sensor: bias, noise, bandwidth.
9. Confirm Gazebo loads the model with `gz sim -r --headless-rendering my_robot_description/sdf/robot.sdf` (generated on the fly by `gz sdf -p robot.urdf`).

### Part E — Export the USD (Isaac Sim)

10. Programmatically convert the URDF to USD via `omni.isaac.urdf.parse_urdf`:
    - `merge_fixed_joints = false`.
    - `convex_decomp = true` (V-HACD).
    - `import_inertia_tensor = true` so our computed inertias survive the round-trip.
    - Default drive strengths set to approximate the real controller gains.
11. In Isaac Sim, verify:
    - The articulation root is on the correct base link.
    - Each joint's `PhysicsDriveAPI` matches the intended control mode (position / velocity / effort).
    - Each sensor prim (`RtxLidar`, `RtxCamera`, etc.) has a `frame_id` that matches the URDF-produced TF.

### Part F — Round-trip validation

12. Author `test/test_round_trip.py`:
    - Load the URDF with `pinocchio`.
    - Load the USD with Isaac Sim's Python API in a headless kit.
    - Sample 1000 random joint configurations (within joint limits).
    - For each, compute end-effector pose through both; assert the translation differs by < 1 mm and the rotation by < 0.1°.
    - Fail with a verbose diff if the tolerance is exceeded.
13. Author `test/test_kinematics.py`:
    - Load the URDF with `pinocchio`.
    - At the zero configuration, verify the published TF chain's end-effector matches the vendor-documented pose (or the measured pose for your own robot) to within encoder precision.
14. Add a GitHub Actions workflow (or GitLab CI equivalent) that:
    - Builds the package.
    - Runs both tests.
    - Diffs the generated `.sdf` and `.usd` against the committed artefacts and fails if they differ.

## Requirements

- URDF + xacro + SRDF are the source of truth; SDF and USD are committed only for tagged releases, not per commit.
- Every `<inertial>` block is non-placeholder and either cites the datasheet or was computed from the collision mesh.
- Every sensor on the real robot is present in the URDF with a matching `<gazebo>` extension; the USD has a matching sensor prim.
- `test_round_trip.py` runs green on CI.
- The asset pack has a `README.md` with installation, build, and validation instructions.

## Starter guidance

- **Do not** manually edit the URDF Importer's output; edit the xacro source and re-generate. Keeping the generated files out of version control except at release tags avoids the merge-conflict firehose.
- Use `check_urdf <your.urdf>` from `urdfdom` as the first sanity check after any xacro edit.
- When trimming the collision mesh: look at `PyBullet`'s `obj2wrl` or `V-HACD` for convex decomposition; Isaac Sim's URDF Importer calls into V-HACD already if you enable it.
- The Setup Assistant will emit an SRDF in the old format; the `moveit2` version supports xacro-SRDF — use it so the SRDF can share xacro macros with the URDF (e.g. the per-arm prefix parameter).
- `pinocchio` loads a URDF directly via `pinocchio.buildModelFromUrdf(path, root_joint=FreeFlyer)` for mobile or legged robots; strip the free-flyer for arm-only tests.
- The round-trip tolerance is tighter than you might think for a 7-DoF arm: 1 mm end-effector on 2000 samples is achievable with careful inertia and joint-axis handling.

## Acceptance criteria

- [ ] `my_robot_description` builds cleanly with `colcon build`; `colcon test` passes.
- [ ] `check_urdf` and `check_urdf_file` pass on the generated URDF.
- [ ] Gazebo loads the generated SDF; the robot stands under gravity without the base rising or sinking.
- [ ] Isaac Sim loads the generated USD; the robot stands under gravity; all sensor prims report their `frame_id`.
- [ ] `test_round_trip.py` passes with the stated tolerance on 1000 samples.
- [ ] CI runs the test suite and the generated-artefact diff; any manual regeneration flows through a PR.
- [ ] `README.md` documents the three-line command chain to regenerate SDF and USD from the xacro source.

## Stretch goals

- **System identification.** Collect a rosbag of the real robot executing a known trajectory; use `pinocchio.rnea` to fit joint friction + motor constants against the log; update `params/inertia.yaml` with the fitted values; re-run the round-trip test.
- **Multi-variant asset.** Parameterise the xacro with a `variant: {left, right, dual}` argument; show all three building and loading cleanly.
- **Conversion quality metric.** Add a `trimesh` workflow that reports the volume delta between the original visual mesh and the convex-decomposed collision mesh; fail CI on > 20 % volume loss unless explicitly flagged.
- **Humanoid floating base.** If your robot has a floating base (quadruped, humanoid), add a `floating` joint between `world` and `base_link`, verify TF publishes the base pose, and verify Isaac Sim's articulation root picks it up.
- **MuJoCo bonus.** Add a MuJoCo MJCF export (via `obj2mjcf` or a hand-written conversion) and include a third row in the round-trip test for triple-simulator agreement.
