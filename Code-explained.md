## C++
a

## Qt
b

## ROS node
c

## CMake
Because we want to combine Qt and ROS we have to create our own [CMakeLists.txt](https://github.com/minhtrietdiep/ESA-PROJ/blob/Gui/src/map_marker/CMakeLists.txt) to compile the code. We use the ROS compiler `catkin_make` and have to link the Qt library to this compiler.

**Do not change this unless you fully understand what you are doing!**

The CMakeList is made for 2 different ROS versions:
* ROS Indigo, running on Ubuntu 14.04, using Qt4
* ROS Kinetic, running on Ubuntu 16.04, using Qt5

Currently the robot is running on Indigo but to make the application future-proof we decided to test the application on a Kinetic machine.

### ROS Indigo
To find the required libraries we have to tell CMake to link to the right files, using `find_package` CMake will look for the right package and link it to the compiler. 

```make
find_package(catkin REQUIRED COMPONENTS qt_build tf roscpp)
```

We have to initialize the ROS components, this can be done using the `catkin_package` command. 

```make
catkin_package()
```

In ROS Indigo we can use the component `qt_build` which is enables us to use the `rosbuild_prepare_qt4` macro. This will initialize the Qt instances. Next we can use the `QT4_ADD_RESOURCES`, `QT4_WRAP_UI` and `QT4_WRAP_CPP` macros which compiles the Qt specific files.

```make
rosbuild_prepare_qt4(QtCore QtGui)
QT4_ADD_RESOURCES(QT_RESOURCES_CPP ${QT_RESOURCES})
QT4_WRAP_UI(QT_FORMS_HPP ${QT_FORMS})
QT4_WRAP_CPP(QT_MOC_HPP ${QT_MOC})
``` 

Now we compiled all the ROS and Qt specific files we can create and install an executable using the standard CMake method.

```make
add_executable(map_marker ${QT_SOURCES} ${QT_RESOURCES_CPP} ${QT_FORMS_HPP} ${QT_MOC_HPP})
target_link_libraries(map_marker ${QT_LIBRARIES} ${catkin_LIBRARIES} yaml)
install(TARGETS map_marker RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION})
```

### ROS Kinetic