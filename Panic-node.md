This node was made to provide an easy way of stopping 

![-](https://raw.githubusercontent.com/minhtrietdiep/ESA-PROJ/master/img/emergency_stop/Panic%20node%20diagram.png)

## Subscribed topics

`move_base/cmd_vel` ([geometry_msgs/Twist Message](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) <br />
Velocity messages from `move_base/cmd_vel` meant for the robot base.

`~<name>/emergency_stop` ([std_msgs/Bool Message](http://docs.ros.org/api/std_msgs/html/msg/Bool.html)) <br />
Boolean value used to activate the emergency stop.


## Published topics

`~cmd_vel` ([geometry_msgs/Twist Message](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) <br />
Velocity messages from `move_base/cmd_vel` that are passed to this topic for the robot base.