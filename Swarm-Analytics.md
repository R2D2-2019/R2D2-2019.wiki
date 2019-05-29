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
* The application saves the frame data to the database using the interface.
* The application provides the user a way to intuitively get/see/print specific logs.

## Context
“As a swarm operator I want individual modules/robots log to a central place.”

Every module will/can send a frame type specifically for logging over the CAN-bus that this module will pick up and store its data in a database. An operator can print specific logs from the database using a Python application.

## Research

For more information visit the trello board where you can find a link to working with Python and mySQL.

This is the Database Design for the non-frame tables

![Database Design](https://trello-attachments.s3.amazonaws.com/5c88f491a1c0ce3178e63cd5/5cb4d2ac003d5a2d62856164/df19f6d8857df1012a21426a07c1b6c0/R2D2_mysql-2.png)

### _old research for Swarm Server_

[Server Environment](https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Server:-Server-Environment-Research)

## Development Log

### Sprint 11
This sprint we set up the first version of swarm analytics, when requested we can now respond with a new Command_ID (for now this is just a random number) that can be used by Swarm Management to issue a new command to the swarm.

### Sprint 10
This sprint we contacted another module RobOS about universal frames and we have contacted the python bus about possibilities surrounding automating the database structure so that if changes occur they can automatically be implemented in the database. The first frame was made for swarm management so that they can request a command id from us, the next step will be to create a python bus interface for sending command ids to swarm management. The first version of the database structure was also made without the frames.

### Sprint 9
This sprint we contacted one of the other swarm modules, swarm management, to talk about what they expected from swarm analytics. This has given us an insight into what is expected from swarm analytics.

### Sprint 8
There was some disagreement about what the swarm modules should be this had to be discussed by the PO and the leads. This made it so that we could do little for the module.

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

