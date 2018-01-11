## Launchfile structure
In order to simplify the startup of the robot in pre-competition and during the competition launch files have been created. 

![-](https://raw.githubusercontent.com/wiki/minhtrietdiep/ESA-PROJ/img/launchfiles/launchfiles.png)

The structure of the launch files is divided into two separate categories (and also physical locations); generic and robot specific. Generic files are located in `src/fontys_at_work/faw/launch` and robot specific files are located in `src/[robot name]/[robot name]/launch` (for example `src/youbot/youbot/launch`). The primary reason is that we wanted our launch file structure to support multiple robot platforms. The launch files have the following content and goals:

| Name            | Generic / Robot specific | Description                                                                              |
|-----------------|--------------------------|------------------------------------------------------------------------------------------|
| map_create      | Generic                  | Create a map by driving the robot around the arena                                       |
| map_normal_save | Generic                  | Save the map to file when running map_create                                             |
| pre_competition | Generic                  | Run the robot in navigation mode and run map_marker GUI to create markers and nogo zones |
| map_nogo_save   | Generic                  | Save the nogo zones map when running pre_competition                                     |
| competition     | Generic                  | Run the robot in competition mode (with referee)                                         |
| gamepad         | Generic                  | Start-up gamepad interface to manually drive robot via cmd_vel                           |
| navigation      | Robot specific           | Start the robots autonomous navigation stack.                                            |
| map_create      | Robot_specific           | Start-up the robot driver, mapping sensors and mapping algorithm.                        |


The selection of the robot is made in the setup.bash file (located in the workspace folder). This file contains the following user variables:


| Variable | Option(s)  | Description                                                                                         |
|----------|------------|-----------------------------------------------------------------------------------------------------|
| ROBOT    | youbot     | Set the robot platform to use when launching.                                                       |
| SIM      | true false | If true run in simulation mode (simulator launched separately) If false run on real robot platform. |

Note that the robot value needs to match the `[robot name]` in the robot specific path mentioned earlier.

### Adding a new robot platform
With the current launch file structure it is possible to add a new robot platform to the src folder. For this example we will add a robot platform called baxter. We need to add a folder into src called baxter. In this baxter folder we create the package baxter

`mkdir baxter && cd baxter && catkin_create_pkg baxter rospy roscpp std_msgs`

Next, in the baxter package, we need to create the launch folder add the necessary launch files.
* launch/navigation.launch
* launch/map_create.launch

What's in these launch files is up to the person(s) implementing it. But keep in mind that the original intention of the launch remains in tact. This creates a minimum implementation of the baxter robot. The next is to extend the create launch-files with robot specific nodes / launch files. 

It is now possible to select the baxter robot by changing the `ROBOT` parameter in the setup.bash file (workspace folder). The source the setup.bash file to change to the new platform.

`source setup.bash`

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