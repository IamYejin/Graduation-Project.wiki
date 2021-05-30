## Concept
**SLAM (Simultaneous localization and mapping)** is a technique used in self-driving vehicles/robots to map the surroundings and recognize their location within the map at the same time.
This is a concept used in robotics, and SLAM algorithms allow vehicles to map unknown environments.
Using a map made of SLAM, robots can use that map to perform tasks such as path planning and obstacle avoidance.

## Execution Step
Before start SLAM, install the below packages.        
`$ sudo apt-get install ros-kinetic-gmapping`          
`$ sudo apt-get install ros-kinetic-map-server`   

1. [Remote PC] Run roscore <br>
   `$ roscore`     

   <img src="https://user-images.githubusercontent.com/63957500/120106000-43b32080-c196-11eb-8373-f4a9b9ff176e.png" width="460px" height="260px"></img>

1. [Turtlebot] Run bringup <br>
   `$ roslaunch turtlebot3_bringup turtlebot3_robot.launch`     

1. [Remote PC] Run Teleoperation Node <br>
   `$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`        

   <img src="https://github.com/IamYejin/Graduation-Project/blob/main/wiki_img/SLAM%20Teleoperation%20Node.PNG?raw=true" width="460px" height="260px"></img>

1. [Remote PC] Start SLAM Node <br>
   `$ roslaunch turtlebot3_slam turtlebot3_slam.launch`        

   <img src="https://github.com/IamYejin/Graduation-Project/blob/main/wiki_img/SLAM%20node.PNG?raw=true" width="460px" height="260px"></img>

1. [Remote PC] Move turtlebot using keyboard <br>              

   <img src="https://user-images.githubusercontent.com/63957500/120106710-25025900-c199-11eb-8368-859df669a745.gif" width="460px" height="260px"></img>

1. Save map to files <br>
   `$ rosrun map_server map_saver -f ~/[map name]` <br>
   The map will be saved to "[map name].pgm" and "[map name]".yaml

