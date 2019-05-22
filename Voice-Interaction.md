# Module Voice interaction

A module that does interact with a human voice, by voice recognition.

|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface Description](2-Interface-Description)  |
| 3 |[Research](#3-Research)  |
| 4 |[UML Diagrams](#4-UML-Diagrams)  |
| 5 |[Development Log](#5-Development-Log)  |
| 6 |[Requirements](#6-Requirements)  |

## 1. Description
The [voice interaction]( https://trello.com/c/apoLrHkh/6-defenitions) module is aimed to make operating a robot / robots less dependent on physical interaction with controller interface. The operator will be able to give the robot instructions using their voice which the robot will then execute giving more freedom to operators and people working with the robot.
Voice interaction can take place both locally, meaning the module itself is embedded on the robot on location, or on a remote server whereby the robot functions only as a throughput for the audio stream, with the server handling the interaction. This module has been split into these two different approaches as such, with EMBEDDED and SERVER marking their respective module approach. Server has low priority, Embedded high.

## 2. Interface description
The interface is divided in two parts:

#### Input
- **Audio stream:** needs to be further researched which kind of audio stream is needed this differs depending on the library or hardware used. 

#### Output
- **Robot interpretable commands:** These commands are shared between this module and the RMM(robot management module)and maybe even the swarm management module. The basic idea is a enum class with commands and the packet for the can bus only contains an variable from the type commands. More about this can be found [here](https://docs.google.com/document/d/1sY_fgovZxItJYEgZ9unOefylNj5e4uo-Ay2g0Jt5aOs/edit?usp=sharing)

#### Interface
##### SimpleVR
##### Device
The device recommended in the SimpleVR user guide manual is the Arduino Uno. The reason behind it we don't know yet, as we haven’t received this chip yet to test it with an Arduino Due or other devices. 
##### Wiring
This wiring schematic is based on the standard simpleVR library for the Arduino Uno, if other type of Arduino is used, the wiring might be different.
![SimpleVR](https://user-images.githubusercontent.com/31691920/57607989-7caad900-756c-11e9-9f03-1c31e01af3ab.jpg "Uno to SimpleVR")

Arduino Uno | SimpleVR 
--- | --- 
Pin 3 | RXD
Pin 2 | TXD
Ground | Ground
5 Volt | VCC

[Google drive files](https://drive.google.com/open?id=1eBgl4LAZx_xMfnJCZZ2fWwW22D-Njkir)

## 3. Research

All the sub questions will have their own card on the [voice Interaction board](https://trello.com/b/v6a0wT3m/voice-interaction) 

Word Extraction reserearch: (https://trello.com/c/cPUgKAxH/17-what-ways-are-there-to-recognize-a-spoken-word-13-p)
https://docs.google.com/document/d/1bu1xSBANk6y15Tq1egFJk19OXBGGR70rEpUsuIXEg8M/edit

Noise reduction research:
https://docs.google.com/document/d/1WsDCWw9B68meZsEt64IMMSRw-RpAiijOUf4nDj38Gmg/edit#

Pocket Sphinx microphone input research: (https://trello.com/c/pel8Q6mX/63-check-if-its-possibile-to-change-the-microphone-input-on-pocket-sphinx-to-another-microphone-or-audio-file)
https://docs.google.com/document/d/1x27E6JAK-OA5bhdmcTUOKEaUJjHqDIMffYL0wbp3vFM/edit#heading=h.98jiv6hv4yzh

Pocket sphinx raspberry pi compatibility research: (https://trello.com/c/Vp18LWkI/59-check-whether-pocket-sphinx-is-compatible-with-the-raspberry-pi)

Voice interaction libraries research: (https://github.com/R2D2-2019/R2D2-2019/wiki/What-hardware-and-sofware(api's-libraries)-possibility's-are-available-for-voice-recognition%3F#tested-librarys)
https://github.com/R2D2-2019/R2D2-2019/wiki/What-hardware-and-sofware(api's-libraries)-possibility's-are-available-for-voice-recognition%3F#tested-librarys

## 4. UML Diagrams

## 5. Development Log

### Sprint 10
+ Redefining the requirements for the server side: [mail](https://docs.google.com/document/d/1XpX3uNOz0eyXj8McfHf0ggYn--64d70WDzDcxycEGbY/edit?usp=sharing) **This is still in progress** 

### Sprint 9
+ Made wiring schematic for simpleVR module and added it to the wiki.
+ Improved research using feedback from peer reviews.
+ We decided that we are going to work more on the server version(Due to the lack of tasks on the embedded version).

### Sprint 8
+ Reconstruct Trello board for more clarity.
+ Stopped Bitvoicer library research definitively.
+ Updated the wiki.

### Sprint 7
+ This week we prepared the documentation for the transfer.

### Sprint 6
+ This week we have made pocketsphinx working on a raspberry pi. The module is not yet ready.


## User Stories
- As a user I want to able to control a robot with speech commands, So I can  use my hands for other things.
- As a user I want to be able to have an alternative method (speech control) of controlling a robot in addition to a remote control, so I always have a backup.
- As a developer I want a clear definition of what the average volume is of the background noise in relation to the spoken commands, so that I can develop an algorithm that can extrapolate the commands from the background noise.

## Requirements
The requirements derived from the user stories, further defined through interviews with stakeholders.
- Able to interpret a single spoken word as a system command.
- Able to access and operate the module without physical contact of operator.
- Has to be speaker independent.
- Has to function without a internet connection.

# Hypothesis


# Index:
