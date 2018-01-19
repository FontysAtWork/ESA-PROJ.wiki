One requirement is that we can "tell" the robot what areas it cannot go into. These are called no-go zones. We want to continue using the current navigation stack, this means we want to use a [costmap](http://wiki.ros.org/costmap_2d) to mark the no-go zones. For more information about the costmap structure see the [[ Costmaps | Costmaps]] page. In our case we would like the following structure:

![Costmap flow](https://raw.githubusercontent.com/wiki/minhtrietdiep/ESA-PROJ/img/keepout_map_server/costmap_flow.png)

We want to enter (draw) no-go zones from the [[ GUI|Map-marker-user-interface]]. These should then be dynamically added to the costmap of the robot. Because the GUI uses pixel coordinates it would be nice to create an interface which accepts "drawing" pixel based. 

ROS offers three different types of costmap: [static](http://wiki.ros.org/costmap_2d/hydro/staticmap), [obstacles](http://wiki.ros.org/costmap_2d/hydro/obstacles) and [inflation](http://wiki.ros.org/costmap_2d/hydro/inflation). From these the static costmap is the most suitable because it accepts a map as its input source. We already know how to work with maps (both in the GUI and navigation stack) and a map is in essence (in c++) an array of pixels. This would give the following structure:

![no-go flow](https://raw.githubusercontent.com/wiki/minhtrietdiep/ESA-PROJ/img/keepout_map_server/keepout_flow.png)

ROS however doesn't have a node with this implementation. For this reason we create our own node (nogo_zone_map_server). This node supports drawing lines and squares on a map. It then publishes the map at a preset interval. 

## Subscribed topics

`~<name>/clear` ([std_msgs/Empty](http://docs.ros.org/api/std_msgs/html/msg/Empty.html)) <br />
Clear all pixels of the map (set their value to -1).

`~<name>/drawline` (nogo_zone_map_server/Line) <br />
Draw a line on the map.

`~<name>/drawsquare` (nogo_zone_map_server/Square) <br />
Draw as square on the map.

## Published topics

`~<name>/map` (nav_msgs/OccupancyGrid) <br />
The map containing the keep-out zones.

## Parameters

`~map_width` (default: 1000) <br />
Width of the map in pixels.

`~map_height` (default: 1000) <br />
Height of the map in pixels.

`~map_resolution` (default: 0.01) <br />
Resolution of the map in meters per pixel.

`~publish_interval` (default: 1) <br />
Publish interval of the map in seconds.

## Messages

These messages have been moved into their own package named nogo-zone-map-server-msg. This is a package to provide these messages to all packages that need them. 

### nogo_zone_map_server/Line

`x1` <br />
X coordinate of the first point on the map.

`y1` <br />
Y coordinate of the first point on the map.

`x2` <br />
X coordinate of the second point on the map.

`y2` <br />
Y coordinate of the second point on the map.

`gradient` <br />
Gradient of the line (-1: empty space, 0: passable map area, 100: obstacle)

### nogo_zone_map_server/Line

`x` <br />
X coordinate of the square top-left on the map.

`y` <br />
Y coordinate of the square top-left on the map.

`Width` <br />
Width of the square.

`Height` <br />
Height of the square

`gradient` <br />
Gradient of the square(-1: empty space, 0: passable map area, 100: obstacle)