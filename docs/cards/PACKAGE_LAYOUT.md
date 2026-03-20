# Recommended ROS 2 workspace package layout

```text
ws_vla_mvp/
  src/
    robot_description/
    robot_moveit_config/
    mujoco_ros2_control/
    vla_episode_runner/
    vla_scene_bridge/
    vla_dataset_logger/
    vla_bringup/
```

## Package responsibilities

### `robot_description`
Contains:
- URDF/Xacro
- meshes
- ros2_control tags
- robot semantic naming consistency

### `robot_moveit_config`
Contains:
- SRDF
- kinematics config
- joint limits
- controller config for MoveIt
- OMPL/planning config

### `mujoco_ros2_control`
Provides:
- MuJoCo-backed ros2_control system interface
- simulator bridge
- demos and examples

### `vla_scene_bridge`
Custom package.

Responsibilities:
- read obstacle definitions from MuJoCo or episode config,
- publish `CollisionObject` messages,
- clear/update scene on reset.

### `vla_episode_runner`
Custom package.

Responsibilities:
- reset scene,
- sample target,
- request motion plan,
- send trajectory to controller,
- notify logger.

### `vla_dataset_logger`
Custom package.

Responsibilities:
- save frames,
- save robot state,
- save actions,
- save episode metadata.

### `vla_bringup`
Contains launch files for:
- simulation only,
- simulation + MoveIt,
- full data collection pipeline.
```
