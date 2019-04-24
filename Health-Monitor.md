# Module X
A module that does something, somehow.

THIS PAGE IS STILL A W.I.P.
Todo:
inventarize the subjects needed

Find out how to create anchor links

find out how to enable mermaid

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
This module checks the health of a person. This information is acquired by checking movement, body warmth, voice feedback and then an operator verifying using video. The operator can use this module to send help to victims, and this module can also be used as input for hazard detection.  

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
Every summary has a header with the week/sprint, the most recent sprint needs to be above the older ones.
Example:
### Sprint 7
This sprint we have researched X and programmed Y. The current state of the module is Z.
### Sprint 6
This sprint we have researched X and programmed Y. The current state of the module is Z.

## 5. Unit tests

This needs to be determined how the documentation exactly needs to be done. 

## 6. Development log

The development log show what every sprint has been done.
