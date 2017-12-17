**to do**

![-](https://raw.githubusercontent.com/minhtrietdiep/ESA-PROJ/master/img/emergency_stop/Panic%20node%20diagram.png)

## Subscribed topics

`move_base/cmd_vel` ([geometry_msgs/Twist Message](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)) <br />
Clear all pixels of the map (set their value to -1).

`~<name>/emergency_stop` ([std_msgs/Bool Message](http://docs.ros.org/api/std_msgs/html/msg/Bool.html)) <br />
Draw a line on the map.

`~<name>/drawsquare` (keepout_map_server/Square) <br />
Draw as square on the map.

## Published topics

`~<name>/map` (nav_msgs/OccupancyGrid) <br />
The map containing the keep-out zones.