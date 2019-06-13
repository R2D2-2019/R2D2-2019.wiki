# **Module Scheduler** 
A module that handles the processes of multiple modules on a arduino.

|Index| Subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface](#2-Interface)  |
| 3 |[Research](#3-Research)  |
| 4 |[UML Diagrams](#4-UML-Diagrams)  |
| 5 |[Unit tests](#5-Unit-Test) |
| 6 |[Development log](#6-Development-Log) |

## 1. Description
The robot consists of many, often small modules. Requiring each module to have their own Arduino Due is quite wasteful of space, electricity and processing power. When it comes to processing power, many modules would nicely fit on a single Due without issue. The module scheduler allows for that. This module has two main tasks:
 - Provide an RTOS environment that integrates with the generic module interface to facilitate modules.
 - Examine all Arduino modules and make a schematic of what modules can go together on an Arduino, such that the least amount of Arduino's is used while providing enough processing power.


## 2. Interface 
The module facilitates; it doesn't directly have "input" or "output".

## 3. Research
-

## 4. UML Diagrams
This is the UML class diagram for the module scheduler:
[![Module-Scheduler.png](https://i.postimg.cc/CL7dm443/Module-Scheduler.png)](https://postimg.cc/PPLtqY9y)

## 5. Unit Test
-

## 6. Development Log
### Sprint 11
Asked leads what was already done for this module. The leads also gave us suggestions how to make this module.

### Sprint 10
Created this module, as requets of the PO. <br>
Created wiki page, trello board and google drive folder.


