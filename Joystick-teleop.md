Currently, the [navigation stack starts the nodes to get a controller working](https://github.com/minhtrietdiep/ESA-PROJ/blob/master/src/youbot/faw/templates/youbot_control/gamepad.template). This controller, a Playstation 4 controller, is connected to the controlling laptop with Bluetooth.

The [`src/youbot/faw/config/ps3.config.yaml`](https://github.com/minhtrietdiep/ESA-PROJ/blob/master/src/youbot/faw/config/ps3.config.yaml) file is used for reading the controller parameters, and the nodes `youbot_joy_node` and `teleop_twist_joy` translate controller output to `cmd_vel` commands. This controller is used during mapping and to move the robot directly.

## Controls

The left stick controls the movement, the right stick controls the rotation.

On the PS4 controller:
* X moves the robot quickly. __DO NOT__ use this mode while navigating or anything related to accurate movement.
* O moves the robot slowly. This speed is suitable for the sensors and the robot tracks its position.

The slow movement speed should always be used, unless navigating is not necessary. If the robot has been moved at high speed, the navigation stack needs to be restarted with the robot in its home position, for it to be able to accurately locate itself again.


