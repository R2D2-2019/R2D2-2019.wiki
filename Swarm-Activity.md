# Table of Contents
1. [Description module](#description-module)
2. [User story](#user-story)
3. [Input](#input)
4. [Output](#output)
5. [Why is this module relevant?](#why-is-this-module-relevant)
6. [Definition of Done](#definition-of-done)
7. [Research](#Research) 
8. [Development Log](#Development-Log) 

 ## Responsible Persons
24-03-2019: Nico & en Brandon(SC) (#2)

## Management summary
Waiting for review of progress.

The module would have to do the following:
* Use Python to interface with a locally hosted mySQL database.
* Provide an application that uses the Python CAN-bus to listen for frame types for logging.
* The application saves the frame data to the database using the built interface.
* The application provides the user a way to intuitively get/see/print specific logs.

## Context
“As a robot operator I want individual modules to be able to log to a central place.”
Every module will be able to send a frame type specifically for logging over the CAN-bus that this module will pick up and store its data in a database. An operator will be able to print specific logs from the database using a Python application.

## Hypothesis
TODO


## Research

For more information visit the trello board where you can find a link to working with Python and mySQL.

_old research for Swarm Server, not much use for Activity_
Due to HU policy this URL will be deactivated after thirty minutes. If this is the case, please leave a comment or send a message internally and the URL will be updated again.

https://hogeschoolutrecht-my.sharepoint.com/:f:/g/personal/jens_bouman_student_hu_nl/Eny5qg6NUUtLpGlGe3WNIF4BoR-RPcjFunl6fXTfi929lw?e=TCJnDr

## Development Log

### Sprint 7
Made sure the module (wiki and trello board) are transferable to another group. Removed/changed everything from "Server" to the new "Activity" approach.

### Sprint 6
After a talk with the PO this module is no longer needed in it's current form. Swarm server has been revamped to Swarm Activity and had its requirements redefined. It will now just be a database that provides a Python based interface for module logging. Trello board has been slightly altered to no longer contain server stuff (research is still there obviously).

### Sprint 5
Finished up research by processing the interal peer review feedback. PO put both Swarm Server and Swarm Logic on hold and asked us to pick up a new module for the time being.

### Sprint 4
Continued the research and added a database topic to explore.

### Sprint 3
During this first sprint we researched a bunch of different topics/possibilities that we want to explore regarding the web technologies behind the swarm server:
* Programming languages
* Frameworks
* Hosting Solutions
* Client/server Protocols
* Content Management Systems
* Container-centric Management Environments

The result of this research can be found [here.](#Research)

