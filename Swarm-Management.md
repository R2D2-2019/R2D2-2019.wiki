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
In the basis we distinguish 2 types of commands: **frame based** and **intelligent**
Each command is made up of a few different parts.
* **The command name:**
The command name also specifies the type of command for example a frame based command will always start with frame_ followed by the frame_name.
* **The command data(parameters):**
This field contains all the necessary parameters for each command this could be only one but also two or even ten depending on the command
* **The destination(s):**
The destination speciefies to which robot(s) the command needs to be send.

below we will specify the meaning of both command types.

### Frame based commands
A frame based command is the most simple command, the user chooses a frame type and gives all the necessary parameters to fill the frame. For example a robot-arm frame could need an (x,y,z) value. Swarm logic only converts the contents of the parameters to a frame ready to send to RobOs. 

### Intelligent commands
An intelligent command is a bit more sophisticated than a frame based command, this command can contain actions such as goto a certain location. To achieve this we need to gather more information such as navigation and mapping data. So these commands are 
characterized by needing a bit of processing behind the scenes before being sent to the RobOs modules. Commands for a group of robots will most of the time be intelligent commands, because for example location data is needed.



### Input
* An intelligent or frame based command, via the python bus sent by swarm_ui module
* Data from swarm_analytics module depending on command, for each command the required data is different.
### Output
* One or more RobOs instruction frame(s), to one or more robot(s)

## Research
- ["Can we use Robotic Process Automation (RPA) to automate more operator processes in the R2D2 Swarm Controller logic base?"](https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Logic:-RPA-Research)

## Diagrams

### Command handling
The flowchart linked below describes the basic flow of a command from receiving it to sending data to robots. Each command might have specific parts that can be added but in general these are the steps to follow. 

When a command is received a log packet is send to swarm analytics and a command id is linked to the specific command, this will later be useful to check and update statuses etc.
After logging we distinguish between a intelligent or a frame based command  both command have a different path from this point forward.

**Frame based commands:**
A frame based command is the most simple path during the execution we encode the received data and send it to the robOs module of the specified robot. Alse we update the status to “send to robot” and this is basically the end for a frame based command since no intelligence is needed.

**Intelligent commands:**
This path is slightly more complicated since we actually need to process some data before sending commands to robOs. First we gather the necessary data from swarm analytics, this can be different for each command. Based on the gathered data and the input data from the command decisions will be made. After the decisions the generated commands will be send to the involved robOs modules. The first part is now done.

After the commands have been send there is a constant loop of gathering new data and checking if the command is fully executed. Each time the status of the command changes swarm analytics will be informed about this. When the command is fully executed the status will once again be updated and the loop ends.

The diagram is to big to show as a image on this page directly for this reason please follow link below.<br>
[image link to diagram](https://ibb.co/nL6qZ09)<br>
The diagram could also be found in the shared drive folder.


### Command class

The command class will be used to store all relevant information for each command, when a command is received and the command id is retrieved from swarm analytics, a class will be created containing the information for this specific command.

This is the class diagram for the command class.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/JQgnXyx/command-class.png" alt="command-class" border="0"></a>

Below an explanation for each of the variables and functions:


**Variables:**

-   **Original_command:** string containing the command received from swarm_ui
    
-   **Parameters:** The parameter list corresponding to the command, for example when a command requires an x and y parameter. the parameters[0] will return x and parameters[1] will return y
    
-   **Destinations:** This list contains the destinations for which the command needs to be applied, at this point this list contains strings however the destination may be specified by only an integer.
    
-   **Intelligent:** This bool specifies if the command is considered intelligent or not, 1 being an intelligent command and 0 being a frame_based command.
    
-   **cmd_id:** This is the cmd_id given by swarm_analytics this is used to refer back to a command without needing to send all information again.
    
-   **status:** This integer represents the current status, swarm_analitycs will provide a table to lookup each integer and match it with a explanation: for example received, running, wrong parameters etc. this table will be created in conjunction with swarm_ui, swarm_management and swarm_analytics.
    
-   **output_frames:** This list contains all the frames that need to be send to the destinations, in the case of a frame_based command this will only contain one frame at a time. This may vary with intelligent commands.
    

**Functions:**

-   **command:** The constructor of course constructs a instance of the class the given parameters are the basics received from swarm_ui and the cmd_id received from swarm_analytics
    
-   **check_command_type:** This function checks if the command is intelligent or not and sets the intelligent variable. The check is based on the string in the original_command variable since a frame_based command starts with the keyword “frame”
    
-   **check_frame_type:** When the command is a frame_based command this function will extract the type of frame based on the name given in the original command.
    
-   **update_status:** This function updates the status corresponding to the current status.
    
-   **convert_parameters_to_frame:** This function converts the stings in the parameter variable to the correct type for the frame for example int or char.
    
-   **log_status:** This function sends the status to the swarm_analytics.


## Development Log


### Sprint 11
We spent this week on Command UML diagram and wiki updated. Started on research threads in python.


### Sprint 10
We spent this week on our ideas for the packets that we are going to process as swarm management. coding has also started. We have encountered a number of problems in the python build environment. Issues have been created.

### Sprint 9
During this sprint we had discussions with Swarm ui and swarm analytics. created a message diagram. 


### Sprint 5
During this sprint we got peer reviews for the RPA research and processed this. Towards the middle of this sprint we met with Brian and decided this module would go on hold for now.

### Sprint 4
During the second sprint we’ve mostly peer reviewed other documents and done inventory. A small portion of time was spent on setting up the wiki. We also refined the RPA research a bit and set it up to be peer reviewed.

### Sprint 3
This was the first sprint. The module was introduced later because of the separation of the Swarm Controller. The first week of this module consisted of setting up the [board]( https://trello.com/b/fHvCAC8w/swarm-logic) and doing the research regarding [Robot process automation (RPA)]( https://github.com/R2D2-2019/R2D2-2019/wiki/Swarm-Logic:-RPA-Research).