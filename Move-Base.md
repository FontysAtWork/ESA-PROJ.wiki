A big part of the navigation stack is the ROS [move_base](http://wiki.ros.org/move_base) package. Looking at the ROS documentation this package is almost always used for getting a navigation stack up and running. There is a lot of documentation explaining the inner workings, we use it because it makes the navigation stack more portable. To be more specific, we can load different configurations in this package for different robot frames and sensor types.  

The move_base package can be split into multiple components. We explain these components on different wiki pages.

* [[Local planner | Local-Planner]]
* [[Global planner | Global-Planner]]
* [[Move base configuration | Move-Base-Config]]
* [[Costmaps | Costmaps]]
* [[Recovery behaviour | Recovery-Behaviour]]
