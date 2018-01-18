We used the [ROS Navigation Stack](http://wiki.ros.org/navigation) as the base of our ROS application. It takes in information from odometry, sensor streams, and a goal pose and outputs safe velocity commands that are sent to the mobile base. This all revolves around the [[Move base|Move-base]] part of the application.

If you need a startingpoint for understanding the workings of the ROS navigation stack we'd recommend looking at the provided tutorials on the [ROS Navigation Stack](http://wiki.ros.org/navigation) page.

* [[TF structure|TF-structure]]
  * [[Move base|Move-Base]]
    * [[Local Planner|Local-Planner]]
    * [[Global Planner|Global-Planner]]
    * [[Move Base config|Move-Base-Config]]
    * [[Costmaps|Costmaps]]
    * [[Recovery behaviour|Recovery-Behaviour]]
  * [[Sensors|Sensors]]
    * [[LiDARs|LiDARs]]
    * [[IMU|IMU]]
    * [[Odometry|Odometry]]
  * [[Map Server|Map-Server]]
  * [[Gmapping SLAM (creating the map)|Gmapping SLAM (creating the map)]]
  * [[AMCL|Amcl]]
  * [[Joystick teleop|Joystick-teleop]]
  * [[Base controller|Base-controller]]
    * [[Generic part|Basecontroller-Generic]]
    * [[Youbot-specific part|Basecontroller-Youbot]]