# Module X
A module that does something, somehow.

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Getting Started  |
| 6 |Unit tests |
| 7 |Development log |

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
The research part should be kept to a minimum. 
It's recommended to paste an URL here to the designated research document. 
An example of such a piece would be:

### "What type of X do we need for Y?" 

Put the Management summary for the research here.
Link to drive document

Keep in mind that this shouldn't bog the entire screen, if you feel like it's more useful to paste it on the page.
Place it in a [details](https://gist.github.com/ericclemmons/b146fe5da72ca1f706b2ef72a20ac39d#file-example-md) tag.

## 4. UML diagrams
There is a shared drive, this can be used to link to Draw.io for drawing diagrams.
It is recommended to show the different constructed diagrams here.

## 5. Getting started
There needs to be a small introduction of how people can start using your module for development. The following criteria under advisement when setting up your page:

- Code example
- Wiring tips
- Advice for acquiring parts (are they in the lab? do you need to place an order?)

Ensure that your user has all the information to actually get started that is specific to this module.

## 6. Unit tests
This needs to be determined how the documentation exactly needs to be done. 

## 7. Development log
A quick summary of the work done to the specific module during the most recent sprint.
Every summary has a header with the week/sprint, the most recent sprint needs to be above the older ones.
Example:
### Sprint 7
This sprint we have researched X and programmed Y. The current state of the module is Z.
### Sprint 6
This sprint we have researched X and programmed Y. The current state of the module is Z.

