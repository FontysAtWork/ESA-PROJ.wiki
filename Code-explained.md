## C++
a

## Qt
b

## ROS node
c

## CMake
Because we want to combine Qt and ROS we have to create our own [CMakeLists.txt](https://github.com/minhtrietdiep/ESA-PROJ/blob/Gui/src/map_marker/CMakeLists.txt) to compile the code. We use the ROS compiler `catkin_make` and have to link the Qt library to this compiler.

The CMakeList is made for 2 different ROS versions:
* ROS Indigo, running on Ubuntu 14.04
* ROS Kinetic, running on Ubuntu 16.04
Currently the robot is running on Indigo but to make the application future-proof we decided to test the application on a Kinetic machine.