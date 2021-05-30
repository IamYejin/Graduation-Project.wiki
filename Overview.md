## Motivation
<img src="https://platum.kr/wp-content/uploads/2021/01/1-8.jpg" width=45%>
<img src="https://image.newsis.com/2021/02/22/NISI20210222_0000694570_web.jpg?rnd=20210222141447" width=51%><br>
Nowadays, we can easily feel the effects of COVID-19. We have meetings, take classes over the Internet. Disposable masks have now become indispensable items for our everyday life. In addition, demand for delivery service has grown significantly. We focused on this and found a discomfort.

When we use delivery service, delivery driver can easily find out the location and entrance of the building through map. But, the inside structure of building is difficult to know. We tried to solve this using robots.

<p align="center"><img src="https://user-images.githubusercontent.com/43923181/119260459-d17a9300-bc0d-11eb-8b03-5e77d867137e.jpg" width=60%></p>

If the robot can remember the map inside building, and autonomously drive itself to the specific location, it will be able to reduce misdelivery and the time for delivery.

To do this, we need a storage space in robot like cabinet, autonomous driving technology, and an easily-accessible interface for users to operate the robot.

When the driver arrives at the building, all he have to do is 1) put the food in the robot, 2) access the website, and 3) click the location on the map to deliver.

## Key Features
<p align="center">
<img src="https://kr.seaicons.com/wp-content/uploads/2015/11/maps-icon.png" width=15%>
<img src="https://kr.seaicons.com/wp-content/uploads/2015/06/Transport-Steering-Wheel-icon.png" width=15%>
<img src="https://img-premium.flaticon.com/png/512/2108/2108832.png?token=exp=1621772076~hmac=8e4d0fc599f43869e992fe33d8f2b03b" width=15%>              
Making map, autonomous driving, setting destination through web
</p>

***
## For Implementation
<img src="http://shop1.mdsshop.cafe24.com/file_data/mdsshop/2018/04/17/e94bfe587bb82aacd7b7ab9a4772d75a.PNG" width=60%>       

* Turtlebot waffle pi: enough power to move things, and computing power

<img src="http://www.geduino.org/site/wp-content/uploads/2015/04/map-gmapping.png" width=60%><br>

* Gmapping SLAM : Simultaneous Localization and Mapping - make map for autonomous driving.

<img src="https://user-images.githubusercontent.com/43923181/119258919-ba847280-bc06-11eb-9019-1044a4658860.PNG" width=60%><br>

* Website : provides interface and map that robot made 
