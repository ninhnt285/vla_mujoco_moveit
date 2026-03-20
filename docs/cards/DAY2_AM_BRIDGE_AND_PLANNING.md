# Day 2 AM — Planning scene bridge and collision-aware planning

## Objective
By lunch on Day 2, MoveIt must see the same obstacles as MuJoCo and produce collision-free motion around them.

## Hard deliverable
A custom bridge node publishes obstacle geometry from the MuJoCo scene into MoveIt's planning scene.

## Scope cut for speed
For the MVP:
- only support **boxes** first,
- only support **static obstacles** first,
- publish a full obstacle set on reset,
- do not optimize diff updates yet.

## Step 1 — Define obstacle schema
Use a tiny internal schema like:
```yaml
id: box_0
type: box
size: [sx, sy, sz]
pose:
  position: [x, y, z]
  orientation: [qx, qy, qz, qw]
```

## Step 2 — Read obstacle states from MuJoCo
From the MuJoCo side, extract for each obstacle:
- object name,
- size,
- world pose.

## Step 3 — Publish to MoveIt
Implement `mujoco_scene_bridge`.

Responsibilities:
- on episode reset, clear previous collision objects,
- publish the current obstacle set,
- optionally republish once after 0.5–1.0 s for safety.

## Step 4 — Collision planning test
Create a test scene:
- one box between start and goal,
- planner must detour around the box.

Run three tests:
1. no obstacle -> straight/simple plan,
2. obstacle blocking direct path -> detour,
3. obstacle too close -> planning failure or alternate route.

## Step 5 — Integrate into episode runner
Episode runner now does:
1. reset scene,
2. publish collision objects,
3. sample goal pose,
4. plan,
5. execute,
6. log everything.

## Step 6 — Save planning metadata
For each episode save:
- start joint state,
- goal pose,
- obstacle list,
- planner success/failure,
- full planned trajectory.

## Minimum success criteria
By the end of this block:
- [ ] collision objects appear in MoveIt
- [ ] planner avoids at least one blocking box
- [ ] obstacle metadata is saved per episode
- [ ] failed plans are also logged

## Stretch goal
If the bridge is done early, start a simple Servo branch for local collision-aware control. This is optional and should not block the MVP.
