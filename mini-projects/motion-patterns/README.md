# Turtlesim motion patterns

Simple ROS 2 C++ motion experiments using velocity commands and timers.

| Source | Exercise |
| --- | --- |
| [straight.cpp](../../src/straight.cpp) | Straight motion |
| [square.cpp](../../src/square.cpp) | Square trajectory |
| [spiral.cpp](../../src/spiral.cpp) | Spiral motion |
| [generic.cpp](../../src/generic.cpp) | Repeated straight and turning segments |

Start turtlesim in one sourced terminal and run a built executable in another, e.g. `ros2 run cpp_pubsub square`. Run only one command publisher at a time.

Discuss linear and angular velocity, timer callbacks, open-loop motion versus pose feedback, and why real wheels may not reproduce the simulated trajectory.
