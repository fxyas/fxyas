# Mohammed Fayas MV

**Robotics Software Engineer · Autonomous Mobile Robots · ROS 2 & Nav2**

I work on mobile robots, from sensor drivers and motor control to mapping, obstacle avoidance and docking. My industrial AMR work includes Nav2 tuning, LiDAR and depth cameras, battery integration and diagnostics for operators.

[LinkedIn](https://www.linkedin.com/in/mohammed-fayas-mv/) · [Email](mailto:fayasmvofficial@gmail.com)

## [How much farther should a robot travel for a wider aisle?](https://github.com/fxyas/clearance_planner)

A C++17 global planner for Nav2 on ROS 2 Jazzy. In a synthetic warehouse test, the robot gained **20 cm of minimum obstacle margin** by taking a **1.12 m longer route**. The wider route also took more work to find, with 6,116 cell expansions compared with 161.

[![Distance-only and cost-aware A* paths on the same synthetic map](https://raw.githubusercontent.com/fxyas/clearance_planner/main/bench/routes.png)](https://github.com/fxyas/clearance_planner)

[Reproduce the benchmark](https://github.com/fxyas/clearance_planner#reproduce-without-ros) · [Review the C++ search](https://github.com/fxyas/clearance_planner/blob/main/src/search.hpp) · [See the ROS integration and 200-grid Dijkstra tests](https://github.com/fxyas/clearance_planner/blob/main/tests/search.cpp)

## More robotics projects

| Project | What to look for |
|---|---|
| [Mobile robot navigation](https://github.com/fxyas/navigation_robot) | Custom differential-drive model in Gazebo, LiDAR mapping with SLAM Toolbox and Cartographer, and a TurtleBot3 Nav2 example on a saved map. |
| [Self-balancing robot](https://github.com/fxyas/Self-Balancing-Robot) | Hardware videos of PID tuning and recovery after a disturbance. ROS 2 velocity commands connect the joystick to the robot. |
| [Hand-eye calibration](https://github.com/fxyas/hand_eye_callibration) | Five OpenCV solvers, calibration error reporting and ArUco marker targets for a robot arm. |
| [UBot arm vision](https://github.com/fxyas/UBot_arm) | ROS 2 camera publisher and marker pose estimation from a calibrated USB camera. |

**Tools** · C++, Python, Linux, TF2, RViz, Gazebo, OpenCV, ESP32, Arduino, CAN and serial communication

**Education** · PG Diploma in ROS, iHub (2025) · BCA in Robotics, AI & ML, Yenepoya University (2021–2024)
