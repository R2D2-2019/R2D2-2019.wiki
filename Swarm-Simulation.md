# 1. Description

**FOR NOW THE POSITION AND FUNCTION IS NOT COMPLETELY CLEAR, WILL BE UPDATED SOON**

A swarm simulator is an application that lets developers and engineers to test if robots that are supposed to work together in a swarm. This software can be useful because not every robot has to be flashed and booted. Furthermore there is no physical danger to the environment and surroundings. Also situations that are hard to test in the real world, can be simulated with relative ease.

***
# 2. Interface description

***

# 3. Research
As a developer I want to be able to test if the software to control the robots is correct without flashing and booting every robot.



### Input
For the input of the simulation, it is not yet definable what exactly will be inputted. Because there is no clear picture of what kind of robots will be in the swarm, and what their function will be, it is hard to determine what is needed. A few ideas that came up in combination with the team researching the module "Swarm Controller" are:
- Weather conditions (wind, rain, strong sunlight) and the effect on the sensors
- Terrain condition. What kind of terrain is the floor, heightmap, rivers, mud, sand, etc.
- Static objects in terrain, like buildings, trees and other.
- Dynamic objects in terrain, like people and animals
- Sensors types and how they read their environment
- Assembly code or bytecode that can be executed 1 instruction every tick of the simulator, this way everything will be in sink and execute as expected

### Output
The output of the simulation is hard to determine. There is no clear picture yet of all the modules and types of robots that will be simulated. This way it is hard to predict what data will be useful for the developers to get back from the simulator. What existing software mainly does is presenting a 2D or 3D rendering of the environment with all robots inside. This way a developer can visually confirm the code is working as expected. But the project is pretty complex, so more objective data will be needed to confirm if everything is working as expected.

***

### What is the function of a swarm simulation?

***

### Why is this module relevant?
A simulator in general for robotics is making an application for physicial robot without depending on the actual machine, so it saves alot of cost and time, this way you can built the robot without modifications
The simulator allows for robotics programs to be conveniently written and debugged off-line with the final version of the program tested on an actual robot. This primarily holds for industrial robotic applications only, since the success of off-line programming depends on how similar the real environment of the robot is to the simulated environment.
Simulators play an important role in robotics research as tools for testing the efficiency, safety, and robustness of new algorithms. This is of particular importance in scenarios that require robots to closely interact with humans, e.g., in medical robotics, and in assistive environments.
This allows robot programs to be prepared in advance or in parallel. It increases profitability by letting you accomplish training, programming, optimization, and troubleshooting without disturbing production.

***

### Existing software
The first piece of software that was found was Argos3. This is software that can simulate robotics in 2D and 3D simulated environments. The input is through an XML configuration file. The output is an visual representation of the environment with al devices in it. The software is open-source and free to download. There is also a lot of documentation and examples to read about Argos3.
Another simulator that was found on the internet was Kilombo. This piece of software to was written in C to simulate swarm robotics. As an input it takes an JSON file. One of the advertences is that the C language could be compatible with the C++ language in which most of the code for Revolving Robotics and Distributed Devices will be written. The software is written by an organization called “Swarm organ”. This organization is occupied with the technology and algorithms behind swarm robotics. They publish a lot op papers, which could also proof useful.

***

# 4. Sources
Pinciroli, C., Trianni, V., O'Grady, R., Pini, G., Brutschy, A., Brambilla, M., ... & Stirling, T. (2011, September). ARGoS: a modular, multi-engine simulator for heterogeneous swarm robotics. In 2011 IEEE/RSJ International Conference on Intelligent Robots and Systems (pp. 5027-5034). IEEE.
Staranowicz, A., & Mariottini, G. L. (2011, May). A survey and comparison of commercial and open-source robotic simulator software. In Proceedings of the 4th International Conference on PErvasive Technologies Related to Assistive Environments (p. 56). ACM.
Website of Argos3: https://www.argos-sim.info/index.php
Jansson, F., Hartley, M., Hinsch, M., Olsson, T., Slavkov, I., & Carranza, N. (2015, November 18). Kilombo. Retrieved March 2, 2019, from http://jic-csb.github.io/kilombo/
Swarm Organ’s website: https://www.swarm-organ.eu/