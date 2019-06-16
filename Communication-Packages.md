## Summary  
Please add a relevant summary here.

For more information on the communication packages, check out their Wiki pages.  
  
**packages/communication**   
├── [[ezrassor_controller_server]]  
├── [[ezrassor_joy_translator]]  
└── [[earassor_topic_switch]]

## Usage   
Each package within this package has its own set of launch files. There are no launch files that sit in the root communication folder and this is by design; any launch files that will need to reference multiple packages exist inside of the **extras** package. 