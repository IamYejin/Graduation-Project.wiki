### SLAM
### Concept
**SLAM (Simultaneous localization and mapping)** is a technique used in self-driving vehicles/robots to map the surroundings and recognize their location within the map at the same time.
This is a concept used in robotics, and SLAM algorithms allow vehicles to map unknown environments.
Using a map made of SLAM, robots can use that map to perform tasks such as path planning and obstacle avoidance.

### Execution Step
1. Run SlAM Node <br>
   `$ roscore`
   ![roscore실행 화면](https://)

1. Launch SLAM Node <br>
   `$ export TURTLEBOT3_MODEL=waffle_pi` <br>
   `$ roslaunch turtlebot3_slam turtlebot3_slam.launch`
   ![slam node실행화면](https://github.com/IamYejin/Graduation-Project/blob/main/wiki_img/SLAM%20Teleoperation%20Node.PNG?raw=true)

1. Run Teleoperation Node <br>
   `$ export TURTLEBOT3_MODEL=waffle_pi` <br>
   `$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`
   ![Teleoperation Node](https://github.com/IamYejin/Graduation-Project/blob/main/wiki_img/SLAM%20Teleoperation%20Node.PNG?raw=true)

1. Save the Map <br>
   `$ rosrun map_server map_saver -f ~/map`
