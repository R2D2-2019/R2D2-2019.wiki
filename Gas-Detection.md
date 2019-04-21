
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

![Class Diagram](https://cdn.discordapp.com/attachments/555768357773901834/569495056998858782/Class_diagram_gas_detection.png)

## 5. Development Log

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
