## Description module
-----
### Short description
The external communication module is responsible for the following communication types:
- Robot to robot
- Robot to base station
- Base station to robot

#### Robot to robot communication
The module should facilitate intercommunication between robots and provide a generic and reliable addressing mode. 

#### Robot to base station communication
The module should provide a reliable method of communication to the base station. The base station aggregrates data from multiple sources into one view. The module will be designed such that it has congestion handling to allow for the central collection (or relaying) of data.

#### Base station to robot communication
The base station support direct remote control of an individual robot. This means that it will issue control signals to robots. These signals are prioritized over generic communications since it is sensitive to latency.

## User story
-----
- As a Robot I have to be able communicate with another Robot to coordinate an cooperate.
- As a Robot I have to be able to communicate with the base station to provide information to the base station.
- As a Base station I have to be able to communicate with a Robot to remote control the Robot and to provide the robot with information. 

## Input
## Output
-----
### Input
When receiving: A message from the ether.
When sending: A message to send.

### Output
When receiving: The received message is given to the internal communication system.
When sending: A message is send out to the ether.

## Why is this module relevant?
-----
External communication is integral to the functioning of the system as a whole. Swarm communication and coordination is almost impossible without it.

## Research
-----
###Protocols
We need to research different communication protocols to find out which one suits our needs.
We will need to compare the protocols with atleast the following points:
- Speed (latency, bandwidth)
- Range (can it penetrate through obstacles?)
- Reliability (packet loss, recoverability)
- Energy consumption

## Definition of Ready
-----
It is clear which communication protocol(s) and what hardware is going to be used for this module.

## Definition of Done
-----
Robots can communicate with other robots. Robots can communicate with the base station and vice versa. This communcation will enable the robots to coordinate and cooperate with each other and the robots will be able to send and gain information from the base station aswell as be remote controlled by the base station.

## Attachments
https://trello.com/c/ZmTv6cl4/155-external-communication