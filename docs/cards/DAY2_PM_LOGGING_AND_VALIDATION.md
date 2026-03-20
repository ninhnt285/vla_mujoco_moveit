# Day 2 PM — Dataset logger, validation, and export

## Objective
Finish Day 2 with a repeatable data-collection loop and a dataset folder that can be inspected immediately.

## Final output format for MVP
Use the simplest inspectable format first:
```text
dataset/
  episode_000001/
    frames/
      000000.png
      000001.png
      ...
    episode.json
  episode_000002/
    ...
```

## Suggested `episode.json` structure
```json
{
  "episode_id": 1,
  "success": true,
  "robot": "panda",
  "camera": "front_fixed",
  "goal_pose": {...},
  "obstacles": [...],
  "steps": [
    {
      "t": 0.00,
      "image_path": "frames/000000.png",
      "q": [...],
      "dq": [...],
      "ee_pose": {...},
      "action_type": "joint_trajectory_waypoint",
      "action": [...]
    }
  ],
  "trajectory": {...}
}
```

## Step 1 — Define what to log every step
Required fields:
- timestamp,
- RGB path,
- joint positions,
- joint velocities,
- end-effector pose,
- current target pose,
- current episode obstacle list,
- action or next waypoint,
- plan success/failure.

## Step 2 — Synchronization rule
For the MVP, use one controller/render loop and save in a single orchestrator process.
That is less elegant, but faster and safer than building a fully asynchronous logger in 2 days.

## Step 3 — Episode manager
Implement:
- `reset_episode()`
- `spawn_or_randomize_obstacles()`
- `sample_goal()`
- `plan_and_execute()`
- `save_episode()`

## Step 4 — Generate pilot data
Generate:
- 20 successful episodes,
- 10 failed/blocked episodes if possible.

Do not chase scale yet. First prove the pipeline is correct.

## Step 5 — Manual validation
Inspect at least 5 random episodes and verify:
- images match the recorded states,
- target pose is reasonable,
- obstacle geometry matches the scene,
- the saved trajectory actually corresponds to the observed motion,
- failed episodes are labeled correctly.

## Step 6 — Export summary
Create a summary file such as:
```json
{
  "num_episodes": 30,
  "num_success": 20,
  "num_fail": 10,
  "avg_steps": 43
}
```

## Minimum success criteria
By the end of Day 2:
- [ ] repeated episode generation works
- [ ] at least 20 episodes saved
- [ ] each episode has images + states + actions
- [ ] at least one cluttered obstacle scene is handled safely
- [ ] sample episodes were manually verified

## After Day 2
Only after this MVP is stable should you move to:
- MoveIt Servo,
- velocity supervision,
- RLDS/LeRobot export,
- domain randomization,
- dynamic obstacles.
