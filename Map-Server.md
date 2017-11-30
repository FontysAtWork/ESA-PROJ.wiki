In our navigation stack we use a static, pre-created map. This map has a size of 10m by 10m and a resolution of 1cm. This map is created using [[gmapping_slam | Gmapping-Slam]] and used with [[AMCL | Amcl]]. In order to use this map we use the [map_server](http://wiki.ros.org/map_server) ROS node. 

## Creating a map
TO create a map we use [[gmapping_slam | Gmapping-Slam]]. We launch the navigation stack in [[ map creating|Launch-files#creating-a-map]] mode. 