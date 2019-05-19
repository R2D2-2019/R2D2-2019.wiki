
# Content

- [MoSCoW analysis](#moscow)
- [Modules:](#modules)
   - [Camera/Vision](#cameravision)
   - [(External) Communication|Communication](#communication)
   - [Display](#display)
   - [End Effectors](#endeffectors)
   - [Fire Extinguisher](#fire-extinguisher)
   - [Gas Detection](#gas-detection)
   - [Hazard Detection](#hazard-detection)
   - [Health Monitor](#health-monitor)
   - [Load Sensor](#load-sensor)
   - [Location Detector](#location-detector)
   - [Mapping](#mapping)
   - [Microphone](#microphone)
   - [Moving Platform](#moving-platform)
   - [Navigation](#navigation)
   - [Power](#power)
   - [Remote Control](#remote-control)
   - [Robot-Arm](#robotarm)
   - [Sound](#sound)
   - [Sonar](#sonar)
   - [Swarm Controller](#swarm-controller)
   - [Swarm Logic](#swarm-logic)
   - [Swarm Activity](#swarm-activity)
   - [Swarm Simulation](#swarm-simulation)
   - [Swarm UI](#swarm-ui)
   - [Voice Interaction](#voice-interaction)
- [Module cohesion diagram](#module-cohesion-diagram)

***

# [MoSCoW analysis](#moscow) 
[MOSCOW Method made by Jorn](https://drive.google.com/file/d/1YdLKEBSe4xIRb177WGbkspGkLPwWIlrx/view?usp=sharing)

***

# [Modules:](#modules)
### [Camera/Vision](#cameravision)
- after discussion with po this has been divided in multiple modules, those are: Depth camera, Webcam, Thermal Vision, Vein detection

### [(External) Comunication](#communication)
 - Must facilitate in robot-to-robot communication
 - Must facilitate in robot-to-base and base-to-robot communication
 - Must provide a dynamic addressing mode for robots

### [Display](#display)
 - Must be able to draw pixels on a display
 - Should be able to draw text on a display
 - Could draw images to a display
 - Could have a color mode

### [End Effectors](#endeffectors)
 - Must be able to pick up a small object with the size 3 cm³.
 - Must be able to move small object with the size 5 cm³.

### [Fire Extinguisher](#fire-extinguisher)
- Must be able to detect if a source of heat is actual fire
- Must be able to deploy extinguishing agent
- Must be able to resist water
- Should be able to perform in high temperatures

### [Gas Detection](#gas-detection)
- Use (at first) the sensors from TI-lab
  - MQ-2
  - MQ-3
  - DSM501A

### [Hazard Detection](#hazard-detection)
- The first disaster area the robot should help, is in an area with collapsed buildings. Specifically: these buildings are houses.
	- Source: [Decisions sprint 3](https://docs.google.com/document/d/1QQUhlcxuAnmmwvAK1XzLYEoASVg9IGZqZEXUE82li2c/view)
- Extinguishing fire, is \***not**\* a priority
	- Source: [Decisions sprint 3](https://docs.google.com/document/d/1QQUhlcxuAnmmwvAK1XzLYEoASVg9IGZqZEXUE82li2c/view)
- Focus on hazardous situations for the robot itself.
- Dont focus on new hazards but on the threshold where hazards occur.

### [Health Monitor](#health-monitor)
low priority, no requirements given.

### [Load Sensor](#load-sensor)
- as discussed with the PO, research takes a backseat because load sensors are relatively simple devices
- the load sensor needs to be able to output a accurate measurement of the force being applied. 

### [Location Detector](#location-detector)
- Accuracy: As good as possible is good enough. 
- Price / Accuracy should be discussed with PO.
- As discussed with PO it is required we focus on GPS only for now.
- For some modules it is required to archive greater accuracy, this can be accomplished with multiple methods though for now the focus is pointed at GPS

### [Mapping](#mapping)
- Every device should have their own map. [04/04/2019](https://docs.google.com/document/d/133SeyRf2C5TRiFkhhmKvbQ8kVas_f6FP3qPG1_wAMio)
- The map must be computed and stored on a server. [04/04/2019](https://docs.google.com/document/d/133SeyRf2C5TRiFkhhmKvbQ8kVas_f6FP3qPG1_wAMio)

### [Microphone](#microphone)
- The microphone module should be able to get a clear audio stream where voices are distinguishable.
- The microphone module should support saving the audio file in a encoded file format.
- The microphone module should be compatible with speech recognition.

### [Moving Platform](#moving-platform)
- platform must move over land
- platform must be able to move a 5x5x5cm object.
- platform must be able to mount different modules

### [Navigation](#navigation)
- Low Prio no requirements given

### [Power](#power)
- Robot has to be powered for 30 minutes. 
   - Source: [Decisions sprint 3](https://docs.google.com/document/d/1QQUhlcxuAnmmwvAK1XzLYEoASVg9IGZqZEXUE82li2c/view)

### [Remote Control](#remote-control)
- The controllers chosen are a PS2 controller and a Trust Formula race master and its pedals.

### [Robot-Arm](#robotarm)
- Robot arm can never collide with itself or the other parts of the robot. 
   - External objects are out of scope.
- For now the uArm swift pro and the 4DOF arms are priority

### [Sound](#sound)
- Minimum volume must be more than basic conversation volume level. At least 60 db. [04/04/2019](https://docs.google.com/document/d/1j40LSSsuka0H6Hw7hu4a8O8vzgKLS-yDAgD89M7XEpo)
- Must be able to generate a given frequency for a given time period. [04/04/2019](https://docs.google.com/document/d/1j40LSSsuka0H6Hw7hu4a8O8vzgKLS-yDAgD89M7XEpo)
- Must be able to play mp3 files. [04/04/2019](https://docs.google.com/document/d/1j40LSSsuka0H6Hw7hu4a8O8vzgKLS-yDAgD89M7XEpo)
- Just beeps will be featured for the first vertical slice [29/04/2019]. 
-- Later iterations might use mp3 files.
-- The module could be split up in to work with voice interaction. 

### [Sonar](#sonar)

### [Swarm Controller](#swarm-controller)
- Seperated in the [swarm logic](#swarm-logic), [swarm server](#swarm-server)and [Swarm UI](#swarm-ui) modules


### [Swarm Logic](#swarm-logic)
- Able to automate very simple and frequent processes
- Able to communicate with other server side tasks

### [Swarm Activity](#swarm-activity)
- Must use Python
- Must have a (mySQL) database for persistent data
- Must provide an interface for modules to log to
- Must use the Python implementation of the CAN bus
- Should be running on a Raspberry Pi
- Don't use SQlite


### [Swarm Simulation](#swarm-simulation)
At the moment there are not a lot of requirements.
- No visual interface, all CLI
- Follow other swarm modules to match their needs
- Don't simulate one robot, simulate the swarm as a whole to test the swarm control logic.
- Use PyGame to start

### [Swarm UI](#swarm-ui)
Currently all requirements are directed at the CLI not the GUI:
- Able to send commands to individual robots
- Able to send commands to groups of robots
- Able to show what commands can be used 


### [Voice Interaction](#voice-interaction)
 - Able to interpret a single spoken word as a system command.
 - Able to access and operate the module without physical contact of operator.
 - Has to be speaker independent.
 - Has to function without a internet connection.


## [Module cohesion diagram](#module-cohesion-diagram)
In the figure below is our cohesion diagram. For a better resolution, you can [click](https://lh6.googleusercontent.com/Docmb-8CgBojiRDMJSbt6wfAEFIyafFTSkSmTZuuwW0FFc5ZB8rELEIwsXNzcauMMQ4v0T7PnSW7RlXRYmHc=w1920-h842-rw) on the image
![](https://lh6.googleusercontent.com/Docmb-8CgBojiRDMJSbt6wfAEFIyafFTSkSmTZuuwW0FFc5ZB8rELEIwsXNzcauMMQ4v0T7PnSW7RlXRYmHc=w1920-h842-rw)