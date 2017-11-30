The navigation stack relies on [TF2](http://wiki.ros.org/tf2) to keep track of the wheels, sensors, etc. The current implementation of the navigation stack has the following tf layout:

![-](https://raw.githubusercontent.com/minhtrietdiep/ESA-PROJ/master/img/tf/tf_tree_navigation_stack.png)

## Map to odom
The map to odom frame is filled by [AMCL](http://wiki.ros.org/amcl). This frame provides a static reference for other tf frames in map space (0,0 on the map). AMCL publishes the robots position as retrieved from the LiDAR sensors in this frame. 

## Odom to base_footprint
This frame is published by the robot driver and contains odometry information. This odometry information is retrieved from the wheel encoders on the robot. On question the might arise is that the odometry of a robot with [mecanum](https://en.wikipedia.org/wiki/Mecanum_wheel) wheels is in it's nature inaccurate (because of wheel slippage). However this gets resolved by AMCL. It handles it by offsetting the odometry drift in the map to odom frame.