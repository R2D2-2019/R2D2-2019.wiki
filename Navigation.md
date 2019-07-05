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
The input is the following:

- ```path_id```, the ID that the swarm management module gives in order to know who it corresponds to.
- ```start```, our starting position
- ```end```, our end position.

#### Output
The output are a series of steps that need to be made. The steps are for the swarm management module and contain the following:

- ```path_id```, the ID that the swarm management module gives in order to know who it corresponds to.
- ```step_id```, the id of the actual step, because the steps are in sequence.
- ```x and y```, the coordinate that corresponds to the previous. 

## 3. Research
For this module there wasn't any research done, this was because the group that actually programmed already did their research part.

## 4. UML diagrams

## Class Diagram
![Navigation interface Class Diagram](https://i.imgur.com/ofxipI7.png)

## Activity Diagram
The activity diagram contains a description how the A* implementation works. It essentially follows the run loop found in the ```astar``` class it self. The reason for only featuring this, is because the logic can be hard to evaluate, which is why a class diagram is useful.
![Activity Diagram](https://i.imgur.com/g8uzhL3.png)

## Sequence Diagram
The sequence diagram shows the interaction with the Swarm Activity module. It displays which packages are sent and a broad definition of we apply them afterwards. 
![Sequence Diagram](https://i.imgur.com/TFjgiGF.jpg)

All diagrams can be found in a higher resolution (and editable) in the Google drive under the navigation folder in the UML folder.

## 5. Development Log
A quick summary of the work done to the specific module during the most recent sprint.

### Sprint 15
Added a new function to Astar and made a demo.
Astar is now capable of finding alternative routs. 
There is a special demo branch. This branch can not be include in to the release branch.
The code of the demo branch is not according to pep8 and not clean

### Sprint 14
Added a save function to map plotergame.py
With this function you can save and load a map you created.

### Sprint 11
This sprint we created two visualization tools. One created using matplotlib and another, more game like version using PyGame. We also created new CAN bus frames for interfacing with Swarm Activity and made progress integrating these frames into the module. We finalized the in_file implementation, we still lacked the implementation of the grid_in_file and created a singleton for all file managment. The last thing we did was create the UML diagrams for everything at that point. 

### Sprint 10
This sprint we spend a lot of time on meetings and the in_file implementation. We've finalised and debugged a lot for file i/o operations. We also did our second round of frame_types based on our meeting with the swarm management team.

### Sprint 9
This sprint we implemented the majority of test cases and in_file implementations. The in_file implementation has been created to lower the RAM burden of the navigation module. The in_file implementations do pretty much what you might suggest, every object becomes a .json file that can be read or be written too. We've also made a pull-request for our frame_type that got accepted in internal communication. After we got our frame_type accepted we continued with setting up a small frame of the main.py that does the interaction with the grid.

### Sprint 8
During the 8th sprint we received the module and got the chance to program the POC-version of the Algorithm. This included the basic set-up of Structure.py (Cell & Grid classes) and the Algorithm.py (AStar class). We


## 5. Unit tests
Every class (except the FileStorage, why will be explained later.) has it's own test case in the repo.
We test the storing of variables and the operations in conditions that are prone to fail, for example acquiring neighbours can cause an issue with different edge cases so those also tested. The FileStorage class doesn't have it's own test cases, the reason for this, is because all validation of the input and output is already implemented in other test cases. Furthermore the FileStorage class is without a doubt the least complicated class since it's mainly native python calls.


# old stuff below (do we need permission to remove this?)
## Communication with other module's
GPS module will support accurate coordinates of the current position. These will be used, in combination with a map made by mapping, to provide paths to given locations(probably in the form of a list with coordinates). 

## Path finding
There are different path finding algorithms, most fast algorithms are based on A*. A few examples can be found on this trello card: [What path finding algorithms exist](https://trello.com/c/Xbk1O1Js/10-what-pathfinding-algoritmes-exist5)