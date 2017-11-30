## Pre-launch setup
Before we can use the launch files we need to prepare our environment (once), build the packages using catkin_make and start the [[ robot hardware|youbot-hardware-setup ]]. For more information view the [[ Robot controller setup|Robot-controller-setup ]] page. Also we need to source the setup bash file using the following command (from the workspace):

``` bash
source devel/setup.bash
```

Also make sure the launchfiles are generated from the [[ template files|Template-files ]] using the following command (from the workspace folder):

``` bash
/src/youbot/faw/templates/build_launch.sh
```



**Note:** When using multiple systems we need to execute some extra commands so they are able to communicate with each other:

``` bash
export ROS_IP=<local ip>
export ROS_MASTER_URI=http://<master_ip>:11311/
```

The first line publishes your own ip address to ROS. this is needed because we don't have hostnames (or DNS) setup. Otherwise the master cannot find us. The second line sets the URL of the ROS master. This master is located on the laptop running the navigation stack on the robot.

## Creating a map

### Robot
When creating a map we start the navigation stack in mapping mode using the following command:

``` bash
roslaunch faw map_create.launch
```

This launches the navigation stack with [[ gmapping_slam|Gmapping-Slam ]] and enables the user to manually drive around the robot using a [[ joypad|Joystick-teleop ]]. It is recommended to launch rviz using the command below (in a new terminal from the workspace). Please note that you need to source the setup bash file before running rviz. Otherwise the robot model is not correctly loaded. In rviz add the map and robotmodel to view the mapping progress clearly.

``` bash
source devel/setup.bash &&
rosrun rviz rviz
```

When the map looks good in rviz it's time to save it. To do so use the following commands (from the workspace):

``` bash
source devel/setup.bash &&
roscd faw/ &&
rosrun map_server map_saver -f <mapname>
```

### GUI laptop
It is also possible to run rviz from the external laptop. The commands for running are the same as described above. So I will not repeat myself. 

## Navigation in a map

### Robot
When a map is created we can start the robot in navigation mode. Please note that before you start the navigation stack that the robot is in the same position as when you started creating the map. Otherwise the robot is incorrectly placed in the map. This because the original position is static. Now we can start the navigation stack in navigation mode (from the workspace):

``` bash
source devel/setup.bash &&
roslaunch faw nav_only.launch
```

Now the robot is ready to navigate the map by receiving [geometry_msgs/PoseStamped](geometry_msgs/PoseStamped) message from another node on the move_base_simple/goal topic.

### GUI laptop
Before the competition starts each team gets time to create markers on the map. To do this we made a GUI tool. It shows the map, robot position on the map and created markers. It also allows to create and save markers. For more info see the [[ Map marker UI|Map-marker-user-interface ]] description. It can be started with the following command (from the workspace):

``` bash
source devel/setup.bash &&
rosrun map_marker map_marker
```