<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>
<p align="center">2018_TCTI-R2D2-17_3_V</p>


***
<p align="center">Robot Arm Research Document</p>

***
<br><br><br><br><br><br>


## Abstract
This research paper is about which robot arm has the most favorable strength/lightness ratio, so that it can be applied to Swarm Robotics, with as research question: “Which robot arm has the most favorable strength/lightness ratio, so that it can take part in as much as possible rescue operations and still be affordable?”.<br>

The applied research method is “Triangulation Framework”, which is commonly used in the Information and Communication Technology sector.

Discussion … etc results… etc

TODO:
In dit stukje tekst zal er nog zo kort mogelijk beschreven moeten worden wat de resultaten zijn van het onderzoek en de discussie. Zie: https://explorable.com/writing-an-abstract

## Management summary
...

## Table of contents
1. [Preface](#Preface)
2. [Introduction to robot arms](#Introduction)
    1. [Available in our context](#Available)
    2. []()
3. Potential solutions
4.
5.

## 1. Preface
As the abstract has clarified us, this research paper is about robot arms for Swarm Robotics. The main problem of finding a proper robot arm is that robot arms can be expensive depending on their precision and lifting power. It will also come in handy if we know how precise this robot arm has to be for these so called, “rescue operations”. Of course, rescue operations is a very broad term, so first, let us explain what the robot should be able to do in these rescue operations.

TODO:
Hier zal het een en ander gevraagd moeten worden over wat onze robot arm in deze rescue operations moet gaan doen


## 2. Introduction to robot arms
Before going into too much detail, we'll explain to you what robot arms are.

> "Robot arms are programmable multifunctional mechanical devices designed to move material, parts, tools, or specialized devices through variable programmed motions to perform a variety of tasks." (OSHA, 2019a)

### i. Available in our context

### ii. ...

* [DIY 4DOF Acryl Robot Arm](https://elektronicavoorjou.nl/product/diy-4dof-acryl-robot-arm/)
* DIY robot arm, see [example](https://howtomechatronics.com/tutorials/arduino/diy-arduino-robot-arm-with-smartphone-control/)
* [uArm Swift Pro Main Body](https://store.ufactory.cc/products/uarm-swift-pro-main-body-accessories-excluded)
* [UR3 from Gibas](https://www.universal-robots.com/media/240787/ur3_us.pdf)

We won't go into too much detail in this section, however, note that the Do It Yourself robot arm is just an example. You can make it as big, or as small as you'd like.

## 3. Comparisons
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


## 4. Recommendations
## References
<details>

# References
(OSHA, 2019a) OSHA. (z.d.). OSHA Technical Manual (OTM) | Section IV: Chapter 4 - Industrial Robots and Robot System Safety | Occupational Safety and Health Administration. Acquired at 10 March 2019, from https://www.osha.gov/dts/osta/otm/otm_iv/otm_iv_4.html