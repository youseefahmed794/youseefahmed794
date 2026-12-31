# Youssef Ahmed Hamed AbdelTawwab

**Mechatronics Engineer | Robotics Software, Autonomous Systems & Physical AI**

I build and evaluate robotics software using ROS 2, C++17 and Python, focusing on mobile-robot state estimation, trajectory tracking, navigation, simulation, perception and repeatable testing. My research interests include robust autonomy under wheel slip, contact uncertainty, embedded AI and embodied AI.

[Research portfolio](https://youseefrobotics.youseefahmed794.workers.dev/) · [Hire me / project case studies](https://youseefrobotics.youseefahmed794.workers.dev/hire/) · [LinkedIn](https://www.linkedin.com/in/yousef-ahmed-609517320/)

## Start here: Autonomous mobile robot in Gazebo

[Watch the 97-second recorded simulation](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/releases/tag/demo-gazebo-tracking-2026-12) · [Reproduce the tagged source](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/tree/demo-gazebo-tracking-2026-12#gazebo-and-remaining-work)

A differential-drive robot follows a figure-eight in Gazebo Harmonic, with RViz and live telemetry side by side. The project contains 3,000 stateful C++/Python controller comparisons; demo tracking measurements are being revalidated.

## Selected engineering projects

- **[AMR tracking, sensor fusion & telemetry](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry)** — ROS 2 Jazzy, C++17 nonlinear controller, six-state wheel/IMU estimator, WebSocket telemetry, controller comparisons and documented wheel-slip limitations. [Merged PR #5](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/pull/5) has [104 verified pre-merge regression checks](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/actions/runs/52983882365) on identical merged file contents; [separate main ROS 2 CI](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/actions/runs/52985620102) also passed 104 tests with zero reported errors, failures or skips.
- **[LiDAR SLAM & Nav2 navigation](https://github.com/youseefahmed794/ros2-amr-slam-navigation)** — SLAM Toolbox, AMCL and Nav2 integration in Gazebo Harmonic. [Recorded simulation demo](https://github.com/youseefahmed794/ros2-amr-slam-navigation/releases/tag/demo-cloud-simulation-2026-12). Localization benchmark reference-frame and timestamp checks are still being validated. [Merged PR #12](https://github.com/youseefahmed794/ros2-amr-slam-navigation/pull/12) passed [main ROS 2 CI](https://github.com/youseefahmed794/ros2-amr-slam-navigation/actions/runs/52986341086) (45 pytest, 39 colcon-reported tests; not additive unique tests). Separate [pre-merge archive audit](https://github.com/youseefahmed794/ros2-amr-slam-navigation/actions/runs/52985967901) passed 10 tests; no new navigation or hardware run.
- **[6-DOF manipulation and grasping](https://github.com/youseefahmed794/ros2-manipulation-grasping)** — inverse kinematics, quintic/SLERP trajectories, 3D perception and simulated pick-and-place sequencing. [Main ROS 2 CI](https://github.com/youseefahmed794/ros2-manipulation-grasping/actions/runs/52985328519): 34 Python tests, successful colcon build and 8/8 CTest targets. Tests are not evidence of physical grasp/contact validation.
- **[Quadruped locomotion & robot learning](https://github.com/youseefahmed794/sim2real-robot-rl)** — MuJoCo experiments comparing classical locomotion control with PPO and domain randomization. The learned PPO policy did not achieve forward locomotion; the classical baseline supports further experiments. [Main CPU CI](https://github.com/youseefahmed794/sim2real-robot-rl/actions/runs/52985448456): 122 tests and a bounded contextual-bandit learning check; not a fresh full locomotion-training run.
- **[Fire and smoke detection](https://github.com/youseefahmed794/fire-smoke-detection)** — local CPU video processing using OpenCV and Ultralytics YOLO, annotated output and JSON summaries; 31 historical automated tests with mocked models. [Merged integration PR #4](https://github.com/youseefahmed794/fire-smoke-detection/pull/4) passed 23 targeted checks before merge ([CLI/EOF](https://github.com/youseefahmed794/fire-smoke-detection/actions/runs/52969388478), [synthetic evaluator](https://github.com/youseefahmed794/fire-smoke-detection/actions/runs/52969388488)) on identical merged file contents. No new real-model runtime or detection-accuracy claim.
- **[Vehicle and plate detection](https://github.com/youseefahmed794/vehicle-plate-monitor)** — CPU image/video bounding-box detection with user-supplied weights, annotated media and structured JSON outputs. [Merged PR #1](https://github.com/youseefahmed794/vehicle-plate-monitor/pull/1) passed [6 mocked media-output integrity tests before merge](https://github.com/youseefahmed794/vehicle-plate-monitor/actions/runs/52804307583). No OCR, identity recognition, or real-model validation claim.

The robotics results listed here are simulated. Project technical reports and reproducible experiments are not peer-reviewed publications or production/hardware validation.

## Additional public projects

- **[Quantum Warehouse](https://github.com/youseefahmed794/quantum-warehouse)** — exploratory two-robot task allocation: exact enumeration, greedy assignment and CPU statevector QAOA across five six-job scenarios. The benchmark has no demonstrated practical or timing advantage on a QPU and is not a robot deployment. [Merged integration PR #4](https://github.com/youseefahmed794/quantum-warehouse/pull/4) passed [pre-merge CI](https://github.com/youseefahmed794/quantum-warehouse/actions/runs/52969356491) and [main CI](https://github.com/youseefahmed794/quantum-warehouse/actions/runs/52983294261): 15 tests, CPU Qiskit proof and benchmark CLI.
- **[ROS 2 motion decision logger](https://github.com/youseefahmed794/robotics-practice)** — a small log-only distance subscriber, not motor control. [Merged PR #2](https://github.com/youseefahmed794/robotics-practice/pull/2) passed [9 offline tests and 7 synthetic ROS 2 Jazzy transport fixtures before merge](https://github.com/youseefahmed794/robotics-practice/actions/runs/52970009280), including invalid-input handling and bounded node cleanup.

CI results are labeled by main or exact pre-merge scope. The motion decision logger and vehicle-media checks are pre-merge evidence, not separate main CI runs. None establishes hardware reliability, production readiness or real-world robot motion.

## Research preprint

- **[When is open-loop probing enough? A matched-budget study of planar pushing under friction and mass shifts](https://doi.org/10.21203/rs.3.rs-12240849/v1)** — Research Square, posted 29 December 2026. Simulation-only preprint; not peer reviewed or hardware validated.

## Available for work

Early-career robotics software, autonomy, research engineering and scoped freelance projects: ROS 2 integration, Gazebo simulation, C++/Python prototyping, automated software testing, telemetry and offline computer vision.

[View case studies and contact](https://youseefrobotics.youseefahmed794.workers.dev/hire/).
