### Responsible Persons

Vera (Write page about research documentation)

### Management summary
![ [https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png](https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png)](https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png)

In this diagram these are 4 lines. The blue one is the minimum value per lowratio. The pink one is the max mg/m3 per lowratio. The red one is the average mg/m3 per lowratio. The black one is the result from the test.

As you can see, the black values are very close to the red values. This means the calculation is accurate.

The formula mg/m3 = 0.001915 * ratio^2 + 0.09522 * ratio - 0.04884  is accurate enough to implement in the code for the dust sensor.


### Context

While researching how to measure the mg/m3 dust for the sensor dsm501a a diagram was shown about how to calculate the mg/m3 with help of a ratio.

![https://cdn.discordapp.com/attachments/555469528843288626/567630018726068234/unknown.png](https://cdn.discordapp.com/attachments/555469528843288626/567630018726068234/unknown.png)

The formula mg/m3 = 0.001915 * ratio^2 + 0.09522 * ratio - 0.04884 can be used for this

(Johhnywalter, 2018)

This formula was given on a blog; therefore, I want to check if this formula is correct. Also the trend is not linear or anything else, so an approach is needed. I want to find out if this approach is accurate.

### Hypothesis

I think this formula is correct, since other users agreed with the formula. (Johhnywalter, 2018)

## Research

This research is done in the workshop. I have made a program to measure the ratio. This ratio is converted to dust in mg/m3. Lowratio is two decimals, so 398 is 3.98 in the diagram. The same is for mg/m3

![ [https://cdn.discordapp.com/attachments/555469528843288626/567633403256766484/unknown.png](https://cdn.discordapp.com/attachments/555469528843288626/567633403256766484/unknown.png)](https://cdn.discordapp.com/attachments/555469528843288626/567633403256766484/unknown.png)

These results are placed in the figure 1 from the context header.

Result is then:

![ [https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png](https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png)](https://cdn.discordapp.com/attachments/555469528843288626/567634382257389592/formuladsm501a.png)

In this diagram these are 4 lines. The blue one is the minimum value per lowratio. The pink one is the max mg/m3 per lowratio. The red one is the average mg/m3 per lowratio. The black one is the result from the test.

As you can see, the black values are very close to the red values. This means the calculation is accurate.

### Conclusion

The formula mg/m3 = 0.001915 * ratio^2 + 0.09522 * ratio - 0.04884 is a correct formula to calculate the mg/m3 for the dust sensor dsm501a.

### Sources

Johhnywalter (2018, July). Dust sensor Samyoung DSM501A. Retrieved 13 April 2019, from https://forum.mysensors.org/topic/9497/dust-sensor-samyoung-dsm501a/7
