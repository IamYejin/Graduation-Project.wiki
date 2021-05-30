## Camera Vision
<img src="https://user-images.githubusercontent.com/63957500/120109313-d9a17800-c1a3-11eb-829d-382607b64eca.gif" width="460px" height="260px"></img>

## How to make the above situation

Camera vision checks in real time where the turtlebot is currently located and displays the map.
And also display the screen that the raspi-camera is filming, unlike the previous that could only be seen in the rviz.

## Execution Step
1. [Remote PC] Run roscore <br>
   `$ roscore`  

1. [Turtlebot] Run bringup & raspicam <br>
   `$ roslaunch turtlebot3_bringup turtlebot3_robot.launch`     
   `$ roslaunch raspicam_node camerav2_1280x960.launch`     

1. [Remote PC] Run Web Video Server <br>
   `$ rosrun web_video_server web_video_server`        
   web_video_server provides a video stream of a ROS image transport topic that can be accessed via HTTP.

1. [Remote PC] Run Robot Pose Publisher <br>
   `$ rosrun robot_pose_publisher robot_pose_publisher`        
   robot_pose_publisher contains a ROS node that will publish the transform between the /base_link frame and the /map frame as a pose message. So we can see the turtlebot pose by triangle in the above video.

1. [Remote PC] Run rosbridge <br>
   `$ roslaunch rosbridge_server rosbridge_websocket.launch`        

1. [Remote PC] Run gotodoor_navigation.launch <br>
   `$ roslaunch grad_project gotodoor_navigation.launch`    
   gotodoor_navigation.launch includes gotohome/A/B/C and anywhere, which defines the navigation goal.