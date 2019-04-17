# Module Voice interaction

A module that does interact with a human voice, by voice reconition.

THIS PAGE IS STILL A W.I.P.
Todo:
inventarize the subjects needed

Find out how to create anchor links

find out how to enable mermaid

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |

## 1. Description
The [voice interaction]( https://trello.com/c/apoLrHkh/6-defenitions) module is aimed to make operating a robot / robots less dependent on physical interaction with controller interface. The operator will be able to give the robot instructions using their voice which the robot will then execute giving more freedom to operators and people working with the robot.

## 2. Interface description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

#### Input
- Audio stream: needs to be further researched which kind of audio stream is needed this differs depending on the library or hardware used. 

#### Output
- Robot interpretable commands, these commands are shared between this module and the RMM(robot management module)and maybe even the swarm management module. The basic idea is a enum class with commands and the packet for the can bus only contains an variable from the type commands. More about this can be found [here](https://docs.google.com/document/d/1sY_fgovZxItJYEgZ9unOefylNj5e4uo-Ay2g0Jt5aOs/edit?usp=sharing)



## 3. Research

All the sub questions will have their own card on the [voice Interaction board](https://trello.com/b/v6a0wT3m/voice-interaction) 

- [[Research voice interaction]] 
- [[Tests voice interaction]]
- [[Implementation voice interaction]]



## 4. UML diagrams

## 5. Development Log
A quick summary of the work done to the specific module during the most recent sprint.
Every summary has a header with the week/sprint, the most recent sprint needs to be above the older ones.
Example:
### week 9
this week we have researched X and programmed Y. The current state of the module is Z.
### week 8
his week we have researched X and programmed Y. The current state of the module is Z.


## User Stories
- As a user I want to able to control a robot with speech commands, So I can  use my hands for other things.
- As a user I want to be able to have an alternative method (speech control) of controlling a robot in addition to a remote control, so I always have a backup.
- As a developer I want a clear definition of what the average volume is of the background noise in relation to the spoken commands, so that I can develop an algorithm that can extrapolate the commands from the background noise.

## Requirements
The requirements derived from the user stories, further defined through interviews with stakeholders.
- Able to interpret a single spoken word as a system command.
- Able to access and operate the module without physical contact of operator.
- Has to be speaker independent.
- Has to function without a internet connection.

# Hypothesis


# Index:
- [[Research voice interaction]] 
- [[Tests voice interaction]]
- [[Implementation voice interaction]]
