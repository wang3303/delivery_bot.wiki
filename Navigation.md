## Navigation

### [localization](http://wiki.ros.org/amcl)
This package provides a particle filter to estimate the location of the robot, given the laserscan and 
odometry message. If odometry from encoders and the measurements of dimensions of robot is perfect, the localization
might not be necessary. However, due to uncertainty of model, the constantly shifting coordinate /odom is dynamically 
changing to correct the localization through partical weight calculation and resampling.  
![tf](https://github.com/wang3303/delivery_bot/blob/master/amcl_localization.png)

### [path planning and localiztion](http://wiki.ros.org/move_base)

Structure:
![tf](https://github.com/wang3303/delivery_bot/blob/master/move_base.png)

Important Parameters:
* ~controller_frequency (double, default: 20.0)
    * The rate in Hz at which to run the control loop and send velocity commands to the base.