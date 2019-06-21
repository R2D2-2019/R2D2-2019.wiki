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
T.B.A

### High level
T.B.A.

### Wiring
T.B.A.


## **Output**

## Can bus packet

As of this moment no packet has been made yet.

# Research

No research has been made for this module yet.

# UML diagrams

![Class diagram](https://cdn.discordapp.com/attachments/555768357773901834/590488314319077377/controller_interface_3.png)

This diagram describes the interface for the led strip(s). [click here](https://drive.google.com/file/d/1XNmyURM5LOK3QksXthwERMBs9IhcgaiW/view?usp=sharing) for the diagram.
#### Decisions:
The decision has been made to start working on the WS2812 by the product owner. 

# Getting Started

# (Unit) Tests
No unit tests has been made yet.


# Development log

## Sprint 13
This sprint the module was created. This wiki page was made, an UML diagram was created and started writing the code for the WS2812. 


---
## Sources
[1] World-Semi (2019). WS2812. Retrieved June 20, 2019, from https://cdn-shop.adafruit.com/datasheets/WS2812.pdf
