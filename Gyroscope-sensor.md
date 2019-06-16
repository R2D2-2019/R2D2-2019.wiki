|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
This module will determine the orientation of the robot using a gyroscope. Also the acceleration of the robot will be determined and also the orientation of the robot to the north. By combining acceleration, gyro, en compass data a accurate orientation can be calculated. 

## 2. Interface description

#### Output
- The orientation of the gyroscope in 3axis.
- The acceleration of the sensor.
- Compass data the orientation of the sensor to the north.(this data wil mainly be used to minimize draft of the gyroscope)


## 3. Research
### [What gyroscopes in the TI lab is most usefull to implement?](https://docs.google.com/document/d/1IOzzeKVkWRVYIb7cmobTrcWG4lN0ueG1CeiZRVtN9c0/edit?usp=sharing)
#### Preface
The PO gave team 9 the order to first look at gyroscope sensors in the lab. This is why this question can be answered  before the research on what kind of gyroscope sensors we need is done. The goal of this document is to research what gyroscope sensor is can be implemented with the least amount of work. 


### [Installation guide](https://github.com/R2D2-2019/R2D2-2019/wiki/MPU9250-installation-guide)


## 4. UML diagrams
![Gyro class diagram](http://i63.tinypic.com/2jfzreo.png)


## 5. Unit tests



## 6. Development Log
 - ### Sprint 11
    - The gyroscope en acceleration data from the mpu9250 can be shown in code.