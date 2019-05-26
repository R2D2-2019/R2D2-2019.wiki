
# Hazard detection

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
|3.1| [Which dangers, that can occur in commonly occuring disasters in the future, need to be detected?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers,-that-can-occur-in-commonly-occuring-disasters-in-the-future,-need-to-be-detected#which-dangers-that-can-occur-in-commonly-occurring-disasters-in-the-future-need-to-be-detected)|
| 3.2| [What is the best method for detecting holes in the surface?](https://github.com/R2D2-2019/R2D2-2019/wiki/What-is-the-best-method-for-detecting-holes-in-the-surface%3F#what-is-the-best-method-to-use-for-detecting-sinkholes)
| 3.3 | [Is CO a relevant gas to detect hazards in an area with collapsing buildings?](https://github.com/R2D2-2019/R2D2-2019/wiki/Is-CO-a-relevant-gas-to-detect-hazards-in-an-area-with-collapsing-buildings%3F) |
| 3.4 | [Which kind of toxic relevant gasses are the most common by our top 5 chosen natural disasters?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-kind-of-toxic-relevant-gasses-are-the-most-common-by-our-top-5-chosen-natural-disasters%3F) |
| 3.5 | [Which sensors are necessary to detect the chosen gasses?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-sensors-are-necessary-to-detect-the-chosen-gasses%3F) |
| 3.6 | [“Which temperature above room temperature is the lowest, that can cause damage to the swarm robot component(s)?](https://github.com/R2D2-2019/R2D2-2019/wiki/Dangerous-temperatures-for-robot-components)
| 4 |UML Diagrams  |
| 5 | [Development Log](https://github.com/R2D2-2019/R2D2-2019/wiki/Hazard-Detection#5-development-log)| 

## 1. Description
The hazard detection module collects all the data from relevant modules to check for hazards. The types of hazards the module can detect depends on the given data, for example, detecting dangerous gasses, detecting fire or detecting radiation. When dealing with disasters there are certain hazards the swarm needs to deal with. The module hazard detection is meant to detect and identify these hazards and then send data to relevant modules to deal with those hazards or to mark them on a map so that these hazards are known to humans.

## 2. Interface description
#### Input
The input received depends on the connected modules, when a module for detecting gas is connected the input received is the input from this module.
#### Output
The output of the hazard detection depends on the connected input modules and the connected output modules. The module will make an estimate on how hazardous the current situation is. If it detects any hazards it will send data to relevant modules, what will mostly be the location of a threat to the relevant module.

## 3. Research

### [Which dangers, that can occur in commonly occuring disasters in the future, need to be detected](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers,-that-can-occur-in-commonly-occuring-disasters-in-the-future,-need-to-be-detected#which-dangers-that-can-occur-in-commonly-occurring-disasters-in-the-future-need-to-be-detected)

The most imported hazards in a top 5, ranked from most frequent to least frequent, would be:

1. Flood
2. Extreme weather (hurricanes, typhoons, cyclones and tornadoes)
3. Extreme temperatures
4. Earthquakes
5. Landslides

In the [table](https://cdn.discordapp.com/attachments/555469528843288626/560135701123825674/modules_per_danger.JPG) underneath you can see the detection methods needed per disaster.
![Disastermodule table](https://cdn.discordapp.com/attachments/555469528843288626/560135701123825674/modules_per_danger.JPG)

### ["What is the best method for detecting holes in the surface?"]

The best way to implement detection for holes in the surface is to combine the thermal camera, visual light camera and distance sensor method. Depending on the budget, sensors can be added to the swarm. Most of the robots will have a distance sensor, some will have a visual light camera and a few will have a thermal camera. This way every robot helps to scout for holes. Robots can communicate the found holes so that all robots can avoid them. 

### ["Which kind of relevant gasses are the most common by our top 5 chosen natural disasters?"]

The most toxic/relevant gasses/vapors by out top 5 chosen natural disasters. Are the gasses that are located inside our homes. Like:
- carbon monoxide
- hydrogen cyanide [(fire victims of house fires)](https://www.sciencedirect.com/science/article/pii/0735675787903603)
- asbestos (old buildings) [(toxicity building materials)](https://books.google.nl/books?hl=nl&lr=&id=ywtaAgAAQBAJ&oi=fnd&pg=PP1&dq=mercury+toxicity+indoor&ots=625fBH5aEa&sig=OOQi2XNk-gVzD3AnawMOzD6vIV4#v=onepage&q=asbestos&f=false)
- mercury [(toxicity building materials)](https://books.google.nl/books?hl=nl&lr=&id=ywtaAgAAQBAJ&oi=fnd&pg=PP1&dq=mercury+toxicity+indoor&ots=625fBH5aEa&sig=OOQi2XNk-gVzD3AnawMOzD6vIV4#v=onepage&q=asbestos&f=false)
- radon [(toxicity building materials)](https://books.google.nl/books?hl=nl&lr=&id=ywtaAgAAQBAJ&oi=fnd&pg=PP1&dq=mercury+toxicity+indoor&ots=625fBH5aEa&sig=OOQi2XNk-gVzD3AnawMOzD6vIV4#v=onepage&q=asbestos&f=false)

We must add an oxygen gas sensor for specific operations. (cave, fire, mines)


## 4. UML diagrams
This is the `module_hazard_detection_c` class so far.
![](https://i.imgur.com/pIsSGov.png)

## 5. Development Log

### Installation guides:
  - [MLX90615](https://github.com/R2D2-2019/R2D2-2019/wiki/MLX90615-Temperature-Sensor)

---
### Sprint 11
- Started with implementation of `hazard_detection`.
- Created class diagram.

### Sprint 10
- Implementation of MLX90615 is done. Code is available [here](https://github.com/R2D2-2019/temperature_sensor)
- Compatible with CAN-bus/

### Sprint 9
- Finished [research](https://github.com/R2D2-2019/R2D2-2019/wiki/Dangerous-temperatures-for-robot-components) about dangerous temperatures for robot components

### Sprint 8
- Created new modules:
  - Temperature sensor
  - Humidity sensor
  - Flame sensor
  - Tilt sensor / gyro sensor
- Started a new research about what temperatures are dangerous to swarm robotics components
- Created a class `hazard_detection_c`

### Sprint 7
Documentation about what to do for the next team with hazard detection

### Sprint 6
This sprint hazard detection had no activity

### Sprint 5
Nothing has been done for Hazard Detection

### Sprint 4
Wiki has been updated this sprint.  We created a new module "Gas Detection". Class structure gasdetection has been made. Test code MQ-2 is done. A new research about dsm501a is started. GP2Y1014AU0F is no longer an option for a dustsensor, since this one is not available in the TI-lab-shop

### Sprint 3
This sprint we started our research about the sensors MQ-2, MQ-3, MQ-7 MQ-8 and GP2Y1014AU0F. 

### Sprint 2
This sprint we looked into depth about which hazards are the most useful to go with our robot. This research contained what the most occuring disasters where and the most deadly. Also research is done about which disasters have which hazards and hich module does the robot need to cover which hazards. 
[https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers,-that-can-occur-in-commonly-occuring-disasters-in-the-future,-need-to-be-detected#which-dangers-that-can-occur-in-commonly-occurring-disasters-in-the-future-need-to-be-detected](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers,-that-can-occur-in-commonly-occuring-disasters-in-the-future,-need-to-be-detected#which-dangers-that-can-occur-in-commonly-occurring-disasters-in-the-future-need-to-be-detected)

Also is researched what the best way is to detect vertical depth and which sensors are needed to detect hazardous gasses. 
[https://github.com/R2D2-2019/R2D2-2019/wiki/What-is-the-best-method-for-detecting-holes-in-the-surface%3F#what-is-the-best-method-to-use-for-detecting-sinkholes](https://github.com/R2D2-2019/R2D2-2019/wiki/What-is-the-best-method-for-detecting-holes-in-the-surface%3F#what-is-the-best-method-to-use-for-detecting-sinkholes) 
[https://github.com/R2D2-2019/R2D2-2019/wiki/Which-kind-of-toxic-relevant-gasses-are-the-most-common-by-our-top-5-chosen-natural-disasters%3F](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-kind-of-toxic-relevant-gasses-are-the-most-common-by-our-top-5-chosen-natural-disasters%3F)

### Sprint 1
The first sprint we looked into different hazards and how to detect these. Our results where that maybe we should detect gas, radiation, heat, fire and vertical depth. These modules depended on the desision of the PO, about which disasters he wants to use the robot in. 