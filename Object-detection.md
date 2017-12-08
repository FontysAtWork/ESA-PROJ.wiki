# Camera
## Supported cameras
The following cameras are supported:
* Intel realsense F200
* Intel realsense R200
* Intel realsense SR300
* Intel realsense ZR300

## Camera used
We used the Intel realsense SR300 camera to test our implementation. This sensor contains a RGB camera, an infrared sensor and a laser projector. The range for depth images is 0.2 to 1.5 meters.

# Previous implementation
The previous group did already have an implementation for object detection using a 3D camera. This implementation used the following ROS packages:
* object_recognition_core (ORK)
* realsense_camera
* object_recognition_ros
* object_recognition_tabletop
* object_recognition_msgs
* object_recognition_reconstruction

All these packages work on ROS indigo, but the object_recognition_tabletop package is not (yet) available for ROS kinetic or any newer versions. As this package is essential for the object detection functionality, we had to search for an alternative solution for object detection to be able to work on ROS kinetic. 

# New implementation
An alternative for object detection, is PCL (Point Cloud Library). This is a library which can be used for point cloud processing. 

## Setup
This library can be installed using the following commands:
```bash
sudo apt-get update 
sudo apt-get install libpcl1-dev
```
Besides PCL, we will keep using the realsense_camera ROS package. This package can be installed using the following command:
```bash
sudo apt-get install ros-kinetic-realsense-camera
```
The realsense_camera ROS package is responsible for getting the camera input, which it will publish as `sensor_msgs/PointCloud` messages over multiple topics.

To be continued...

sudo apt-get install realsense-uvcvideo



 