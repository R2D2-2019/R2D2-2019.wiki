# Robot Arm
|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Development log |

## 1. Description
The robot arm is a way to move a end effector to its destination in location and orientation. There must be a way to attach the base-plate for the End effectors. This module is relevant because the way the robot arm is controlled needs to be specified. 

## 2. Interface description

#### Input
The input of the robot arm will be the location the robot arm has to move to.
Also the speed at with the robot arm moves must be specified.

#### Output
T.B.D. Maybe the current position of the robot arm.




## 3. Research

### ["Robot Arm Research Document"](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm-Research-Document)

This research paper is about which robotic arm is suitable in rescue operations. This research is necessary because a robot arm not only becomes more expensive if it can lift more, but also becomes heavier. The weight of the arm should be taken into account as this research is in the context of Robo Rescue and these robotic vehicles are powered by batteries. Thus draining faster as they become heavier. A small robot arm is recommended as the size of the [moving platform](https://github.com/R2D2-2019/R2D2-2019/wiki/Moving-Platform) is limited. The budget that the University of Applied Sciences Utrecht can use is limited to 5000 [ask PO for exact amount money available] euros.

### "uArm swift Pro"

TODO  - Description/creation


### "Servo Controlled 4DOF DIY"

TODO - Description/creation

## 4. UML diagrams

TODO

## 5. Development Log

#### Target functionality
- Universal interface for all implemented robot arms.
- Implementation for uArm swift pro
- Implementation for 4DOF DIY robot arm


#### Current functionality



#### Required Hardware
- uArm swift pro
- arduino due
- 4DOF DIY robot arm

### Sprint 6
The week we have implemented movement of the uArm swift pro, vector3 object creation, 