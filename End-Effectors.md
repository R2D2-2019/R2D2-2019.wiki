
# Module End Effector

|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface](#2-Interface) |
| 3 |[Research](#3-Research) |
| 4 |[UML Diagrams](#4-UML-Diagrams) |
| 5 |[Unit tests](#5-Unit-tests) |
| 6 |[Development log](#6-Development-log) |

# 1. Description
In R2D2 the boundary objects that can be found at the end of a robot arm are defined as end effectors.
This module has the responsibility to operate the current attached end effector. A universal interface handles all incoming commands and operates the end effector. 

## List of end effectors:
### Claw
The claw can pick up small / light objects.

# 2. Interface
The interface for this module is still being worked on. There will be a different frame for different end effectors since they will most likely require different variables and the frames will be of different sizes. At the moment we are working on the Claw end effector. This end effector will listen to the END_EFFECTOR_CLAW frame.

## Module frames
### Frame struct
END_EFFECTOR_TYPE
- type (end_effector_type)

### Input
A request to see what end effector is attached to the robot.

### Output
The type of the end effector attached to the robot.


## Claw
### Frame structs
END_EFFECTOR_CLAW
- close (bool)

### Input
A single bool (close).
- True to close the claw.
- False to open the claw.

### Output
Depending on the input the claw will do as follows:
- Close: the claw will close in small steps until it either is blocked by an object or reaches its final state. 
- Open: the claw opens.


## Connection diagram
<img src="https://i.imgur.com/Bvms0M3.jpg" border="0" alt="Connection diagram" width="400"></a>

| Wire(color) | Pin |
|--|--|
| Brown | Ground |
| Red | 5 Volt |
| Orange | d34 |
| Yellow | a0 |

### Explanation
- a0 
This pin is ment for reading the Potentiometer on the SG90 Servo motor, it sends integer(uint16_t) values to the arduino.
These values can be between 1 - 16000 for this end effector, these values can be used to detect collision if the claw has a hold on an object with a certain algorithm that is combined with the PWM signals. Furthermore about this algorithm will be explained in the research.

- d34 
This pin is ment for sending the PWM(Pulse-width modulation) Signals to the Servo motor. these values are also integers(uint8_t) do not have a wide range compared to the a0. The range for this end effector will be around 10 - 35.
Each integer is a position for the claw to be in. This means that the maximum of being opened and closed are const values for a certain end effector. These values still variate per different type of end effector.

# 3. Research
When the swarm is operational in the field, they operate as the third arm of a rescue worker. This means they need to be able to assist the rescue effort in ways unforeseen forehand. To fully equip the robots to deal with every situation that comes their way, end effectors offer a solution. Yet end effectors are a broad concept, and some may fit the use of the R2D2 project more than others.

### Available end effectors
The following end effectors are in company possession and available for use:
- uArm Metallic Universal Holder
- uArm Metallic Gripper
- uArm Suction Cup

### 3d printed end effectors
Multiple end effector designs are available. By default they aren't designed with the uArm in mind. To be able to use them a connecting unit is designed.
To proof the possibility of printing own end effectors for the uArm, a claw has been printed (https://www.thingiverse.com/thing:2538588).
<br>
<img src="https://i.ibb.co/Xth1qPg/IMG-20190416-135940.jpg" alt="RobotClaw"
	title="The printed prototype" width="300" height="200" align="right" />
<br>
The claw is powered by a servo motor (SG90 http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf). To read the value of the potentiometer inside the servo, a wire has been attached to the servo. This has been tested and is accurate enough to work with. We made a formula to calculate the value the potentiometer should read for a given claw_step:

desired_pot_value = 132 * claw_step + 1250

and a formula for the PWM signal for that same claw step:

PWM_signal = claw_step + 13

If the potentiometer reads a value that is too far off then that means that an object is blocking the claw from closing further, and the claw can stop closing and stay in the desired state holding the object.

### Detecting Collision
Working with a expected/fake pot_value and a real pot_value makes it possible to detect collision. When the claw is closing both of the pot values will be almost similar as you can see in this diagram. Once the claw reaches the object while closing, the real value will stop giving the "expected values", meanwhile the fake pot value will give the "expected values". This means both values spread out from each other, once the difference is big enough it will stop closing and collision is detected.

<img src="https://i.imgur.com/5qZ5EPk.png" width="50%" height="50%">
<img src="https://i.imgur.com/p8X0TGD.png" width="50%" height="50%">

# 4. UML-diagrams

<img src="https://i.imgur.com/GDozWzx.png" border="0" alt="Class diagram end effectors"></a>

## Explanation
We decided to make a base end_effector class and let the different kinds of end effectors inherit from the base class. The reason behind this is so that we can give a generic end_effector object to the module class which makes the module class compatible with every kind of end effector. Every end effector has to override the process function because it is impossible to make a generic process function that works with every single end effector. The type of the end effector gets set in the constructor of the end effector and can be requested with get_type() to get the type of end effector that is connected. The set_listen_for_frames function has to be overwritten by the end effector to set the frames that the module will listen to. By default the module will listen to all end effector frames but with the set_listen_for_frames you can for example listen to only claw frames. The last function that any end effector class has to overwrite is the reset function. This function is used to reset the end effector to its default state, this is different for every end effector. In case of the claw the reset function would open the claw.

# 5. Unit tests
The tests are still being worked on. We already tested if the claw can pick up cubes with the sizes 3x3x3 cm and 5x5x5 cm. We have not printed the tips of the claw so separate tests with the tips attached still need to be done. A thing that also could be tested is the grip on different materials and the amount of weight that the claw can hold.
https://docs.google.com/document/d/1yCiF1QL_twKMFI9juPhW5864F3rBgfmaKQWeQEXYTNY/edit

# 6. Development log

### Sprint 11
We tested the functionality of the claw (if it can pick up objects of certain sizes).
We Made progress on the interface and the frames for internal communication.
### Sprint 10
We tested the potentiometer in the servo and made formulas to normalise the servo pwm signal and the potentiometer value.
We made the code for the claw functionality and the interface.
### Sprint 9
We tested the claw with a different servo motor and made a new class diagram.
### Sprint 8
This week we tested the claw that the previous team made. 
### Sprint 7
This week we prepared the documentation for the transfer.
### Sprint 6
This week we made a claw for Uarm. a PWM library has also been created.