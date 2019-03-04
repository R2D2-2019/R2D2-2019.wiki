## Description module

The hazard detection module collects all the data from relevant modules to check for hazards. The types of hazards the module can detect depends on the given data, for example, detecting dangerous gasses, detecting fire or detecting radiation.

-----
## User story

As a first-reponder, I want a swarm robot to detect hazards using certain sensors so that other robots in this swarm can deal with said hazard.

As a robot, I want to detect hazards using certain modules so that I can react to said hazards.

-----
## Input

The input received depends on the connected modules, when a module for detecting gas is connected the input received is the input from this module.

## Output

The output of the hazard detection depends on the connected input modules and the connected output modules. The module will make an estimate on how hazardous the current situation is. If it detects any hazards it will send data to relevant modules, what will mostly be the location of a threat to the relevant module.




-----

## Why is this module relevant?

When dealing with disasters there are certain hazards the swarm needs to deal with. The module hazard detection is meant to detect and identify these hazards and then send data to relevant modules to deal with those hazards or to mark them on a map so that these hazards are known to humans.

-----

## Research

Main question: What are the most efficient ways to detect common hazards after disasters?

Before we can determine what kind of hazards can be attested during disasters, we need to clarify what kind of disasters we face. Disasters are mainly divided into two categories: man-made disasters and natural disasters. Natural disasters are more common and more destructive than man-made disasters- there were 1808 (Earthquake Statistics, n.d.) earthquakes in 2018 alone. 

During a natural disaster, such as a tornado, the possibility exists of structural, electrical, or gas-leak hazards in civilian houses. Detecting gas-leaks using gas sensors could be a way for our drone to check if a building is safe before rescue workers enter the building. In doing so the rescue workers can carry the right equipment when entering a building. 

A man-made disaster of the nuclear kind, the Chernobyl disaster, for instance, could greatly benefit from a swarm-bot using a Geiger counter to detect radiation. The advantage of a robot using a Geiger counter presents itself in the fact that it suffers less from radiation compared to humans, including long term health issues.


### sources

Earthquake Statisstics. (sd). Retrieved from USGS: 
https://earthquake.usgs.gov/earthquakes/browse/stats.php


-----

## Definition of Ready
At this point in time it is not yet know what kind of hazards need to be detected, this makes the definition of ready very general.

Hazard detection is ready when it is possible to detect the defined hazards and their location.

-----

## Definition of Done

At this point in time it is not yet know what kind of hazards need to be detected, this makes the definition of done very general.

hazard detection is done when it has been thoroughly tested in simulated environments.

-----

## Attachments
-----