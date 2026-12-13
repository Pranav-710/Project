# ROS 2 C++ Robotics Examples

A collection of ROS 2 learning and prototyping nodes covering publish/subscribe communication, turtlesim motion, goal tracking and joystick control. The repository is an ament_cmake package named `cpp_pubsub`.

## Examples

| Source | Concept |
| --- | --- |
| [talker.cpp](src/talker.cpp), [listener.cpp](src/listener.cpp) | ROS 2 messaging |
| [straight.cpp](src/straight.cpp), [square.cpp](src/square.cpp), [spiral.cpp](src/spiral.cpp), [angle.cpp](src/angle.cpp) | Turtlesim motion commands |
| [gtg.cpp](src/gtg.cpp) | Pose feedback and goal tracking |
| [ps4.cpp](src/ps4.cpp) | Joystick-to-Twist conversion |
| [ps4_combined.cpp](src/ps4_combined.cpp) | Separate drive and arm command topics |
| [lidar_min_dist.cpp](src/lidar_min_dist.cpp), [gps_sub.cpp](src/gps_sub.cpp) | Sensor experiments |

Only the targets in [CMakeLists.txt](CMakeLists.txt) are currently built and installed. Some additional source files are exploratory and require target definitions and dependency review before use.

## Mini-projects

- [Go-to-goal controller](https://github.com/Pranav-710/ros2-go-to-goal): pose feedback and proportional steering in turtlesim.
- [GPS waypoint navigation and obstacle avoidance](https://github.com/Pranav-710/gps-waypoint-navigation): related GPS, IMU and LiDAR source examples.
- [Motion patterns](https://github.com/Pranav-710/ros2-motion-patterns): straight, square and spiral motion experiments.

## Build

Install ROS 2, colcon, rosdep and turtlesim for your distribution. In a fresh sourced ROS 2 terminal:

```bash
mkdir -p ~/robotics_examples_ws/src
cd ~/robotics_examples_ws/src
git clone https://github.com/Pranav-710/Project.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Do not place this package and the NOIR-26 cpp_pubsub package in the same colcon workspace: they share a package name.

## Run examples

Start the talker and listener in separate sourced terminals:

```bash
ros2 run cpp_pubsub talker
ros2 run cpp_pubsub listener
```

For simulated motion, start `ros2 run turtlesim turtlesim_node` in one terminal and `ros2 run cpp_pubsub square` in another. Inspect topics using `ros2 topic list -t`.

## Engineering status

Learning and prototype code. The build instructions are derived from the package manifest and CMake configuration, not a newly verified build. Review hard-coded parameters and joystick mappings before any hardware deployment.

## Related work

- [NOIR-26](https://github.com/Pranav-710/NOIR-26): Team Drishti competition rover workspace.
- [Arduino](https://github.com/Pranav-710/Arduino): embedded firmware experiments.

See the existing [LICENSE](LICENSE) for licensing terms.
