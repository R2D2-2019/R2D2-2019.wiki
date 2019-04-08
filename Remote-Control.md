# Description module
A module that reads what type of button is pressed from a PS2 controller and which direction the analog sticks are pushed. The module also read from a "Trust Formula race master" wheel which direction its pulled, which of its pedals is pressed and from a PC keyboard.

---

## Table of content
- [User stories](#user-stories)
- [Input](#input)
- [Output](#output)
- [Wiring](#wiring)
- [Low level](#low-level)
- [High level](#high-level)
    + [Command byte](#1-command-byte)
    + [Data byte](#2-data-byte)
- [Why is this module relevant?](#why-is-this-module-relevant)
- [Research](#research)
    + [Why do we need to make an own controller?](#why-do-we-need-to-make-an-own-controller)
    + [How does a PS2 controller work?](#how-does-a-ps2-controller-work)
    + [What does a PS2 controller send?](#what-does-a-ps2-controller-send)
    + [How do we connect a PS2 controller to a robot?](#how-do-we-connect-a-PS2-controller-to-a-robot)
    + [How are the buttons and steering wheel of the Trust Formula 1 steering wheel connected to the game port?](#How-are-the-buttons-and-steering-wheel-of-the-Trust-Formula-1-steering-wheel-connected-to-the-game-port)
    + [How do we make the data packages the same?](#how-do-we-make-the-data-packages-the-same)
    + [Does libusb work with an Arduino Due?](#does-libusb-work-with-an-arduino-due)
- [Sources](#sources)

---

## Responsible Persons
> Tony(Researcher) 

> Marty(Researcher)

> Jasper P(Researcher)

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

## Wiring
There are 9 wires for the PS2 controller;
Brown - Data: Controller -> PlayStation
Orange - Command: PlayStation -> Controller.
Grey - Vibration Motors. We can't use it on a Arduino Due because it needs between 7-9 voltage.
Black - Ground
Red - Power: 3.3 - 5 voltage
Yellow - Slave select
Blue - Clock:100- 500kH/z, 
White - Unknown
Green - Acknowledge

---

## Low level
A PS2 controller sends and receives bytes at the same time(full duplex).
The clock is held high until a byte is to be sent. It then drops low (active low) to start 8 cylces during which data is simultaneously sent and received. When the clock edge drops low, the values on the line start to change. When the clock goes from low to high, value are actually read. Bytes are transferred LSB (least significant bit) first, so the bits on the left (earlier in time) are less significant.

---

## High level
Packets exist out of 3 header bytes and then 2, 6 or 18 bytes for commands and controller.

#### 1. Command byte:
The first byte is always 0x01
The second byte is 0x41 to find out which buttons are included. only works when in config mode. 0x42 is the main polling command. 0x43 is to enter/exit config mode. 0x44 is to switch to analog or digital(The 4th byte is 0x01 for analog and 0x00 for digital. If the 5th byte is 0x03 locks the controller). 0x45 for more info which controller it is(Only in config mode).
Third byte is always 0x00

#### 2. Data byte:
The first byte always 0xFF
The second byte is 0xnm where n can be 4 for digital mode, 7 for analog and f for config/escape. m is how many 16 bit words follow the header
The third byte is always 0x5A

if the packet is 5 bytesthe post header bytes are only the buttons per bit.
if the packet is 9 bytesthe post header bytes are used for settings and info.
if the packet is 21 bytes the post header are first 2 bytes for vibration then 4 bytes for analog sticks then per byte one button.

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

### How are the buttons and steering wheel of the Trust Formula 1 steering wheel connected to the game port?
On internet is no information about the connection between the buttons and the controller, so we have to find out our self.
The first thing that was tried is connecting the game port following the scheme found on wikipedia [5]. This didn't work, the Arduino couldn't read the buttons and potentiometers properly. The next thing tried was opening the wheel and pedals, this dit work. With help of reverse engineering a table is constucted with all the connections.

Color inside connector | Game port pin | Button / Joystick                       | Gameport name
---------------------- | ------------- | --------------------------------------- | -------------- 
Black                  | 2             | Left upper button <br> Gear shift up    | Button 1   
Brown                  | 7             | Right upper button <br> Gear shift down | Button 2     
Red                    | 10            | Left down button                        | Button 3      
Orange                 | 14            | Right down button                       | Button 4      
Yellow                 | 3             | Wheel                                   | Joystick 1 X  
Green                  | NC            | NC                                      | NC            
Blue                   | 11            | NC                                      | NC            
Purple                 | 6             | Pedals                                  | Joystick 1 Y  
Gray                   | 1             | VCC                                     | VCC           
White                  | 4             | Ground                                  | Ground        

### How do we make the data packages the same?
# TO DO
### Does libusb work with an Arduino Due?
We can't communicate with the Arduino Due using libusb. When you print the list of connected devices, you can find the Arduino Due However, Windows sees the Arduino Due as a COM-port. A solution for this is using a library for serial communication.

---
## Sources
[1] Lu, W. (2003). Evolution of Video Game Controllers. Retrieved March 8, 2019, from https://web.stanford.edu/group/htgg/cgi-bin/drupal/sites/default/files2/wlu_2003_1.pdf

[2] Tyson, J. (2018, 28 June). How PlayStation 2 Works. Retrieved March 4, 2019, from https://electronics.howstuffworks.com/ps2.htm

[3] Anarion. (2010, 7 January). Introduction To Using LibUSB-1.0 - C++ Tutorials | Dream.In.Code. Retrieved March 9, 2019, from https://www.dreamincode.net/forums/topic/148707-introduction-to-using-libusb-10/

[4] Ada L0ve Lace & Djack. (2014, 9 February). DS4-USB - PS4 Developer wiki. Retrieved March 10, 2019, from https://www.psdevwiki.com/ps4/DS4-USB

[5] Wikipedia contributors. (2019, 4 March). Game port - Wikipedia. Geraadpleegd op 5 april 2019, from [https://en.wikipedia.org/wiki/Game_port](https://en.wikipedia.org/wiki/Game_port)