# Description module
A module that can output the load it receives in newton. 
# User stories
As a drone pilot I want to know how much tress a tire is experiencing.
As a rescuer I need to know how much force my robot arm is outputting.
As a rescuer I want to know the weight of the things on the platform I am carrying.

# Input
Force.

# Output
The current load in Newton meters, which can be used to calculate weight and strain.

# Why is this module relevant?
In order to monitor force that is being applied to various parts of the drone, being able to weigh what you are carrying which you can use for monitoring as well as calculating strain on the robot.

# Research
[load cell research](https://drive.google.com/file/d/1GI-sDuD7xY5AsdQMuTpzDiWwk7hGzCO_/view?usp=sharing)
below are the load cells that the board decided to use.

## Load Cell – 3kg up to 10kg, Straight Bar (TAL220)
![](https://image.prntscr.com/image/waDDPedKTy_GYgkiIb9ynQ.png)

[Datasheet](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/TAL220M4M5Update.pdf)

Possible suppliers: [Antratek](https://www.antratek.nl/load-cell-10kg-straight-bar-tal220), [Kiwi Electronics](https://www.kiwi-electronics.nl/load-cell-10kg-straight-bar-tal220)

## Mini Load Cell - 100g up to 1500g, Straight Bar (TAL221)
![](https://image.prntscr.com/image/k6VgAvaKSWyYIklnUe7snw.png)

[Datasheet](https://cdn.sparkfun.com/assets/9/9/a/f/3/TAL221.pdf)

Possible suppliers: [Antratek](https://www.antratek.nl/load-cell-100g-straight-bar-tal221), [Sparkfun](https://www.sparkfun.com/products/14727)

# Schematics
## Wiring diagram loadcell(tal221 + HX711)
![](https://i.imgur.com/WoWcA86.png)

You only really need 2 cables between the amplifier circuit and the arduino. The Data wire(yellow) and the clock wire (green). The red wire is to be connected to a voltage between 2.7V and 5.5V. The black wire goes to ground.

[Full explanation load cell](https://docs.google.com/document/d/e/2PACX-1vTIKGiZmj-QGNxib-hTr59N_7bES3lrMcQMEaDaQbixKI9NLYauD4S1ma6KImZgtD7w38BYLYaLna9N/pub)

## Class diagram hx711_c
![](https://i.imgur.com/pCCiBpE.png)

[Link draw.io](https://www.draw.io/?state=%7B%22ids%22:%5B%221r-ADz4l--Lvw7VnrSKh3EK0Npn71RY6r%22%5D,%22action%22:%22open%22,%22userId%22:%22112896109913723944215%22%7D#G1r-ADz4l--Lvw7VnrSKh3EK0Npn71RY6r)

## Requirements
A [Load cell amplifier](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf) is required in order to use these load sensors.

## Development log
### Sprint 8 / Week 12
* To fill in
### Sprint 7 / Week 11
* To fill in
### Sprint 6 / Week 10
* To fill in
### Sprint 5 / Week 9
* To fill in
### Sprint 4 / Week 8
* Ordered and received hardware
* Updating wiki page

### Sprint 3 / Week 7
* Ordered hardware

### Sprint 2 / Week 6
* Finalized hardware advice Load sensor
* continuation of research load sensor

### Sprint 1 / Week 5
Set up Microsoft Teams within scrum team.
* Research load sensors

### Week 1 - Week 4
Preparation work R2D2 project(classes about research, scrum, making project cards on Trello, module idea's, scrum Workshop)