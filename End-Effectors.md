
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


## Input
- Function call per type of end effector.

## Output
- Movement

## 3. Research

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
The claw is powered by a servo motor (SG90 http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf). To read the value of the potentiometer inside the servo, a wire has been attached to the servo. This method has not yet been tested. One should first test the voltage of this wire before attaching it to an Arduino.



## 4. UML diagrams


## 5. Development Log
A quick summary of the work done to the specific module during the most recent sprint.
Every summary has a header with the week/sprint, the most recent sprint needs to be above the older ones.
Example:
### Sprint 7
This sprint we have researched X and programmed Y. The current state of the module is Z.
### Sprint 6
This sprint we have researched X and programmed Y. The current state of the module is Z.

## 5. Unit tests

This needs to be determined how the documentation exactly needs to be done. 

## 6. Development log

The development log show what every sprint has been done.
