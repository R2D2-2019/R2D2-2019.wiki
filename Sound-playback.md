# Sound Playback

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Connection diagrams |
| 6 |Development log |
| 7 |Unit tests |

## 1. Description
This module is responsible for making sound.

## 2. Interface description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

#### Input
The input description contains all data or actions that is necessary for the module to react to and work with.
This includes the input it can get from other modules, e.g. The turn speed the motor controller should use.
But it also includes input like timers or temperature.

#### Output
The output description contains all data or actions that the module outputs. This includes the data a camera outputs, the LEDs that turn on, the input on the screens, etc.

<sup>All interfaces must have inputs _and_ outputs</sup>


## 3. Research

## Management summary
To answer the main question:
> What is the best way to communicate with surrounding humans to inform them with as minimal hardware and expenses as possible. The problem we are trying to tackle is the need for information when a screen cannot be seen. We advise the use of tones for normal use made by the PWM chip on the arduino due and voice by the DFPlayer when clear information is needed. Not all robots of the swarm need the extended hardware to accomplish the voice sound that will be given by an Mp3 file on a microSD. The extra cost of sound will be around two euro per device. The sound should be 60 dB in normal use and 90 in emergency cases.

TODO: 
    Het probleem: wat is de aanleiding en waarom wordt het advies uitgebracht?
    Het advies: welke maatregelen worden voorgesteld om het probleem op te lossen?
    De argumentatie: waarom worden deze maatregelen voorgesteld?
    De consequenties: wat zijn de kosten en welke werkzaamheden moeten er verricht worden om de maatregelen door te voeren?

https://docs.google.com/document/d/1zf2iicbWecizvPGcugnClvZ_wDfnwuI-xrCz2HAlR6E/edit?usp=sharing


## 4. UML diagrams

![activity_diagram](https://i.ibb.co/6w54fFS/activity-diagram-sound.png)

![class_diagram](https://i.ibb.co/tBRYzPk/class-diagram-sound.png)

## 5. Connection diagrams
![r2d2_mp3_wires](https://user-images.githubusercontent.com/22635990)/55038904-9460e900-5022-11e9-8714-5d2dc7ac1d7f.PNG)


![dfplayer_bb](https://user-images.githubusercontent.com/22635990/55036438-ee5db080-501a-11e9-9a63-d185d2a3f7fc.png)

## 6. Development Log

### sprint 9
getting things to the master and documenting code

### sprint 8
this week we have started working on the USART lib to be used for the DFPlayer

### sprint 7
this week we have researched for a beeping device and the use of a PWM and received the DFPlayer hardware

### sprint 6
this week we have researched for better hardware and checked what the board wanted

### sprint 5
his week we have researched Sound and programmed a prototype since the board wanted quick results. 

## 7. Unit tests

This needs to be determined how the documentation exactly needs to be done. 

