# Robot Arm
|index| subject |
|--|--|
| 1 |[Description](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm#1-description)  |
| 2 |[Interface description](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm#2-interface-description)  |
| 3 |[Research](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm#3-research)  |
| 4 |[UML Diagrams](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm#4-uml-diagrams)  |
| 5 |[Development log](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm#5-development-log) |

## 1. Description
The robot arm is a way to move an [end effector](https://github.com/R2D2-2019/R2D2-2019/wiki/End-Effectors) to its destination in location and orientation. There must be a way to attach the base-plate for the End effectors. This module is relevant because the way the robot arm is controlled needs to be specified. 

## 2. Interface description

After creating a robot arm that is based upon this interface you can use the following methods.

### move_head_to_coordinate
Move the Head of the arm to a specific point.
#### Parameters
const vector3i_c &coordinate - X and Y are for the vertical movement of the arm. Z is the rirection of the arm in degrees.
Overload uint16_t speed - The speed at which the arm has to move.

### rotate_head
Rotate the the head of the robot arm. If the arm supports it.
##### Parameters
int16_t rotation - The direction it has to rotate to.


### Interface file
https://github.com/R2D2-2019/robot_arm/blob/master/code/headers/robot_arm_interface.hpp

## 3. Research

For the Robot Arm Research Document, see [this](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm-Research-Document) link.
<br>

This research paper is about which robotic arm is suitable in rescue operations. This research is necessary because a robot arm not only becomes more expensive if it can lift more, but also becomes heavier. The weight of the arm should be taken into account as this research is in the context of Robo Rescue and these robotic vehicles are powered by batteries. Thus draining faster as they become heavier. A small robot arm is recommended as the size of the [moving platform](https://github.com/R2D2-2019/R2D2-2019/wiki/Moving-Platform) is limited. The budget that the University of Applied Sciences Utrecht can use is also limited.
<br><br>
When we keep the weight, budget, lifting capacity and size of the arm in mind, we can draw the following conclusion [we will draw conclusion when the desired information is known].
[[This link is for development of the paper only]](http://libguides.usc.edu/writingguide/abstract)
<br><br>
[Installation of the uArm](https://github.com/R2D2-2019/R2D2-2019/wiki/uArm-Swift-Pro-installation-guide)
<br>
[Installation of Servo Controlled 4DOF DIY](https://github.com/R2D2-2019/R2D2-2019/wiki/Servo-Controlled-4DOF-DIY)

### Conversation with a professional about inverse kinematics (Marius Verstegen)
Inverse kinematics is the mathematical process of recovering the movements of an object in the world from some other data, such as a film of those movements, or a film of the world as seen by a camera which is itself making those movements. This is useful in robotics and in film animation.

We thought that the inverse kinematics were complex. So we wanted to meet a professional who could taught us some basics about it. The conversation is documented in this file ["Inverse kinematics conversation with Marius"](https://docs.google.com/document/d/1mG4doOo1VOwVIjqMK5cTDLGRxDVNZ_aC6CgtTRC9huc/edit?usp=sharing)

### Hardware Tests:

#### Uarm:
the Uarm had many setbacks in terms of hardware failure. So we made a hardware test for our current Uarm.
Here are is the document and video as supporting document:

[document](https://docs.google.com/document/d/1GsrpK_QNDb8cWepVHByJcNTNtTgn175YunmEh_EdnGs/edit?usp=sharing) & 
[video](https://cdn.discordapp.com/attachments/590072613968019511/593412974320812032/IMG_3942.MOV)

### Software comparison tests & precision and accuracy tests uArm swift pro

#### Document contents
The test document contains the following things:
 - Hardware & software setup instructions
 - Test overview explaining the tests
 - Instructions on how to replicate these tests
 - The test results
 - A conclusion taken from said test results
 - A retrospective on the tests and setup

#### Introduction
Since there were some hardware issues surrounding the uArm swift pro, we’ve decided to make standardized tests to check the basic functionalities of the uArm swift pro. We will also be looking at the accuracy and precision during these tests. All these tests will be executed using uArmStudio and self-written code. uArmStudio is software that sends gcode over the serial connection to the robot arm. This software was developed by the company that made the uArmSwift pro so we can assume that this software can control the uArm swift pro without any issue. The self-written code can be found on our GitHub linked in the test document.

#### Results
uArmStudio software precision

|        | X-axis | Y-axis |
|--------|--------|--------|
| Spread | 4 mm   | 5 mm   |

uArmStudio software accuracy

|        | X      | Y     |
|--------|--------|-------|
| Target | 150 mm | 50 mm |
| Result | 144 mm | 47 mm |
| Offset | -6 mm  | -3 mm |

uArmStudio software grid
As seen on the pictures in the test document the further outward from the center the further the z-axis lifts.

self-written code precision

|        | X-axis | Y-axis |
|--------|--------|--------|
| Spread | 5 mm   | 4 mm   |

self-written code accuracy

|        | X      | Y     |
|--------|--------|-------|
| Target | 150 mm | 50 mm |
| Result | 146 mm | 47 mm |
| Offset | -4 mm  | -3 mm |

uArmStudio Software grid
As seen on the pictures in the test document the further outward from the center the further the z-axis lifts just like the uArmStudio software.

#### Conclusion
After taking the tests and reviewing the data retrieved from said tests, there is little difference between our self-written code and the uArmStudio code as far as we can see. This is a good thing since our code performs the same as uArmStudio and does not lose any quality. It is hard to say that our code is better this is because of the sample size. The grid tests showed us that the z-axis will be higher the further you are from the origin at the base of the uArm swift pro we can assume this is due to the construction or firmware rather than uArmStudio or our self-written code.

For the full test raport see the document [here](https://drive.google.com/file/d/1CYEprQcUoGGB6Qq1fMkmKHXush5-kg5M/view?usp=sharing).

## 4. UML diagrams

### 'Full class diagram without the DIY robot arms'
![](https://cdn.discordapp.com/attachments/590072613968019511/591268666566377483/class_diagram.png)

This diagram describes the robot arm interface. click here for the [diagram](https://www.draw.io/?state=%7B%22ids%22:%5B%221zwDxWyXE1x3QexdubeFUEDYi1OMLPTOs%22%5D,%22action%22:%22open%22,%22userId%22:%22105629879655330536740%22%7D#G1zwDxWyXE1x3QexdubeFUEDYi1OMLPTOs). This interface will be a standard robot arm and all the robot arms wil get the methods of the interface.
![](https://cdn.discordapp.com/attachments/590072613968019511/596585259643043840/dd605f09f50836568bb23021caab8bf0_original.png)

As shown in the image above. The robot arm will have to move in 3d (xyz) so the minimal joints are 3.

**Decisions:**
we have thought about creating only 1 function that can call multiple gcode commands. The idea was to set all the commands in an enum class and set a parameter in the function that uses the enum class. Unfortunately, that is impossible because every gcode command requires different parameters to enter the gcode as desired like (moving the head: g0 X"param" Y "param" Z"param") . So we chose to create a function for every gcode command.

The only thing that can be added is an enum class for reading the commands per function and a better overview.


### `gcode_generator_c`
The `gcode_generator_c` is an interface. The reason this is an interface is because every robot arm may have different gcode commands. The interface has a protected `char buffer[Size]`, because the size of every arm may differ aswell. The `uarm_gcode_generator_c` inherits from `gcode_generator_c` and is responsible for creating a gcode command for the uArm Swift Pro.
<p align="center">
  <img src="https://i.imgur.com/MDT6TfH.png" width="80%" height="80%">
</p>

### `robot_arm_interface_c`
The `robot_arm_interface_c` is responsible for creating an all-purpose class. Every robot arm has the following functionality:
- Ability to move its head to a coordinate
- Ability to move its head to a coordinate, given a certain speed
- Ability to rotate its head

<p align="center">
  <img src="https://i.imgur.com/RjvTPbe.png" width="80%" height="80%">
</p>

### Overview
Currently, this is the overview of the class diagram. So far, only `uarm_swift_pro_c` has been implemented.

<p align="center">
  <img src="https://i.imgur.com/AvY5YdP.png" width="80%" height="80%">
</p>

##3 axis robot arm

![Imgur](https://i.imgur.com/UTlMM1q.png)

we have chosen to make an own class for the inverse kinematics because there are difrent way to use inverse kinematics so it`s easy to switch to a diffrent method of inverse kinematics. 3_axis_robot_controller_c class can control the SNAM and MeArm but not the Uarm beacuse that works with diffrent protocols. Beacuse of the fact that the 3_axis_robot_controller_c is a inherantence of the  robot_interface_c it will be easy to control all the arms with the same frames via the can bus and easy to switch from robot arm type in a demo. 

![](https://i.imgur.com/w7GR0um.png)

The inverse kinematics class can calculate angle of theta and beta if there is a coordinate given for the end effector. In the image the first joint of the arm is line c. line a is the second joint of the robot arm and line b is the vector of the coordinate of the end effector. Angle theta is on the me arm at the right bottom and angle beta is at the left bottom.

below some code for the main to move SNAM only on the x as, when i tested it it was also only moving on the x-as with a little precision error on the y as.

`
int main() { 
//kill the watchdog WDT->WDT_MR = WDT_MR_WDDIS;
hwlib::wait_ms(1000);
auto test_channel = r2d2::pwm_lib::pwm_c(4); 
auto freq = r2d2::pwm_lib::frequencies::f_320hz;
test_channel.select_frequency(freq);
auto test_channel2 = r2d2::pwm_lib::pwm_c(5);
test_channel2.select_frequency(freq); 
auto clockA = r2d2::pwm_lib::clocks::CLOCKA;
test_channel.set_global_pwm_clock(50, clockA);
auto clockB = r2d2::pwm_lib::clocks::CLOCKB;
test_channel2.set_global_pwm_clock(50, clockB);
auto calculator = calculate_inverse_kinematics_c(100, 190);
auto servo1 = servo_c(test_channel);
auto servo2 = servo_c(test_channel2);
auto meArm = axis_robot_arm_c(servo1, servo2, calculator);
auto coordinate = vector3i_c(120, 20, 0);
while (1) { for (int16_t i = 10; i < 200;
i += 5) { hwlib::cout << i << '\n';
auto coordinate = vector3i_c(i, 25, 0);
meArm.move_head_to_coordinate(coordinate);
hwlib::wait_ms(76); 
} hwlib::wait_ms(1500); } `


## 5. Development Log

#### Target functionality
- Universal interface for all implemented robot arms.
- Implementation for uArm swift pro
- Implementation for MeArm
- Implementation for SNAM arm


#### Current functionality
- Universal interface for all implemented robot arms.
- Basic implementaiton uarm swift pro

#### Required Hardware
- uArm swift pro
- arduino due
- MeArm
- SNAM arm
### sprint 14
We have inserted and finished the uarm classes with all the gcode commandos that were necessary for the robot arm or the demo. Also we got some tests done with the accuracy and precision of the uarm. Our main focus this week for the uarm was to make a demo application so we added the canbus implementation.

### Sprint 13
We have finished processing the comments from the code review of the pull request to the master branch.
The previous sprint we had an issue with our Uarm that the USB port broke off. This issue is apparently very common and multiple of the Uarm's have this issue. The last working Uarm has been taken from storage to be used and it has been tested for its basic functionalities. After when the Uarm was tested we added some extra functionalities, such as move to polaire coordinates and move a specific motor separately 

Also we have got some interest in inverse kinematics for the robot arms beside the Uarm, but we thought that the inverse kinematics methods were complex. So we wanted to meet a professional who could taught us some basics about it. The conversation is documented in this file ["Inverse kinematics conversation with Marius"](https://docs.google.com/document/d/1mG4doOo1VOwVIjqMK5cTDLGRxDVNZ_aC6CgtTRC9huc/edit?usp=sharing)

There are some methods in the interface that were not implemented and could not fit with the uarm gcode implementation. So we decided to delete them and translate it to rotate_motor_by_id method. 


### Sprint 12
The Uarm had an issue where the usb port broke of, this has been mentioned to the ceo. 

### Sprint 11
We started looking at the PWM library and how to use it with the small SG90 servos. Small code was written as test but nothing major yet

### Sprint 10
We build the SNAM arm

### Sprint 9
We build the MeArm and started reading up on how to implement it. Started small testing's outside the R2D2 environment to figure out how it works

### Sprint 8
We (team 2) took over the module from this point on, sprint 7 dev log was not present. 
- Worked on reading up on everything

### Sprint 7
- 

### Sprint 6
- Created UML diagrams for `gcode_generator_c` and its derived classes
- We've integrated `uarm_gcode_generator_c` with `uarm_swift_c`
  - This way, `uarm_swift_c` can call functions from `uarm_gcode_generator_c`
- Pull requests from `features` to `release`
- Pull requests from `release` to `master`
- Troubleshooting uarm
  - When sending a command to the uarm, it does not work, however it has worked before.

### Sprint 5
- Implemented movement of the uArm swift pro
- Created `vector3_c` class
  - Including adjacent tests with `Catch2`
- Created `uarm_gcode_generator_c` and `gcode_generator_c`
  - Including adjacent tests with `Catch2`