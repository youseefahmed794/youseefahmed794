# Youseef Abdel Tawwab

**Mechatronics Engineer | Robotics Software, Autonomous Systems & Embodied AI**

I build and evaluate autonomous robotics software in ROS 2, C++, Python, and MuJoCo — focusing on state estimation under contact uncertainty (wheel slip, friction changes, pushing), trajectory tracking, navigation, and manipulation.

[Research Portfolio](https://youseefrobotics.youseefahmed794.workers.dev/) · [Hiring Portfolio](https://youseefrobotics.youseefahmed794.workers.dev/hire/) · [LinkedIn](https://www.linkedin.com/in/yousef-ahmed-609517320/)

## Start here: AMR trajectory tracking in Gazebo

[Watch the 97-second demo](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/releases/tag/demo-gazebo-tracking-2026-12) · [Reproduce the run from the tagged source](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry/tree/demo-gazebo-tracking-2026-12#gazebo-and-remaining-work)

See a differential-drive robot follow a figure-eight in Gazebo Harmonic, with RViz and live telemetry side by side. The recorded ROS 2 Jazzy run achieved **7.5 cm tracking RMSE** (`0.057 m` post-startup in matched runs). Simulation only, not hardware validation.

## Featured robotics & embodied AI projects

- **[AMR trajectory tracking, sensor fusion & digital twin](https://github.com/youseefahmed794/ros2-amr-tracking-fusion-telemetry)** — Lyapunov-style nonlinear tracking (C++17), six-state wheel–IMU velocity/gyro-bias EKF with conservative consider-pose update, Gazebo Harmonic tracking demo, and a 560-trial excitation-gated digital twin slip-observability study.
- **[6-DOF robotic manipulation & grasping](https://github.com/youseefahmed794/ros2-manipulation-grasping)** — C++17 DLS inverse kinematics (with tilted-flange TCP fix), quintic/SLERP trajectories, 3D point-cloud perception (`PointCloud2`), feedback-gated pick-and-place FSM, and Gazebo Harmonic demo (`1.19 mm` single-run pad offset).
- **[LiDAR SLAM & Nav2 warehouse navigation](https://github.com/youseefahmed794/ros2-amr-slam-navigation)** — Gazebo Harmonic warehouse simulation with SLAM Toolbox, AMCL (`map`-frame) evaluation, Nav2 path planning/control, and archived runtime validation cases.
- **[Quadruped locomotion & PPO evaluation (MuJoCo)](https://github.com/youseefahmed794/sim2real-robot-rl)** — MuJoCo 3.17 study comparing an onboard-gyro `TrackingTrotController` baseline against repaired PyTorch PPO across `0–40 ms` action latency and six held-out domain-randomization suites.
- **[Quantum Warehouse (side study)](https://github.com/youseefahmed794/quantum-warehouse)** — Exploratory comparison of exact search, greedy dispatch, and CPU statevector QAOA simulation for two-robot task allocation (no claimed quantum advantage).

*(Additional research on budgeted probing in planar pushing — PushLab — is in preparation for public release.)*

**Open to** robotics software, autonomy, embodied AI, and research engineering opportunities.
