## C++
The application is written in C++ and is divided in several classes. We chose C++ as programming language for several reasons:
* C++ has an easy structure which can be splitted in seperate files
* C++ and ROS are compatible
* Creating user interfaces is possible in several ways
* C++ allows us to create threads.
* The project group has experience with C++

## Qt interface

**Todo**


## ROS node
The ROS node is the part of the user application that communicates with the robot using the ROS framework. Before you continue reading we recommend to study how ROS works. This information can be found on the [ROS wiki](http://wiki.ros.org/).

To initialize the ROS node we have to connect to the ROS core. This can be done using the [ROS Environment Variables](http://wiki.ros.org/ROS/EnvironmentVariables#Required_ROS_Environment_Variables) or by setting the `master_url` and `host_url` manually. Next we have to start the node using `ros::start()`. Now we can set the node-handlers which allows us to publish and subscribe to certain topics.

```c++
bool QNode::Init() {
...
}

bool QNode::Init(const std::string &master_url, const std::string &host_url) {
...
}
```

This is the main loop containing the ROS features. At the moment this only retrieves the position of the robot. Using a [`tf::TransformListener`](http://docs.ros.org/diamondback/api/tf/html/c++/classtf_1_1TransformListener.html) subscribed to the `/map` and the `/base_link` topics we are able to achieve this.

```c++
void QNode::run() {
...
}
```

To make it possible to get the robot position the `GetRobotPosition()` function can be used. This returns a [`geometry_msgs::Pose`](http://docs.ros.org/api/geometry_msgs/html/msg/Pose.html) message.

```c++
geometry_msgs::Pose QNode::GetRobotPosition() {
...
}
```

The `Panic()` function is called when the user pushes the Panic button in the user interface. This will send commands to the robot to stop moving and kills the running processes.

```c++
void QNode::Panic() {
...
}
```

To move the robot to a selected position on the map we have to send a [`geometry_msgs::PoseStamped`](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html) to the `/move_base_simple/goal` topic. We stored the position in the map as a vector containing [`geometry_msgs::Pose`](http://docs.ros.org/api/geometry_msgs/html/msg/Pose.html) so we have to convert this to a [`geometry_msgs::PoseStamped`](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

```c++
void QNode::MoveRobotToPose(geometry_msgs::Pose pos) {
...
}
```

## Yaml 
### Write
**todo**
### Read
**todo**

## Marker
The `Marker` class is used to store marker data in a simple way. It contains the information we want to store and some methods to retrieve the data. The robot position is stored as a [`geometry_msgs::Pose`](http://docs.ros.org/api/geometry_msgs/html/msg/Pose.html). We also store the name of the marker as a `std::string` and the type of the marker as an enum `MarkerType`.

```c++
enum MarkerType {
    Navigation = 0,
    Workspace = 1,
    Robot = 2
};
```

## Map config
To store the map configuration we retrieved from the YAML file we use the `MapConfig` class. This contains a `std::string` containing the name, a ` geometry_msgs::Pose` with the origin of the map and the resolution, negate, occupied threshold and the free threshold as `double`. The values can be retrieved with some methods.

## CMake
Because we want to combine Qt and ROS we have to create our own [`CMakeLists.txt`](https://github.com/minhtrietdiep/ESA-PROJ/blob/Gui/src/map_marker/CMakeLists.txt) to compile the code. We use the ROS compiler `catkin_make` and have to link the Qt library to this compiler.

**Do not change this unless you fully understand what you are doing!**

The CMakeList is made for 2 different ROS versions:
* ROS Indigo, running on Ubuntu 14.04, using Qt4
* ROS Kinetic, running on Ubuntu 16.04, using Qt5

Currently the robot is running on Indigo but to make the application future-proof we decided to test the application on a Kinetic machine.

### ROS Indigo
To find the required libraries we have to tell CMake to link to the right files, using `find_package` CMake will look for the right package and link it to the compiler. 

```cmake
find_package(catkin REQUIRED COMPONENTS qt_build tf roscpp)
```

We have to initialize the ROS components, this can be done using the `catkin_package` command. 

```cmake
catkin_package()
```

In ROS Indigo we can use the component `qt_build` which enables us to use the `rosbuild_prepare_qt4` macro. This will initialize the Qt instances. Next we can use the `QT4_ADD_RESOURCES`, `QT4_WRAP_UI` and `QT4_WRAP_CPP` macros which compiles the Qt specific files.

```cmake
rosbuild_prepare_qt4(QtCore QtGui)
QT4_ADD_RESOURCES(QT_RESOURCES_CPP ${QT_RESOURCES})
QT4_WRAP_UI(QT_FORMS_HPP ${QT_FORMS})
QT4_WRAP_CPP(QT_MOC_HPP ${QT_MOC})
``` 

Now we compiled all the ROS and Qt specific files we can create and install an executable using the standard CMake method.

```cmake
add_executable(map_marker ${QT_SOURCES} ${QT_RESOURCES_CPP} ${QT_FORMS_HPP} ${QT_MOC_HPP})
target_link_libraries(map_marker ${QT_LIBRARIES} ${catkin_LIBRARIES} yaml)
install(TARGETS map_marker RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION})
```

### ROS Kinetic
In ROS Kinetic we have a different structure to compile the application. We don't have the `rosbuild_prepare_qt4` macro in this version so we have to do some things manually. First we have to set`CMAKE_INCLUDE_CURRENT_DIR` to `ON`, this will include each folder which is accessed by the compiler to the includes. This is necessary to find the generated header files which are created when making the Qt forms.

```cmake
set(CMAKE_INCLUDE_CURRENT_DIR ON)
``` 

Next we have to manually find the required packages and include them. We use the `find_package` macro and then check if the package is found, if it's not found we return an error message.

```cmake
find_package(catkin REQUIRED COMPONENTS tf roscpp)
include_directories(${catkin_INCLUDE_DIRS})

if(NOT catkin_FOUND)
	message(FATAL_ERROR "find_package(catkin) failed...")
endif()
```

We have to initialize the ROS components, this can be done using the `catkin_package` command. 

```cmake
catkin_package()
```

Next we add some Qt specific definitions and flags.

```cmake
add_definitions(${Qt5Widgets_DEFINITIONS})
set(CMAKE_CXX_FLAGS "${Qt5Widgets_EXECUTABLE_COMPILE_FLAGS}")
```

We can use the `qt5_add_resources`, `qt5_wrap_ui` and `qt5_wrap_cpp` macros which compiles the Qt specific files.

```cmake
qt5_add_resources(QT_RESOURCES_CPP ${QT_RESOURCES})
qt5_wrap_ui(QT_FORMS_HPP ${QT_FORMS})
qt5_wrap_cpp(QT_MOC_HPP ${QT_MOC})
```

Now we've compiled all the ROS and Qt specific files we can create and install an executable using the standard CMake method. We've added each library individually to have a nice overview.

```cmake
add_executable(map_marker ${QT_SOURCES} ${QT_RESOURCES_CPP} ${QT_FORMS_HPP} ${QT_MOC_HPP})

target_link_libraries(map_marker ${catkin_LIBRARIES})
target_link_libraries(map_marker Qt5::Widgets)
target_link_libraries(map_marker ${PYTHON_LIBRARIES})
target_link_libraries(map_marker ${Boost_LIBRARIES})
target_link_libraries(map_marker yaml)

install(TARGETS map_marker RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION})
```