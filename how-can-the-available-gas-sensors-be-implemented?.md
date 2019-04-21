# how can the available gas sensors be implemented?

## Responsible Persons

> Bas E (Writing this page & MQ-2 research)

> Dylan E (MQ-8 research)

> Jasper O (MQ-9 research)

## Management summary
>To Do
## Context

It is necessary to know how the gas-sensors work before we're able to program them. This means we need to look at wiring schemes, pin-outs and return values.  

## Hypothesis

>to do: (?irrelevant?)

## Research
>to do

## Sub questions

| index | question |
|--|--|
|1| [How can the MQ-2 be implemented?](https://github.com/R2D2-2019/R2D2-2019/wiki/how-can-the-available-gas-sensors-be-implemented%3F#how-can-the-mq-2-be-implemented) |
|2| [How can the MQ-9 be implemented?](https://github.com/R2D2-2019/R2D2-2019/wiki/how-can-the-available-gas-sensors-be-implemented%3F#how-can-the-mq-9-be-implemented) |
|3| [How can the MQ-8 be implemented?](https://github.com/R2D2-2019/R2D2-2019/wiki/how-can-the-available-gas-sensors-be-implemented%3F#how-can-the-mq-8-be-implemented)|
|4| []()|

---

## How can the MQ-2 be implemented?
The MQ-2 can be used to detect Alcohol, LPG, CO ,Propane, Hydrogen and methane.

### Wiring scheme

![Pin-out MQ-2](https://cdn.discordapp.com/attachments/555768357773901834/557522445062635542/unknown.png)

figure 1: pinout from [[1] (components101)](#references)

![wiring scheme MQ-2](https://cdn.discordapp.com/attachments/555768357773901834/557522243266019328/unknown.png)

figure 2: wiring scheme from [[1] (components101)](#references)

### Features
- The MQ-2 has a digital and an analog output. The analog output is a 0-5V output depending on the intensity of the gas. The digital output is received by setting a threshold value with a potentiometer.
- Sensitivity of the digital output can be varied using the potentiometer.
- The MQ-2 can detect gas. but it can also measure the PPM.
This is done using the table in figure 3. With on the X-axis the PPM value and on the Y-axis Rs/Ro. Rs is the resistance in different gasses and Ro is the resistance of the sensor in 1000ppm hydrogen [[1] (components101)](#references)

![PPM table](https://cdn.discordapp.com/attachments/555768357773901834/557522324639842315/unknown.png)

figure 3: (Rs/Ro) VS PPM graph

### Functions
Suggested functions to write for the MQ-2 are:

- read()
> Returns sensor data

- calibrate()
> Calibrates the sensor

-calculatePPM()
>calculates the ppm value

## Resources
1
: [components101.com](https://components101.com/) (n.d). MQ2 Gas Sensor. Retrieved 19 March, 2019, from [https://components101.com/mq2-gas-sensor](https://components101.com/mq2-gas-sensor)

---

## How can the MQ-9 be implemented?

The MQ-9 is a gas sensor that uses Tin Oxide to detect Carbon Monoxide, Methane and LPG. (Henan Hanwei Electronics Co., Ltd, z.d.)

### Wiring-schematics
The selected sensor is on a module board, this board has four connections("MQ-9 Gas Sensor Module", z.d.-a):

- VCC (5v)
- GND (ground)
- DO (digital out)
- AO (analog out)

This module contains a potentiometer which is used to change the sensitivity of the sensor.

### Suggested list functions
The following functions are suggested to use with this sensor:
- readAnalog
- readDigital

It might also be necessary to convert the analog signal to PPM which is a unit used to indicate the amount of gas. 

Since the used module is not correctly documented some hands-on research is required.

An example of the sensor class would be:

![Example class](https://cdn.discordapp.com/attachments/553506933706063885/556123975231733793/MQ-9_2.png)

### Communication type
The normal sensor only supplies an analog signal. The module that will be bought will however also supply a digital signal, we do not know what kind of data it will send.

##resources
MQ-9 Gas Sensor Module. (z.d.). Retrieved on 14 march 2019, from https://www.tinytronics.nl/shop/nl/sensoren/temperatuur-lucht-vochtigheid/mq-9-gas-sensor-module

Henan Hanwei Electronics Co., Ltd. (z.d.). MQ-9 Semiconductor Sensor for CO/Combustible Gas. Retrieved on 14 march 2019, from http://www.haoyuelectronics.com/Attachment/MQ-9/MQ9.pdf

---
## How can the MQ-8 be implemented?

### Features
This sensor has a sensitivity to hydrogen gas in a wide range by measuring Tin(4)oxide in the air.

### Main applications
It is used in gas leakage alarms at home,  industrial flammable gas alarms and portable gas detectors.

### Wiring-schematics
The selected sensor doesn't have a module board included, so this board has:
- VCC (5v)
- GND (ground)
- Analog (analog out)

("image.png", Zhengzhou Winsen Electronics Technology Co. MQ-8 Ver1.3 - Manual.pdf)

The alternative below does have a module included, This board has 4 connectors:

- VCC (5v)
- GND (ground)
- DO (digital out)
- AO (analog out)

This module also includes a potentiometer which can be used to change the sensitivity of the sensor.

### suggested list of functions
Suggested functions to write for the MQ-8 that is bought is:

- read()

Suggested functions to write for the new suggested MQ-8 are:

- read()
> Returns sensor data from digital pin

- calibrate()
> Calibrates the sensor

- calculatePPM()
> Uses sensor data to calculate PPM

###communication type
There is no communication type like SPI and I2C.

###Alternative to buy
Because this one has hundred percent sure a module included.
https://www.tinytronics.nl/shop/nl/sensoren/temperatuur-lucht-vochtigheid/mq-8-gas-sensor-module

## Sources

--- 

