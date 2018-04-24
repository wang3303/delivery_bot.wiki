Welcome to cellphone robot project! This Wiki is part of [Project Cellphone robot](https://github.com/AGKhalil/Cellphone_Robot/wiki) and is mainly focused on a ROS package including some extended functionalities, hardware control, as well as message-passing between the android application and the ROS system resided on any linux system. In our project, we decide to use [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/), a single-board computer with considerate computation power. 
# Structure of Package
![img](https://github.com/wang3303/ros_cellphonerobot/blob/master/ROS.png)
# Interaction with Android
![img](https://github.com/wang3303/ros_cellphonerobot/blob/master/android.png)
# Quick tutorial
Check [Here](https://github.com/wang3303//blob/master/README.md).

## External Resources
### Hardware
* [Raspberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)- We implement this microchip to run ROS as well as get and send signals.
### Software
* [Robot Operating System (ROS)](http://www.ros.org/)- ROS is used as the base for organizing message passing.
## Documentation
Here is the documentation for concrete functions for each node and detailed explanations of the organization of the system. 
Wiki
- [Home](https://github.com/wang3303/delivery_bot/wiki/Home)
- [Basics](https://github.com/wang3303/delivery_bot/wiki/Basics)
- [Start Remote Node/Rviz](https://github.com/wang3303/delivery_bot/wiki/remote-machine)
- [Start Remote launch file](https://github.com/wang3303/delivery_bot/wiki/remote-launch)
- Components of system
    - [Lidar Setup](https://github.com/wang3303/delivery_bot/wiki/laser-scanner-setup)
    - [Differential Drive ROS Package](https://github.com/wang3303/delivery_bot/wiki/Diferential-drive)
    - [Differential Drive Arduino Package](https://github.com/wang3303/delivery_bot/wiki/ROS-arduino)
    - [SLAM](https://github.com/wang3303/delivery_bot/wiki/SLAM)
    - [Navigation](https://github.com/wang3303/delivery_bot/wiki/Navigation)
    
## Open Source Code Implemented In This Project
* [nav_stack]()
* [hector_mapping]()