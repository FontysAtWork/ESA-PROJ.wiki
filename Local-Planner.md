
***
# Local planner
We currently use the standard [local planner](http://wiki.ros.org/base_local_planner) provided in the ROS navigation stack. 

## Configuration  

## Parameters
The following parameters differ from their defaults. 

### Robot Configuration Parameters

`~<name>/acc_lim_x (double, 0.5)`  
The x acceleration limit of the robot in meters/sec^2

`~<name>/acc_lim_y (double, 0.5)`  
The y acceleration limit of the robot in meters/sec^2

`~<name>/max_vel_x (double, 0.3)`  
The maximum forward velocity allowed for the base in meters/sec

`~<name>/min_vel_x (double, default: 0.1)`  
The minimum forward velocity allowed for the base in meters/sec. It is useful to specify this to guarantee that velocity commands sent to a mobile base are high enough to allow the base to overcome friction.

`~<name>/escape_vel (double, default: -0.1)`  
Speed used for driving during escapes in meters/sec. Note that it must be negative in order for the robot to actually reverse. A positive speed will cause the robot to move forward while attempting to escape. New in navigation 1.3.1

`~<name>/holonomic_robot (bool, default: true)`  
Determines whether velocity commands are generated for a holonomic or non-holonomic robot. For holonomic robots, strafing velocity commands may be issued to the base. For non-holonomic robots, no strafing velocity commands will be issued.

### TrajectoryPlannerROS Parameters

`~### TrajectoryPlannerROS Parameters<name>/acc_lim_th (double, default: 3.2)`  
The rotational acceleration limit of the robot in radians/sec^2

`~TrajectoryPlannerROS/max_rotational_vel (double, default: 1.0)`  
The maximum rotational velocity allowed for the base in radians/sec

`~TrajectoryPlannerROS/min_in_place_rotational_vel (double, 0.05)`  
The minimum rotational velocity allowed for the base while performing in-place rotations in radians/sec

### TrajectoryPlannerROS Parameters

`~<name>/yaw_goal_tolerance (double, default: 0.05)`  
The tolerance in radians for the controller in yaw/rotation when achieving its goal

`~<name>/xy_goal_tolerance (double, default: 0.10)`  
The tolerance in meters for the controller in the x & y distance when achieving a goal

### Forward Simulation Parameters

`~<name>/sim_time (double, 1.7)`   
The amount of time to forward-simulate trajectories in seconds

`~<name>/sim_granularity (double, default: 0.025)`  
The step size, in meters, to take between points on a given trajectory

`~<name>/vx_samples (integer, default: 3)`  
The number of samples to use when exploring the x velocity space

`~<name>/vtheta_samples (integer, 6)`  
The number of samples to use when exploring the theta velocity space

### Trajectory Scoring Parameters

### Oscillation Prevention Parameters