# Health Monitor
A module that checks a persons health. 

THIS PAGE IS STILL A W.I.P.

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
>to do

Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

#### Input
>to do

The input description contains all data or actions that is necessary for the module to react to and work with.
This includes the input it can get from other modules, e.g. The turn speed the motor controller should use.
But it also includes input like timers or temperature.

#### Output
>to do

The output description contains all data or actions that the module outputs. This includes the data a camera outputs, the LEDs that turn on, the input on the screens, etc.

<sup>All interfaces must have inputs _and_ outputs</sup>


## 3. Research

### "What sensors are most suitable to detect human health in a disaster area?"
This document compares a few sensors that are able to detect human health against each other, the goal is to find out what we should use.

[Document](https://docs.google.com/document/d/1S29HbObZx6Out0IT8lmsWC6UYmbND1ZmEUkEzCQIs6c/edit#)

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
### Sprint 10
No progress

### Sprint 9
Research to determine what sensor is best suited to detect the health of someone.

## 5. Unit tests
>to do

This needs to be determined how the documentation exactly needs to be done. 

## 6. Development log
>to do

The development log show what every sprint has been done.
