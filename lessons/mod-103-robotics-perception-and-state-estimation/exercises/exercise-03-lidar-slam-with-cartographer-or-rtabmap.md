# exercise-03: LiDAR SLAM with Cartographer and RTAB-Map

**Estimated effort:** 2 hours

## Objective

Build and run **Google Cartographer** on a public 2-D (or 3-D) LiDAR dataset, build and run **RTAB-Map** on the same data (or a sibling RGB-D + LiDAR dataset), compare the resulting maps and trajectories with [`evo`](https://github.com/MichaelGrupp/evo), and author a one-paragraph platform-selection recommendation. The exercise closes with a stress test — deliberately introduced loop-closure corruption — to make the robust-pose-graph / min-score trade-offs concrete.

## Prerequisites

- Chapters 02 and 04.
- Ubuntu 22.04 or 24.04 host (or devcontainer) with ROS 2 Humble / Iron / Jazzy. `cartographer_ros2` is available for current ROS 2 distros via the community fork; `rtabmap_ros` ships upstream.
- ~15 GB disk for datasets and build artefacts.
- `python` env with `evo`.

## Problem statement

### Part A — Build Cartographer and RTAB-Map

1. Build `cartographer` + `cartographer_ros` from source in a ROS 2 workspace (use a known-good community fork on your target ROS distro; note the fork + commit in your scratch repo's README).
2. Install `rtabmap` and `rtabmap_ros` via apt where available; fall back to building from source for a current release. Note the version used.
3. Verify both installations with a small demo (`cartographer_ros2` ships `backpack_2d.launch` demos; `rtabmap_ros` ships `demo_robot_mapping.launch` / `rtabmap_launch` demos).

### Part B — 2-D LiDAR SLAM (Cartographer)

4. Download the **Cartographer backpack 2-D** public rosbag (`cartographer_paper_deutsches_museum.bag` or equivalent 2-D bag the current `cartographer_ros2` demos reference; alternatively any public 2-D LiDAR bag such as the MIT Stata Center dataset converted to ROS 2 bag).
5. Launch Cartographer on the bag with the chapter-04 reference Lua config (or the shipped demo config, modified to point at your bag).
6. In RViz, watch the sub-map formation in real time. When the bag finishes, dump the final occupancy grid with `cartographer_ros`'s `finish_trajectory` + `write_state` services (see the Cartographer docs); convert the resulting `.pbstream` to a `.pgm` + `.yaml` occupancy grid with `cartographer_pbstream_to_ros_map`.
7. Capture metrics:
   - Total trajectory length (sum of `Δx, Δy` between poses).
   - Number of sub-maps.
   - Number of loop-closure constraints.
   - Wall-clock to process the bag (vs. bag duration — real-time factor).
   - Peak RAM.

### Part C — Mixed-modality SLAM (RTAB-Map)

8. Pick a public RGB-D + optional LiDAR bag — e.g. a TUM RGB-D sequence, or a ROS 2-ported Kinect / RealSense bag, or re-use the Cartographer bag if it includes depth.
9. Launch RTAB-Map's standard mapping config against the bag; enable at least one of (RGB-D) or (RGB-D + LiDAR) depending on what the bag contains.
10. Use `rtabmap_viz` to inspect:
    - Short-term, working, and long-term memory counts over time.
    - Loop-closure detections and their verification residuals.
    - The output 3-D mesh / point cloud.
11. Export the final database (`~/.ros/rtabmap.db`) and open it in `rtabmap` standalone for offline inspection.

### Part D — Comparison + platform-selection paragraph

12. If both pipelines ran on datasets with available ground-truth trajectory (e.g. Vicon, RTK), compute APE RMSE with `evo` for each. If no ground truth is available, pick a known distance in the room and measure that instead (map-measured hall length vs. ground truth).
13. Write a one-paragraph platform-selection recommendation covering four scenarios: **warehouse 2-D AMR**, **indoor mobile manipulator**, **outdoor quadruped with 3-D LiDAR**, **drone with LiDAR**. For each, which of (Cartographer 2-D, Cartographer 3-D, RTAB-Map, LIO-SAM, FAST-LIO2) would you reach for and why? Cite chapter 04's table.

### Part E — Loop-closure stress test

14. Re-run Cartographer on the Part B bag with `POSE_GRAPH.constraint_builder.min_score` set to `0.4` (down from the chapter-04 default of `0.65`). Observe: do false loop closures corrupt the global map? Capture a before / after screenshot.
15. Re-run with `min_score = 0.85`. Does recall drop? How does APE change if measurable?
16. Write a short analysis in the report: how would you set `min_score` for a one-shot mapping run vs. a repeated-visits live localisation run?

### Part F — ROS 2 bag of your own (optional)

If a mobile base / handheld LiDAR + IMU rig is available:

17. Record a 2–5 minute ROS 2 bag of the robot or the handheld scanner moving through a known loop (end at the same pose as start).
18. Run Cartographer and RTAB-Map on the bag.
19. Measure loop-closure accuracy: `|start_pose − end_pose|` after SLAM has processed the whole bag.
20. If motion-capture ground truth is available, run `evo` against it; otherwise report the loop-closure residual.

## Requirements

- All launch files, config files, and Lua options saved in scratch repo. Never edit a demo config in-place.
- `REPORT.md` with:
  - Metrics tables for Parts B, C, E.
  - Side-by-side screenshots of Cartographer's and RTAB-Map's maps on the common dataset.
  - Platform-selection paragraph for Part D.
  - Loop-closure stress-test writeup for Part E.
- Scripts to reproduce every run: `cartographer_run.sh`, `rtabmap_run.sh`.
- ROS distro + Cartographer / RTAB-Map version pinned in the README.

## Starter guidance

- Both Cartographer and RTAB-Map tend to be CPU-bound at playback rates > 1×. If your machine struggles, play rosbags with `--rate 0.5` and treat the real-time factor as diagnostic, not evaluative.
- Cartographer's `.pbstream` is the authoritative state; the `.pgm` map is a projection. For debugging, prefer `.pbstream` + `cartographer_rosbag_validate`.
- RTAB-Map's `~/.ros/rtabmap.db` is a sqlite DB; the standalone GUI (`rtabmap` command) is the fastest inspection path.
- Tune one parameter at a time. Keep a notebook of what you changed and what happened.
- For the loop-closure stress test, pick a bag with repeated hallways / rooms — easy EuRoC sequences won't trigger false loops.

## Acceptance criteria

- [ ] Cartographer runs on a public 2-D LiDAR bag; a saved `.pbstream` and derived `.pgm` + `.yaml` exist.
- [ ] RTAB-Map runs on an RGB-D (± LiDAR) bag; a saved database exists.
- [ ] Metrics tables populated (trajectory length, sub-maps, loops, real-time factor, peak RAM).
- [ ] Platform-selection paragraph written.
- [ ] Loop-closure stress test executed with `min_score ∈ {0.4, 0.65, 0.85}`; before / after visuals captured; analysis written.
- [ ] Optional self-recorded bag: loop-closure residual < 30 cm on a ~50 m hallway loop (for a working 2-D Cartographer setup).

## Stretch goals

- **Run FAST-LIO2 on a 3-D LiDAR + IMU dataset** (e.g. the `fast_lio` repo's sample bags, or a public outdoor dataset such as Newer College or MulRan). Compare its output trajectory to Cartographer 3-D.
- **Dynamic-object removal.** Record a bag through a populated hallway; use `Removert` or an online dynamic-point-filter to compare maps with and without dynamic removal.
- **Hybrid stack: AMCL on a pre-built Cartographer map.** After Part B, launch `nav2_amcl` using the generated `.pgm` map and localise the robot (replayed from the same bag with Cartographer off). Compare AMCL's pose to Cartographer's and discuss the `localisation vs. one-shot mapping` split in chapter 04's platform table.
- **Benchmark with HDL Graph SLAM or SC-LOAM** on the same 3-D bag; measure wall-clock vs. accuracy against FAST-LIO2.
- **Cartographer + a learned place-recognition network.** Replace Cartographer's branch-and-bound place matching with a learned module (e.g. a point-cloud-based descriptor) and compare loop recall / precision.
