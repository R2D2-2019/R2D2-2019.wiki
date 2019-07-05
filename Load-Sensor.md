# Description module
A module that can output the load it receives in newton/grams. 
# User stories
As a drone pilot I want to know how much tress a tire is experiencing.
As a rescuer I need to know how much force my robot arm is outputting.
As a rescuer I want to know the weight of the things on the platform I am carrying.

# Input
Force.

# Output
The current load in grams.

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
![](https://i.imgur.com/Wx4VjGG.png)

### hx711_c
hx711_c is the class that controls the amplifier and ADC combo circuit that is attached between the load cell and the arduino.

[Link draw.io](https://www.draw.io/?state=%7B%22ids%22:%5B%221r-ADz4l--Lvw7VnrSKh3EK0Npn71RY6r%22%5D,%22action%22:%22open%22,%22userId%22:%22112896109913723944215%22%7D#G1r-ADz4l--Lvw7VnrSKh3EK0Npn71RY6r)

# How to use
First you have to make sure your apply the force onto the loadcell in the correct way.
![](https://i.imgur.com/VWTeLKB.png)
You do this my making a platform like shown above. The arrow represent the direction of the force applied.
After this you will need an amplifier in order to read the micro volts the load cell returns.
For r2d2 we have chosen the hx711, an amplifier and ADC combo.

Connect the wires like shown in the wiring diagram.

## Using the R2D2 hx711 library
First you have to call the constructor with 2 digital pins.
The first is your clock pin and the second your data pin.
```
r2d2::load_sensor::hx711_c scale = r2d2::load_sensor::hx711_c(clk , data);
```
After that you have to calibrate the scale in order to get grams out of it
For the scale shown above, the calibration factor is about 208. This varies based on conditions surrounding the load cell.

To calibrate the scale for the current conditions, you will need an object with a known weight.
Call the calibrate function with the weight of the object in grams.
```
scale.calibrate(grams);
```
After that is done. You can either call:
```
scale.read();
```
or
```
read_average(amount_of_samples);
```
Using read() returns the current value.
Using read_average(amount_of_samples) returns the average of the amount of samples you tell it to.

I would recommend using read_average(20) or something close to that. I've found that this returns a really accurate results without taking too long to read all the data.

You can call:
```
scale.tare();
```
anytime if you want to set the current weight as its zero point

## Requirements
A [Load cell amplifier](https://cdn.sparkfun.com/datasheets/Sensors/ForceFlex/hx711_english.pdf) is required in order to use these load sensors.

# Unit Tests
## Description
The goal of these test is to make sure the load cell works as it should.

## Pre-requisites
- The loadcell should be connected as shown [here](https://camo.githubusercontent.com/f69c9dee2a07f78d6b6479110cf2413002d05b53/68747470733a2f2f692e696d6775722e636f6d2f576f57634138362e706e67)
- The code used for these tests can be found [here](https://github.com/R2D2-2019/load_sensor/commit/d70d0e443c5fda265d573b5724410b073f04992c)
- The load cell should be built into a solid construction like shown [here](https://camo.githubusercontent.com/af62038b1ce1f5e4adc93b6c04825798f8b81f84/68747470733a2f2f692e696d6775722e636f6d2f565754654c4b422e706e67)

## Tests
|Test 1: |tare()| 
|------------ | -------------|
|Module name: | Load_sensor|
|Test designed by: | Lars Versteeg|
|Test performed by: | Lars Versteeg|
|Test date: | 05-07-2019|
|Description: | Tests the tare functionality|

|Pre-conditions|
|--|
|The load cell should be placed on a sturdy and flat surface|
|There should be nothing placed on the load cell|

|Steps||
|--|--|
|1: | Run the tare function|
|2: | Run the read function|

|Expected result|Real result|
|--|--|
|The read function should return 0 | The read function returns 0|
<br>
<br>

|Test 2: |calibrate()| 
|------------ | -------------|
|Module name: | Load_sensor|
|Test designed by: | Lars Versteeg|
|Test performed by: | Lars Versteeg|
|Test date: | 05-07-2019|
|Description: | Tests the calibrate functionality|

|Pre-conditions|
|--|
|The load cell should be placed on a sturdy and flat surface|
|There should be nothing placed on the load cell|

|Steps||
|--|--|
|1: | Run the calibrate function with object with a known weight|
|2: | Run the read function|

|Expected result|Real result|
|--|--|
|The read function should return the weight of the object used to calibrate | The read function returns the weight of the object used to calibrate|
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