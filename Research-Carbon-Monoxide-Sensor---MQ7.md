## Responsible Persons
Vera (Write page about research documentation)

# Research

Research Carbon Monoxide Sensor - MQ7
## Introduction
This research will be about how to use this carbon monoxide sensor. We will look into the datasheet, wiring scheme and its communication type.

## Wiring scheme
Input: Gas molecules
Output: a value between 0 and 1023
Wiring scheme is below: 

![Figure 1, Wiring scheme [1]](https://cdn.discordapp.com/attachments/555469528843288626/555472127038455827/mq7-wiring.png)

## List of functions:
This sensor only returns analogue data.
The function we can write for it is read();
The data we will receive will be in the range of 0 – 1023.
This means we need to make a conversion from this analogue value to a CO ppm value.
The range of the measurement: 10～500ppm CO (wiring.org.co, n.d)

The conversion will be: ( (500-10) / 1023 * analogVal ) + 10

Minimum of this calculation will be 10 ppm, so our threshold is that the converted value should be > 10. 
## Communication bus 
This sensor does not have a communication bus

## Resources
wiring.org.co (n.d). Air Quality MQ135. Retrieved 13 March, 2019, from http://wiring.org.co/learning/basics/airqualitymq135.html



