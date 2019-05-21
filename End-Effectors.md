
# Module End Effector

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
“In robotics, end effectors are the end robotic parts that attach to robotic arms or appendages. End effectors are instrumental in robot design and engineering, because so much of what robots do involves the manipulation of objects, or other key tasks for which the robot needs some form of a hand, grip or grasping device at the end of a limb.” ([https://www.techopedia.com/definition/15220/end-effector](https://www.techopedia.com/definition/15220/end-effector)) In R2D2 the boundary objects that can be found at the end of a robot arm are defined as end effectors.

### User stories
The following user stories have been specified:
- As a system I want to have access to the end effectors module so the system can issue commands to an end effectors.
- As a robot arm module I want to be able to get the physical length of an end effectors so I’m able to calculate and end position.

## 2. Interface description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:


### Input
- Function call per type of end effector.

### Output
- Movement

### Connection diagram
<img src="https://i.imgur.com/Bvms0M3.jpg" border="0" alt="Connection diagram" width="400"></a>

| Wire(color) | Pin |
|--|--|
| Brown | Ground |
| Red | 5 Volt |
| Orange | d34 |
| Yellow | a0 |

## 3. Research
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

If the potentiometer reads a value that is too far off then that means that an object is blocking the claw from closing further.

## 4. UML diagrams

<img src="https://i.imgur.com/xjjT1Vr.png" border="0" alt="Class diagram end effectors"></a>

## 5. Unit tests
\-
## 6. Development log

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