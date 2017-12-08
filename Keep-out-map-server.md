One requirement is that we can "tell" the robot what areas it cannot go into. These are called keep-out zones. We would like to use the current navigation stack. This means we want to use a [costmap](http://wiki.ros.org/costmap_2d) to mark the keep-out zones. For more information about the costmap structure see the [[ Costmaps | Costmaps]] page. In our case we would like the following structure:

![-](https://raw.githubusercontent.com/minhtrietdiep/ESA-PROJ/master/img/keepout_map_server/costmap_flow.png)

ROS offers three different types of costmap: [static](http://wiki.ros.org/costmap_2d/hydro/staticmap), [obstacles](http://wiki.ros.org/costmap_2d/hydro/obstacles) and [inflation](http://wiki.ros.org/costmap_2d/hydro/inflation). What we want to d