### SLAM
### Concept
**SLAM (Simultaneous localization and mapping)** is a technique used in self-driving vehicles/robots to map the surroundings and recognize their location within the map at the same time.
This is a concept used in robotics, and SLAM algorithms allow vehicles to map unknown environments.
Using a map made of SLAM, robots can use that map to perform tasks such as path planning and obstacle avoidance.

### Execution Step
1. Run SlAM Node
`$ roscore`

`$ export TURTLEBOT3_MODEL=burger`
`$ roslaunch turtlebot3_slam turtlebot3_slam.launch`

`$ export TURTLEBOT3_MODEL=burger`
`$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

`$ rosrun map_server map_saver -f ~/map`
