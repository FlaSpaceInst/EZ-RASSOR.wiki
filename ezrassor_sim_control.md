## Summary
The ezrassor_sim_control package subscribes to several instruction topics and converts those values into data that can be sent directly to the EZ-RASSOR's joint controllers, based on joint mappings in the sim_control.yaml file. These joint controllers then move the robot's drums, drum arms, and wheels in the simulation.   

The data conversion performed in this package is especially necessary to apply a constant speed modifier to each instruction. Each python node in the ezrassor_sim_control package has a max_speed variable which serves as this modifier.

## Inputs
None  

## Outputs
None  

## Topics   
### Subscribes To   
> front_arm_instructions, back_arm_instructions, front_drum_instructions, back_drum_instructions, wheel instructions   
> 
### Publishes To   
> arm_front_velocity_controller, arm_back_velocity_controller, drum_front_velocity_controller, drum_back_velocity_controller, left_wheel_front_velocity_controller, left_wheel_back_velocity_controller, right_wheel_front_velocity_controller, right_wheel_back_velocity_controller

## Launch File(s)
> **model_controls.launch**   
> 
> Description: Spawns the EZ-RASSOR joint controllers so that they can receive data and starts the python nodes for the arms_driver, wheels_driver, and drums driver. 
>
> Arguments:   
> * **id** (default="") | The robot ID number   