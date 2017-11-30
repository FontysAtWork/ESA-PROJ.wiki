TODO: add instructions for different launch files used in project.

## Pre-launch setup
Before we can use the launch files we need to prepare our environment (once) and build the packages using catkin_make. For more information view the [[ Robot controller setup|Robot-controller-setup ]] page. Also we need to source the setup bash file using the following command (from the workspace):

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
When creating a map we start the navigation stack in mapping mode using the following command:

``` bash
roslaunch faw
```

### Robot

### GUI laptop

## Navigation in a map

### Robot

### GUI laptop