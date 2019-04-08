## Responsible Person(s)
> Jalu<br>

## What is the best deploying platform for the 2D mapping module to maintain a fast performance for the swarm robots?

original .doc file : https://drive.google.com/open?id=16cZD7pOMRSPiOa732exqk1AtgB3gVG_4

The following research contains the possible options of deploying platforms for the 2D mapping module. Its listing several type of platforms which its advantages and disadvantages. At the end of this page is the advice for the product owner.

## Table of Contents

1. [What are the possible options where the map module can be deployed?](#What-are-the-possible-options-where-the-map-module-can-be-deployed)
2. [What are the options for using a server?](#What-are-the-options-for-using-a-server)
3. [What is the best server to maintain a good performance?](#What-is-the-best-server-to-maintain-a-good-performance)
4. [Is it possible to use a server and receive several input sources to build one map in real-time?](#Is-it-possible-to-use-a-server-and-receive-several-input-sources-to-build-one-map-in-real-time)
5. [Do we compute on the bot, server or both?](#Do-we-compute-on-the-bot,-server-or-both)
6. [Advice](#Advice)
## Research Sub-Questions

#### What are the possible options where the map module can be deployed?

This section is limited to only discuss the kind/type of solution, so this doesn’t include the devices. There are 2 types of options we can use. First option is using a server and the second option is using the bot itself.

If we use a server, we must send the data to the server and the server will do the computations. This means we have an extra device besides the bot, because we still have the bot to move around. If we use the bot, we don’t need to send the data from the bot to a server. The bot can directly access and use the data from the sensors. 


#### What are the options for using a server?
------
There will be unlimited options if we discuss all the possible devices we could use, therefore this section will be restricted to devices that are available on the spot (TI Lab). 

The available devices that can be used as a server are as following; a computer, a Raspberry Pi 3 Model B or an Arduino Due. We will compare its computer power, because we need to maintain a good performance.

Aspect | Arduino Due | Raspberry Pi 3 Model | Computer
--- | --- | --- | ---
**Clockspeed** | 180 MHz | 1.2 GHz | ~2GHz Multicores
**RAM** | 96 KB SRAM | 1GB SDRAM | 4-16 GB 
**Operating Voltage** | 3.3 V | 3.3 V | 16-22 V

#### What is the best server to maintain a good performance?

Looking at the discussion earlier, it is clear that the computer has the best computional power. Although these are only the available platforms rightnow, we can asume that computer is the best option. 

#### What are the options for using the bot?

Again, there will be unlimited options if we discuss all the possible devices we could use, therefore this section will be restricted to devices that are available on the spot (TI Lab). However, the bot that will be used is the scope of this project is beyond our decision. This is because another team is doing the moving platform module. 


#### Is it possible to use a server and receive several input sources to build one map in real-time?

It is possible to use more input sources (multiply inputs). However, it is not possible to generate the map in real time, except one condition, if all moving platforms start form the same position. The reason for this is because moving platforms don’t know their starting location and orientation. Moving platforms use a technique called Odometry. 

“Odometry is the use of data from moving sensors to estimate change in position over time. Odometry is used by some robots, whether they be legged or wheeled, to estimate (not determine) their position relative to a starting location. This method is sensitive to errors due to the integration of velocity measurements over time to give position estimates. Rapid and accurate data collection, equipment calibration, and processing are required in most cases for odometry to be used effectively.” (Mader, 2011, p. 13)

Therefor if multiple moving platforms move from the same location/position (without needing to know its actual position) it is possible to make the map in Realtime. All the robots start from point 0,0. 
But sometimes is this option not fast enough or not efficient enough. Another method of doing it is with multiple pairs of moving platforms. In this method it is not possible to generate the map in real-time. Multiple moving platforms starting from different locations are estimated to bump into each other later, when this happens, they can calculate each other relative positions (assuming the moving platforms can recognize each other). Then the data the multiple moving platforms can be fused to generate one map. 

Another solution is that the bots know their own position from beginning. If another module (location detection) can give mapping module accurate location of each bot then its possible to do real-time mapping even without all the bots starting from the same location.

So, **it is theoretically possible in real-time** if all bots start from the same location or from different location but given accurate location from location detection module. Also this feature will need a good communication support.


#### Do we compute on the bot, server or both?

After answering some sub other questions, now we can answer this question, where should we do the computation? We will compare the advantages and disadvantages of both the server and the bot.

|               | Server                                                                        | Bot                                                   |
|---------------|-------------------------------------------------------------------------------|-------------------------------------------------------|
| Advantages    | Faster Communication                                                          | Direct data acces                                     |
|               | Possible to use more bot simultaneously                                       |                                                       |
|               | Navigation module also uses server (direct access from mapping to navigation) |                                                       |
| Disadvantages | Need to send the data from bot to server (need good communication module)     | Slower computation                                    |
|               |                                                                               | No possibility to use more than 1 bot  simultaneously |


Viewing the points above, computing at the server has more benefits than computing on the bot. Beside that, the map will be used by the Navigation Module which also runs on the server side, which is a big consideration the also do the mapping on server.

#### Do we save the map on the bot?

The bot has the space to save the map on it, but if we save the map on the bot there will be several disadvantages. First, the map will have a certain size limit, regarding small saving capacity on the bot. Second, we need to send the data to the server anyway for other modules. Therefor we can better save it on the server, if we save it on the bot as well, there will be two places for saving the map that we probably have to sync. It also doesn’t have any good point of having. Third and last, this is only an option if we only want to use one bot for one area, this limits the system to be using multiple bots for 1 area. We also decided that we will probably be using a server to compute the map. So, **we don’t recommend save the map on the bot.**

#### Advice

Looking at all the advantages and disadvantages of deploying the map module on a server or on the bot itself. We would like to recommend deploying the map module on a server, this includes computing the map and saving it as well. The server we would like to recomend is a computer/PC
