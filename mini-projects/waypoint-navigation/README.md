# GPS waypoint navigation and obstacle avoidance

A robot project using GPS for position, an IMU for heading and LiDAR for detecting obstacles. The linked sources document related navigation and sensor experiments; the exact standalone robot firmware and test logs are not included here.

## Available source

- [GPS and IMU subscriber](../../src/gps_sub.cpp): receives latitude, longitude and heading.
- [LiDAR minimum-distance experiment](../../src/lidar_min_dist.cpp): examines scan ranges and reports nearest reading.
- [Team Drishti RADO navigation](https://github.com/Pranav-710/NOIR-26/blob/main/src/cpp_pubsub/src/rado_final.cpp): collaborative competition implementation using GPS, UTM coordinates, IMU heading, LiDAR and cone detections.

The competition node is team work, not a claim of sole authorship or the exact original standalone bot.

## Principle

1. Convert target and current GPS coordinates to a common local metric frame.
2. Find the relative displacement and desired bearing.
3. Compare the target bearing with measured IMU heading.
4. Use forward and angular velocity to approach the waypoint.
5. Check LiDAR ranges and adjust motion or stop when an obstacle is present.

This is waypoint guidance with reactive obstacle avoidance. It is not A*, Dijkstra, a global route planner or SLAM.

## Interview notes

Know latitude/longitude versus metric coordinates, heading convention, angle wrapping, LiDAR range and scan angle, and how a Twist command controls a differential drive. Explain how GPS noise, heading calibration and obstructed paths affect the robot. No measured accuracy or obstacle-avoidance success rate is claimed.
