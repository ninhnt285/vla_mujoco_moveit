# Day 1 AM — Environment, Workspace, MuJoCo, ros2_control

## Objective
Before lunch on Day 1, the robot must exist in MuJoCo and must be controllable from ROS 2.

## Hard deliverable
You can run one launch file and confirm:
- MuJoCo opens,
- the robot loads correctly,
- `/joint_states` is published,
- a ROS 2 controller can move the arm,
- one camera topic or image callback works.

## Step 1 — Create workspace
Create a new colcon workspace.

Suggested layout:
```text
~/ws_vla_mvp/
  src/
```

Inside `src/`, clone:
- robot description package
- robot MoveIt config package
- `mujoco_ros2_control`
- your custom integration packages

## Step 2 — Install base dependencies
Install:
- ROS 2 Humble
- MoveIt 2 for Humble
- MuJoCo
- rosdep / colcon tools
- controller packages

## Step 3 — Add `mujoco_ros2_control`
Use `mujoco_ros2_control` as the simulator bridge.

Why this is the fastest path:
- it wraps MuJoCo as a `ros2_control` system interface,
- it lets you use standard ROS 2 controllers against MuJoCo,
- it supports MJCF/URDF-based workflows and demos.

## Step 4 — Pick the control interface
For the 2-day MVP, use:
- `joint_trajectory_controller`

Reason:
- simpler than tuning a pure velocity loop,
- easier to connect with MoveIt `move_group`,
- enough for collecting a first safe dataset.

## Step 5 — Load the robot in MuJoCo
Choose one of these two options:

### Option A — existing MuJoCo-ready robot
Use an existing MuJoCo/MJCF model for Panda.

### Option B — convert from URDF
Use the URDF-based route supported by `mujoco_ros2_control`.

Choose whichever gets the robot on screen faster.

## Step 6 — Bring up controllers
Minimum controllers:
- `joint_state_broadcaster`
- `joint_trajectory_controller`

## Step 7 — Camera output
For the MVP, one fixed camera is enough.
Record one image stream with a clear top/front view of:
- arm,
- table,
- obstacles,
- target region.

## Step 8 — Smoke test
Run these checks:
- robot starts in a valid configuration,
- joints move when a small trajectory is sent,
- no exploding physics,
- timestamps advance correctly,
- camera image can be saved to disk.

## Minimum success criteria
By the end of this block:
- [ ] MuJoCo is running
- [ ] robot is visible
- [ ] `/joint_states` exists
- [ ] controller is active
- [ ] one short trajectory executes
- [ ] one RGB image is saved

## If blocked
If the MuJoCo + controller layer is unstable, do **not** continue to MoveIt yet.
Fix only these first:
1. joint order,
2. joint limits,
3. controller activation,
4. basic image capture.
