The navigation stack relies on [TF2](http://wiki.ros.org/tf2) to keep track of the wheels, sensors, etc. The current implementation of the navigation stack has the following TF layout:

![-](https://raw.githubusercontent.com/minhtrietdiep/ESA-PROJ/master/img/tf/tf_tree_navigation_stack.png)

## Map
The map frame is filled by [AMCL](http://wiki.ros.org/amcl). It containts the static world reference (0,0 on the map). It is used for keeping track of the robots position in map space.

