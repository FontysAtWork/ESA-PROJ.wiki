
***
# Local planner
We currently use the standard [local planner](http://wiki.ros.org/base_local_planner) provided in the ROS navigation stack. 

## Configuration  

## Parameters
The following parameters differ from their defaults. 

### Robot Configuration Parameters

`~<name>/acc_lim_x (double, default: 2.5)`  
The x acceleration limit of the robot in meters/sec^2

`~<name>/acc_lim_y (double, default: 2.5)`  
The y acceleration limit of the robot in meters/sec^2

`~<name>/acc_lim_theta (double, default: 3.2)`  
The rotational acceleration limit of the robot in radians/sec^2

`~<name>/max_vel_x (double, default: 0.5)`  
The maximum forward velocity allowed for the base in meters/sec

`~<name>/min_vel_x (double, default: 0.1)`  
The minimum forward velocity allowed for the base in meters/sec. It is useful to specify this to guarantee that velocity commands sent to a mobile base are high enough to allow the base to overcome friction.

`~<name>/max_vel_theta (double, default: 1.0)`  
The maximum rotational velocity allowed for the base in radians/sec

`~<name>/min_vel_theta (double, default: -1.0)`  
The minimum rotational velocity allowed for the base in radians/sec

`~<name>/min_in_place_vel_theta (double, default: 0.4)`  
The minimum rotational velocity allowed for the base while performing in-place rotations in radians/sec



