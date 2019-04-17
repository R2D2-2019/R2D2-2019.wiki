<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<br>
<p align="center">R2D2</p>
<p align="center">2018_TCTI-R2D2-17_3_V</p>


***

<p align="center"><b>Robot Arm Research Document</b></p>

***

<p align="center">
  <b><i>Authors:</i></b><br>
  - Rik <i>Honcoop</i> <br>
  - Tim van <i>Dijk</i><br>
  - Jasper de <i>Winther</i><br>
  - Renske <i>Kuip</i><br>
  - Marc <i>Dirven</i><br>
</p>

<br>

> ‘‘Based on its characteristics of a robot arm - which will operate in the following calamities: (forest) fires, gas leaks and earthquakes - is there an arm that you can select that can help victims in disastrous situations by, for example, removing obstacles or administering devices?’’

<br><br><br><br>

## Abstract
This research paper is about which robotic arm is suitable in rescue operations. This research is necessary because a robot arm not only becomes more expensive if it can lift more, but also becomes heavier. The weight of the arm should be taken into account as this research is in the context of Robo Rescue and these robotic vehicles are powered by batteries. Thus draining faster as they become heavier. A small robot arm is recommended as the size of the [moving platform](https://github.com/R2D2-2019/R2D2-2019/wiki/Moving-Platform) is limited. The budget that the University of Applied Sciences Utrecht can use is limited to 5000 [ask PO for exact amount money available] euros. 
<br><br>
When we keep the weight, budget, lifting capacity and size of the arm in mind, we can draw the following conclusion [we will draw conclusion when the desired information is known].

[[This link is for development of the paper only]](http://libguides.usc.edu/writingguide/abstract)

# Table of contents
1. [Introduction](#1-Introduction)
    1. [Purpose & main question](#1i-purpose--main-question)
    1. [Theoretical framework](#1ii-theoretical-framework)
        1. [Fire](#1iia-fire)
        1. [Gasleak](#1iib-gasleak)
        1. [Earthquake](#1iic-earthquake)
1. [Introduction to robot arms](#2-introduction-to-robot-arms)
    1. [Available arms](#2ii-available-arms)
    1. [Properties](#2iii-properties)
1. [Comparisons](#3-comparisons)
1. [Control of robot arms](#4-control-of-robot-arms)
1. [Recommendations](#5-recommendations)
1. [References](#References)

# 1. Introduction
Nowadays, a lot of processes becomes automated. From gigantic factories to small parts such as lighting in our houses. This also applies to rescue operations. A major advantage of automated rescue operations is that the risk of casualties is reduced because there are simply fewer people present. Automated rescue operations can be accomplished by swarm robots. Swarm robots are numerous, autonomous, small robots that accomplish a task. They coordinate the behaviors of a large number of relatively simple robots in a decentralized manner [[18]](#references). A robot arm is advantageous here because it can be used for many different tasks. The reason for this is, is because a robot arm can move in multiple directions [[4]](#references) and its end-effectors can be replaced depending on which tasks it must perform. The reason for this research, is because robotic arms can be expensive [[6]](#references) and a proper selection must be made because of this.

## 1.i Purpose & main question
The purpose of this research is to determine what a robot arm can do, based on their characteristics, in the event of (forest) fires, earthquakes and gas leaks and find a suitable robot arm that can fulfill these needs. In order to determine what a robotic arm can do, we must first describe what the dangers are of these calamities and what to take into account when dealing in these environments. The main question therefore is:
<br>
> ‘‘Based on its characteristics of a robot arm - which will operate in the following calamities: (forest) fires, gas leaks and earthquakes - is there an arm that you can select that can help victims in disastrous situations by, for example, removing obstacles or administering devices?’’

## 1.ii Theoretical framework
In the following few sections, we will describe the theoretical framework of this research. We will discuss the dangers of the calamities and what a robot arm must be able to do and withstand, in order to have a positive impact in these situations. No conclusions and / or recommendations will be made in these sections yet.

### 1.ii.a Fire
In this section we will look at the dangers of (forest) fires that apply for robot arms. The following sub-question thus applies to this heading:

> ‘‘What are the dangers of (forest) fires that apply for robotic arms?’’

The main threat for robotic arms in catastrophic situations as these, is the heat of the fire that arises when a fire burns. So let us look at the types of fires there are and when the material most robot arms are made off, will melt. This table is based on the following two sources [[1]](#references), [[2]](#references).

|Type                 |Temperature  |
|---------------------|:-----------:|
|Forest fire          |      ~800 °C|
|Log fire flames      |      ~600 °C|
|Bonfire flames       |    ~1.100 °C|
|Bunsen burner flames |    ~1.100 °C|

Note that the temperatures listed above, are the temperatures measured in the core of the fire. Our robot arm will not work in the core of the fire, but just next to it or near it. The temperature will thus vary considerably. Think about keeping your hands over a fire. The temperature on your hands will not be 600 °C.

And, as discussed, the table of certain materials.

|Material         |Melting temperature |
|-----------------|:------------------:|
|Stainless Steel  |             1,510°C|
|Aluminum         |               660°C|
|Cast iron        |     1,127 – 1,204°C|

Now, let's take a look at extinguishing a fire. A fire needs three elements: oxygen, fuel and sufficient temperature. In order to extinguish a fire, one of these three elements needs to be removed.

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Fire_tetrahedron.svg/1024px-Fire_tetrahedron.svg.png" width="50%" height="50%">
</p>

The following enumeration will show what to think about, when removing one of the three elements. Please note that removing fuel from the fire does not prevent the fire from continuing burning. It just prevents the fire from spreading. The fire continues to burn until the fuel that is still available is consumed. This method is commonly used in wildfires [[3]](#references).

* Oxygen
    * Fire blankets;
    * Water;
    * Fire retardants
    * Dirt;
    * Foam;
* Heat (comparable with reducuing the oxygen level)
    * Water;
    * Dirt;
    * Foam;
    * Spreading the fuel to reduce reduce radiant heat
* Fuel
    * Chemical retardants (removes fuel by 'coating' a barrier that protects the fuel from preheating as well as cutting off the supply of oxygen)

Now allow us to return to the sub-question of this section. Depending on what kind of fire the robot arm will assist in, it can surely grab a fire blanket/fire retardant and put/spray this over the fire for example. Fire blankets/fire retardants are not heavy per say, so it does not require a robot arm with a high payload. A robot arm can also hold a fire hose to assist fire-fighters. The robot must be heavy enough to withstand the water pressure that comes out of the hose. <br>

Furthermore, fire can release toxic gasses, and proper gas masks needs to be worn to prevent inhaling these toxic gasses. A robot arm attached to a vehicle can pick up and bring a gas mask to the victim. The disadvantage is however, that the victim needs to be in a state that he/she is still able to apply this gas mask to him-/herself. The weight of the gas mask will be discussed in section [2.i.b Gasleak](#2ib-gasleak).

### 1.ii.b Gasleak
The following sub-question applies to this heading:
> In event of a gasleak, how can a robot arm assist (a person/victim) without harming the victims and itself?

First of all, let us take a look at the following table [[8]](#references). The table describes the top 3 most toxic gasses currently known. Also, it'll give you an indication of the side effects and how it is recognized (signs).

| Number | Gas | Side effects | Signs |
|--------|-----|--------------|-------|
| 1 | Hydrogen Sulphide |  - Reduces body’s oxygen supply <br> - Damages the cells nervous system <br>  - Paralyzes the respiratory system <br> | - Immediate coma |
| 2 | Arsine | - Destroys red blood cells | - Severe headaches <br> - Haemolytic anaemia <br> - nephropathy <br> |
| 3 | Chlorine |  - Irritates the respiratory system <br> - Lung damage |  - Coughing <br> - Vomiting <br> |

Humans are not capable of keeping alive long in these environments as you understand. Either a gas mask will be required or external oxygen. So, that's why our robot arm will transport a gas mask or external oxygen. A gas mask is not very heavy and external oxygen doesn't have to be either. In planes for example, they use a Chemical Oxygen Generator (COG) because a plane has to be light as possible so you can't just bring a huge metal oxygen tank. The COG will generate oxygen based on chemical reactions [[9]](#references)(Skybrary, 2016a). Example of a COG:

<p align="center">
  <img src="https://2.bp.blogspot.com/-ly5oKKHYRPs/WRRfSzwrBnI/AAAAAAAAFYQ/dhQRDiIOdRYY7d_oL_m93RLrRSPRQDH-QCLcB/s1600/7.png" width="40%" height="40%">
</p>

So, COGs and gas masks. That is how a robot arm can assist in gas leaks. The robot arm attached to a vehicle will enter the toxic area and bring the gas mask/COG with him. Then, either a fire brigade assistant can put this gas mask on the victim, or the victim can do this by himself, if he is still physically/mentally able to do this. Of course the fire brigade assistant can bring a gas mask to the victim himself, but that requires at least one of his hands (maybe more if there are multiple victims) which may interfere with his activities in the toxic area.
<br><br>
Another way a robotic arm can help in such areas, is by searching and locating victims. Once a victim has been found, the robot will send location information to notify the rescue workers. In order to recognize a victim, a camera can be placed in the robot end effector. This way, a robot arm with >= 4 DOF (Degrees Of Freedom) can perform a detailed inspection on the victim, a lot of body parts of the victim can be checked. With such a camera arm the robot would also be able to move through small holes in walls to check for victims on the other side.
 
### 1.ii.c Earthquake
The following sub-question applies to this heading:
> In event of an earthquake, how can a robot arm assist (a person/victim) without harming the victims and itself?

First of all, earthquakes themselves aren't really dangerous themselves. People can't be shaken to death by an earthquake. Some movies however may show sudden pieces of ground opening up and people falling into it. But that never happens in real life.
<br>
The first main hazard of earthquakes is that it can cause damage to other objects (buildings in particular) by the shaking of the earthquake or by the ground beneath the objects settling to a different level than it was before (subsidence).

<p align="center">
  <img src="https://static.boredpanda.com/blog/wp-content/uploads/2016/08/italy-earthquake-before-after-fb__700-png.jpg" width="80%" height="80%">
</p>

Another very dangerous occurence during earthquakes is 'liquefaction'. Liquefaction is when pieces of sand or soil get mixed with water during moderate or strong earthquakes. This will result in the ground becoming very soft, thus causing a quicksand effect. If this happens underneath a building it may start to lean, tip over, or sink several feet. After the shaking, the ground firms up again and the water settles back to its original position. This hazard obviously will only happen when the area has groundwater in it. <br>

Earthquakes can also cause ground displacements. Ground displacements are movements of multiple surfaces relative to each other. This can cause grooves in a surface if the movement relative of each other, are opposite. But it really depends on what the movements are of the surfaces [[10]](#references). One example is shown below.

<p align="center">
  <img src="https://patbrittenden.files.wordpress.com/2012/01/ch-quake.jpg" width="50%" height="50%">
</p>

A robot arm can assist in a variety of tasks in earthquake environments. If a victim gets covered under large pieces of debris, a robot arm attached to a vehicle can lift these pieces of (heavy) debris and free the victim potentially.

# 2. Introduction to robot arms
First of all, let us explain what robot arms are.

> ‘‘Robot arms are programmable multi-functional mechanical devices designed to move material, parts, tools, or specialized devices through variable programmed motions to perform a variety of tasks.’’ [[4]](#references)

Robot arms are expensive. Not per say the production of it, but the development of it. We are talking the development of the software here. Robot arms do not look complex at all, but it requires very complex algorithms to determine what the fastest way from point A to B is, in 3D space. There are solutions for this, such as using feedback by using camera's [[5]](#references). Look at this undermentioned picture for example. There are a lot of axis you have to take into account.

<p align="center">
  <img src="https://global.yamaha-motor.com/business/robot/lineup/ya/ya-7/img/index/img_001.jpg" width="70%" height="70%">
</p>
<p align="center">
  <em>Fig. 1.a A robotic arm with 7 shafts</em>
</p>

## 2.i Rescue Operations
Rescue Operations. What are they? Rescue operations are operations /../
<br><br>
In the following few headings, the sub-questions of the main question will be answered.



## 2.ii Available arms
In this section we will show you the robot arms we found in an enumeration, based on the requirements talked about earlier. We will also list the arms we currently have in stock at our Computer Science Lab. It is good to know that customized, professional and accurate robot arms are not just for sale on some webpage. There are companies who specializes in robotic arms. We are a University of Applied Science, so we probably won't spend €90.000 [[6]](#references) on a robotic arm. However, for this research, we will ignore this available budget, and still compare it with other robotic arms. See the enumeration below. Furthermore, we won't go into too much detail in this enumeration. Note that the Do It Yourself robot arm is just an example. You can make it as big, or as small as you'd like. 

* [DIY 4DOF Acryl Robot Arm](https://elektronicavoorjou.nl/product/diy-4dof-acryl-robot-arm/)
* DIY robot arm, see [example](https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/)
* [uArm Swift Pro Main Body](https://store.ufactory.cc/products/uarm-swift-pro-main-body-accessories-excluded)
* [UR3 from Gibas](https://www.universal-robots.com/media/240787/ur3_us.pdf)
* [Advanced Rootic Manipulator (ARM 3.0) Closed Loop](https://www.robotshop.com/ca/en/advanced-robotic-manipulator-arm-3.html)
* [FANUC R-1000iA/120F-7B](https://www.fanuc.eu/be/en/robots/robot-filter-page/r-1000-series/r-1000ia-120f7b)

Currently available in the Computer Science Lab:
* A few [uArm Swift Pro's](https://store.ufactory.cc/products/uarm-swift-pro-main-body-accessories-excluded)
* 1x [UR3 from Gibas](https://www.universal-robots.com/media/240787/ur3_us.pdf)
* Multiple [4DOF robot arms](https://elektronicavoorjou.nl/product/diy-4dof-acryl-robot-arm/)


## 2.iii Properties
Before we are going to show you a table of all the robot arms that might be a potential candidate for this project, we would like you to show the next graph. Keep in mind that this graph is not 100% accurate, it is just an indication. This information is based on the following source [[7]](#references) plus the robot arms we found, further in the document.

<p align="center">
  <img src="https://i.imgur.com/4XjVExp.png" width="100%" height="100%">
</p>

This graph shows that robotic arms starting from 300 to 400 kg can start to perform really heavy tasks.

https://www.robotshop.com/en/dr-robot-jaguar-robotic-arm.html <br>
https://www.robotshop.com/en/advanced-robotic-manipulator-arm-3.html

# 3. Comparisons
### [DIY 4DOF Acrylic Robot Arm](https://elektronicavoorjou.nl/product/diy-4dof-acryl-robot-arm/)
* Weight: 450g
* Max payload:
* Range:
* Input: 5 Volt, 2 Ampère
How to program:
Any hardware that can control 4 servos at the same time can be used to program this robot arm.

Pros:
* Manual control build in

Cons:
* No rotation for end effectors
* Implementing movement algorithm necessary

### [DIY robot arm](https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/)

Entirely customizable

How to program:
Any hardware that can control 6 servos at the same time can be used to program this robot arm.(As by the design specified in the link)

Pros:
* Can be tailor made for a specific robot

Cons:
* Has to be 3d printed
* Implementing movement algorithm necessary
 

### [uArm Swift Pro](https://store.ufactory.cc/products/uarm-swift-pro-main-body-accessories-excluded)
[Details](http://download.ufactory.cc/docs/en/uArm%20Swift%20Pro%20Quick%20Starter%20Guide%20v1.0.17_20180619.pdf)
* Available in our Technical Computer-science lab
* Weight: 2.2kg
* Max payload: 500g
* Range: ~50mm - ~320mm
* Input Voltage: 12V DC

How to program:
https://github.com/uArm-Developer
* Pyhton via serial
* c++ via serial
* ROS

Pros:
* Customizable
* Bluetooth
* Build in Extension port for end effectors

Cons:
* Weight constraints limited to certain angles
* Only 180 degrees of range
* End effectors can’t be rolled over
 
### [UR3 from Gibas](https://www.universal-robots.com/media/240787/ur3_us.pdf)
* Available in our Technical Computer-science lab
* Weight: 11kg
* Max payload: 3kg
* Range: 500mm
* Input Voltage: 24V

How to program:
* [DSL: URScript via a TCP/IP socket](http://me.umn.edu/courses/me5286/robotlab/Resources/scriptManual-3.5.4.pdf)
* User interface

Pros:
* Highest range of available robots
* Can carry the most weight
* Force control
* Fully supported script language
* 360 degrees of range

Cons:
* Meant for static use

# 4. Control of robot arms

### Introduction
We want to create a universal library to control multiple types of robot arms. For this, we have to know how we can control each robot. The library we want to create must be in C++, because this is the most relevant language in our context, as this will most likely be implemented on a (Arduino) microcontroller and C++ affords us a good performance. In this section we explored the possible ways of controlling our robots using C++.

### uArm swift pro
For the uArm Swift pro there is the uArm library available. This library provides a basic interface for Python. (Ufactory, 2017)  The downside of this software is that there is no support for C++ which we’d prefer to use, however it is a (albeit inconvenient) possibility to combine C++ and Python code.

The uArm is controlled with Gcode, so we could utilise a C++ to Gcode parser for our program. This parser will send the desired commands to the arm from a C++ program. An example is GPR, the C++ Gcode parser from Dilon Huff. (Huff, 2017)

### UR3
The UR3 from Gibas can be controlled with the software from Universal Robots (UR) which can be found on their website or using the UR script language. The disadvantage with the software is that it has no direct C++ interface. (Universal Robots, z.d.) However, with script programming you can send a raw script command from an external program, which we can make using C++. The script will then be sent from the host to the robot via a socket connection. (Skovsgaard, 2018) This can also be done using RS-232 connection, so that there is no TCP Port implementation needed.
 
Another way to implement an interface with C++ could be with a library as the free XML-RPC library. This library uses XML documents that contain procedure calls and sends it to a remote server, which is the UR3 in our case. (Kidd, 2001) The downsides to this method are that it might take more memory use and is more complex to implement as opposed to using script programming.

### 4-DOF DIY Robot arm
The 4DOF robot arms we have available don’t have any software on their own yet, but we can connect and control the arm with the Arduino Due. If we’d like to control them with the same interface as the others we’ll have to control the servo motors in the arm separately.
 
To control a servo motor you need pulse width modulation (PWM) to control the electrical pulses.  The servo motor will need a pulse every 20 milliseconds and the length of the pulse will determine the angle wherein the motor rotates. For example, a 1.5ms pulse will make the motor turn to the 90° position. Shorter than 1.5ms moves it in the counter clockwise direction toward the 0° position, and any longer than 1.5ms will turn the servo in a clockwise direction toward the 180° position. (Jameco Electronics, z.d.) (Halherta, 2014)
 
By implementing and using the PWM we can control the joints of the arms and implement the same interface as the other arms. This might be complex to implement, but it is an efficient method.  


## 5. Recommendations
## References
[1] Wildfire Today. (2012, 13 September). At what temperature does a forest fire burn? Retrieved 17 March 2019, from https://wildfiretoday.com/2011/02/26/at-what-temperature-does-a-forest-fire-burn/

[2] Cityfire. (2018, 6 December). The Temperature Of Fire - City Fire Protection. Retrieved 17 March 2019, from https://www.cityfire.co.uk/news/the-temperature-of-fire/

[3] Auburn University. (n.d.). Breaking the Fire Triangle. Retrieved 17 March 2019, from https://www.auburn.edu/academic/forestry_wildlife/fire/breaking.html

[4] OSHA. (n.d.). OSHA Technical Manual (OTM) | Section IV: Chapter 4 - Industrial Robots and Robot System Safety | Occupational Safety and Health Administration. Retrieved 10 March 2019, from https://www.osha.gov/dts/osta/otm/otm_iv/otm_iv_4.html

[5] IEEE Xplore. (2013) Controlling a robotic arm in the 3D space with stereo vision - IEEE Conference Publication. Retrieved at 11 March 2019, from https://ieeexplore.ieee.org/document/6716380

[6] RobotWorx. (n.d.) How Much Do Industrial Robots Cost? Retrieved 11 March 2019, from https://www.robots.com/faq/how-much-do-industrial-robots-cost

[7] Yaskawa America, Inc.- Motoman Robotics Div. (n.d.). Motoman Industrial Robots. Retrieved 12 March 2019, from https://www.motoman.com/industrial-robots

[8] Gas Alarm Systems. (2012, 23 March). 3 of the World's Most Dangerous Gases. Retrieved 14 March 2019, from https://www.ranker.com/list/3-of-the-world_s-most-dangerous-gases/gas-detection

[9]  SKYbrary. (2016a, 17 juli). Chemical Oxygen Generators - SKYbrary Aviation Safety. Retrieved 14 March 2019, from https://www.skybrary.aero/index.php/Chemical_Oxygen_Generators
[10]  UPSeis. (n.d.). What Are Earthquake Hazards? Retrieved March 20, 2019, from http://www.geo.mtu.edu/UPSeis/hazards.html

[11] Halherta. (2014a, July 16). Drive a Servo Motor with The Raspberry Pi's PWM1 Peripheral in C++ · Hertaville.com. Retrieved from http://www.hertaville.com/rpiservo.html

[12] Huff, D.(2017a, October 19). A C++ Parser for GCODE - Dillon Huff. Retrieved from http://www.dillonbhuff.com/?p=399

[13] Jameco Electronics. (n.d.). How Do Servo Motors Work? Retrieved from https://www.jameco.com/jameco/workshop/howitworks/how-servo-motors-work.html

[14] Kidd, E.(2001). XML-RPC for C and C++: Description. Retrieved from http://xmlrpc-c.sourceforge.net/

[15] Skovsgaard (2018, July 25). Script from host to robot via socket connection. Retrieved from http://www.zacobria.com/universal-robots-knowledge-base-tech-support-forum-hints-tips/knowledge-base/script-from-host-to-robot-via-socket-connection/

[16] Ufactory. (2017). uArm Swift Pro Developer Guide. Retrieved from http://download.ufactory.cc/docs/en/uArm-Swift-Pro-Develper-Guide-171013.pdf

[17] Universal Robots.(n.d.). UR3 collaborative table-top robot arm that automates almost anything. Retrieved from https://www.universal-robots.com/products/ur3-robot/

[18] TechTarget. (2017, June). What is swarm robotics? - Definition from WhatIs.com. Retrieved April 2, 2019, from https://searchenterpriseai.techtarget.com/definition/swarm-robotics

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

### ["Robot Arm Research Document"](https://github.com/R2D2-2019/R2D2-2019/wiki/Robot-Arm)

This research paper is about which robotic arm is suitable in rescue operations. This research is necessary because a robot arm not only becomes more expensive if it can lift more, but also becomes heavier. The weight of the arm should be taken into account as this research is in the context of Robo Rescue and these robotic vehicles are powered by batteries. Thus draining faster as they become heavier. A small robot arm is recommended as the size of the [moving platform](https://github.com/R2D2-2019/R2D2-2019/wiki/Moving-Platform) is limited. The budget that the University of Applied Sciences Utrecht can use is limited to 5000 [ask PO for exact amount money available] euros.

### "uArm swift Pro"

TODO  - Description/creation


### "4DOF DIY"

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