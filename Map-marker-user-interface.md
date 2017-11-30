## Goal of the application
At the RoboCup@Work competition, before the actual tasks start, the teams get an hour to map the arena for the robot and prepare the robot. The guidelines state that the robot needs to know these points and no human can interfere after the robot has started working automatically. There is a computer attached to the robot on which most software runs. 

The RoboCup@Work guidelines also state that each team has a period of an hour before their turn to map the arena and set up the interesting points. In order to create the list of interesting points we have to create a way for the user to mark them on the created map. 

## Application features
The main features of the application are:
* The user has a visual representation of the map
* The user can see the position and orientation of the robot on this map
* The positions of the navigation points and work area’s are visible on the map
* New navigation points and work area’s can easily be added, updated or removed
* The user can add no-go zones on the map
* Markers can be imported and exported using YAML files
* Markers will be stored in the ROSPARAM

## How to use the application
[How to use the user interface](How-to-use-the-interface).  
[How the application is built](How-the-application-is-built).

## Dependencies
### ROS Indigo
Qt (tested with 4.8.6)
```bash
sudo apt-get install qtcreator
```
Yaml (tested with 0.1.4)
```bash
sudo apt-get install libyaml-dev
```

### ROS Kinetic
Qt (tested with 5.9.2)
```bash
wget https://download.qt.io/official_releases/qt/5.9/5.9.2/qt-opensource-linux-x64-5.9.2.run
chmod +x qt-opensource-linux-x64-5.9.2.run
./qt-opensource-linux-x64-5.9.2.run
```
Python (tested with 2.7.12)
```bash
sudo apt-get install python-dev
```
Boost (tested with 1.58.0)
```bash
sudo apt-get install libboost-all-dev
```
Yaml (tested with 0.1.6)
```bash
sudo apt-get install libyaml-dev
```