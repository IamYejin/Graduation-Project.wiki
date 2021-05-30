## Package
Create our own package(named [grad_project](https://github.com/IamYejin/Graduation-Project)) to launch file.

* Create Package          
`cd ~/catkin_ws/src`            
`catkin_create_pkg grad_project std_msgs rospy roscpp`         
<br><img src="https://user-images.githubusercontent.com/63957500/119086582-a2fb8d00-ba40-11eb-9862-394488d067fd.png" width="460px" height="260px"></img>

* Update files(Modify package.xml and CMakeLists.txt like below link)           
(1) [package.xml](https://github.com/IamYejin/Graduation-Project/blob/main/package.xml)           
(2) [CMakeLists.txt](https://github.com/IamYejin/Graduation-Project/blob/main/CMakeLists.txt)

* Build Packages            
`cd ~/catkin_ws/`      
`catkin_make`      

* Create Folder             
  > scripts([button_control.html](https://github.com/IamYejin/Graduation-Project/blob/main/scripts/button_control.html) / [video.html](https://github.com/IamYejin/Graduation-Project/blob/main/scripts/video.html))                 

  > src([robot2_listener.py](https://github.com/IamYejin/Graduation-Project/blob/main/src/robot2_listener.py) / [gotohome.py](https://github.com/IamYejin/Graduation-Project/blob/main/src/gotohome.py) / [gotoA.py](https://github.com/IamYejin/Graduation-Project/blob/main/src/gotoA.py) / [gotoB.py](https://github.com/IamYejin/Graduation-Project/blob/main/src/gotoB.py) / [gotoC.py](https://github.com/IamYejin/Graduation-Project/blob/main/src/gotoC.py))

  > launch([robot2.launch](https://github.com/IamYejin/Graduation-Project/blob/main/launch/robot2.launch) / [turtlebot.launch](https://github.com/IamYejin/Graduation-Project/blob/main/launch/turtlebot.launch) / [gotodoor_navigation.launch](https://github.com/IamYejin/Graduation-Project/blob/main/launch/gotodoor_navigation.launch)) 

  <img width="460px" height="260px" alt="folder" src="https://user-images.githubusercontent.com/63957500/120105874-b4a60880-c195-11eb-941f-2e71ed173649.PNG"></img>
