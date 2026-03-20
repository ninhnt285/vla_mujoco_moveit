# Suggested ROS 2 topics and message flow

## Core topics

### From ros2_control / simulation
- `/joint_states`
- `/tf`
- `/tf_static`

### Controller execution
- `/joint_trajectory_controller/joint_trajectory`

### Camera
- `/sim/camera/rgb`

### Planning scene
- `/collision_object`
- `/planning_scene`

### Optional orchestration
- `/vla/episode_reset`
- `/vla/episode_status`
- `/vla/current_goal`

## Message flow
```text
MuJoCo
  -> ros2_control state interfaces
  -> /joint_states
  -> MoveIt current state

MuJoCo obstacles
  -> vla_scene_bridge
  -> /collision_object or /planning_scene
  -> MoveIt planning scene

MoveIt plan
  -> JointTrajectory
  -> joint_trajectory_controller
  -> MuJoCo execution

MuJoCo camera
  -> /sim/camera/rgb
  -> vla_dataset_logger
```

## Logging note
For the 2-day MVP, it is acceptable to bypass ROS image transport and save frames directly inside the orchestrator process if that is faster.
