# Object detection and recognition

The robot needs to recognize several different objects, for example metal bars or screws. We're using a camera with depth sensor to achieve this.

## Camera used
The camera used is a Intel RealSense SR300 ([BlasterX Senz3D](https://us.creative.com/p/web-cameras/blasterx-senz3d#specs)). We used this camera to test our implementation. This sensor contains a RGB camera, an infrared sensor and a laser projector. 

### Specifications

* RGB Resolution: 1920x1080, 30FPS
* IR Depth Resolution: 640x480, 60FPS
* Range: 0.2m to 1.5m
* Projector type: Class 1 IR Laser Projector

## Previous implementation

The previous group did already have an implementation for object detection using a 3D camera. This implementation used the following ROS packages:
* realsense_camera
* object_recognition_core (and supporting packages)
* object_recognition_tabletop
* object_recognition_reconstruction

Most of these packages are available on both ROS Indigo and ROS Kinetic, but the `object_recognition_tabletop` package is not available for ROS Kinetic and newer versions. 
As this package is essential for the object detection functionality, we had to search for an alternative solution for object detection to be able to work on ROS Kinetic. 

# 3D mapping  
Using the RealSense packages, the info from the camera is published over ROS. Once this is started, we can feed the information to whatever we use to recognize images. For this, we use [OctoMap](https://octomap.github.io/). OctoMap has support for [tabletop mapping](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/perception_configuration.html).

For purely trying out OctoMap, we need to launch the camera, and octomap itself. 

```xml
<launch>
  <include file="$(find realsense_camera)/launch/sr300_nodelet_rgbd.launch"/>
  <node pkg="octomap_server" type="octomap_server_node" name="octomap_server">
    <param name="resolution" value="0.005" />
    <param name="frame_id" type="string" value="map" />
    <param name="sensor_model/max_range" value="1.0" />
    <param name="pointcloud_max_z" value="1" />
    <param name="pointcloud_min_z" value="0" />
    <remap from="cloud_in" to="/camera/depth/points" />
  </node>
  <node name="rviz" pkg="rviz" type="rviz" required="true" />
  <node pkg="faw_vision" type="broadcast_tf_node" name="broadcast_tf_node">
  </node>
</launch>
``` 
`broadcast_tf_node` gives the tf of the camera node relative to the map. The tf of the camera needs to be fed to this so the node knows where the camera is relative to the static map, so it can reliable scan a 3D object.

We realized OctoMap wasn't suitable for building 3D models of objects and was more intended for navigation purposes, than for object recognition purposes.

# New implementation
An alternative for the object detection is PCL ([Point Cloud Library](http://pointclouds.org/)). This is a library which can be used for point cloud processing. The library contains useful functions to work with point clouds, and should be suitable for recognizing objects.

Besides PCL, we will keep using the realsense_camera ROS package. The realsense_camera ROS package is responsible for getting the camera input, which it will publish as `sensor_msgs/PointCloud` messages over multiple topics.

## Setup
This library can be installed using the following commands:
```bash
sudo apt-get update 
sudo apt-get install libpcl1-dev ros-kinetic-pcl-ros ros-kinetic-realsense-camera realsense-uvcvideo
```

## Launching

<todo>
