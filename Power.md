

# Power

|index| subject |
|--|--|
| 1 | Description  |
| 2 | How to connect |
| 3 | User story  |
| 4 | Input/Output  |
| 5 | Why is this module relevant? |
| 6 | Possibilities |
| 7 | Research |
| 8 | Sources |
| 9 | Attachments |

# Important! when using Lipo batteries make sure they don't discharge below their recommended threshold as this would damage the battery beyond repair!
The specifications of the Lipo batteries are normally printed on the batteries.

## Description


This module is about providing the rescue robots with power.
There are two sides to this module:
* The actual electrical system that the different (hardware) sensors, microcontrollers and servo motors will connect to.
* The software side, which provides the robot controller with information about the battery (percentage full, voltage)


## How to connect

[![power.png](https://i.postimg.cc/wxhs37Z3/power.png)](https://postimg.cc/6TpQm59N)
This is the most simple way to get a 12V line and a 5V line (The stepp down/up converter can make the '5V' line between 3V and 50V).
To connect different arduino's to the batteries you can connect the **Vin** pin on the arduino due to the **+12V** line and connect the **ground of the arduino due** (_doesn't matter wich one_) to the **ground of the 12v** line.

The 5V line (_Or other configured voltage_) can be handy for lower voltage operating hardware wich require more current to keep powered.

TODO:
- Stack more LiPo batteries in paralel to get more power capasity.
- Order LiPo size cables to create a paralel circuit to provide power.


-----
## User stories

* As a rescue robot, i need to have a certain amount of energy to complete my mission. 
* As a rescue worker, i need the rescue robot that has a safe power supply in a disaster site so the robot does not give more risks in the disaster site. 
* As an rescue worker I want to see how much battery is remaining in a percentage and a predicted time how long the system will last with the remaining battery percentage to make a planning what I can do as rescue worker with the swarm.
 

-----
## Input

Data from the voltage sensor measuring the battery.

## Output
 - Remaining battery in percentage
 - Voltage currently supplied by the battery
 - Low battery warning
-----

## Why is this module relevant?
Its important to have a reliable power supply in a disaster site. The rescue robots needs to work as efficient as possible, considering this we need:
- a power supply that has enough energy for his mission.
- the power supply of the robot is safe in the environment we sent it in.

-----

## Power usage of all the different modules
A sheet has been compiled with the power usage of all (used) modules in the project.
The sheet describes the absolute worst case scenario, where all the modules consume the maximum amount of power.
If the power module can comfortably and safely deliver this amount of power, it is safe for use in the rescue robot.

This sheet can be found at (https://docs.google.com/spreadsheets/d/1F6ghJUtA1ee7GRRfBPmJyE75rucoK37JPt9nRcDcRkQ)

-----

## Possibilities

### Wireless charging
Wireless charging can be used to charge the robot, this is very useful because there are no cables that have to be plugged in.

**Positives:**
- No cable
- Easy to implement (can be bought)

**Negatives:**
- Slower charging (compared to regular cable charging) [1]

### Solar panels
Solar can be used to charge the robots, this can be useful because it can be used while supporting rescue workers.

**Positives:**
- No cable
- Can be used while in use

**Negatives:**
- Slow(er) charging (compared to regular cable charging)
- Needs sun

### A robot that is able to charge other robots when they are deployed
A robot made to charge other robots when in need, this could be automated so the robot can move to robots that need it the most.

**Positives:**
- Fast charging
- A lot of electricity available very fast
- Can have multiple in a swarm

**Negatives:**
- Needs some sort of 'docking' mechanism with other robots
- Also needs to be transported to a disaster area (may be heavy)
- Needs a lot of research

### Single battery
Robots need batteries to work wirelessly, a single battery is a good solution.

**Positives:**
- Easy to implement
- Lightweight
- Cost effective

**Negatives:**
- Battery failure is fatal for the robot (as it no longer has any power)
- Not able to implement hot-swap batteries (as it requires 2 or more batteries to be possible)

### Redundant batteries
Redundant batteries are 2 batteries of which 1 serves just as a backup in case of damage to the other battery, and when the first battery is empty will be used as the primary battery.

**Positives:**
- Higher uptime (due to less battery failures)
- Option to add hot-swapping (next item)

**Negatives:**
- Battery failures are not very common (1 in 200 000) [2]
- Takes more time to implement compared to singe battery as this needs more research to be done

### Hot-swappable batteries 
Hot-swappable batteries can be useful to charge the robots without powering off the robot, this is done by replacing one of the redundant batteries (the robot will switch to the other battery), then place back a charged battery, now the same can be done to the other battery.

**Positives:**
- comparatively (in comparison to wireless, solar and charging robot) easy way to charge the robots

**Negatives:**
- Battery failures are not very common
- Takes more time to implement then a simple single battery

-----
## Research
### Current measurement - sprint 8
#### Main question:
Which current measurement method meets the system requirement and scores the highest on the set criteria?
#### Abstract:
<p>A clear view of power usage enables the power module to determine the uptime of the system so other methods can ensure the system doesn’t fail in the middle of nowhere through a lack of power. It also enables the system to secure itself in the event of a power failure. </p>
<p>The current method for determining the charge level of a battery is lacking and should be upgraded via current measuring. By measuring the current, the system is able to calculate the average power use, and in succession the remaining battery duration. It also enables the system to detect a short circuit by comparing the measured current with the expected current.</p>
<p>Through these methods the system is able to secure itself when batteries are running low, and to secure itself from damages by power failure.</p>
<p>By measuring the voltage drop over a resistor the current can be calculated via Ohm’s law. There are two chips available within the R2D2 organisation which are capable of measuring and scaling this voltage drop. The Max471 and the INA219. The INA219 comes standard with a 0,1Ω resistor, but can be outfitted with a 0,01Ω resistor to increase its range.</p>
<p>The INA219 0,01Ω meets the requirements of the R2D2 scope the best, and therefore is the favourite choice to be implemented.</p> 

#### Drive link:
https://docs.google.com/document/d/1qU4HVS8hf8rusauT_ZuPOccJsqsYR10LH-V2PTqpMXU/edit?usp=sharing

### Power -  sprint 2

To select a fitting battery for our rescue robot we need a defined task for the robot, a defined operating time of the robot and all hardware components need to be defined. For now the recommendation is to use available batteries (DC 12680) at the Hogeschool Utrecht until there is more information of which electric consuming hardware components will be used in R2D2. 

Optionally if new batteries have to be bought now, [HERE](https://docs.google.com/spreadsheets/d/1C5KRy-nTvRm5PLsXKd8GRW_ovjF6523nHGNDsYlBA14/edit#gid=1671342516) is the is the rough estimate, and [HERE](https://docs.google.com/spreadsheets/d/1thzdI7DtK0CHfUXiRLVtD4TX2bXXSNWSonEpCrDGStk/edit#gid=0) is the battery comparison.

Recommendations:
- List of specific hardware used in R2D2
- Create a backlog item for research of voltage regulator circuit
- a big power user are the accumulators, there is yet no research of it


### Sources

 [1] Tom Rolfe, T. (2018, 7 april). Charging speeds: wireless vs. wired vs. fast charging. Geraadpleegd op 31 maart 2019, van http://www.tapsmart.com/tips-and-tricks/charging-speeds-wireless-vs-wired-vs-fast-charging/

 [2] BatteryUniversity. (2019, 23 januari). Safety Concerns with Li-ion Batteries – Battery University. Geraadpleegd op 31 maart 2019, van https://batteryuniversity.com/learn/article/safety_concerns_with_li_ion




### Power - sprint 3
# Main question

Witch solutions are available so that the roving robot’s system will get power independent on what battery type the has been chosen for the system. 

The Arduino due has been chosen as the main microcontroller for the roving robot project. The Arduino due has an usb port which required 5 voltage and has a protection when the current is too high at 500mAh (Arduino Due store, 2019). Because the Arduino due requires a 5-voltage input and some sensor requires 3.3 voltage input the research will be focused on how to get a 5-voltage input. To get a 3.3 voltage will also be researched for secondary components like sensors.  

# Dc-Dc Step up Converter.

If the chosen battery has an voltage below 5 volt there is the option to use a dc-dc step up converter wich will boost the voltage to 5 volt. Figure 1 compares 3 step up converters. There are to adjustable converters which can be used to configure the output voltage. the 5v DC-DC Booster ce8301 has a fixed output. The 5v DC-DC Booster ce8301 has also an USB type-A output connector.


|                                    | Input voltage min | Input voltage max | Output voltage min | Output voltage max |
|------------------------------------|-------------------|-------------------|--------------------|--------------------|
| lm2577   STEP-UP spanningsregelaar | 3.5 V             | 55V               | 5 V                | 55 V               |
| MT3608                             | 2V                | 24v               | 5V                 | 28V                |
| 5V   DC-DC Booster CE8301          | 0,9               | 5v                | 5v                 | 5v                 |
Figure 1

----------

The 5v Dc-Dc booster Ce8301 is tested in the lab with the following test configuration in figure 2 which resulted in figure 3. figure 3 shows that the measurements show only result from 1.5 input voltage because the measurement tool didn`t show any voltage. From 3.5 volt the booster gives a 5-volt output voltage.

![Imgur](https://i.imgur.com/Fsmkr30.png)
figure 2

![Imgur](https://i.imgur.com/uL9xsWX.png)
Figure 3
----------

Step down voltage regulator  
On the market are also voltage regulators available which bring back the voltage to a lower voltage. The most common voltage outputs are 3.3 , 5 and 9 volt. In Figure 4 there is a comparison of different voltage regulator and 2 has been tested with the test result in Figure 6 and 7. The test results show that from 6 volt input with the L7805CV will gives an 5 volt output and the LM1117T-3.3 NOPB will give from a input of 4.5 volt a 3.3 volt output.

|                                                                            | uitgansspanning min | uitgansspanning max | Ingansspanning min | Ingansspanning max | max amper | prijs euro |
|----------------------------------------------------------------------------|---------------------|---------------------|--------------------|--------------------|-----------|------------|
| L7805CV                                                                    | 5v                  | 5v                  | -                  | 35v                | 1.5       | 0.75       |
| LM1117T-3.3   NOPB                                                         | 3.3v                | 3.3v                | -                  | 15V                | 1.5       | 2.90       |
| AMS1117   5V Spanningregelaar                                              | 5v                  | 5v                  | 6V                 | 12V                | 0.8       | 0.95       |
| AMS1117   3.3V Spanningregelaar                                            | 3.3V                | 3.3v                | 4.5V               | 7V                 | 0.8       | 0.95       |
| Texas   Instruments LM2936DTX-5.0/NOPB                                     | 5v                  | 5v                  | -                  | 40V                | 0.50      | 2.20       |
| Spanningsregelaar   - DC/DC-schakelregelaar TRU COMPONENTS W78-ADJ ModuLEl | 3,3V                | 12v                 | -                  | 35V                | 1         | 15,03      |


Figure 4

![Imgur](https://i.imgur.com/fjRtiOL.png)  
figure 5

![Imgur](https://i.imgur.com/8eC9LO0.png)  
figure 6

![Imgur](https://i.imgur.com/724A1SA.png) 
figure 7. The same measurement circuit as in figure 5 but the l7805CV has been replaced with the LM1117T-3.3 NOPB

----------

**Conclusion**
The solutions that are available for types of batteries that have a lower voltage input voltage than 5 volt the 5v Dc-DC booster ce3801 is the cheapest option and the MT3608 is an option if the engineer want to configure the output voltage.
If the voltage is above 5v the available solutions is a stepdown regulator like the LM1117T-3.3 NOPB or L7805CV.  


**Recommendation**
The engineer can use a step-up converter when the battery voltage is lower than 5 voltage but the performance won\`t be well with low voltage. A battery with a voltage above 3.5 volt is recommend. The step down voltage regulators works really well and the L7805CV is a cheap option but there can be also chosen for a configure voltage regulator for 15.03 euro\`s which give the engineer more flexibility.  
  
----------

# Development log:

### Sprint 7
Clarifying existing documents for the next team. 

### Sprint 6
Improved code to estimate the remaining power percentage.

### Sprint 5
Created class diagram for final Module

### Sprint 4
Finished Power POC 

### Sprint 3
Started on Power POC

### Sprint 2
Research a list of possible batteries

### Sprint 1
Research possibilities for Charging and Powersupply

----------

# Sources:

5V DC-DC Booster CE8301. (2019, march). Opgehaald van HobbyElectronica: https://www.hobbyelectronica.nl/product/5v-dc-dc-booster-ce8301/

AMS1117 3.3V Spanningregelaar. (2019, march). Opgehaald van HobbyElectronica: https://www.hobbyelectronica.nl/product/ams1117-3-3v-spanningregelaar/?gclid=CjwKCAjw1dzkBRBWEiwAROVDLCagFsXu6HRtEMVRH\_gTdqNi4lEpswpQL5bqr0kVj6hSNJg0LgraHhoCVsoQAvD\_BwE

AMS1117 5V Spanningregelaar. (2019, march). Opgehaald van HobbyElectronica: https://www.hobbyelectronica.nl/product/ams1117-5v-spanningregelaar/?gclid=CjwKCAjw1dzkBRBWEiwAROVDLJ7LiV21PywuIVFR\_VI1NIXmtp8-hbrQ7DOWbnMRNfOErkp1z8BCJxoCCVMQAvD\_BwE

Arduino Due store. (2019, march). Opgehaald van Arduino: https://store.arduino.cc/due

datasheet l78. (2019, march). Opgehaald van farnell: http://www.farnell.com/datasheets/1805459.pdf?_ga=2.101378241.1501298064.1553470194-459073002.1552321898

LM1117T-3.3 NOPB. (2019, march). Opgehaald van HobbyElectronica: https://www.hobbyelectronica.nl/product/lm1117t-3-3-nopb/

LM1577/LM2577 SIMPLE SWITCHER® Step-Up Voltage Regulator datasheet. (2019, march). Opgehaald van product info: http://www.produktinfo.conrad.com/datenblaetter/1600000-1699999/001612776-da-01-en-MF\_LM2577\_DC\_DC\_VOLTAGE\_STEP\_UP\_\_BOOST\_.pdf

MT3608 datasheet. (2019, march). Opgehaald van olimex: https://www.olimex.com/Products/Breadboarding/BB-PWR-3608/resources/MT3608.pdf

Spanningsregelaar - DC/DC-schakelregelaar TRU COMPONENTS W78-ADJ Modul Positief Instelbaar 1 A. (2019, march). Opgehaald van Conrad: https://www.conrad.nl/p/spanningsregelaar-dcdc-schakelregelaar-tru-components-w78-adj-modul-positief-instelbaar-1-a-1566636# Main question



-----

## Definition of Ready

-----

## Definition of Done
This module will be seen as done when a robot can take electricity from a battery reliably.

-----

## Attachments

[Trello](https://trello.com/b/7Vd8yzH4/power)

-----