# Mapping 2D

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
This module generates a map based on data it receives. It does not generate the data by itself.

It can create, update, expand a map.

## 2. Interface description
There is no interface yet

#### Input
datatypes for the input are yet to be determent but wil represent the following information.
direction,
distance(lidar sensor in meters with degrees),
location(GPS coordinates)

#### Output
The output is a 2D grid that simulates a map.


## 3. Research

Put the Management summary for the research here.

https://docs.google.com/document/d/1rxoiyMBKo3GNFPLtWF2g9fUiaDnJI-fZ-crDEBiu7DQ/edit?usp=sharing


## 4. UML diagrams

### Activity Diagram
First we start with a setup that clears the map, all variables are set to default. We do this because the robot can be started on a different location that is completely new.

After the clear the module receives three frame types from three different modules; the gyroscope, location detection and distance sensor. The reasoning behind the chosen order is because we need to know at first which direction the robot faces himself. After that we need the location detection data to know the world coordinates from the robots' position. This way we can track the robot with his new positions and directions of facing. 

At last mapping will receive data from the distance frame in order to see if there are obstacles nearby. If there are obstacles, we save them to be able to visually make a map, saving the coordinates from non-obstacles would be impractical.  


<img src="https://imgur.com/FZctRXY.png" width="50%" height="50%">

### Class Diagram

<img src="https://imgur.com/I8PSh2h.png" width="100%" height="100%">



## 5. Development Log
A quick summary of the work done to the specific module during the most recent sprint.
Every summary has a header with the week/sprint, the most recent sprint needs to be above the older ones.
Example:

There has been a lot of research done on this module. We tested a lot of open source libraries. 

The PO made the decision to make our own library. We are now testing different kinds of implementations.

### sprint 14
PO gave team 6 this module to fullfill its own purpose our priority was to get it working as fast as possible before doing anything else around it
### sprint 7
We are researching different kind of implementations.

### sprint 6
Researching different libraries.

## 5. Unit tests

None