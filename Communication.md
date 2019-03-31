
<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>

***

<p align="center"><b>(External) Communication</b></p>

***

|index| subject |
|--|--|
| 1 |[Description](#1.-Description)  |
| 2 |[Interface description](#2.-Interface-description)  |
| 3 |[Research](#3.-Research)  |
| 4 |[UML Diagrams](4.-UML-diagrams)  |

## 1. Description
The external communication module is responsible for the following communication types:

-   Robot to robot
-   Robot to base station
-   Base station to robot

#### Robot to robot communication

The module should facilitate intercommunication between robots and provide a generic and reliable addressing mode.

#### Robot to base station communication

The module should provide a reliable method of communication to the base station. The base station aggregrates data from multiple sources into one view. The module will be designed such that it has congestion handling to allow for the central collection (or relaying) of data.

#### Base station to robot communication

The base station support direct remote control of an individual robot. This means that it will issue control signals to robots. These signals are prioritized over generic communications since it is sensitive to latency.

## 2. Interface description
#### Input
-   When receiving: A message from the ether.
-   When sending: A message to send.
#### Output
-   When receiving: The received message is given to the internal communication system.
-   When sending: A message is send out to the ether.


## 3. Research

### "**What is the maximum range of the ESP8266 while maintaining no packet loss?**" ([Measurement report](https://drive.google.com/open?id=1VM1M4yqs7OQBlBe_0exeZ8eW2mgkKjXX4OmHkfrJxMo))

The maximum range of the ESP8266 is around 150 meters. Increasing the range further will result in huge delays, packet loss and even connection loss. This however can be increased with an external antenna, since this ESP8266 module uses an PCB antenna.

### 3.1. More research documentation
[Research document](https://drive.google.com/open?id=1YEv0rRthWBPvho3einJ44LrPwxoyvZtkPtMgxCMLkpQ)

## 4. UML diagrams
To be made in a later stage