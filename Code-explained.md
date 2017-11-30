## C++
a

## Qt
b

## ROS node
c

## CMake
Because we want to combine Qt and ROS we have to create our own `[CMakeLists.txt](https://github.com/minhtrietdiep/ESA-PROJ/blob/Gui/src/map_marker/CMakeLists.txt)` to compile the code. We use the ROS compiler `catkin_make` and have to link the Qt library to this compiler. 