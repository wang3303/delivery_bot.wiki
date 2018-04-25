## Basics


### Message Types
#### [OccupancyGrid](http://docs.ros.org/api/nav_msgs/html/msg/OccupancyGrid.html)

This represents a 2-D grid map, in which each cell represents the probability of occupancy.

Occupancy probabilities are in the range [0,100].  Unknown is -1. Setting a threshold for distinguishing 
between free and occupied space.

#### [Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)
This message expresses velocity in free space broken into its linear and angular parts.

#### [Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html)
This represents an estimate of a position and velocity in free space.  
The pose in this message should be specified in the coordinate frame given by header.frame_id.
The twist in this message should be specified in the coordinate frame given by the child_frame_id

#### [LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html)
This message consists of an array of ranges and an array of intensity at specified angles from 
a planar laser range-finder.

### Transformation
![tf](https://github.com/wang3303/delivery_bot/blob/master/tf.png)
* base_link: The coordinate frame called base_link is rigidly attached to the mobile robot base.
* odom: It is a world-fixed frame and can drift over time, correcting error caused by dead reckoning.
* map: The coordinate frame called map is a world fixed frame, with its Z-axis pointing upwards.
Read [Coordinate Frames for Mobile Platforms](http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot) for details.

### Differential Drive
In baselink coordinate, if the distance between wheels is L, then:

![equation](http://latex.codecogs.com/gif.latex?\dot{x}=\frac{v_{left}+v_{right}}{2}) 

![equation](http://latex.codecogs.com/gif.latex?\dot{y}=0) 

![equation](http://latex.codecogs.com/gif.latex?\dot{\phi}=\frac{v_{left}-v_{right}}{L}) 

*Note: differential drive is not able to move sideways*




