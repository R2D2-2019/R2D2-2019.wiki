# Description module
A module that reads what type of button is pressed from a PS2 controller and which direction the analog sticks are pushed. The module also read from a "Trust Formula race master" wheel which direction its pulled, which of its pedals is pressed and from a PC keyboard.

---

## Table of content
- [User stories](#user-stories)
- [Input](#input)
- [Output](#output)
- [Why is this module relevant?](#why-is-this-module-relevant)
- [Research](#research)
    + [Why do we need to make an own controller?](#why-do-we-need-to-make-an-own-controller)
    + [How does a PS2 controller work?](#how-does-a-ps2-controller-work)
    + [What does a PS2 controller send?](#what-does-a-ps2-controller-send)
    + [How do we connect a PS2 controller to a robot?](#how-do-we-connect-a-PS2-controller-to-a-robot)
    + [What does a Trust Formula game master wheel and pedals send?](#what-does-a-trust-formula-game-master-wheel-and-pedals-send)
    + [How do we make the data packages the same?](#how-do-we-make-the-data-packages-the-same)
    + [Does libusb work with an Arduino Due?](#does-libusb-work-with-an-arduino-due)
- [Sources](#sources)

---

## Responsible Persons
> Tony(Researcher) 

> Marty(Researcher)

---

## User stories
As an operator I want to control the robot on the computer and on a controller.

As an operator I want to control different robots with the same controller.

As an operator I want no noise in sending data to the robot.

As an operator I want an easy to use controls for the robot.

As an operator I want to use different kinds of controllers.

---

## Input
The input of a remote controller are the buttons and 2-axis joysticks.
The button reacts with a metal disc on the bottom of the button that touches a strip.
The 2-axis joystick works with a potentiometer where the resistance is measured to know which direction it is pushed.

---
## Output
The output of a remote controller used with the library "libusb" are sending 6 to 8 bytes of data. 
The first 4 bytes are reserved for which button is pressed

---
# Why is this module relevant?
All robots need a type of controller to be given instructions. But we don't want to build a unique controller for every robot. So we are going to make a universal remote control so that it works on every robot.

---
## Research
### Why do we need to make an own controller?
The project owner told us to not make an controller, but to use an existing controller to connect with a
pc. More research and time are required for designing, creating and testing a custom-made
controller. With an existing controller you only need to research what the format of the output is and
decode the data on the pc. While you can make a controller with cheap components, you can buy
USB-controllers at web shops for a low prize.
### How does a PS2 controller work?
For a handheld game controller all buttons have a tiny curved disk that is very conductive. It pushes against a strip which than raises the level of conductivity of the strip. With this technology it has a small sense of pressure-sensitivity. The input of a 2-axis joystick is how much the potentiometer resistance is measured with a 5k ohm as center. [1] 
### What does a PS2 controller send?
# TO DO
### How do we connect a PS2 controller to a robot?
We create a vector that contains a byte with the data of a button or the X- and Y value of the joysticks
### What does a Trust Formula game master wheel and pedals send?
# TO DO
### How do we make the data packages the same?
# TO DO
### Does libusb work with an Arduino Due?
We can't communicate with the Arduino Due using libusb. When you print the list of connected devices, you can find the Arduino Due However, Windows sees the Arduino Due as a COM-port. A solution for this is using a library for serial communication.

---
## Sources
[1] Lu, W. (2003). Evolution of Video Game Controllers. Retrieved March 8, 2019, from https://web.stanford.edu/group/htgg/cgi-bin/drupal/sites/default/files2/wlu_2003_1.pdf

[2] Tyson, J. (2018, 28 June). How PlayStation 2 Works. Retrieved March 4, 2019, from https://electronics.howstuffworks.com/ps2.htm

[3] Anarion. (2010, 7 January). Introduction To Using LibUSB-1.0 - C++ Tutorials | Dream.In.Code. Retrieved March 9, 2019, from https://www.dreamincode.net/forums/topic/148707-introduction-to-using-libusb-10/

[4] Ada L0ve Lace & Djack. (2014, 9 februari). DS4-USB - PS4 Developer wiki. Retrieved March 10, 2019, from https://www.psdevwiki.com/ps4/DS4-USB