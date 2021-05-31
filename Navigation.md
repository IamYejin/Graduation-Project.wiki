## Concept
**Navigation** is to move the robot from one location to the specified destination in a given environment. For this purpose, a map that contains geometry information of furniture, objects, and walls of the given environment is required. As described in the previous SLAM, the map was created with the distance information obtained by the sensor and the pose information of the robot itself. 

## Execution Step
Before start Navigation, install the below packages.        
`$ sudo apt-get install ros-kinetic-navigation`           

1. [Remote PC] Run roscore <br>
   `$ roscore`     

   <img src="https://user-images.githubusercontent.com/63957500/120106000-43b32080-c196-11eb-8373-f4a9b9ff176e.png" width="460px" height="260px"></img>

1. [Turtlebot] Run bringup & raspicamera <br>
   `$ roslaunch turtlebot3_bringup turtlebot3_robot.launch`     
   `$ roslaunch raspicam_node camerav2_1280x960.launch`     

1. [Remote PC] Start Navigation Node <br>
   `$ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/[map name].yaml`        

   <img src="https://user-images.githubusercontent.com/63957500/120107083-8e369c00-c19a-11eb-8068-b6ca4a937e88.png" width="460px" height="260px"></img>

1. [Remote PC] Set Nav Goal to turtlebot move <br>    

   > Existing turtlebots had to **select Navigation Goal directly on the map** through Rviz

   <img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/navigation/2d_nav_goal_button.png"></img>

   > We can move the turtlebot to Navigation Goal **by button**.

   <img src="https://user-images.githubusercontent.com/63957500/120107465-12d5ea00-c19c-11eb-882b-2c0bb25b2c3c.gif" width="460px" height="260px"></img>