## Description module
A module to generalize a collection of end effectors so the main system can operate without direct knowledge of the type of end effector.
And the specified list of the end effectors used within R2D2.

-----
## Context
“In robotics, end effectors are the end robotic parts that attach to robotic arms or appendages. End effectors are instrumental in robot design and engineering, because so much of what robots do involves the manipulation of objects, or other key tasks for which the robot needs some form of a hand, grip or grasping device at the end of a limb.” (https://www.techopedia.com/definition/15220/end-effector)
In R2D2 the boundary objects that can be found at the end of a robot arm are defined as end effectors. 

### User stories
The following user stories have been specified:
- As a system I want to have access to the end effectors module so the system can issue commands to an end effectors.
- As a robot arm module I want to be able to get the physical length of an end effectors so I’m able to calculate and end position.

### System requirements
The following system requirements have been specified by the product owner:
- Must be able to pick up a small object with the size 3 cm³.
- Must be able to move small object with the size 5 cm³.

The following system requirements are derived from talks with stakeholders:
- The CEO of R2D2 specified the use of the uArm swift pro. To accommodate the uArm, end effectors must be able to fit.
- End effectors can be used without the uArm. requiring them to be control independent with the uArm.


-----
## Input
- Function call per type of end effector.

## Output
- Movement

-----

## Why is this module relevant?

To make the system independent of variable end effector hardware.

-----

## Research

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




