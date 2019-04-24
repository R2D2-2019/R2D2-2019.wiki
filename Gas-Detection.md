
# Gas Detection
|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
|3.1|[how can the available gas sensors be implemented?](https://github.com/R2D2-2019/R2D2-2019/wiki/how-can-the-available-gas-sensors-be-implemented%3F#how-can-the-available-gas-sensors-be-implemented)|
| 3.1| [Research Carbon Monoxide Sensor MQ7](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-Carbon-Monoxide-Sensor---MQ7) | 
|3.2 | [Research dust sensor dsm501A](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-dust-sensor-dsm501A) |
|3.3 | [Research dust sensor GP2Y1014AU0F](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-sensor-dust-GP2Y1014AU0F)|
|3.4 | [Is the given formula for calculating the mg/m3 for the dustsensor dsm501a correct?](https://github.com/R2D2-2019/R2D2-2019/wiki/Is-the-given-formula-for-calculating-the-mg-m3-for-the-dust-sensor-dsm501a-correct%3F)
|3.5 | [[research measurement of gasses](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-measurement-of-gasses)]
| 4 |[UML Diagrams](https://github.com/R2D2-2019/R2D2-2019/wiki/Gas-Detection#4-uml-diagrams)  |
| 5 | [Development Log](https://github.com/R2D2-2019/R2D2-2019/wiki/Gas-Detection#5-development-log) |

## 1. Description
The gas detection module collects all the data from the connected gas sensors. This module will then calculate the PPM values of the relevant gasses with the collected data. Those PPM (particles per meter) values give a clear indication about how much of a certain gas is present. 

## 2. Interface description
#### Input
The input of this module consists of values that are received from various gas sensors.These values will be converted to PPM(particles per meter) values.  
#### Output
This module will return the PPM values of the requested gasses. 

## 3. Research

## 4. UML diagrams

![Class Diagram](https://cdn.discordapp.com/attachments/555768357773901834/570364793526157342/Class_diagram_gas_detection_2.png)

The gas_container_c will contain all the gas values. In the process function from gas_sensors_c, the gas_container_c will constantly be updated. Then when the gas_sensors_c class gets a request for a certain gas from the CAN bus, it will consult the gas_container_c the value of that gas and send that back on the CAN bus. 

gas_sensor_interface_c is an template'd interface class for all the gas sensors. This class inherits from gas_sensor_interface_base_c so that they can be grouped in an array.  

## 5. Development Log

### Sprint 7
Base gas-class is made. 

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | | | | | 
| DSM501A | **✔**| **✔** | **✔**|**✔** |  | | | 

### Sprint 6
New Githubpage for Gas detection has been made. dsm501a has been implemented with hwlib. 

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
