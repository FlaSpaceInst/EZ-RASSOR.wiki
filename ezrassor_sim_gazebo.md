## Summary
The ezrassor_sim_gazebo package launches the Gazebo simulation program with the appropriate world configuration. Also included are the custom object files for the world and the ISS which are stored through git-lfs. This allows for the user to only need to clone the repository and have immediate access to the material files.

## Inputs
Utilizes objects from the materials, dem, and gazebo_models folders.

## Outputs
None

## Topics   
None

## Launch File(s)
> **sim_gazebo.launch**   
> 
> Description: Launches Gazebo from the passed in world file name. 
> 
> Arguments:   
> * **world** (default="base") | The name of the .world file that will launch in Gazebo
> * **use_sim_time** (default="true") | Use Gazebo-published simulation time over the ROS topic/clock for ROS nodes
> * **gui** (default="true")   | Launch the GUI for Gazebo after once is running
> * **recording** (default="false") | Enable Gazebo state log recording
> * **debug**  (default="false")   | Start gzserver in debug mode using gdb
> * **paused** (default="false")   | Start Gazebo in paused state