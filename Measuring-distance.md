## Description module
-----
**Short Description:**

This module will be used to read the distance to objects in a direction.
It can be used for different situations and sub-modules will specify different sensors.

**Examples**
- Distance to the ground for a flying drone.
- Distance to the nearest object in front or around the robot.

**Sub-modules**
Sub-modules will be made for different types of distance detection, that will require different sensors. A flying drone will need to measure large distances to the ground, and a driving robot needs to measure more close-range and precise distances to obstacles.

## User story
-----
- As a robot I want to detect my distance to objects precisely over short distances.

- As a robot I want to detect my distance to objects over long distances.

## Input
## Output
-----
**Input**
- sensor data

**Output**
- distance in centimeters

Distance output unit can be different for sub-modules, depending on accuracy.

## Why is this module relevant?
-----
This module will be needed for many situations and for (almost) every robot:
Drones will need it to know their distance to the ground to function properly.
Driving robots will need it to detect objects.

## Research
-----
**Types**
We need to research different types of distance detection. We will search for the best sensors / methods to detect distance for these situations:
- short / precise distances through air
- long distances through air

**Things to look for**
- Speed
- Range
- Latency
- Stability (e.g. packet loss)
- Physical size and weight

## Definition of Ready
-----
 * It is clear what methods of measuring are going to be used for this module.
 * It is clear what hardware is going to be used for measuring the distance.

## Definition of Done
-----
 * The robot can measure the distance to an object in a chosen direction.
 * There are sub-modules for the different types of measuring that are selected.

This will enable robots to measure distance to objects and make decisions based on this information.

## Attachments
https://trello.com/c/RQMbLlkb/170-sonar-distance-sensor