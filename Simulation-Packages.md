## Summary  
The simulation packages are a collection of packages that are directly related to running and operating the Gazebo simulation.    

For more information on the simulation packages, check out their Wiki pages.  
  
**packages/simulation**   
├── [ezrassor_sim_control](simulation-packages/ezrassor_sim_control.md)   
├── [ezrassor_sim_description](simulation-packages/ezrassor_sim_description.md)   
└── [ezrassor_sim_gazebo](simulation-packages/ezrassor_sim_gazebo.md)

## Usage   
Each package has its own set of launch files. There are no launch files that sit in the root simulation folder and this is by design; any launch files that will need to reference multiple packages exist inside of the **extras** package. 