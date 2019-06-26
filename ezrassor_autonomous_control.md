# Summary
The ezrassor_autonomous_control package utilizes the stereo camera and inertial measurement unit (IMU) to navigate, avoid obstacles, and mine regolith on extraterrestrial surfaces. The package is lightweight so that it can run on weaker hardware at a decent frame rate. The package utilizes visual odometry for self-localization and navigation and is designed to work with the [Zed Mini](https://www.stereolabs.com/zed-mini/). The [Zed Mini](https://www.stereolabs.com/zed-mini/) provides all computation for stereo odometry and point cloud generation so in this case, the system can simply subscribe to all of the topics produced by the camera. In the event that another camera is being used that does not provide the stereo odometry, the [viso2_ros](http://wiki.ros.org/viso2_ros) package or something similar will be necessary to produce the proper output.

# Nodes
## autonomous_control
This node functions as the central control hub of the autonomous system and performs the majority of the publishing. In order to add autonomous functionality, new functions should be created in auto_functions.py, utility_functions.py, or nav_functions.py and then would be called inside autonomous_control.py. ai_objects.py contains two classes which encapsulate the publishers and state variables relevant to the autonomous system. If new environmental variables or publishing is required this file is where those changes should be made.
## distance_map
This node performs the obstacle detection and laser scan functionality for the autonomous system. The node subscribes to the disparity image and performs a custom mock laser scan using the information available in this image. It publishes this laser scan data and a warning flag if an obstacle is detected.
## tf_camera_broadcaster
This node simply broadcasts the transform from the baselink of the robot to the position of the left camera. This allows for more accurate pose calculations when visual odometry is running. 

# Inputs
## autonomous_control
#### stereo_odometer/odometry
Type: [Odometry](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html)

Callback: odometryCallBack

#### imu
Type: [IMU](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Imu.html)

Callback: imuCallBack

#### joint_states
Type: [Joint State](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/JointState.html)

Callback: jointCallBack

#### obstacle_detect
Type: [Int8](http://docs.ros.org/indigo/api/std_msgs/html/msg/Int8.html)

Callback: visionCallBack

#### autonomous_toggles
Type: [Int8](http://docs.ros.org/indigo/api/std_msgs/html/msg/Int8.html)

Callback: autoCommandCallBack

## distance_map
#### disparity
Type: [DisparityImage](http://docs.ros.org/jade/api/stereo_msgs/html/msg/DisparityImage.html)

Callback: callback

## Notes
The current version of the software is set up to work with Gazebo reading from several topics that are published by the simulation. In order for the package to work on a physical robot, the subscriber callbacks which are assigned in ai_objects.py should be altered to match the specific hardware being used. Future development on this package will work to make this process automated by querying certain topic names in the launch file._

# Outputs
## autonomous_control
#### wheel_instructions
Type: [Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)

#### autonomous_front_arm_instructions
Type: [Float32](http://docs.ros.org/melodic/api/std_msgs/html/msg/Float32.html)

#### autonomous_back_arm_instructions
Type: [Float32](http://docs.ros.org/melodic/api/std_msgs/html/msg/Float32.html)

#### autonomous_front_drum_instructions
Type: [Float32](http://docs.ros.org/melodic/api/std_msgs/html/msg/Float32.html)

#### autonomous_back_drum_instructions
Type: [Float32](http://docs.ros.org/melodic/api/std_msgs/html/msg/Float32.html)

#### status
Type: [String](http://docs.ros.org/melodic/api/std_msgs/html/msg/String.html)

#### secondary_override_toggle
Type: [Bool](http://docs.ros.org/melodic/api/std_msgs/html/msg/Bool.html)

## distance_map
#### obstacle_detect
Type: [Int8](http://docs.ros.org/indigo/api/std_msgs/html/msg/Int8.html)

#### scan
Type: [LaserScan](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/LaserScan.html)


# Launch Files
## autonomous_control.launch
This launch file launches all of the necessary components of the autonomy suite. It contains arguments that allow for different components of the system to be toggled on and off, as well as, allowing for the names of each of the movement topics to be set. All possible inputs are listed below:

#### wheel_instructions_topic
The wheel instructions topic name. This argument is required.

#### front_arm_instructions_topic
The front arm instructions topic name. This argument is required.

#### back_arm_instructions_topic
The back arm instructions topic name. This argument is required.

#### front_drum_instructions_topic
The front drum instructions topic name. This argument is required.

#### back_drum_instructions_topic
The back drum instructions topic name. This argument is required.

#### digsite_x_cord
The target x coordinate for the initial dig site. 

Default: 10

#### digsite_y_cord
The target y coordinate for the initial dig site. 

Default: 10

#### max_linear_velocity
The max linear velocity of the system. This should not be changed in most circumstances. 

Default: 1

#### max_angular_velocity
The max angular velocity of the system. This should not be changed in most circumstances. 

Default: 1

#### enable_real_odometry
Whether or not the odometry being used is real or if the information is gathered directly from the simulation. This is useful for testing parts of the system not involving odometry directly or avoiding errors for low texture sim environments. 

Default: false

#### enable_cameras
Whether or not the camera displays are enabled and the stereo image processing is being calculated. If real odometry is not being used and obstacle avoidance is not required then the autonomous system does not require processing and display of camera feeds. In most circumstances, this should be set to true, but setting it to false can significantly reduce computational requirements. 

Default: true