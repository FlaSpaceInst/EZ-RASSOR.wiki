## Summary
The ezrassor_sim_control package defines the actual look of the EZ-RASSOR model inside of the simulation environment. The URDF format in conjunction with Xacro is used to define the properties of the EZ-RASSOR model, especially since ROS already understands these formats. This package also defines the scale and pose of the robot model with its various parts. 

## Inputs
The package inputs for the URDF file are the custom model meshes. All of these meshes were built by the original team for the EZ-RASSOR and are contained inside of the meshes folder. For more information on these meshes, please see [[Blender Modeling]].

## Outputs
None

## Topics   
  
### Subscribes to 
> joint_states
  
### Publishes to 
> tf

## Launch File(s)
> **spawn_model.launch**   
> 
> Description: Generates the full robot description by parsing through the xacro files by passing that input to the spawn_model package. Also launches the robot_state_publisher node so that state positions can be published to tf. 
>
> Arguments:   
> * **id**    (default="")    | The robot ID number   
> * **x**     (default="0")   | Starting x position for robot pose (not recommended to change)
> * **y**     (default="0")   | Starting y position for robot pose (not recommended to change) 
> * **z**     (default="0.2") | Starting z position for robot pose (not recommended to change)
> * **roll**  (default="0")   | Starting roll orientation for robot pose (not recommended to change)
> * **pitch** (default="0")   | Starting pitch orientation for robot pose (not recommended to change)
> * **yaw**   (default="0")   | Starting yaw orientation for robot pose (not recommended to change)