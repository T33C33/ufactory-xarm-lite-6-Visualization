# TeeCee — Task 4 Workspace (task4_ws)

This repository is a ROS workspace for the "TeeCee — Task 4" exercises used in Aurora Robotics Training. The instructions herein are written to whomever wants to clone this project to their own machine, build it, and run the included packages.

Quick start (clone + build)
- Clone the repository (replace <repo-url> with the actual URL):
    - git clone <repo-url> teecee-task-4
    - cd teecee-task-4/task4_ws
- Choose your ROS distribution (see Prerequisites) and follow the appropriate build steps below.

Prerequisites
- Ubuntu (recommended) matching your ROS distro.
- ROS1 (Melodic/Noetic) or ROS2 (Foxy/Galactic/Humble) installed.
- Python matching your ROS distro (python3 for modern ROS1/ROS2).
- Standard tools: git, build-essential, python3-venv (optional), rosdep.

Inspect the workspace
- From the workspace root:
    - ls -la .
    - tree -L 2   # if tree is installed
- To list packages:
    - ROS1: source devel/setup.bash && rospack list
    - ROS2: source install/setup.bash && ros2 pkg list

Install dependencies
- From the workspace root:
    - rosdep update
    - rosdep install --from-paths src --ignore-src -r -y

Build instructions

ROS1 (catkin)
1. From workspace root:
     - catkin_make    OR    catkin build
2. Source the workspace:
     - source devel/setup.bash

ROS2 (colcon)
1. From workspace root:
     - colcon build --symlink-install
2. Source the workspace:
     - source install/setup.bash

Run (examples)
- Replace <package> and <launch_file> with the actual package and launch file names found in src/.

ROS1:
- Run a launch file:
    - roslaunch <package> <launch_file>.launch
- Run a node directly:
    - rosrun <package> node_executable

ROS2:
- Run a launch file:
    - ros2 launch <package> <launch_file>.py
- Run a node directly:
    - ros2 run <package> node_executable

Common notes
- Start ROS1 core if needed:
    - roscore
- Visualize topics:
    - ROS1: rostopic list / rqt_graph
    - ROS2: ros2 topic list / rqt_graph
- Check logs:
    - ~/.ros/log or package-specific build logs under build/

Testing & linting
- ROS1 tests: rostest / rostest <pkg> <test_file>.launch
- ROS2 tests: colcon test
- Linters: flake8 (Python), ament_lint (ROS2) / catkin_lint (ROS1)

Troubleshooting
- Missing dependencies:
    - rosdep install --from-paths src --ignore-src -r -y
- Build failures:
    - Inspect build/<pkg>/log or console output.
    - Clean and rebuild:
        - rm -rf build/ devel/ install/ && rebuild
- Environment not found:
    - Ensure you sourced devel/setup.bash (ROS1) or install/setup.bash (ROS2).

How to document the actual contents
1. From workspace root run:
     - tree -L 2  (or ls -R)
2. Replace the "Expected repository layout" in this README with the real output.
3. Update run/build instructions with actual package and launch file names.

License & maintainers
- Add or update the repository license (e.g., MIT, Apache-2.0).
- Maintainer: TeeCee / Aurora Robotics Training
- Please open issues or pull requests in the upstream repository for corrections or improvements.

Repository layout (example — adjust to match your clone)
- task4_ws/
    - src/          # ROS packages (replace with actual package names)
    - build/
    - devel/        # ROS1
    - install/      # ROS2
    - README.md
    - scripts/

Maintainer contact: TeeCee / Aurora Robotics Training
