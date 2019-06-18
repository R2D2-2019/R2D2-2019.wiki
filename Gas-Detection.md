
# Gas Detection
|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
|3.1|[How can the available gas sensors be implemented?](https://drive.google.com/open?id=1fJ5VdYwux1X5YncZ0iBUilYxPBqR8m6e)|
| 3.2| [How can the selected dust sensors be implemented?](https://drive.google.com/open?id=1NHCJDZ2WEqQQxmEK63FHPDYCPHnYgVKG) | 
| 3.5| [research measurement of gasses](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-measurement-of-gasses)|
| 4 | [UML Diagrams](https://github.com/R2D2-2019/R2D2-2019/wiki/Gas-Detection#4-uml-diagrams)  |
| 5 | [Getting started]() |
| 6 | [Unit tests]() |
| 7 | [Development Log](https://github.com/R2D2-2019/R2D2-2019/wiki/Gas-Detection#5-development-log) |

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

## 5. Development Log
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
