The communication component of the EZ-RASSOR handles processing inputs from controllers, apps, and autonomous control routines, before routing these processed inputs into the simulation and/or the hardware controllers of the robot. Each package in the communication component is completely independent and configurable, so these packages can be dragged and dropped into other projects, or configured in interesting and unexpected ways to suit the needs of the EZ-RASSOR's users.

**packages/communication**   
├── [[ezrassor_controller_server]]  
├── [[ezrassor_joy_translator]]  
└── [[ezrassor_topic_switch]]