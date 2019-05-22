# Module Thermal Vision

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description

Thermal vison, also known as heat vision is the practice of detecting and processing IR camera data which reacts to heat as opposed
to the normal visible RGB light. The camera detects heat by reacting to the
infrared spectrum of 14000nm.  


![Thermal Radiation On The Electromagnetic Spectrum](http://uavonline.ru/wp-content/uploads/2019/03/01-10.jpg)

## 2. Interface Description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

### Input
- 

### Output
- Thermal Camera Image
- Packets/Frames containing temperature data

The main purpose of the camera is detecting temperatures that the human body
emits. Normally het human body is between 36.8 °C and 37.7°C . Besides this it
should be accounted for that people are cold or even suffering from hypothermia.
Mild hypothermia can already appear at a temperature between 36°C and 34°C .

### Connection Diagram
- Will be added later

## 3. Research
- A quick synopsis on thermal camera research can be found[here](https://drive.google.com/file/d/1MAlISbYYtwITgBEm5j_toPmlRQ0LDm3T/view?usp=sharing).


## 4. UML Diagrams

<img src= "https://trello-attachments.s3.amazonaws.com/5cd2a821401984562819fc8a/778x643/4ae911e6c449e0e159ca129be5596f61/Thermal_Vision_Class_Diagram.png" border="0" alt="Class diagram Thermal Vision"></a>

## 5. Unit Tests
\-

## 6. Development  Log

### Sprint 9
Updated the wiki to match template and allow more information and a more clear overview.



### Sprint 8
Created and uploaded class diagram.
Started tracking of development log.
