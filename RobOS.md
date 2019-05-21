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
| 3 |[How to use RobOS](#3-How-to-use-RobOS)  |
# 1. Description

<p>RobOS is the operating system that combines all modules by handling their internal communication. RobOS listens for frame_types processes frame_types and send beck out frame_types. These frame types are packets in the shape of structs with different data elements. RobOS can acces these elements to either copy, send or change the data that is stored in these elements.</p>

# 2. RobOS current state

<p>16-5-2019: RobOS is now setup for the first demo scheduled on 22th May. In short, for this demo RobOS will be handling 5 modules. "Manual control", "moving platform", "distance sensor", "power" and "display". RobOS can now listen to the frames send by "manual control", "distance sensor" and "power". RobOS can send frames to "display" and "moving platform."</p>

<p align="center">
  <img src="https://imgur.com/wc8vI08.png" width="60%" height="60%">
</p>

# 3. How to use RobOS

## 3.1. Creating a new module

In order to add a module to RobOS you first need to add a new class for this module.
In this example we will be adding the temperature module

1. Inside `code->headers` create a new header file, we will name it `temperature_frame_action.hpp`
2. The bare-metal module class looks like this and will be the same for all future modules:

```c++
#pragma  once

#include  <frame_action.hpp>
#include  <hwlib.hpp>

namespace r2d2::robos {
	class  temperature_frame_action_c : public  frame_action_c {
	private:
		int16_t ambient_temperature;
		int16_t object_temperature;
	public:
		temperature_frame_action_c(base_comm_c &comm, actions_t  &actions);
		
		void  process_packet(frame_s &frame);

		virtual  void  reply_to_data();

	}; // class temperature_frame_action_c
} // namespace r2d2::robos
```
**Note:** We added two variables inside the private block in this example for saving the received information, this is not a must for every module.

We will explain what each function does in step 4.

3. Inside `code->src` create a new source file, we will name it `temperature_frame_action.cpp` 
4. In the code below you can see how all the required functions are implemented:

```c++
#include  <temperature_frame_action.hpp>

namespace r2d2::robos {
	temperature_frame_action_c::temperature_frame_action_c(base_comm_c &comm, actions_t  &actions)
		: frame_action_c(comm, frame_type::TEMPERATURE, actions) {
	}

	void  temperature_frame_action_c::process_packet(frame_s &frame) {
		auto temperature_frame =  frame.as_frame_type<frame_type::TEMPERATURE>();
		// If the ambient temperature of the object temperature is changed,
		// mark changed to true and set local values to the received values
		if (ambient_temperature !=  temperature_frame.ambient_temperature) {
			changed =  true;
			ambient_temperature =  temperature_frame.ambient_temperature;
		} else  if (object_temperature !=  temperature_frame.object_temperature) {
			changed =  true;
			object_temperature =  temperature_frame.object_temperature;
		}

		// Data recieved, reset timer
		mark_received();
	}

	void  temperature_frame_action_c::reply_to_data() {
		if (changed) {
			hwlib::cout << "Ambient temp: " << ambient_temperature / 10
						<< " Object temp: " << object_temperature / 10 << '\n';
			changed = false;
		}
	}
} // namespace r2d2::robos
```
Inside the constructor's initialization list you specify what `frame_type`  this module is expecting, in our case it's `frame_type::TEMPERATURE` **make sure** to set this correctly after copying this code.

The `process_packet(frame_s &frame)` function get's called every time when a in the constructor specified frame is received.

The piece of code `auto temperature_frame =  frame.as_frame_type<frame_type::TEMPERATURE>();` is used to get the actual frame. Change `frame_type::TEMPERATURE` to the frame_type you specified in the constructor

The boolean `changed` which comes from the `frame_action_c` inherited class can be used with for example the `reply_to_data()` function to only run a piece of code if the new information is received

The `mark_received();` is called at last to reset a timer which i used to request a in the constructor specified frame_type.

The `reply_to_data()` function get's called every ~150ms, here you can see the `changed` boolean being used. In this example it only prints the ambient temperature and object temperature, when either of these where changed.
Printing something in the terminal is not the use case of the RobOS module and is just as an example. In the actual temperature module code, the received temperature is parsed to a `frame_display_8x8_character_via_cursor_s` frame_type and send over the CAN-bus so the temperature can be displayed on a display.

## 3.2. Making use of the new module

1. Inside `code->headers->module.hpp` include the newly created module.
2. Create an instance of the class inside the private block.
3. Add the module inside `module_c`'s initialization list and add your module's required parameters, which should be `comm` and `actions`
4. Underneat that, inside `comm.listen_for_frames` add the required frame, in our case it is `frame_type::TEMPERATURE`
**Note:** The maximum amount of frames you can listen for the time is 8, this won't be enough in the near future, if more then 8 are going to be necessary you will need to talk to Lex or Koen.
5. Congrats you made it to the end 🎉 you should now be able to upload RobOS to the Due and the frames should be getting processed.