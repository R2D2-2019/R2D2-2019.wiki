# Power

|index| subject |
|--|--|
| 1 |Description  |
| 2 |User story  |
| 3 |Input/Output  |
| 4 | Why is this module relevant? |
| 5 | Possibilities |
|6 | Research |
| 7 | Sources |
| 8 | Attachments |

## Description

This module is about providing the rescue robots with power.

-----
## User story

As a rescue robot, i need to have a certain amount of energy to complete my mission.

As a rescue worker, i need the rescue robot that has a safe power supply in a disaster site so the robot does not give more risks in the disaster site. 

As an rescue worker I want to see how much battery is remaining in a percentage and a predicted time how long the system will last with the remaining battery percentage to make a planning what I can do as rescue worker with the swarm.

-----
## Input

Data from the battery

## Output
how much battery there is remaining in percentage and a predication how long the system will last

-----

## Why is this module relevant?
Its important to have a reliable power supply in a disaster site. The rescue robots needs to work as efficient as possible, considering this we need:
- a power supply that has enough energy for his mission.
- the power supply of the robot is safe in the environment we sent it in.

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
Redundant batteries are 2 batteries of which 1 serves just as a backup incase of damage to the other battery, and when the first battery is empty will be used as the primary battery.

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

Power -  sprint 2

To select a fitting battery for our rescue robot we need a defined task for the robot, a defined operating time of the robot and all hardware components need to be defined. For now the recommendation is to use available batteries (DC 12680) at the Hogeschool Utrecht until there is more information of which electric consuming hardware components will be used in R2D2. 

Optionally if new batteries have to be bought now, [HERE](https://docs.google.com/spreadsheets/d/1C5KRy-nTvRm5PLsXKd8GRW_ovjF6523nHGNDsYlBA14/edit#gid=1671342516) is the is the rough estimate, and [HERE](https://docs.google.com/spreadsheets/d/1thzdI7DtK0CHfUXiRLVtD4TX2bXXSNWSonEpCrDGStk/edit#gid=0) is the battery comparison.

Recommendations:
- List of specific hardware used in R2D2
- Create a backlog item for research of voltage regulator circuit
- a big power user are the accumulators, there is yet no research of it


### Sources

 [1] Tom Rolfe, T. (2018, 7 april). Charging speeds: wireless vs. wired vs. fast charging. Geraadpleegd op 31 maart 2019, van http://www.tapsmart.com/tips-and-tricks/charging-speeds-wireless-vs-wired-vs-fast-charging/

 [2] BatteryUniversity. (2019, 23 januari). Safety Concerns with Li-ion Batteries – Battery University. Geraadpleegd op 31 maart 2019, van https://batteryuniversity.com/learn/article/safety_concerns_with_li_ion


-----

## Definition of Ready

-----

## Definition of Done
This module will be seen as done when a robot can take electricity from a battery reliably.

-----

## Attachments

[Trello](https://trello.com/b/7Vd8yzH4/power)

-----