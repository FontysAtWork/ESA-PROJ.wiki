# Welcome to the ESA-PROJ wiki!

This project will realize the architecture for the RoboCup@Work entry for the Fontys@Work team.

# Repository instructions
Check the [[Robot controller setup page|Robot-controller-setup]] to get started with building and dependencies.

The repository itself is the catkin workspace, so you can work right in the cloned folder. Be sure to clone with the `--recursive` option and to `git submodule init && git submodule update` to get the dependencies.

# Template files
In order to set up the launch files with params from another file, execute `src/youbot/faw/templates/build_launch.sh`.

Then, run everything with `roslaunch faw <file>.launch`. Note that only relevant launch files are listed as dependencies of those launch files are with the .include extensions.

