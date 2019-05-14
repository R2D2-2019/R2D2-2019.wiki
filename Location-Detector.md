# Location Detector
|Index|subject|
|--|--|
|1|Description|
|2|Interface description|
|3|Research|
|4|UML Diagrams|

## 1. Description 
A module that retrieves the current position of the robot it is attached to from a GNSS. It then proceeds to modify this signal to the agreed format. And finally sends this to the central module. 

### 1.1. User stories
As a drone pilot I want to be able to find my drone if it crashes.

As a rescuer, when mapping I want to know which part of the world my map corresponds to. 

As a rescuer I want a location to be sent with distress signals. 

## 2. Interface description 
**Input**
- request for location
This modules only input for now is a request for location. In later iterations we could take more input such as reference points to achieve a better accuracy. 

**Output**
- Longitude position
- Latitude position
- altitude position 
The output will most likely be at least a longitude and latitude position. This is enough for ground based vehicles but aerial drones also require an altitude position. 

## 3. Research
### [How does gps work?](https://github.com/R2D2-2019/R2D2-2019/wiki/How-does-GPS-work%3F)
GPS is a network of 27 satellites orbiting earth. By the use of trilateration a GPS-receiver can determine what it's location is on the earth.
### [Which GNSS is best suited for rescue operations?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-GNSS-is-best-suited-for-rescue-operations%3F)
We can conclude that Galileo is the most suited GNSS for rescue operations when money is not taken into consideration. GPS is the most accurate free GNSS and for this project, it is therefore recommended we use it.
### [How reliable is GPS?](https://github.com/R2D2-2019/R2D2-2019/wiki/How-reliable-is-GPS%3F) 
Reliable is an abstract word, however as discussed with the CEO, "The most accurate you can get, is accurate enough". Without researching multiple GPS receivers, we cannot say what is the best one. 
### [What is the best NMEA sentence format for our project?](https://github.com/R2D2-2019/R2D2-2019/wiki/What-is-the-best-NMEA-sentence-format-for-our-project%3F) 
The outcome of this research is that GPGGA and GPRMC are our prefered formats. 
### [What GNSS modules are best to use?](https://github.com/R2D2-2019/R2D2-2019/wiki/GNSS-Comparison-Page)
We made a list of 3 modules so far that would be considered 'the best', but since these are not in yet, we cannot test it. The list is as follows:

NEO-6M <br>
BN-280 <br>
BN-880 <br>

## 4. UML diagrams

![](https://cdn1.imggmi.com/uploads/2019/4/18/999aad06be39c64556da61dcac9a4261-full.png)

![](https://imggmi.com/full/2019/4/18/98e500a6896f6bd92ceb2a6b1ebccd2c-full.png)

## 5. Development Log 

### week 14
GPS modules are function relatively well, some functionality has been added, abstract class is made. Converting some Arduino code to C++.

### week 13
Received 'Location Detection' as a module and read the old research. Started reading up on NMEA protocols.

### week 12
Slow week due to Easter and not having classes. 

### week 11
Last week of Moving Platform Module. Finished some code and polished the documentation.

### week 10
Code was added to the gy-neo library and research on nmea sentences was completed. Adding GNSS modules to the decision list. 

### week 9
Activity and class diagrams were made, started on nmea research, started on research on which GNNS modules to buy. 

### week 8 
Worked on uniform testing with the 'Moving Platform'.

