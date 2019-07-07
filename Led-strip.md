# Module Manual Control

Color can give a lot of information about the current situation. For this reason a LED strip will be added to a moving platform. 

| Index | Subject |
| -- | -- |
| 1 | [Description](#description) |
| 2 | [Interface](#interface) |
| 3 | [Research](#research) |
| 4 | [UML diagrams](#uml-diagrams) |
| 5 | [Gettting Started](#getting-started) | 
| 6 | [(Unit) Tests](#unit-tests) | 
| 7 | [Development log](#development-log) |

---

## Responsible Persons
### Current team
> Jesper Obbes (Code & Research)

> Stefan van der Ham (Code & Research)


---

# Description
This module will make it easier for operator and bystanders to see the current situation of the robot. For example which way the robot is going. An interface will be made so that different sort of LED strips can easily be added.

## User stories
As an operator I want to see current situation of the robot by color.

As a bystander I want to see which way the robot is going.

As an operator I want to see which way the robot is going.

---

# Interface

## **Input**

## WS2812
### Low level
The WS2812B receives bits and bytes. It cannot send any. It uses a non-return-to-zero communication protocol. Once the pixel power-on has been reset, the DIN port receives data from its controller. The WS2812B can be seen as a shift register. Each LED takes 24 bits of data and sends the next bits to the LED after it.
![eletricalsignals](https://i.imgur.com/PxpofND.png)

The data transmission method can be seen in the following diagram.

![Datatransmissionmethod](https://i.imgur.com/OVZTAMH.jpg)

### High level
T.B.A.

### Wiring
![wiringdiagram](https://i.imgur.com/nHgdRNi.jpg)

The usage of the WS2812B is quite simple. Default the D8 pin is used to send data. The power supply voltage can use from 3.5 to 5.3volt and so the 5volt has been used from the Arduino itself. It is however recommended to use another power supply than the Arduino DUE once quite a bit of LEDS are used.

Wiring | Usage
------ | --------------------------
White  | Control data signal input                  
Orange | Power supply LED                   
Black  | Ground 


## **Output**

## Can bus packet

As of this moment no packet has been made yet.

# Research

### [Engine to create swarm simulation](https://docs.google.com/document/d/1YLM6zHMxBDXnRaB_pIXh00FHF2C6juSn8Mb4kLyXGjQ/edit#)
Two game engines were compared with their ease of use of several aspects to create a swarm simulation for R2D2. We found out that Unreal engine has the better ease of use. 

# UML diagrams

![Class diagram](https://cdn.discordapp.com/attachments/597418713011978261/597509773260488728/class_diagram.png)

This diagram describes the interface for the led strip(s). [click here](https://drive.google.com/file/d/1XNmyURM5LOK3QksXthwERMBs9IhcgaiW/view?usp=sharing) for the diagram.

The led strip consists of different classes to create a proper overview. The led_strip_c class is an interface. The reason for this is so we can easily add in different sort of led strips to the module and they all can function the same way.

The led_strip_c class has different functions to change the behaviour of a led strip. It can turn on all leds, turn them on, change the colour and brightness of all leds.
the led_strip_c contains a diverse amount of led_c units. A led_c is a single led and has his own colour values. This class can change his own colour values based on RGB, HSV and brightness.

The rgb_s and hsv_s are both a struct. The reason we chose for this is because we want to hold the values of these together. 
#### Decisions:
The decision has been made to start working on the WS2812B by the product owner. 

# Getting Started

# (Unit) Tests
Since the WS2812B only takes RGB values the HSV values need to be transformed in to RGB Values. A formula has been written for this. For this reason unit tests has been made for the following operators: ==, *, += and *=


# Development log

## Sprint 16
Final touches on the ws2812B library which is finished and showed a demo together with the sonar distance sensor.

## Sprint 15
This sprint work was done on the library for the WS2812B

## Sprint 14
This sprint we updated the wiki page to add the updated class diagram.

## Sprint 13
This sprint the module was created. This wiki page was made, an UML diagram was created and started writing the code for the WS2812. The code as described in the class diagram was finished and a demo has been showed for the WS2812B. 


---
## Sources
[1] World-Semi (2019). WS2812. Retrieved June 20, 2019, from https://cdn-shop.adafruit.com/datasheets/WS2812.pdf
