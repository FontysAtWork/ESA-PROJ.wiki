## Marking no-go zones
In order to mark no-go zones we've written a custom [[ ROS package|No-go-map-server ]]. 

See [[the interface|How-to-use-the-interface#creating-no-go-zones]] on how to do this.

## Global costmap params
During testing, we noticed the robot having some drift. In an early attempt to counter it, before properly [[merging the LiDAR outputs|Lidars]], we increased the resolution:

Original : `resolution: 0.05` (5cm)
New: `resolution: 0.01` (1cm)

This proved to be counterproductive however, since ROS had trouble keeping up and the update times increased, so we set the resolution back to 5cm again.
