## Responsible Persons

Vera (Write page about research documentation)

Bas E (Reviewed research)

# Research

Research dust sensor DSM501A

## Introduction

This research will be about how to use this dustsensor. We will look into the datasheet, wiring scheme and its communication type.

## Wiring scheme

Input: dust molecules

Output: PWM

Wiring scheme is below: (Elecrow, 2015).

![Figure 1, wiring sceme](https://cdn.discordapp.com/attachments/555469528843288626/564020652898779157/unknown.png)

## List of functions:

This sensor only returns PWM output. (Samyoung. n.d.).

The function we will write is 

 * read();

     * The data we will receive will be in PWM, so we need a function which can translate this to a ratio.
![Figure2, Conversion]( https://cdn.discordapp.com/attachments/555469528843288626/564020991819513856/unknown.png)
As visualized in the picture above, we need to measure the amount of seconds that the voltage is low (0.7V). This is measured in 30 seconds. With this information we can calculate a ratio.(Samyoung. n.d.).
The conversion will be: **t(sec) /30 (sec) * 100**
To change the ratio to mg/m3 we need the formula: 
concentration in mg/m3 = 0.001915 \* ratio^2 + 0.09522 \* ratio - 0.04884
(Johhnywalter, 2018)

## Important
The dust-sensor needs one minute of starting up time. During this minute, it will not give normal output. (as far I have experienced, it returns 0)

## Communication bus

This sensor does not have a communication bus such as SPI or I2C

## Resources

Elecrow. (2015, July 25). Dust Sensor- DSM501A. Retrieved 6 April, 2019, from [https://www.elecrow.com/wiki/index.php?title=Dust_Sensor-_DSM501A](https://www.elecrow.com/wiki/index.php?title=Dust_Sensor-_DSM501A)

Johhnywalter (2018, July). Dust sensor Samyoung DSM501A. Retrieved 13 April, 2019, from [https://forum.mysensors.org/topic/9497/dust-sensor-samyoung-dsm501a/7](https://forum.mysensors.org/topic/9497/dust-sensor-samyoung-dsm501a/7)

Samyoung. (n.d.).DUST SENSOR MODULE. Retrieved 6 April, 2019, from [https://www.elecrow.com/wiki/images/3/3a/DSM501.pdf]( https://www.elecrow.com/wiki/images/3/3a/DSM501.pdf)
