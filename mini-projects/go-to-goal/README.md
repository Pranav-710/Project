# Go-to-goal in ROS 2 (turtlesim)

The existing [gtg.cpp](../../src/gtg.cpp) implements proportional goal tracking using the simulated turtle pose.

## How it works

- Subscribe to /turtle1/pose (x, y, theta).
- Read a target coordinate from the terminal.
- Compute dx = goal_x - x, dy = goal_y - y and distance = sqrt(dx*dx + dy*dy).
- Desired heading = atan2(dy, dx).
- Publish a Twist with linear.x = distance and angular.z = 4 * (desired_heading - theta).
- Publish zero velocity near the goal.

## Run

Build the package as described in the [workspace README](../../README.md). Start turtlesim and the controller in separate sourced terminals:

```bash
ros2 run turtlesim turtlesim_node
ros2 run cpp_pubsub gtg
```

Enter a nonzero target inside the turtlesim workspace, for example x=8, y=8. This is a suggested simulation exercise, not a recorded test.

## Limitations and interview discussion

The original source uses blocking terminal input inside the pose callback, zero as a coordinate sentinel, an unusually small stop tolerance, and an unwrapped heading difference. Improvements would include nonblocking goal input, wrapping heading error to [-pi, pi], and limiting velocity. It is a goal-tracking controller, not a map-based path planner or obstacle-avoidance algorithm.

Explain pose feedback, atan2, heading error, proportional control and Twist messages.
