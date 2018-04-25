## SLAM
[How to setup your hector slam](http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot)

[hector_mapping](http://wiki.ros.org/hector_mapping?distro=kinetic)

1. Introduction    
    * hector_mapping is a SLAM approach that can be used without odometry as well as on platforms that exhibit roll/pitch 
    motion (of the sensor, the platform or both). It leverages the high update rate of modern LIDAR systems like the Hokuyo 
    UTM-30LX and provides 2D pose estimates at scan rate of the sensors (40Hz for the UTM-30LX). 
2. Important parameter
    * ~map_resolution (double, default: 0.025)
        * The map resolution [m]. This is the length of a grid cell edge.
    * ~map_size (int, default: 1024)
        * The size [number of cells per axis] of the map. The map is square and has (map_size * map_size) grid cells.
    * ~map_update_distance_thresh (double, default: 0.4)
        * Threshold for performing map updates [m]. The platform has to travel this far in meters or experience an angular change as described by the map_update_angle_thresh parameter since the last update before a map update happens.
    * ~map_update_angle_thresh (double, default: 0.9)
        * Threshold for performing map updates [rad]. The platform has to experience an angular change as described by this parameter of travel as far as specified by the map_update_distance_thresh parameter since the last update before a map update happens.
3. Lesson learnt
    * Make sure your encoder or IMU does not have much error,
    since hector slam is computing the transformation based on
    laser scan cloud point. When walking down the hall, the feature of
    cloud point would not change much and mapping might get accumulated
    error.
    * Your laser should have large range and fast updating frequency.

[hector_geotiff](http://wiki.ros.org/hector_geotiff?distro=kinetic)
1. Introduction:
    * hector_geotiff provides a node that can be used to save occupancy grid map, robot trajectory and object of interest
     data to RoboCup Rescue compliant GeoTiff images.
2. Parameters almost need no tweaking.