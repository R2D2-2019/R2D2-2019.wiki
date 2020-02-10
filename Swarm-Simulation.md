#swarm simulation

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |UML Diagrams  |
| 4 |Research |
| 5 |Development log |

***
# 1. Description

A swarm simulator is an application that lets developers and engineers to test if robots that are supposed to work together in a swarm. This software can be useful because not every robot has to be flashed and booted. Furthermore there is no physical danger to the environment and surroundings. Also situations that are hard to test in the real world, can be simulated with relative ease.

Our vision for the software is that one pc can run multiple robots simultaneously and there by simulate a full swarm of working robots or one robot. This is useful for the server for testing with a complete swarm of robots without the need of a full swarm of physical robots or for easy debugging of server results.

 


***
# 2. Interface description
Programming language
The Programming language we chose for this project is C++. We chose C++ for easy integration with the existing code base and universal platform integration. The universal platforms means that we could emulate more than one robot from one pc running windows,linux or mac . 

***
# 3. UML Diagrams
![swarm simulation UML](https://drive.google.com/open?id=19qxia8dqv4hnQ0YJw2pPqp2UKXda2baG)
!https://drive.google.com/open?id=19qxia8dqv4hnQ0YJw2pPqp2UKXda2baG

# class
Classes

class: robo_cop_c
Robot control operation program or RoboCOP is the “os” of the virtual robot. The task of this class is to connect all the other classes together. This initialize all the other classes and given states that the robot is in. RoboCOP is able to start and stop or restart with new state. RoboCop acts to the server as a facade as if it was a normal robot.
class: state_storage_c
State storage like a internal database. This class will store all the dat that is connected to the virtual modules.
class: frame_operation_c
Frame operation is the class that passes the incoming frame data to the modules.
class: abstract_module_c
The abstract module is the abstract version of a module. All module will be based on the abstract module. It is the base generalization for all the modules.
class: virtual_module_control_c
The virtual module control manages all the running virtual modules in the system.


***



# 4. Research

## What is a swarm simulator?

A swarm simulator is an application that lets developers and engineers to test if robots that are supposed to work together in a swarm. This software can be useful because not every robot has to be flashed and booted. Furthermore, there is no physical danger to the environment and surroundings als, situations that are hard to test in the real world, can be simulated with relative ease.

[Research document](https://docs.google.com/document/d/1dbKicPkC0tiipK1q27jlsxN1xumJGV-yr-FGYnInUYc/edit?usp=sharing)

***

# 5. Development log

### sprint ?
Rick an Thomas start working on the new basic structure of swarm simulation. 
We build our vision on how the simulation should communicate and react to the server.
We started with the UML diagram with this in hand the first abstract classes were created.
In this version of swarm sim there is no more pygame or things like that. The code will be in C++ to ensure better compatibility with other modules on the robot.

### sprint ?
Currently only real research has been done to what a swarm simulator is, in the direction the PO thought of. This vision about the module has changed. While Brian van der Bijl was PO the decision is made to start with a simple pygame that displays a topdown view of a flat terrain. The robots can move inside the terrain. The movement should be done according to the interface the moving platform uses. Everything that is rendered can be a simple pictogram.