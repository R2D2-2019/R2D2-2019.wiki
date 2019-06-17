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
![Gyro class diagram](http://i68.tinypic.com/34e3mtw.png)

### Description
The way this code is setup is fairly simple. Request data return data. This code does not need other design pattern to be clear and easily mutable.

### mpu9250_c
This class is responsible for the communication with the mpu9250 chip. This class tells the i2c bus at what register the mpu9250 chip is requesting data. This is done for gyroscope and acceleration data. 

### gyro_data_s
This struct  represents the data structure of the gyroscope data. The gyro data represents the change in orientation since the last time the data is being requested.

### accel_data_s
This struct represents the data structure of the acceleration data. The acceleration data represents the force that in being put on the chip at that moment.

### mpu9250_adress_map
This enum class contains all the register values form the mpu9250. This is being done so we don’t need to use magic values in the code.

## 5. Unit tests



## 6. Development Log
 - ### Sprint 11
    - The gyroscope en acceleration data from the mpu9250 can be shown in code.