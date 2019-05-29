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
For sound playback the input is fairly simple. namely sound data and for the first slice this would be an rtttl string. 

#### Output
The output of the sound_playback module is sound...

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

![class_diagram](https://i.ibb.co/xfdfQR4/class-diagram-sound.png)

## 5. Connection diagrams
![r2d2_mp3_wires](https://user-images.githubusercontent.com/22635990/55038904-9460e900-5022-11e9-8714-5d2dc7ac1d7f.PNG)


![dfplayer_bb](https://user-images.githubusercontent.com/22635990/55036438-ee5db080-501a-11e9-9a63-d185d2a3f7fc.png)

## 6. Development Log

### sprint 11 
We finished the demo only it broke just before the presentation. An advice document was made in retrospective to the rtttl player feature which can be found here :https://docs.google.com/document/d/18pzlFCHb0vloJW7pibk0c4ToZPzC_JFpMTTHBlVtibI/edit#heading=h.w81nffgbwyah . 

### sprint 10
We began with the feature rtttl player and changed de class and activity  diagrams accordingly. We would have made an demo but it was not finished in time. 

### sprint 9

We made and activity diagram and a class diagram further we worked on frame types.

### sprint 8
Talked with the PO about slicing and and revising the requirements. For the fist slice we should play rtttl strings. 

### sprint 7
getting things to the master and documenting code

### sprint 6
this week we have started working on the USART lib to be used for the DFPlayer

### sprint 5
this week we have researched for a beeping device and the use of a PWM and received the DFPlayer hardware

### sprint 4
this week we have researched for better hardware and checked what the board wanted

### sprint 3
his week we have researched Sound and programmed a prototype since the board wanted quick results. 

## 7. Unit tests

This needs to be determined how the documentation exactly needs to be done. 

