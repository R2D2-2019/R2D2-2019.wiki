|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Getting started  |
| 6 |Unit tests |
| 7 |Development log |

## 1. Description
This module will determine the orientation of the robot using a gyroscope. Also the acceleration of the robot will be determined and also the orientation of the robot to the north. By combining acceleration, gyro, en compass data a accurate orientation can be calculated. 

The sensor being used is the mpu-9250, this sensor is capable of measuring the following: gyroscope, acceleration, magnetic field(magnetometer). 

## 2. Interface description

#### Output
- The orientation of the gyroscope in 3axis.
- The acceleration of the sensor.
- Compass data the orientation of the sensor to the north.(this data wil mainly be used to minimize draft of the gyroscope)


## 3. Research
### [What gyroscopes in the TI lab is most usefull to implement?](https://docs.google.com/document/d/1IOzzeKVkWRVYIb7cmobTrcWG4lN0ueG1CeiZRVtN9c0/edit?usp=sharing)
#### Preface
The PO gave team 9 the order to first look at gyroscope sensors in the lab. This is why this question can be answered  before the research on what kind of gyroscope sensors we need is done. The goal of this document is to research what gyroscope sensor is can be implemented with the least amount of work. 


## 4. UML diagrams
![Gyro class diagram](http://i67.tinypic.com/1znphmr.png)

### Description
The way this code is setup is fairly simple. Request data return data. This code does not need other design pattern to be clear and easily mutable.

### gyroscope_c
This is the superclass that also houses the process function for the canbus and frame. it also declares the virtual functions that the mpu9250 uses. 
The process function gets the data from the mpu9250 and stores them in variables that in turn are received by the frame from internal communication.

### mpu9250_c
This class is responsible for the communication with the mpu9250 chip. This class tells the i2c bus at what register the mpu9250 chip is requesting data. This is done for gyroscope and acceleration data. 

### gyro_data_s
This struct  represents the data structure of the gyroscope data. The gyro data represents the change in orientation since the last time the data is being requested.

### accel_data_s
This struct represents the data structure of the acceleration data. The acceleration data represents the force that in being put on the chip at that moment.

### mpu9250_adress_map
This enum class contains all the register values form the mpu9250. This is being done so we don’t need to use magic values in the code.

## 5. Getting started
### Test main

    
    auto bus = r2d2::i2c::i2c_bus_c(r2d2::i2c::i2c_bus_c::interface::interface_1, 400000);

    r2d2::gyroscope::mpu9250_c gyro(bus);

    for (;;) {

        r2d2::gyroscope::gyro_data_s gyro_data = gyro.get_gyro_xyz();
        hwlib::cout << "gx: "<< gyro_data.x << "\n" << "gy: "<< gyro_data.y << "\n"<< "gz: "<< gyro_data.z<< "\n\n";

        r2d2::gyroscope::accel_data_s accel_data = gyro.get_accel_xyz();
        hwlib::cout << "ax: "<< accel_data.x << "\n" << "ay: "<< accel_data.y << "\n"<< "az: "<< accel_data.z<< "\n\n";
        hwlib::wait_ms(1000);
    }

### Aansluitschema
![Aansluitschema mpu9250](http://i66.tinypic.com/14lst1v.png)

### Usefull documents
[MPU9250 implementatie van kdhansen](https://github.com/kdhansen/MPU9250)

[MPU-9250 Product Specification Revision 1.1](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf)

[MPU-9250 Register Map and Descriptions Revision 1.4](https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU-9250-Register-Map.pdf)


## 6. Unit tests



## 7. Development Log
 - ### sprint 14
    - finished canbus implementation for the accelerator meter and gyroscope.  
 - ### sprint 13
    - started working on the canbus implementation for the accelerator meter and gyroscope.
 - ### sprint 12
    - Worked on the flame sensor, started working on magnetometer code from the mpu9250.
 - ### Sprint 11
    - The gyroscope en acceleration data from the mpu9250 can be shown in code.