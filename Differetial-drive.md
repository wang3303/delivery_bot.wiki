## Differential Drive
This package is modified from [differential_drive](http://wiki.ros.org/differential_drive).

#### diff_tf 
Provides the base_link transform.
1. Published Topics
    * odom - (nav_msgs/Odometry)
        * Publishes the odometry (the current pose and twist) of the robot.
    * tf
        * Broadcasts the transform between the odometry frame and the robot's base_link.
2. Subscribed Topics
    * lwheel_vel (std_msgs/Float32)
        * left wheel velocity in m/s
    * rwheel_vel (std_msgs/Float32)
        * right wheel velocity in m/s
    * lwheel_distance (std_msgs/Float32)
        * left wheel distance traveled in meter within last period
    * rwheel_distance (std_msgs/Float32)
        * right wheel distance traveled in meter within last period
3.  Important Parameters
    * ~rate: This is the tf and odom publishing rate and should NOT be faster than pid_velocity.

####pid_velocity 
A basic PID controller with a velocity target.
1. Published Topics
    * wheel_vel (Float32)
        * The current velocity of the wheel in meters/second.
2. Subscribed Topics
    * wheel (Int16)
        * The output of the rotary encoder, in ticks.
    * wheel_vtarget (Float32)
        * The desired velocity in meters/second. If no messages are received for timeout_ticks ticks
        , wheel_vel is driven to zero.
    * wheel_vel (std_msgs/Float32)
        * wheel velocity in m/s
    * wheel_distance (std_msgs/Float32)
        * wheel distance traveled in meter within last period
3. Important parameters
    * ~Kp (float, default:10)
        * Proportional gain to the PID controller.
    * ~Ki (float, default:10)
        * Integral gain to the PID controller.
    * ~Kd (float, default:0.001)
        * Derivative gain to the PID controller.
    * ~out_min (float, default: -255)
        * Minimum output of the wheel_vel topic.
    * ~out_max (float, default: 255)
        * Maximum output of the wheel_vel topic.
    * ~rate (float, default: 20)
        * The frequency at which to publish the wheel_vel topic (in Hz)
    * ~rolling_pts (float, default: 2)
        * The number of previous velocity used in the PID calculations. A median, average, or low-pass filter
        can be applied.
    * ~deadband (Int, default: 8)
        * When control effort is greater than 0 but less than deadband, the motor drive will output deadband with
        expected sign.
    * ~windup (float, default: .05)
        * If velocity error is larger than windup, the error integral will not change.
    * wheel_low_wrap (int, default: 0.3 * (encoder_max - encoder_min) + encoder_min
    * wheel_high_wrap (int, default: 0.7 * (encoder_max - encoder_min) + encoder_min
        * If a reading is greater than wheel_high_wrap and the next 
        reading is less than wheel_low_wrap, then the reading has 
        wrapped around in the positive direction, and the odometry 
        will be calculated appropriately. The same concept applies 
        for the negative direction.
####twist_to_motors 
Translates a twist to two motor velocity targets
1. Published Topics
    * lwheel_vtarget - (std_msgs/Float32)
        * The target velocity for the left wheel (in M/s)
    * rwheel_vtarget - (std_msgs/Float32)
        * The target velocity for the right wheel (in M/s)
2. Subscribed Topics
    * twist - (geometry_msgs/Twist)
        * The target twist for the robot. Only the x and r components of the twist message are used, the others are ignored.
3. Important Parameters
    * ~base_width - (float, default:0.1)
        * The distance between the robot's wheels in meters.
    * ~rate - (int, default:50)
        * The rate that the output velocity target messages will be published (in Hertz)
    * ~timeout_ticks - (int, default:2)
        * The number of velocity target messages that will be published after the last twist message is recieved.
####hardware
It is a class including a DCmotor class consisting of a motor driver and encoder driver.
    * DCmotor.request_encoder_ticks()
        * getting encoder (int)ticks
    * DCmotor.change_duty_cycle(m_cmd)
        * change control effort output to motor