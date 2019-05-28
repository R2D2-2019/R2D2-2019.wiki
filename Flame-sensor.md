# Flame sensor

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |
| 7 |Sources |

## 1. Description

This page is for the flame sensor module. This module is part of [Hazard Detection](https://github.com/R2D2-2019/R2D2-2019/wiki/Hazard-Detection). The sensor should detect flames near the robot and be able to roughly tell where the flame is (in relation to the robot).

The flame sensor has two pins for each IR-led: one for digital output and one for analog output. (Arduino automotive, z.d.) We decided to use the digital pins at first, because it’s easy to check if the sensor works properly that way. In the future, the plan is to use the analog pins to get more precision. 

The digital pins just send a 1 or a 0 whether (respectively) an object is in front of the sensor or not. In the context of the flame sensor whether it detects a flame or not. In the schematic image is seen how to connect it to the Arduino Due. If you turn on the power of the Arduino/sensor you might notice that the leds will respond on sunlight, to adjust the sensitivity you can turn the potentiometer on the breakout board of the sensor. It might take a few turns before it responds correctly.

![Schematic Arduino Due & flame sensor](https://i.imgur.com/zKIPKnq.png)

## 2. Interface description

#### Input

Flames/light.

#### Output

A boolean if there is a flame near and if so, where it is.

## 3. Research

Research on _"Which sensors can effectively detect nearby fire?"_ can be found [here](https://docs.google.com/document/d/1gJORhnu0tAPUwcMNJfwe31GzsHw075QeyMpjdMqVsk0/edit?usp=sharing). 


## 4. UML diagrams



## 5. Unit tests



## 6. Development Log

- ### Sprint 10
    - TBD

- ### Sprint 9
    - Research on what sensor will be used is done (can be found under Research).
    - A flame sensor from the TI-lab has been bought.

- ### Sprint 8
    - Module is made.

## 7. Sources

Arduino automotive. (z.d.). How to use the Flame sensor with Arduino. Geraadpleegd van http://www.ardumotive.com/how-to-use-the-flame-sensoren.html