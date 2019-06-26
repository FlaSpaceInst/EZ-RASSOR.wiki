# Summary
The ezrassor_autonomous_control packages utilizes the stereo camera and inertial measurement unit (IMU) to navigate, avoid obstacles, and mine regolith on extraterrestrial surfaces. The package is lightweight so that it can run on weaker hardware at a decent frame rate. The package utilizes visual odometry for self localization and navigation and is designed to work with the [Zed Mini](https://www.stereolabs.com/zed-mini/). The [Zed Mini](https://www.stereolabs.com/zed-mini/) provides all computation for stereo odometry and point cloud generation so in this case the system can simply subscribe to all of the topics produced by the camera. In the event that another camera is being used that does not provide the stereo odometry, the [viso2_ros](http://wiki.ros.org/viso2_ros) package or something similar will be necessary to produce the proper output.

# Inputs
* [Disparity Image](http://docs.ros.org/api/stereo_msgs/html/msg/DisparityImage.html)
* [IMU](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Imu.html)
* [Joint State](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/JointState.html)

The package also expects several other [Standard Messages](http://wiki.ros.org/std_msgs) which will contain information about battery life and other hardware related errors and statuses. The current version of the software is set up to work with Gazebo reading from several topics that are published by the simulation. In order for the package to work on a physical robot, the subscriber call backs which are assigned in ai_objects.py should be altered to match the specific hardware being used. 

_Note - Future development on this package will work to make this process automated by querying certain topic names in the launch file._

# Outputs
* [Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html)

The package will also output a variety of strings providing information about the status of the system.

# Nodes
## autonomous_control
## distance_map
## tf_camera_broadcaster

# Launch Files
* autonomous_control.launch
    This launch file launches all of the necessary components of the autonomy suite. It contains arguments that allow for different components of the system to be toggled on and off, as well as, allowing for the names of each of the movement topics to be set. All possible inputs are listed below:

``wheel_instructions_topic``
    \nThe wheel instructions topic name. This argument is required.

``front_arm_instructions_topic``

    The front arm instructions topic name. This argument is required.

``back_arm_instructions_topic``

    The back arm instructions topic name. This argument is required.

``front_drum_instructions_topic``

    The front drum instructions topic name. This argument is required.

``back_drum_instructions_topic``

    The back drum instructions topic name. This argument is required.

``digsite_x_cord``

    The target x coordinate for the initial dig site. Default: 10

``digsite_y_cord``

    The target y coordinate for the initial dig site. Default: 10

``max_linear_velocity``

    The max linear velocity of the system. This should not be changed in most circumstances. 

Default: 1

``max_angular_velocity``

    The max angular velocity of the system. This should not be changed in most circumstances. 

Default: 1

``enable_real_odometry``

    Whether or not the odometry being used is real or if the information is gathered directly from the simulation. This is useful for testing parts of the system not involving odometry directly or avoiding errors for low texture sim environments. 

Default: false

``enable_cameras``

    Whether or not the camera displays are enabled and the stereo image processing is being calculated. If real odometry is not being used and obstacle avoidance is not required then the autonomous system does not require processing and display of camera feeds. In most circumstances, this should be set to true, but setting it to false can significantly reduce computational requirements. 

Default: true



