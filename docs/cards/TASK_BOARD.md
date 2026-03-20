# 2-Day task board

## Day 1 AM
- [ ] create workspace
- [ ] install dependencies
- [ ] clone `mujoco_ros2_control`
- [ ] bring up robot in MuJoCo
- [ ] activate `joint_state_broadcaster`
- [ ] activate `joint_trajectory_controller`
- [ ] save one RGB frame

## Day 1 PM
- [ ] launch MoveIt config
- [ ] verify `/joint_states` in MoveIt
- [ ] obstacle-free plan succeeds
- [ ] execute trajectory in MuJoCo
- [ ] save debug episode

## Day 2 AM
- [ ] create scene bridge node
- [ ] publish one box obstacle
- [ ] verify obstacle in RViz/MoveIt
- [ ] plan around obstacle
- [ ] log obstacle metadata

## Day 2 PM
- [ ] implement episode runner
- [ ] implement logger
- [ ] generate 20+ episodes
- [ ] validate 5 random episodes
- [ ] write dataset summary

## Stretch goals
- [ ] add MoveIt Servo
- [ ] add velocity supervision
- [ ] export LeRobot or RLDS converter stub
