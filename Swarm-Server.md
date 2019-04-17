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
* Use Python (built-in HTTP server modules) to create a quick first iteration using a PC as host
* Decide based on the first iteration if a full Django application is desirable

For a Django application:
* Decide whether it should be hosted on a local machine or on Heroku.
* Decide whether to dockerize the application or not.
* Build the application using Django and DjangoCMS.



## Context
“As an operator I want a central communication sever for the swarm so I can control the swarm and apply automation in decision making”
The Swarm Server is a branch of the swarm controller. The swarm controller allows the operator to control the swarm. The Swarm Server functions as a network access terminal which can take input from the the swarm and the operator.

## Hypothesis
We assume that the programming language will become a language that we've already learned during our time at the HU University of Applied Sciences Utrecht.


## Research
The research and the sub questions can be found in the document listed below. Due to HU policy this URL will be deactivated after thirty minutes. If this is the case, please leave a comment or send a message internally and the URL will be updated again.

https://hogeschoolutrecht-my.sharepoint.com/:f:/g/personal/jens_bouman_student_hu_nl/Eny5qg6NUUtLpGlGe3WNIF4BoR-RPcjFunl6fXTfi929lw?e=TCJnDr

## Development Log

### Sprint 7
Made sure the module (wiki and trello board) are transferable to another group.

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

