### Package
Create our own package(named [grad_project](https://github.com/IamYejin/Graduation-Project)) to launch file.

> Create Package

`cd ~/catkin_ws/src`        

`catkin_create_pkg grad_project std_msgs rospy roscpp`        

<img src="https://user-images.githubusercontent.com/63957500/119086582-a2fb8d00-ba40-11eb-9862-394488d067fd.png" width="460px" height="260px"></img>

<br>

> Update files

Modify package.xml and CMakeLists.txt like below link

###### (1) [package.xml](https://github.com/IamYejin/Graduation-Project/blob/main/package.xml)

###### (2) [CMakeLists.txt](https://github.com/IamYejin/Graduation-Project/blob/main/CMakeLists.txt)

<br>

> Build Packages

`cd ~/catkin_ws/`

`catkin_make`      

<br>

> Create Folder

In scripts Folder(button_control.html / video.html)

###### (1) [button_control.html]

###### (2) [video.html]

<br>

In src Folder(robot2_listener.py / gotohome.py)

###### (1) [robot2_listener.py]

###### (2) [gotohome.py]

<br>

In launch Folder(robot2.launch / turtlebot.launch / gotodoor_bringup.launch / gotodoor_navigation.launch)

###### (1) [robot2.launch]

###### (2) [turtlebot.launch]

###### (3) [gotodoor_bringup.launch]

###### (4) [gotodoor_navigation.launch]