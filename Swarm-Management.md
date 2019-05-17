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

<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#000000&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;url&quot;:&quot;https://drive.google.com/uc?id=1TLQlitLC-EVKAzzdmJHE6KmWkDiFai35&amp;export=download&quot;}"></div>
<script type="text/javascript" src="https://www.draw.io/embed2.js?&fetch=https%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1TLQlitLC-EVKAzzdmJHE6KmWkDiFai35%26export%3Ddownload"></script>

##
## Development Log
### Sprint 5
During this sprint we got peer reviews for the RPA research and processed this. Towards the middle of this sprint we met with Brian and decided this module would go on hold for now.

### Sprint 4
During the second sprint we’ve mostly peer reviewed other documents and done inventory. A small portion of time was spent on setting up the wiki. We also refined the RPA research a bit and set it up to be peer reviewed.

### Sprint 3
This was the first sprint. The module was introduced later because of the separation of the Swarm Controller. The first week of this module consisted of setting up the [board]( https://trello.com/b/fHvCAC8w/swarm-logic) and doing the research regarding [Robot process automation (RPA)]( https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Logic:-RPA-Research).