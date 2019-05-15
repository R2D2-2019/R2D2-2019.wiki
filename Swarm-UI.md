# Table of Contents
1. [Description module](#description-module)
2. [User story](#user-story)
3. [Input](#input)
4. [Output](#output)
5. [Why is this module relevant?](#why-is-this-module-relevant)
6. [Definition of Done](#definition-of-done)
7. [Research](#research) 
8. [Development Log](#development-log) 

## Description module
The Swarm UI module is responsible for giving an interface to swarm. It contains a user interface that allows the users to execute commands that end up on the server.
There are two types of user interfaces
-	GUI (Graphical User Interface)
-	CLI (Command Line Interface)
The current state of the Swarm UI merely contains the CLI interface. GUI might be added later down the road, but no plans have been made.
The Swarm UI doesn’t need to be on an embedded system.

## User story
As a swarm operator, I want to be able to control the swarm with ease with a user interface.

## Input
User input 
## Output
Commands for the swarm server

## Why is this module relevant?
The swarm needs to be able to communicate with the operator and vice versa, this is the role of Swarm UI. 

## Definition of Done
- Approval from the executive board based on the presented usage (does it do what it should?)
- Tested by developers
- Peer Reviewed
- Merge approval by leads

## Research
- ["Command line interface Github page"](https://github.com/r2d2-2019/swarm_controller)
- ["What would be the ideal command line interface for the Swarm Controller of R2D2?"](https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-UI:-CLI-Research)
- ["Interview results"](https://hogeschoolutrecht-my.sharepoint.com/:w:/r/personal/jens_bouman_student_hu_nl/_layouts/15/Doc.aspx?sourcedoc=%7B186842eb-150e-4e3d-9140-3d41148d2237%7D&action=default&cid=4c16147b-b717-4a4b-9eda-831d20bd7bb4)

## Development Log
### Sprint 9
We made a lot of internal changes to the code. Mostly how the commands are saved, and increased the performance a lot by using the python dictionary searching functionality. We also discussed how swarm UI and swarm server are going to communicate.(can be found in [this](https://docs.google.com/document/d/1Os19hqnqh1QjiJVSL9kkHsbZJmAHYGIJk4a--wRPf0E/edit?usp=sharing) document)

### Sprint 8
We have mostly been reading up on the code and documentation. There were still some open issues like the feedback from [this](https://github.com/R2D2-2019/swarm_controller/pull/5) pull request, so we fixed that. We also started working on parsing the documentation of [these](https://github.com/R2D2-2019/internal_communication/blob/master/code/headers/frame_types.hpp) frames.

### Sprint 7
We have been focussing on making the module ready to be carried over by another team. We have taken the research, the code, and the wiki into consideration while doing so. The code is not yet ready to be pulled into release. At the end of the sprint, there was a suggestion to make the CommandNode like a python dictionary as can be seen in [this pull request](https://github.com/R2D2-2019/swarm_controller/pull/5#discussion_r276751135).

### Sprint 6
Due to increased transparency with the python communication bus, we have started restructuring the code to better accommodate a server-less environment. This meant that some code had to be redone. The new code has also incorporated the answers of the first year students to our questionnaire.

### Sprint 5
The tests have been conducted in the form of a survey. The results can be found [here](https://hogeschoolutrecht-my.sharepoint.com/:w:/g/personal/jens_bouman_student_hu_nl/EetCaBgOFT1OkUA9QRSNIjcBAWfEXY25ybtK7w6JUKOEWw?e=wRXUIa).

### Sprint 4
This sprint the code of the command line interface was changed to make adding commands easier, the addressing of separate robots has been added, and we have created a small test that first-year students can fill out to give us feedback. The tests will be conducted in sprint 5.

### Sprint 3
During the third sprint, we had a chat with first-year students on what they expect a command line interface to have, and after some small ideas, we started. We have started programming a mockup command line interface. This was mainly the structure of commands and the tree-like form it would take. This also includes chaining commands.
