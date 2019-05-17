# Table of Contents
| index | subject |
|--|--|
| 1 | [Description module](#description-module) |
| 2 | [Interface description](#Interface-description) | 
| 3 | [Research](#research) | 
| 4 | [Diagrams](#Diagrams) |
| 5 | [Development Log](#development-log) | 

## Description module
The Swarm Logic module is responsible for automating swarm processes. Its build up of procedures that can (at least to some degree) automate the problem-solving for issues that might occur. An example would be accessing the map data and plotting a new route when the path is blocked.
The Swarm Logic doesn’t need to be on an embedded system.

### User story
As a swarm operator I want the swarm to make simple decision on its own so I can spend my time making more complex decisions.

### Why is this module relevant?
Imagine having a swarm of 40 robots and you want to execute a rescue operation. If all you are doing is solving movement issues past rocks or similar situations you will not be very effective in the field.

## Interface description:

### Input
Swarm status packages
### Output
Commands for the swarm server

## Research
- ["Can we use Robotic Process Automation (RPA) to automate more operator processes in the R2D2 Swarm Controller logic base?"](https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Logic:-RPA-Research)

## Diagrams

### Command handling
 descriptive text will be added later
<a href="https://imggmi.com" target="_blank"><img src="https://cdn1.imggmi.com/uploads/2019/5/17/ea90e607ce4eef1be8170255d6803d44-full.jpg" border="0"/></a>
[link to diagram](https://drive.google.com/file/d/1TLQlitLC-EVKAzzdmJHE6KmWkDiFai35/view?usp=sharing)
##
## Development Log
### Sprint 5
During this sprint we got peer reviews for the RPA research and processed this. Towards the middle of this sprint we met with Brian and decided this module would go on hold for now.

### Sprint 4
During the second sprint we’ve mostly peer reviewed other documents and done inventory. A small portion of time was spent on setting up the wiki. We also refined the RPA research a bit and set it up to be peer reviewed.

### Sprint 3
This was the first sprint. The module was introduced later because of the separation of the Swarm Controller. The first week of this module consisted of setting up the [board]( https://trello.com/b/fHvCAC8w/swarm-logic) and doing the research regarding [Robot process automation (RPA)]( https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Logic:-RPA-Research).