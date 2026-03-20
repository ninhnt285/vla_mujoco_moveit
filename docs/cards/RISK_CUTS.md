# Scope cuts and risk control for the 2-day sprint

## What we intentionally cut
To fit into 2 days, we do **not** require:
- dynamic obstacles,
- MoveIt Servo in the main path,
- multi-camera logging,
- depth/segmentation,
- analytic collision margins,
- RLDS conversion,
- full fine-tuning pipeline,
- multi-robot support.

## Main risks

### Risk 1 — Robot model mismatch
Symptom:
- MoveIt and MuJoCo disagree about joint names, limits, or frames.

Mitigation:
- validate joint names and order first,
- compare a known pose in both systems.

### Risk 2 — Controller mismatch
Symptom:
- MoveIt plan exists but controller rejects or poorly tracks it.

Mitigation:
- use `joint_trajectory_controller` first,
- avoid velocity-only control in the MVP.

### Risk 3 — Planning scene mismatch
Symptom:
- obstacle exists in MuJoCo but not in MoveIt.

Mitigation:
- publish only simple boxes first,
- verify in RViz before any batch data run.

### Risk 4 — Logging drift
Symptom:
- saved image does not match recorded state.

Mitigation:
- use one orchestrator loop,
- save images and state in the same step callback.

## Triage rule
If you are behind schedule, keep only this path alive:
1. MuJoCo running,
2. MoveIt planning,
3. one box obstacle,
4. one successful episode logger.
