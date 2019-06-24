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
* autonomy.launch
    This launch file launches all of the necessary components
* disparity.launch
    This launch file
