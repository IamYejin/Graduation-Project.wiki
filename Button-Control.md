## Remote turtlebot by button
<img src="https://user-images.githubusercontent.com/63957500/120107465-12d5ea00-c19c-11eb-882b-2c0bb25b2c3c.gif" width="460px" height="260px"></img>

## How to make the above situation

<img width="250" alt="buttoncontrol" src="https://user-images.githubusercontent.com/63957500/120107914-d0ada800-c19d-11eb-93a6-26568348847d.PNG"></img>

Button control is a HTML created to verify that communication between the web and the turtlebot is working well. This allows the turtlebot move up, down, left, right and stop through the web instead of using the terminal or the joystick.

In this step, we execute scripts(button_control.html) / src(robot2_listener.py) / launch(robot2.launch & turtlebot.launch)

## Execution Step
1. [Remote PC] Run turtlebot.launch <br>
   `$ roslaunch grad_project turtlebot.launch`     
   turtlebot.launch includes rosbridge_websocket.launch, which is a specification for sending JSON-based commands to ROS. Simply, turtlebot can communicate with web via turtlebot.launch

   turtlebot.launch also includes robot2_listener.py, which defines the turtlebot moving for each button. 


1. [Turtlebot] Run robot2.launch <br>
   `$ roslaunch grad_project robot2.launch`     
   robot2.launch is the same as running roslaunch turtlebot3_bringup turtlebot3_robot.launch. That is, it is basic launch file to move the turtlebot.
