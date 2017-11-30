# Welcome to the ESA-PROJ wiki!

This project is about making an architecture for the RoboCup@Work entry for the Fontys@Work team.
To use the wiki, check the sidebar.

# Repository instructions
Check the [[Robot controller setup page|Robot-controller-setup]] to get started with building and dependencies.

The repository itself is the catkin workspace, so you can work right in the cloned folder. Be sure to clone with the `--recursive` option and to `git submodule init && git submodule update` to get the dependencies.

When the system is setup is done check the [[ Launch files page|Launch-files ]] for launch instructions for the robot platform.

## Template files  
Check the [[Template file page|Template-files]] for information on why we use template files to create launch files and how they are structured.

## Building and running  
1. `cd` into the root of the git repo. This is the catkin workspace. Run `catkin_make` and wait for it to be done.
2. Set up the launch files by building from the template files. Run `src/youbot/faw/templates/build_launch.sh`.
3. Run the module you want with `roslaunch faw <file>.launch`. For example, for navigation: `roslaunch faw nav_only.launch`
4. Start [[the UI (instructions)|How-to-use-the-interface]] with `rosrun map_marker map_marker`.

## Other entries  
Previously the Fontys@Work team also participated. Following is their code:

* [Fontys@Work Youbot repository](https://github.com/Youbotfontysatwork/youbot_fontys)
* [Fontys@Work Youbot interface](https://github.com/BasB1/youbot_interface)
