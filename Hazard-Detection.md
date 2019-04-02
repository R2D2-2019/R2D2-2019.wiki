
# Hazard detection

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
|3. 0| [Which dangers, that can occur in commonly occuring disasters in the future, need to be detected?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers,-that-can-occur-in-commonly-occuring-disasters-in-the-future,-need-to-be-detected#which-dangers-that-can-occur-in-commonly-occurring-disasters-in-the-future-need-to-be-detected)|
| 3.1| [Which disasters are the most deathly?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-disasters-are-the-most-deathly)|
| 3.2| [What kind of disasters will be occurring in the future?](https://github.com/R2D2-2019/R2D2-2019/wiki/What-kind-of-disasters-will-be-occurring-in-the-future%3F)|
|3.3| [Which dangers can occur per disaster?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-dangers-can-occur-per-disaster%3F)
| 3.4| [What kind of modules does the robot need per danger?](https://github.com/R2D2-2019/R2D2-2019/wiki/What-kind-of-modules-does-the-robot-need-per-danger%3F) |
| 3.5| [Check if CO is relevant to collapsing buildings](https://github.com/R2D2-2019/R2D2-2019/wiki/Check-if-CO-is-relevant-to-collapsing-buildings)
| 3.6| [Research Carbon Monoxide Sensor MQ7](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-Carbon-Monoxide-Sensor---MQ7)
| 3.7 | [What is the best method for detecting holes in the surface?](https://github.com/R2D2-2019/R2D2-2019/wiki/What-is-the-best-method-for-detecting-holes-in-the-surface%3F#what-is-the-best-method-to-use-for-detecting-sinkholes) |
| 3.8 | [Which kind of toxic relevant gasses are the most common by our top 5 chosen natural disasters?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-kind-of-toxic-relevant-gasses-are-the-most-common-by-our-top-5-chosen-natural-disasters%3F) |
| 3.9 | [Which sensors are necessary to detect the chosen gasses?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-sensors-are-necessary-to-detect-the-chosen-gasses%3F) |
| 4 |UML Diagrams  |

## 1. Description
The hazard detection module collects all the data from relevant modules to check for hazards. The types of hazards the module can detect depends on the given data, for example, detecting dangerous gasses, detecting fire or detecting radiation. When dealing with disasters there are certain hazards the swarm needs to deal with. The module hazard detection is meant to detect and identify these hazards and then send data to relevant modules to deal with those hazards or to mark them on a map so that these hazards are known to humans.

## 2. Interface description
#### Input
The input received depends on the connected modules, when a module for detecting gas is connected the input received is the input from this module.
#### Output
The output of the hazard detection depends on the connected input modules and the connected output modules. The module will make an estimate on how hazardous the current situation is. If it detects any hazards it will send data to relevant modules, what will mostly be the location of a threat to the relevant module.

## 3. Research
### ["Which disasters are the most deathly?"]

![Global deaths from natural disasters 2010 - 2018 (EM-DAT)](https://cdn.discordapp.com/attachments/553506933706063885/553646198247129105/unknown.png)

### ["What kind of disasters will be occurring in the future?"]
The top 5, ranked from most frequent to least frequent, would be:

1. Flood
2. Extreme weather (hurricanes, typhoons, cyclones and tornadoes)
3. Extreme temperatures
4. Earthquakes
5. Landslides

### ["Which dangers are relevant for each disaster?"]
![Relevant dangers](https://cdn.discordapp.com/attachments/555768357773901834/555768540129525771/Dangers_per_disaster.jpg)

### ["What kind of modules does the robot need per disaster?"]

![Modules per danger](https://cdn.discordapp.com/attachments/555768357773901834/555768546488090645/modules_per_danger.jpg)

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
