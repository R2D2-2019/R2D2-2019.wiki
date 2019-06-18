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
- Thermal image in Thermal image shell
- Packets/Frames containing temperature data

### Connection Diagram
- Will be added later

## 3. Research
- A quick synopsis on thermal camera research can be found[here](https://drive.google.com/file/d/1MAlISbYYtwITgBEm5j_toPmlRQ0LDm3T/view?usp=sharing).


## 4. UML Diagrams

<img src= "https://trello-attachments.s3.amazonaws.com/5cd2a821401984562819fc8a/778x643/4ae911e6c449e0e159ca129be5596f61/Thermal_Vision_Class_Diagram.png" border="0" alt="Class diagram Thermal Vision"></a>

<br>

This is the `dynamic_var_c` class responsible for reading RAM data. RAM data changes the whole time.

<img src= "https://i.imgur.com/LMqeEqa.png" border="0" alt="Class diagram"></a>

<br>

This is the `lookupable_c` class. It reads calibration data for every pixel given a row and col.

<img src= "https://i.imgur.com/xTnPoZf.png" border="0" alt="Class diagram"></a>

<br>

This is the `pixel_manipulator_c` class. It takes a `array<array<float, 32>, 24>` as parameter and it calculates the values to a temperature. There are multiple steps for converting it into a temperature.


<img src= "https://i.imgur.com/Vr3wJZm.png" border="0" alt="Class diagram"></a>

<br>

The `static_var_c` class is responsible for reading EEPROM data and storing it into the `mlx90640_parameters_s` struct. Only done after POR once.

<img src= "https://i.imgur.com/W6gOyKl.png" border="0" alt="Class diagram"></a>

This is an overview of all the classes.

<img src= "https://i.imgur.com/YStPQ3j.png" border="0" alt="Class diagram"></a>
## 5. Unit Tests
\-

## 6. Development  Log
### Sprint 18
Refactoring of code + created UML diagrams.

### Sprint 17
Large refactoring

### Sprint 16
Implemented more functionality to the mlx chip. It can now get and set a refresh rate, 'ask' the chip if a new frame is available, set the reading pattern, get the Vdd, Ta and Gain parameters.

### Sprint 15
Started with writing own implentation. Register is readable. 

### Sprint 13 & 14
Transform the standard c library that comes with MLX90640. https://github.com/melexis/mlx90640-library/


### Sprint 9
Updated the wiki to match template and allow more information and a more clear overview.



### Sprint 8
Created and uploaded class diagram.
Started tracking of development log.
