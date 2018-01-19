This node was made to handle the [refbox](https://github.com/industrial-robotics/atwork_central_factory_hub) commands and was based on the [atwork_refbox_ros_client example](https://github.com/industrial-robotics/atwork_refbox_ros_client). It handles the protobuf messages that are sent from the refbox. The node will publish all the tasks as [`atwork_ros_msgs/Task.msg`](https://github.com/industrial-robotics/atwork_refbox_comm) on the topic `/refbox_receiver/task_info`. The [[Task handler|Task-handler]] node is subscribed to this topic and will handle the contents of this message.

The diagram below shows the communication between the nodes.  
  
![Panic node diagram](https://raw.githubusercontent.com/wiki/minhtrietdiep/ESA-PROJ/img/refbox/Refbox-Comm.png)