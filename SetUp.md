## SetUp Remote PC & Turtlebot PC(called SBC)
## 1. Remote PC
* Setting up and updating ubuntu(VMware)   
`$ sudo apt-get update`    
`$ sudo apt-get upgrade`          


* Install ROS(ver. Kinetic)              
`$ wget https://raw.githubusercontent.com/ROBOTIS-GIT/robotis_tools/master/install_ros_kinetic.sh`    
`$ chmod 755 ./install_ros_kinetic.sh`   
`$ bash ./install_ros_kinetic.sh`             


* Install ROS package                  
`$ sudo apt-get install ros-kinetic-joy ros-kinetic-teleop-twist-joy ros-kinetic-teleop-twist-keyboard ros-kinetic-laser-proc ros-kinetic-rgbd-launch ros-kinetic-depthimage-to-laserscan ros-kinetic-rosserial-arduino ros-kinetic-rosserial-python ros-kinetic-rosserial-server ros-kinetic-rosserial-client ros-kinetic-rosserial-msgs ros-kinetic-amcl ros-kinetic-map-server ros-kinetic-move-base ros-kinetic-urdf ros-kinetic-xacro ros-kinetic-compressed-image-transport ros-kinetic-rqt-image-view ros-kinetic-gmapping ros-kinetic-navigation ros-kinetic-interactive-markers`    
`$ cd ~/catkin_ws/src`   
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3.git`    
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3_msgs.git`   
`catkin_ws/src$ git clone https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git`     
`catkin_ws/src$ cd ~/catkin_ws && catkin_make`                 
                  

* Network Configuration      
<img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration.png" width="450px" height="220px" title="turtlebot2"></img>                       
`$ hostname -I`       
<br><img width="225px" height="80px" alt="ifconfig" src="https://user-images.githubusercontent.com/63957500/119082161-780d3b00-ba38-11eb-86b5-f622f0274459.PNG"> <img width="225px" height="80px" alt="ifconfig(2)" src="https://user-images.githubusercontent.com/63957500/119082411-ff5aae80-ba38-11eb-8fa6-3110f0067e3b.PNG"></img>            


* Update the ROS IP settings           
`$ nano ~/.bashrc`        
<img width="450px" height="220px" alt="remotenano" src="https://user-images.githubusercontent.com/63957500/119082606-60828200-ba39-11eb-96af-e47b61de701b.png"></img>


* Source the bashrc(with changed IP settings)                        
`$ source ~/.bashrc`     


## 2. SBC

* Connect to Wi-Fi           
`$ sudo raspi-config`             
Select Advanced Options -> Expand Filesystem -> Select Network Options -> Wi-Fi(Enter SSID and Password) -> Finish


* Synchronize the computer's date        
`$ sudo apt-get install ntpdate`         
`$ sudo ntpdate ntp.ubuntu.com`        


* Network Configuration      
<img src="https://emanual.robotis.com/assets/images/platform/turtlebot3/software/network_configuration.png" width="450px" height="220px" title="turtlebot2"></img>              
`$ hostname -I`         
<br><img width="225px" height="80px" alt="ifconfig" src="https://user-images.githubusercontent.com/63957500/119082161-780d3b00-ba38-11eb-86b5-f622f0274459.PNG"> <img width="225px" height="80px" alt="ifconfig(2)" src="https://user-images.githubusercontent.com/63957500/119082411-ff5aae80-ba38-11eb-8fa6-3110f0067e3b.PNG"></img>            
                  

* Update the ROS IP settings           
`$ nano ~/.bashrc`       
<img width="450px" height="220px" alt="turtlebotnano" src="https://user-images.githubusercontent.com/63957500/120105015-2b410700-c192-11eb-994f-ad37179c5036.png"></img>


* Source the bashrc(with changed IP settings)                        
`$ source ~/.bashrc`     


## 3. Update OpenCR Firmware
* Firmware upload      
`$ nano ~/.bashrc`       

* Add at final lines               
export OPENCR_PORT=/dev/ttyACM0            
export OPENCR_MODEL=waffle             
`$ source ~/.bashrc`          
`$ sudo dpkg --add-architecture armhf`        
`$ sudo apt-get update`         
`$ sudo apt-get install libc6:armhf`       
`$ cd`         
`$ rm -rf ./opencr_update.tar.bz2 `           
`$ wget https://github.com/ROBOTIS-GIT/OpenCR-Binaries/raw/master/turtlebot3/ROS1/latest/opencr_update.tar.bz2 && tar -xvf opencr_update.tar.bz2 && cd ./opencr_update && ./update.sh $OPENCR_PORT $OPENCR_MODEL.opencr && cd .. `            
<br><img width="450px" height="300px" alt="opencr" src="https://user-images.githubusercontent.com/63957500/119084796-5febea80-ba3d-11eb-9c9b-0b60137e1c7f.png"></img>
<br>When firmware upload is completed, [ jump_to_fw ] text string will be printed on the terminal.
