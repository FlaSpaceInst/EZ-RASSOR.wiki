TEMP
ezrassor_controller_server

* Summary
The ezrassor_controller_server listens for robot instructions on the local area network. Instructions are parsed and routed to appropriate ROS topics as they are received. The instructions detected by the controller server typically originate from the mobile controller application, and may include commands to move the robot forward, backward, or to rotate the robot's drums (among other things).

* Launch Files
** configurable_controller_server.launch
This launch file spins up a single controller server node. This node is configured via arguments at launch.
*** Arguments
port | The port that the server listens on.
wheel_instructions_topic | The topic that wheel instructions are published to.
front_arm_instructions_topic | The topic that front arm instructions are published to.
back_arm_instructions_topic | The topic that back arm instructions are published to.
front_drum_instructions_topic | The topic that front drum instructions are published to.
back_drum_instructions_topic | The topic that back drum instructions are published to.

* Inputs/Outputs
The controller server listens on a port for HTTP JSON requests that contain instructions. The format of a JSON request is as follows:
"""
    {
        "autonomous_toggles" : int [0, 1, 2, 4, 8],
        "target_coordinate" : {
            "x" : float [any],
            "y" : float [any]
        },
        "wheel_instruction" : string [forward, backward, left, right],
        "front_arm_instruction" : float [-1.0 to 1.0],
        "back_arm_instruction" : float [-1.0 to 1.0],
        "front_drum_instruction" : float [-1.0 to 1.0],
        "back_drum_instruction" : float [-1.0 to 1.0]
    }
"""
The domain of each field is shown in brackets. All of these fields are optional (partial instructions are valid).

The controller server outputs partial instructions to several topics.
autonomous toggles -> /autonomous_toggles
target coordinates -> /target_coordinates
front arm instructions -> front_arm_instructions_topic configured at launch
back arm instructions -> back_arm_instructions_topic configured at launch
front drum instructions -> front_drum_instructions_topic configured at launch
back drum instructions -> back_drum_instructions_topic configured at launch