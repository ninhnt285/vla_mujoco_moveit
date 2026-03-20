# Day 1 PM — MoveIt bring-up and obstacle-free planning

## Objective
By the end of Day 1, MoveIt must plan for the same robot that MuJoCo is simulating.

## Hard deliverable
You can:
- launch `move_group`,
- see the robot in RViz,
- read current joint state from `/joint_states`,
- plan from the current state to a target pose,
- execute that trajectory through the ROS 2 controller into MuJoCo.

## Step 1 — Prepare MoveIt config
Use a working config package for the robot.

Must match MuJoCo exactly in:
- joint names,
- joint order,
- base frame,
- end-effector frame,
- limits.

## Step 2 — Start core nodes
Minimum launch stack:
- `robot_state_publisher`
- `move_group`
- RViz (optional but strongly recommended)
- controller manager + active trajectory controller

## Step 3 — Verify current state flow
MoveIt should read current state from `/joint_states`.

Quick checks:
- moving MuJoCo manually updates the RViz robot,
- no missing transforms,
- no stale-state warnings.

## Step 4 — Obstacle-free plan test
Use a simple target pose in front of the robot.

Test sequence:
1. read current state,
2. set goal pose,
3. call planner,
4. receive `JointTrajectory`,
5. execute,
6. verify MuJoCo follows the motion.

## Step 5 — Write the first orchestrator node
Create a minimal node or script:
- input: target pose,
- output: planned trajectory,
- send trajectory to controller.

This will later become the episode runner.

## Step 6 — Save a first debug record
For one successful plan, save:
- start joint state,
- target pose,
- resulting planned trajectory,
- 5–10 RGB frames during execution.

## Minimum success criteria
By the end of Day 1:
- [ ] MoveIt launches
- [ ] current state is read from MuJoCo/ROS
- [ ] one valid plan is found
- [ ] one planned trajectory executes in MuJoCo
- [ ] debug frames are saved

## If there is extra time on Day 1
Add one box as a static obstacle in RViz or via `PlanningSceneInterface` just to confirm the planner responds to collision geometry.
