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

## 1. Description
Modules must be briefly described. The description must tell something about its applications and what it can and can't do.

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

### "Are there IP66 'watertight' Steppenmotors suited for prolonged use in a floating bot?" (make this a link to this research's page)

Put the Management summary for the research here.

### "What type of microcontroller do we need for module X?" (make this a link to this research's page)

Put the Management summary for the research here.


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

````mermaid`
`sequenceDiagram`
  `A->> B: Query`
  `B->> C: Forward query`
  `Note right of C: Thinking...`
  `C->> B: Response`
  `B->> A: Forward response`
```