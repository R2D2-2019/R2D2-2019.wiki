# Responsible Persons

Vera (Write page about research documentation)

# Context

This research will be about how to use this dust sensor. We will look into the datasheet, wiring scheme and its communication type.

# Research

## Wiring scheme

Input:

- Gas/ dust.

- 2x 5V, Digital pin for on/off led. 2x GND

Output:

- Analog result: 0 to 1023.

Wiring scheme is below:

![wiriring sceme](https://cdn.discordapp.com/attachments/555469528843288626/561489951343116289/clip_image001.png)

## Features:

The only thing this sensor can, is returning the analog data

The data in the range of 0.1 V – 1.1V, can be output voltage at no dust. Because of this, we need a function to calibrate our sensor.

This function does not interact with the sensor, but is used for the conversion (see below for the formula)

Sensitivity: 0.5 +- 0.075 V per 100µg/m3

This means we need to make a conversion from this analog value to a µg/m3 value.

The conversion will be:

![conversion](https://cdn.discordapp.com/attachments/555469528843288626/561489975535992843/clip_image003.png)

## Functions

The functions we will make, is:

- read()

	- This function will use the conversion to return a normal dust density in µg/m3

- calibrate();

	- This function will determine the Voc value

## Communication bus

This sensor does not have a communication bus such as SPI or I2C.

# Resources

SHARP (2017, September 28). SPECIFICATIONS. Retrieved 16 March, 2019, from http://www.socle-tech.com/doc/IC%20Channel%20Product/SHARP_GP2Y1014AU0F.pdf

Sharpsensoruser (2018, October 17) Application Guide for Sharp GP2Y1014AU0F Dust Sensor. Retrieved 176 March, 2019, from https://github.com/sharpsensoruser/sharp-sensor-demos/wiki/Application-Guide-for-Sharp-GP2Y1014AU0F-Dust-Sensor
