# Robot Arm
This Wiki is contains all details about the Robot Arm we are going to use and why.
This wiki contains of:

1. Preface
2. Available
3. Comparisons
4. Recommendations


## 1. Preface
First of all, thank you for taking time to read this document, secondly let us introduce you to the definition of what a robot arm is:

> Robot arms are programmable multifunctional mechanical devices designed to move material, parts, tools, or specialized devices through variable programmed motions to perform a variety of tasks. (OSHA, 2019a)


That being said, let's talk robot arm! There are not many prefab robot arms available on the market, so we don't have a great choice. Also, robot arms are often expensive because they're made for specific jobs, made by extern companies who specializes in robot arms. However, we did manage to do some comparisons between the found robot arms.

## 2. Available
As the preface clarified us, there aren't many robot arms available, but let us navigate between the robot arms we found:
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

(OSHA, 2019a) OSHA. (z.d.). OSHA Technical Manual (OTM) | Section IV: Chapter 4 - Industrial Robots and Robot System Safety | Occupational Safety and Health Administration. Acquired at 10 March 2019, from https://www.osha.gov/dts/osta/otm/otm_iv/otm_iv_4.html