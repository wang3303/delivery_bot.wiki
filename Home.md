Welcome to cellphone robot project! This is part of [Project Cellphone robot](https://github.com/wang3303/ros_cellphonerobot)
: a RPi-based navigation robot. In our project we decide to use Raspberry Pi 3 Model B
, a single-board computer with considerate computation power. Read [wiki](https://github.com/wang3303/delivery_bot/wiki)
for concrete details.

Our robot is able to accomplish the following task:
* Build an map while moving around
* Receive goal location from android app and navigate to the goal based on the map built

The android app can be found [here](https://github.com/AGKhalil/Cellphone_Robot/tree/master).

## Demo Video
[![Demo Video](https://github.com/AGKhalil/Cellphone_Robot/blob/master/wiki_images/VideoSS.png)](https://youtu.be/IUkcgtFX2zM)
# SLAM
![img](https://github.com/wang3303/delivery_bot/blob/master/slam.png)
# Navigation
![img](https://github.com/wang3303/delivery_bot/blob/master/navigation.png)
# Quick tutorial
Check [Here](https://github.com/wang3303/delivery_bot).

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
* [nav_stack](http://wiki.ros.org/navigation)
* [hector_mapping](http://wiki.ros.org/hector_mapping)
* [amcl](http://wiki.ros.org/amcl)