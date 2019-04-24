
<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>


***
<p align="center"><b style="font-size:30px;">Measuring distance</b></p>

***


|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Research](#3-Research)  |
| 4 |[Recommendation](#4-Recommendation) |
| 5 |[Lidar to Due](#5-Lidar-to-Due)


## 1. Description
This module will be used to read the distance to objects in a direction. It can be used for different situations and sub-modules will specify different sensors.


## 2. Interface description
### Input
- sensor data


### Output
- distance in milimeters


## 3. Research
**3.1. Selected available distance measure protocols**

| Index | Protocol |
|--|--|
| 1 |Time-of-Flight (ToF) laser-ranging module |
| 2 |Laser Imaging Detection And Ranging (LIDAR) |
| 3 |Ultrasonic ranging |

**3.2. Field tests**

1. VL53L0X-V2 (ToF laser-ranging module) ([Measurement report](https://docs.google.com/document/d/1MWeEW61KNsyQ_keQ_ossVDN89bjvfXbSv4JHlYLqyxU/edit))<br>
We tested the VL53L0X-V2 sensor in different circumstances varying in distance, surface colours & external light sources. According to the measurements we can derive that the sensor is accurate to approximately 180cm. Farther than 180cm the distance sensor becomes too inaccurate for one measurement. It is possible to take the average from more than one measurement and take that value to work with, but the measurement will become a lot slower. We also found out that an external IR source can easily disturb the signal to get non usable results.<br>
Read the measurement report for more information and viewing the testresults.
2. Delta2B (LIDAR) ([Measurement report](https://docs.google.com/document/d/1QYIsTejyr12MkarkpF7vFvjYRIsmYIn5droUx1apxok/edit))<br> We did various tests with the lidar module to get an idea of the possible uses of the module in the project. We quite quickly discovered that the lidar module is far better than the VL53L0X-V2 (ToF laser-ranging module). Because the lidar has a longer range of up to 8 meters and samples distances in 360 degrees. This means that we only need one module to get the distance to degree x and wont need any more modules. According to the datasheets the lidar module is more accurate in measuring distance than the VL53L0X-V2. It is also possible to detect the shapes of objects to, for example, make a distinction between rectangular and round bottles. The lidar can detect objects that reflect 80% light or more. When the object reflects less than 80% light it gets quite hard to detect the object (see the example with the plastic bottle in the measurement report). <br>
We did the testing with [the code/program the lidar comes with](ftp://www.3irobotics.net/lidar.rar). <br>
We also used the datasheet that comes with the lidar [(datasheet)](https://drive.google.com/file/d/1a5Sn2xpXAT_DEsHtjuDex1asiwlkIjm8/view?usp=sharing).
3. HC-SR04 (Ultrasonic ranging) ([Measurement report](https://docs.google.com/document/d/1QmQFwRL439EYA3UnYbLBBlZyezIV4B4Fddj_RQWc5EU/edit))<br>
We tested the HC-SR04 sensor in distances up to 4 meters, with different circumstances. Focusing mainly on the effect of wind and the shape of objects. From the tests we can derive that the sensor is accurate (1% deviation) up to 4 meters with normal circumstances (low-medium wind, flat object). High wind and a smaller/rounder object will cause the sensor to be less accurate. (up to 7.5% deviation).<br>
Read the measurement report for more information and the test results.


## 4. Recommendation
Because we tested the lidar and the ToF sensor we know for sure that the lidar is more usefull for the project, because it has a longer range, is more accurate and it scans in 360 degrees. The lidar is also able to detect shapes because it could make an image of different measurement points. <br>
The ultrasone sensor also has a shorter range than the lidar and detects objects in a wider angle than the lidar so it can be handy in some circumstances.<br>
<br>
By reviewing all the measurements and the datasheets of the modules we came to the conclusion that we would recomend the lidar module to use as main distance detecting module and if needed we can add ultrasone sensor(s) to detecht objects like glass (objects with less than 80% light reflectiness).


## 5. Lidar to Due
The lidar can easily be connected to the Due directly by connecting the coloured wires in the following way: 
[image](https://drive.google.com/open?id=14ORy4wMWJpftKK3eaOBQhd1qLoyh-Nmi) <br>
We the code for the lidar is avaiable at [this github repo](https://github.com/R2D2-2019/distance_sensor/tree/master). [This class diagram](https://drive.google.com/open?id=1SAZsS9E8BlrQT6lEdh0u1627N4UHmaj7) matches the code.