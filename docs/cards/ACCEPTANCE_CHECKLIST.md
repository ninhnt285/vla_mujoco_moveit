# Acceptance checklist for the 2-day MVP

## Simulation layer
- [ ] MuJoCo launches reliably
- [ ] robot appears with correct joint limits
- [ ] one fixed camera produces RGB frames
- [ ] `joint_state_broadcaster` is active
- [ ] `joint_trajectory_controller` is active

## MoveIt layer
- [ ] `move_group` launches
- [ ] MoveIt reads `/joint_states`
- [ ] RViz robot matches MuJoCo robot
- [ ] obstacle-free planning works
- [ ] a planned trajectory executes in MuJoCo

## Collision layer
- [ ] at least one box obstacle is inserted into planning scene
- [ ] planner avoids the obstacle in at least one test
- [ ] failed/blocked plans are logged correctly

## Dataset layer
- [ ] episode folder is created automatically
- [ ] RGB images are saved
- [ ] joint positions are saved
- [ ] joint velocities are saved
- [ ] end-effector pose is saved
- [ ] target pose is saved
- [ ] obstacle list is saved
- [ ] full planned trajectory is saved
- [ ] success/failure label is saved

## Validation layer
- [ ] manually inspect 5 episodes
- [ ] confirm image/state/action consistency
- [ ] confirm obstacle geometry matches recorded scene
- [ ] confirm saved action corresponds to observed motion

## Completion rule
Do not move to Servo or RLDS export until every box above is checked.
