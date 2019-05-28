# Navigation
A module that generates a path for our robots.

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
The Navigation modules' main purpose is pathfinding, our robots will generate a map in which it will need to navigate.
Navigation will take this map and plot a route from a start and end location. It sends the path to the Swarm Activity database over the CAN bus in steps.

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

### "Are there IP66 'watertight' Steppermotors suited for prolonged use in a floating boat?"

Put the Management summary for the research here.

Link to drive document

### "What type of microcontroller do we need for module X?" 

Put the Management summary for the research here.

Link to drive document

## 4. UML diagrams

[Navigation interface Class Diagram](https://drive.google.com/file/d/1_O0UhAZlRJT-MEe_mXH9n6picNPNPpLy/view)

![Activity Diagram](https://cdn1.imggmi.com/uploads/2019/5/28/246c45c52b04c60954a907d07ec8c446-full.png)
this tutorial is directly copied from [StackEdit](https://stackedit.io/app)
You can render UML diagrams using [Mermaid](https://mermaidjs.github.io/). For example, this will produce a sequence diagram:

```mermaid
sequenceDiagram
Alice ->> Bob: Hello Bob, how are you?
Bob-->>John: How about you John?
Bob--x Alice: I am good thanks!
Bob-x John: I am good thanks!
Note right of John: Bob thinks a long<br/>long time, so long<br/>that the text does<br/>not fit on a row.

Bob-->Alice: Checking with John...
Alice->John: Yes... John, how are you?
```

And this will produce a flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

There is a shared drive, this can be used to link to Draw.io for drawing diagrams.

## 5. Development Log
A quick summary of the work done to the specific module during the most recent sprint.

### Sprint 11
This sprint we created two visualization tools. One created using matplotlib and another, more game like version using PyGame. We also created new CAN bus frames for interfacing with Swarm Activity and made progress integrating these frames into the module.

### Sprint 10

### Sprint 9
This sprint we implemented the majority of test cases and in_file implementations. The in_file implementation has been created to lower the RAM burden of the navigation module. The in_file implementations do pretty much what you might suggest, every object becomes a .json file that can be read or be written too. We've also made a pull-request for our frame_type that got accepted in internal communication. After we got our frame_type accepted we continued with setting up a small frame of the main.py that does the interaction with the grid.

### Sprint 8
During the 8th sprint we received the module and got the chance to program the POC-version of the Algorithm. This included the basic set-up of Structure.py (Cell & Grid classes) and the Algorithm.py (AStar class). We


## 5. Unit tests

This needs to be determined how the documentation exactly needs to be done. 


# old stuff below (do we need permission to remove this?)
## Communication with other module's
GPS module will support accurate coordinates of the current position. These will be used, in combination with a map made by mapping, to provide paths to given locations(probably in the form of a list with coordinates). 

## Path finding
There are different path finding algorithms, most fast algorithms are based on A*. A few examples can be found on this trello card: [What path finding algorithms exist](https://trello.com/c/Xbk1O1Js/10-what-pathfinding-algoritmes-exist5)