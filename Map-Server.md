In our navigation stack we use a static, pre-created map. This map has a size of 10m by 10m and a resolution of 1cm. This map is created using [[gmapping_slam | Gmapping-Slam-(creating-the-map)]] and used with [[AMCL | Amcl]]. In order to use this map we use the [map_server](http://wiki.ros.org/map_server) ROS node. 

## Creating a map
To create a map we use [[gmapping_slam | Gmapping-Slam-(creating-the-map)]]. We launch the navigation stack in [[ map creating|Launch-files#creating-a-map]] mode. Then we drive the robot around the map viewing the results in rviz. When the map is good we save it to file.

## Using a map
When a map is succesfully created it's time to actually use it. for launch instructions see the [[ Pre-competition|Launch-files#pre-competition ]] section. A component of the of the stack is the map_server node. This node loads a map from file and creates the /map topic for others to read map information. The [navigation.launch](https://github.com/minhtrietdiep/ESA-PROJ/blob/master/src/youbot/youbot/launch/navigation.launch) file contains the following line:

``` xml
<node name="map_server" pkg="map_server" type="map_server" args="$(env WORKSPACE)/maps/map_normal.yaml" />
```

This line starts the map_server in server mode with the mapfile in the args attribute. The map files are located at the maps directory (in the workspace folder).