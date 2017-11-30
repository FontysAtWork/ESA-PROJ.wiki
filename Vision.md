# Camera used


# Previous implementation
The previous group did already have an implementation for object detection using a 3D camera. This implementation used the following ROS packages:
* object_recognition_core (ORK)
* realsense_camera
* object_recognition_ros
* object_recognition_tabletop
* object_recognition_msgs
* object_recognition_reconstruction

All these packages work on ROS indigo, but the object_recognition_tabletop package is not (yet) available for ROS kinetic or any newer versions. As this package is essential for the object detection functionality, we had to search for an alternative implementation for object detection to be able to work on ROS kinetic. 

# New implementation
An alternative for object detection, is PCL (Point Cloud Library). This is a library which can be used for point cloud processing. 

This library can be installed using the following commands:
```bash
sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
sudo apt-get update
sudo apt-get install libpcl-all
```
Besides PCL, we will keep using the realsense_camera ROS package. This package can be installed using the following command:
```bash
sudo apt-get install ros-kinetic-realsense-camera
```
The realsense_camera ROS package is responsible for getting the camera input, which it will publish as `sensor_msgs/PointCloud` messages over multiple topics.



 