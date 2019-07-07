
<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>

***

<p align="center"><b>RobOS</b></p>

***

|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[RobOS current state](#2-robOS-current-state)  |
| 3 |[Diagrams](#3-Diagrams)  |
| 4 |[How to use RobOS](#4-How-to-use-RobOS)  |
| 5 |[Future Development](#4-Future-Development)  |
| 6 |[Development Log](#6-Development-Log) |
# 1. Description

<p>RobOS is an operating system that acts as the main controller of the system and combines all modules by handling their internal communication. RobOS has the task of executing assigned roles. These roles can be hardcoded, or given by a task giver (such as Swarm Management).</p>

# 2. RobOS current state
06-07-2019: (This is the last version for r2d2 2019) <br>
RobOS has two core components, robos core and robos role. RobOS can be assigned a role and listens for frames internally. These frame types are packets in the shape of structs with different data elements. RobOS can access these elements to either copy, send or change the data that is stored in these elements. Different roles can be assigned to this robot under the condition that each required module is available on the robot.






# 3. Diagrams
## 3.1 UML
**RobOS Class Diagram**

![RobOS Class Diagram](https://user-images.githubusercontent.com/31763631/60773416-ce538800-a105-11e9-8d21-d42e591f44fa.png) <br>
Older version of the class diagram, can be found in the [drive folder](https://drive.google.com/drive/folders/1Jhq835coq7qFWH0Ol7yeGc08JKb9MG5O) of robOS. <br>

**RobOS core class**

The class robos_core_c is the main controller of the module and is made and run on start up. It contains a state machine which calls for different functions depending on the state. The state machine is located in the process function loop wherein robos_core_c listens for frames.

**init(role_states init_state)**
Function that sets the state and should be run first before process is called.

**process()**
The main function of robOS that should be called in the main after the init() has been called. It runs a loop with a state machine.

**wait_command()**
Function that does nothing but wait for command frames. Returns an int errorcode which should be a 0 if no errors occur.

**init_role()**
Function that is called to mount a role, initializing its variables and checking that all required modules are present. Returns an int errorcode which should be a 0 if init was successful.

**run_role()**
Function that calls the run function of the currently mounted role. Returns an errorcode that should be 0 if everything is running correctly.

**update_modules()
Function that acquires all modules present on the robot. It does this by requesting identity packets from the CAN-bus, waiting and filtering for identity frames before adding any found module to the module array.


**RobOS role Class**

![Class_robOS_role](https://user-images.githubusercontent.com/31763631/60773432-0bb81580-a106-11e9-81dd-76f503fec95c.png) <br>
The abstract class *robOS role* must be overriden by a role class, like the *robos_example_role* class as seen in the robOS class diagram. The *robOS role class* contains 2 virtual and 3 pure virtual functions.

**virtual functions:** <br>
+ get_required_modules()
+ get_required_packets()

**pure virtual functions** <br>
+ get_role_name()
+ run(frames)
+ cleanup()

The *robOS core* class can request the modules and packets that are required to run this role. The name can be requested to clarify the role (this information could be stored in swarm analytics). This is done with the *get* functions.

**get_role_name()** <br>
This function must be overriden and should return the name of the role.

**get_required_modules()**<br>
This function could be overriden. It returns an array (of frame_id) with all modules required to run this role.

**get_required_packets()**<br>
This function could be overriden. It returns an array (of frame_types) with all packets required to run this role.

**run(ringbuffer,comm)**<br>
This function must be overriden. You should pass this function a ringbuffer_c and comm_c.
This is like the process function of other modules, it handles all actions of the current role. <br>
+ **example role:** <br>
Take for example a role named *manual_control_robot*, which contains the modules *manual_control*, *moving_platform*, 
 *power* and *robOS*. The *run()* function request input form *manual_control*, this input will be send to *moving_platform* (*moving_platform* has requested this input from *robOS*). *RobOS* request the battery percentage form *power*. When the battery is below a percentage of 5%, it sends data to stop *moving_platform* and quits sending data until the battery is above 5%. <br>
This function returns a integer. This number could indicated the execution was succesfully or not. Currently you can find more info about these numbers [here](https://github.com/R2D2-2019/R2D2-2019/wiki/RobOS#return-messages) (still work in progress).


**cleanup()** <br>
This function must be overriden. This function is called, when a role is finished or a new role is required.
It resets the modules and unnecessary objects, so the robot is ready for a new role. This function also returns a integer.

#### Return messages 

The *run()* and *cleanup()* function return a message. RobOS could handle different actions based on these messages. It could stop de *run()* process, when a module is missing. Numbers 0 to 9 are reserved for *robOS* and numbers above can be used for other modules.

| **number** | **message** |
| ---------- | ----------- |
| 0 | Succes |
| 1 | Succes but don’t run again && Notify smm task finished |
| 2 | Unkown error |
| 3 | Missing module|
| 4 | Timeout on function |
| 5 | Reserved |
| 6 | Reserved |
| 7 | Reserved |
| 8 | Reserved |
| 9 | Reserved |
|>9 | Module defined |


**RobOS State Diagram**
![Imgur](https://i.imgur.com/YPjvTGJ.png)

## 3.2 Wiring with ESP
![robos esp_bb](https://user-images.githubusercontent.com/22635990/60507819-4fa3b880-9cc9-11e9-8e16-af6437b9affc.png)

## 3.3 Position in the system
![RobOS Idea (1)](https://user-images.githubusercontent.com/22635990/59864035-41c76c80-9386-11e9-8848-97be4a02b05a.png)


# 4. How to use RobOS

## 4.1. Creating a new module

In order to add a module to RobOS you first need to add a new class for this module.
In this example we will be adding the temperature module

1. Inside `code->headers` create a new header file, we will name it `temperature_frame_action.hpp`
2. The bare-metal module class looks like this and will be the same for all future modules:

```c++
#pragma  once

#include  <frame_action.hpp>
#include  <hwlib.hpp>

namespace r2d2::robos {
	class temperature_frame_action_c: public frame_action_c<frame_type::TEMPERATURE> {
	public:
		temperature_frame_action_c(base_comm_c &comm, frame_s &frame);

		virtual  void  reply_to_data() override;

	}; // class temperature_frame_action_c
} // namespace r2d2::robos
```
Inside `public frame_action_c` you need to specify which frame_type you expect, in our case it's `frame_type::TEMPERATURE`

3. Inside `code->src` create a new source file, we will name it `temperature_frame_action.cpp` 
4. In the code below you can see how all the required functions are implemented:

```c++
#include  <temperature_frame_action.hpp>

namespace r2d2::robos {
	temperature_frame_action_c::temperature_frame_action_c(base_comm_c &comm,frame_s &frame)
		: frame_action_c(comm, frame){
	}
	
	void  temperature_frame_action_c::reply_to_data() {
		if (!changed) {
			return;
		}
		hwlib::cout << "Ambient temp: " << last_frame.ambient_temperature / 100
					<< " Object temp: " << last_frame.object_temperature / 100 << '\n';
		changed = false;
	}
} // namespace r2d2::robos
```
The `reply_to_data()` function get's called every time when a in the constructor specified frame is received.

The boolean `changed` which comes from the `frame_action_c` inherited class and can be used to only run a piece of code if a new frame is received (if the data inside the new frame is different from the last one).

In this example it only prints the ambient temperature and object temperature, when the frame is different from the previous received frame.

Printing something in the terminal is not the use case of the RobOS module and is just as an example. In the actual temperature module code, the received temperature is using the `display_ostream.hpp` class to send the temperature to a display.

## 4.2. Making use of the new module

1. Inside `code->headers->frame_handler.hpp` include the newly created module.
1. Inside the switch statement add a case for your new module, it should look like this:<br>
```c++
case temperature_frame_action_c::action_type:
	temperature_frame_action_c(comm, frame).reply_to_data();
	break;
```
**Note:** replace `temperature_frame_action_c` with your created module.

1. Go to `code->headers->module.hpp` inside the `comm.listen_for_frames` function add the required frame, in our case it is `frame_type::TEMPERATURE`.
**Note:** The maximum amount of frames you can listen for the time is 8, this won't be enough in the near future, if more then 8 are going to be necessary you will need to talk to Lex or Koen.
1. Congrats you made it to the end 🎉 you should now be able to upload RobOS to the Due and the frames should be getting processed.

## 5. Future Development

Ideally robOS would be divided as such: robos core would act like a kernel, handling internal error messages, mounting, repairing or dismounting roles, send data through to external for Swarm Management. Roles would act like a shell on top of that handling all module communication and executions thereby making the robot “work”. Role would listen to packets relevant for this purpose and core to packets for external and any other packets that would require logging. This latter could potentially also be handled by role and communicated to core if deemed more optimal.

Roles could be made by any team even without access to relevant modules as the internal logic would be set up as such that all actions could be defined abstractly and then implemented when the modules were acquired, by them or other teams. This way development could be done continuously and independently. Additionally, whereas all actions are now done sequentially, an RTOS type of library could be implemented without too much need for tinkering with the core structure.

External still needs to be fully implemented into robOS. Ideally it would be mounted on the SPI of the Arduino containing robOS and be implemented as a library.


## 6. Development Log



**Sprint 19**
(02-07-19)
Demo roles Designed (role_manual_contoller role_controller_slave)

(01-07-19)
New DEMO designed that uses RobOS, manual controlled Beetles that stream vision data to a screen (QR-Readers).

(28-06-19)
RobOS Core state machine basic structure built, RobOS Role Abstract Class finished.
 
(24-6-19)
New RobOS design has been approved by leads and Jorn(PO), development has started.

(20-6-19)
With new information from Ext Com, RobOS has been redesigned as such that Ext Com will be integrated into it. With this new design choice, all data must now go through RobOS. This new change is however pending a decision of the leads and CEO. Additionally roles have been redefined and a class and state diagram has been drafted.

(24-6-19)
The latest design choices have been approved and will now be realized.

**Sprint 18** (19-6-19):
The position and role of RobOS is refined and diagrams are made. The main idea behind the role is to maintain control over the system but can be bypassed by sensors that require a high bandwidth such as audio and video. 

**Sprint x**(May 15th ->):
First version RobOS including a mock test.
Frame_types added for first demo.

**Sprint x:**
Reworked RobOS so that it will be easier in the future to add new fram_types.
Code clean up.

https://github.com/R2D2-2019/RobOS/commits/release