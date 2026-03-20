# 2-Day MVP Plan: ROS 2 + MuJoCo + MoveIt Dataset Generator

## Goal
Build the fastest possible **MVP** that can:
1. run one robot arm in MuJoCo,
2. expose it to ROS 2 through `mujoco_ros2_control`,
3. plan collision-free motion in MoveIt,
4. execute the planned motion back in MuJoCo,
5. save synchronized images + robot state + action into a dataset folder.

## Important scope cut
This is **not** the full 8-week research prototype. This is the **2-day MVP**.
To make it fit, we cut the scope to:
- **one arm only** (Franka Panda is the safest default),
- **static obstacles only**,
- **one fixed RGB camera only**,
- **global motion planning first** using `move_group`,
- **no MoveIt Servo in the main path**,
- **no RLDS export in the first pass**,
- **simple dataset format** first: `images/ + episode.jsonl`.

If there is extra time at the end of Day 2, add Servo as a stretch goal.

## Final deliverable at the end of Day 2
A workspace where you can:
- launch MuJoCo and see the robot move,
- launch MoveIt and plan around boxes added to the planning scene,
- run one script/node that:
  - samples a target pose,
  - calls MoveIt planning,
  - sends the joint trajectory to MuJoCo,
  - records RGB frames, joint states, end-effector pose, target pose, and planned waypoints.

## Recommended robot
Use **Franka Panda** for the MVP because MoveIt examples and configs are widely available and easier to validate.

## Fastest implementation choice
- ROS 2 Humble
- MoveIt 2
- MuJoCo
- `mujoco_ros2_control`
- `joint_trajectory_controller`
- Python for orchestration/logger if possible
- C++ only where unavoidable

## Package list to build
See `PACKAGE_LAYOUT.md`.

## Execution order
1. `DAY1_AM_SETUP.md`
2. `DAY1_PM_MOVEIT.md`
3. `DAY2_AM_BRIDGE_AND_PLANNING.md`
4. `DAY2_PM_LOGGING_AND_VALIDATION.md`
5. `ACCEPTANCE_CHECKLIST.md`

## Definition of done
The MVP is done when all items in `ACCEPTANCE_CHECKLIST.md` are checked.
