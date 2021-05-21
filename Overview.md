### Developing web interfaces for ROS(turtlebot) [ Dept. of Software, Gachon Univ ]
***
#### Project Overview
Recently, self-driving technology without human contact has been in the spotlight due to COVID-19.      
Therefore, we have implemented a bit of autonomous driving technology using Turtlebot3(waffle pi).           

<img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/hardware_setup/turtlebot3_models.png" width="450px" height="220px" title="turtlebot2"></img>

#### Set up PC
> Setting up and updating ubuntu(VMware)   

`$ sudo apt-get update`    
`$ sudo apt-get upgrade`          

<br>

> Install ROS(ver. Kinetic)

`$ wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_kinetic.sh`    
`$ chmod 755 ./install_ros_kinetic.sh`   
`$ bash ./install_ros_kinetic.sh`             

<br>

> Install ROS package

`$ sudo apt-get install ros-kinetic-joy ros-kinetic-teleop-twist-joy ros-kinetic-teleop-twist-keyboard ros-kinetic-laser-proc ros-kinetic-rgbd-launch ros-kinetic-depthimage-to-laserscan ros-kinetic-rosserial-arduino ros-kinetic-rosserial-python ros-kinetic-rosserial-server ros-kinetic-rosserial-client ros-kinetic-rosserial-msgs ros-kinetic-amcl ros-kinetic-map-server ros-kinetic-move-base ros-kinetic-urdf ros-kinetic-xacro ros-kinetic-compressed-image-transport ros-kinetic-rqt-image-view ros-kinetic-gmapping ros-kinetic-navigation ros-kinetic-interactive-markers`    
`$ cd ~/catkin_ws/src`   
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3.git`    
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git`   
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git`     
`catkin_ws/src$ cd ~/catkin_ws && catkin_make`                 
                  
<br>

> Network Configuration      

<img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration.png" width="450px" height="220px" title="turtlebot2"></img>

`$ hostname -I`      

<img width="225px" height="80px" alt="ifconfig" src="https://user-images.githubusercontent.com/63957500/119082161-780d3b00-ba38-11eb-86b5-f622f0274459.PNG"> <img width="225px" height="80px" alt="ifconfig(2)" src="https://user-images.githubusercontent.com/63957500/119082411-ff5aae80-ba38-11eb-8fa6-3110f0067e3b.PNG"></img>            
                  
<br>

> Update the ROS IP settings           

`$ nano ~/.bashrc`     
 
<img width="450px" height="220px" alt="ifconfig" src="https://user-images.githubusercontent.com/63957500/119082606-60828200-ba39-11eb-96af-e47b61de701b.png"></img>

<br>

> Source the bashrc(with changed IP settings)                        

`$ source ~/.bashrc`        
