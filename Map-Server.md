In our navigation stack we use a static, pre-created map. This map has a size of 10m by 10m and a resolution of 1cm. This map is created using [[gmapping_slam | Gmapping-Slam]] and used with [[AMCL | Amcl]]. In order to use this map we use the [map_server](http://wiki.ros.org/map_server) ROS node. 

## Creating a map
To create a map we use [[gmapping_slam | Gmapping-Slam]]. We launch the navigation stack in [[ map creating|Launch-files#creating-a-map]] mode. Then we drive the robot around the map viewing the results in rviz. When the map is good we save it to file using the following commands (from the workspace):

``` bash
source devel/setup.bash &&
roscd faw/ &&
rosrun map_server map_saver -f <mapname>
```

## Using a map
When a map is succesfully created it's time to actually use it. for launch instructions see the [[ Navigating a map|Launch-files#navigation-in-a-map]] section. A component of the of the stack is the map_server node. this node loads a map from file and creates the /map topic for others to read map information. The [nav_only.template](https://github.com/minhtrietdiep/ESA-PROJ/blob/master/src/youbot/faw/templates/nav_only.template) file contains the following line:

``` xml
<node name="map_server" pkg="map_server" type="map_server" args="${MAP_FILE}" />
```

This line starts the map_server in server mode with the mapfile in the args attribute. For more information about this wildcard see [[ Template files|Template-files ]].