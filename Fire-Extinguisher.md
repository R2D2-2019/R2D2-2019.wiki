
# Fire Extinguisher

## Responsible Persons
Christys & Jens

## Management summary
This module can be used when a source of heat has been detected and will be making the following steps:
- Detecting if the source of heat is indeed open fire.
- Detecting what type of fire it is.
- Processing what kind of extinguishing material (foam, co2, water)
- Deploy the chosen extinguishing material in the correct direction

## Context
"As a robot operator, I want to be able to use a robot for fire extinguishing if possible so that human firefighters are not in danger."
"As a firefighter, I want to be able to stay on the outside of buildings which verge on collapsing. I want to be able to send in a robot to make sure I'm safe."

Because disaster areas are not only dangerous to the victims, but also to the rescue workers, a robot capable of extinguishing flames would greatly reduce risk on the rescue workers.

## Input
Different types of light (IR/UV).

## Output
When the location of the fire has been detected, the robot will use its extinguishing method to quench the flames.

## Research
### Different fire types:
All fires fall under different categories and may require different extinguishing agents. This picture (in dutch) shows all combinations:
![Fire types image](https://lh3.google.com/u/0/d/16VlISgTdRkE1vDQZe5G8CHEpA7fPCEc3=w1920-h888-iv1)
Due to different extinguishing agents requiring different deploying methods, and due to the ease of use, the PO has decided that the Fire Extinguisher will use water.

### Fire detection:
The task of detecting fire overlaps a bit with Hazard Detection. Jens (team2) discussed this overlap with Vera and Jasper (team1), and the conclusion was that the flame detection would be required of the Fire Extinguisher.

The research was about different techniques and was more superficial than in-depth. It can be found [here](https://drive.google.com/open?id=1ao2AGAijm97UgPVBD0YD6fx1A_G_nLDjjwfYTAVD84A). 

### Disaster area fires:
[This](https://drive.google.com/open?id=1JlZedcDRFXYqhFDvN_8wjrlWDnUWY4rU) research tackles the different occurrences of fire and possible solutions.

### Deploying mechanism:
![Deploying mechanisms](https://lh3.google.com/u/0/d/1VRwJF1wn8vHJkrF91HONsdm7OelGdGsI=w1920-h888-iv1)
Out of these deploying mechanisms, the PO chose a normal hose. This was due to the chosen extinguishing agent (water).

### Waterproofing the robot:
There are different methods of waterproofing a robot, both from the outside (sealing pastes) or from the inside (covering the electronics). [This](https://drive.google.com/open?id=1KTfcc1pAIVhZ7eCBUP3z13wXueTh3UDKlIutzRz959k) research shows that resins are very promising. The PO hasn't chosen any particular type of resin, and this does not have any importance for now.

### Fireproofing the robot:
Heat is a problem with electronic circuits due to the maximum operating temperature of onboard chips. This is why fireproofing the robot (including cooling the circuitry) is important. The research shows different methods of coating the robots in flame retardant chemicals, and cooling the circuitry. The research can be found [here](https://drive.google.com/open?id=1xQmQGbK5RqLK4IEebx6MmG1bARfUX6riVt9xK9ZBAks)


## Development Log
### Sprint 4
The fire extinguisher has been put on hold and, until further notice, will receive no updates.

### Sprint 3
Research about waterproofing circuits.

### Sprint 2
Research about fireproofing the robot and deployment methods. Secondly, we contacted the fire departments of Den Haag and Utrecht about existing fire extinguishing robots. 

### Sprint 1
The first sprint consists of defining what types of fire exist, where they occur and how to extinguish them.