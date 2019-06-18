
# Gas Detection
|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
|3.1|[How can the available gas sensors be implemented?](https://drive.google.com/open?id=1fJ5VdYwux1X5YncZ0iBUilYxPBqR8m6e)|
| 3.2| [How can the selected dust sensors be implemented?](https://drive.google.com/open?id=1NHCJDZ2WEqQQxmEK63FHPDYCPHnYgVKG) | 
| 3.5| [research measurement of gasses](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-measurement-of-gasses)|
| 4 | [UML Diagrams](#4-uml-diagrams)  |
| 5 | [Getting started](#5-getting-started) |
| 6 | [Unit tests](#6-unit-tests) |
| 7 | [Development Log](#7-development-log) |

## 1. Description
The gas detection module collects all the data from the connected gas sensors. This module will then calculate the PPM values of the relevant gasses with the collected data. Those PPM (particles per million) values give a clear indication about how much of a certain gas is present. 

## 2. Interface description
#### Input
The input of this module consists of values that are received from various gas sensors. These values will be converted to PPM(particles per million) values.  
#### Output
This module will return the PPM values of the requested gasses. 

## 3. Research abstract
### 3.1 How can the available gas sensors be implemented?

In this research, we will look at a select few gas sensors. The primary focus will be to look at how they need to be connected and how their result will need to be calculated to a usable unit of measurement. This will be done mostly by looking at the datasheets and connecting the sensors in the lab.

### 3.2 How can the available dust sensors be implemented?

In this research, we will look at a select few dust sensors. The primary focus will be to look at how they need to be connected and how their result will need to be calculated to a usable unit of measurement. This will be done mostly by looking at the datasheets and connecting the sensors in the lab.

## 4. UML diagrams
![Class diagram gas detection (1)](https://user-images.githubusercontent.com/31653244/58493401-26948300-8173-11e9-94d4-be32f9f4c4d5.png)

The gas_container_c will contain all the gas values. In the process function from gas_sensors_c, the gas_container_c will constantly be updated. Then when the gas_sensors_c class(which has an array of sensors to use the corresponding get function) gets a request for a certain gas from the CAN bus, it will consult the gas_container_c the value of that gas and send that back on the CAN bus. gas_sensor_interface_c is a template'd interface class for all the gas sensors. This class inherits from gas_sensor_interface_base_c so that they can be grouped in an array.  

The struct that is send over the CAN bus consists of a gas ID and the value in parts per million.
The gas ID will always correspond to a specific type of a gas.
Here is an overview of which gas ID corresponds to which type of gas.


| Gas Type | Gas ID |
| --- | --- |
| LPG | 0 |
| CO | 1 |
| SMOKE | 2 |
| ALCOHOL | 3 | 

## 5. Getting started
This module consists of multiple chips/breakout boards which are used to detect gasses. The supported chips/breakout boards are:

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
| [MQ-2](#51-MQ-2) | **✔** |**✔** | **✔** | **✔**| | | | | 
| [MQ-3](#52-MQ-3) | **✔** |**✔** | **✔** |**✔** | | | | | 
| [DSM501A](#53-DSM501A) | **✔**| **✔** | **✔**|**✔** |  | | | 

### 5.1 MQ-2

### 5.2 MQ-3
This breakout board is used to detect alcohol. The module could be connected to a digital input pin or analog input pin. The digital input is high when above a certain treshold set by the potentiometer. However as it is we only use the analog input. The analog input is read and calculations are performed to get a correct ppm output.

The breakout board should be connected as displayed in the picture underneath. I will explain the pins from left to right: <br>
- 1 VCC The 3.3-5V input voltage (red wire)
- 2 GND The 0V reference voltage (black wire)
- 3 D0 The digital output used for a trigger above potentiometer value (not connected)
- 4 A0 The analog output used for analog values (blue wire)

<img src="https://drive.google.com/uc?export=view&id=1107m8zDHx8XWlyXJ8X0svLSIP168xvZW" width="50%" height="50%"> <br>

After connecting the breakout board you should clone the [gas detection](https://github.com/R2D2-2019/gas_detection) code and flash it on the microcontroller. The main should be configured so it can be used for the MQ-3. 
Change the sensor_amount and gasses_amount to the desired amount and create the following objects as you want, the gas_s, mq_sensors_gas_curve_c, r2d2::gas_detection::gas_container_c<gasses_amount>, r2d2::gas_detection::mq_sensor_c<gasses_amount> and r2d2::gas_detection::module_c<sensors_amount, gasses_amount>.

if you want to use mulitple sensors the objects discussed above should be configured so that all the sensors are constructed. Further explaination of how to use multiple sensors is discussed in the [multiple sensors](#54-multiple-sensors) section

after that the sample_interval should be set and the process is called.
```
    // Setting interval and sample time for calibration.
    mq_2.set_sample_interval_time(10, 500);
    mq_2.calibrate();

    // Setting interval and sample time for getting results.
    mq_2.set_sample_interval_time(1, 20);

    for (;;) {
        gas_sensors.process();
}
```
### 5.3 DSM501A

### 5.4 Multiple sensors

## 6. Unit tests

## 7. Development Log

### Sprint 10
Implemented MQ class with interface class. Implemented enumeration for gas types. Process function is working with MQ-sensors.


### Sprint 7
Base gas-class is made. 

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | | | | | 
| DSM501A | **✔**| **✔** | **✔**|**✔** |  | | | 

### Sprint 6
New Github page for Gas detection has been made. dsm501a has been implemented with hwlib. 

### Sprint 5 
New Trello for Gas detection module has been made. 
Progress on the sensors:
New Trello for Gas detection module has been made. 
Progress on the sensors:

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | | | | | 
| DSM501A | **✔**| **✔** | **✔**| |  | | | 
