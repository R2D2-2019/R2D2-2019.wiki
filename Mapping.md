<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<br>
<p align="center">Hogeschool Utrecht</p>
<p align="center">R2D2 2019</p>
<p align="center">2018_TCTI-R2D2-17_3_V</p>


***

<p align="center"><b>Mapping Research Document</b></p>

***

<p align="center">
  <b><i>Authors:</i></b><br>
  Youri M<br>
  Olivier<br>
  Jalu<br>
  Bart<br>
  Gregory<br>
  Mark<br>
  <b><i>Proofreader:</i></b><br>
  Huib Aldewereld
</p>

## Responsible Persons
-----
> Youri M<br>
Jalu<br>
Mark<br>
Olivier<br>
Gregory<br>
Bart<br>

## Table of Contents
----
Research subpage(s) mapping:
1. [Map saving](https://github.com/R2D2-2019/R2D2-2019/wiki/Map-saving)

## Description module
-----
This module create a map using incoming data. This map is stored and is easily readable by humans. 2D mapping visualisation handles the visual representation of this map.

## Why is this module relevant?
-----
This module is relevant for robots that need to find there way through areas.

## User story
-----
As a user, I want to be aware of my surroundings so I know where to go.

## Input
-----

* Distance data
* Direction
* Location
* https://trello.com/c/xBOSmvo6/6-what-input-do-we-support4

## Output
-----

* Mapped representation of a space
* https://trello.com/c/TDM8BsuF/4-what-is-the-best-output6

## Definition of Ready
-----

* Input data is known.
* Output data is known.

## Definition of Done
-----

* Accurate representation of a area
* Storing map data
* Operable map for robots

## Research
-----

* What form of output will this module have? Which dimensions will it use?
   https://trello.com/c/TDM8BsuF/4-what-is-the-best-output6
* Which module is responsible for keeping record of the current location of the robot on the map?
   https://trello.com/c/NvbBwCeV/8-which-module-is-responsible-for-keeping-record-of-the-current-location-of-the-robot-on-the-map
* Will we use real-time communication with navigation or will we generate one set route?
   https://trello.com/c/Y6V88TmR/9-will-we-use-real-time-communication-with-navigation-or-will-we-generate-one-set-route
* What input do we support?
https://trello.com/c/xBOSmvo6/6-what-input-do-we-support4
* How do we save the map inside this module?
https://trello.com/c/QS8GwU79/3-how-do-we-save-the-map-inside-this-module7
* Where will this moduel be deployed?
https://trello.com/c/Rin0ivx3

### What is the best place to deploy the 2D mapping module to maintain a good performance?

original .doc file : https://drive.google.com/open?id=16cZD7pOMRSPiOa732exqk1AtgB3gVG_4

#### What are the possible options where the map module can be deployed? ?

This section is limited to only discuss the kind/type of solution, so this doesn’t include the devices. There are 2 types of options we can use. First option is using a server and the second option is using the bot itself.

If we use a server, we must send the data to the server and the server will do the computations. This means we have an extra device besides the bot, because we still have the bot to move around. If we use the bot, we don’t need to send the data from the bot to a server. The bot can directly access and use the data from the sensors. 


#### What are the options for using a server?

There will be unlimited options if we discuss all the possible devices we could use, therefore this section will be restricted to devices that are available on the spot (TI Lab). 

The available devices that can be used as a server are as following; a computer, a Raspberry Pi 3 Model B or an Arduino Due. We will compare its computer power, because we need to maintain a good performance.

Aspect | Arduino Due | Raspberry Pi 3 Model | Computer
--- | --- | --- | ---
**Clockspeed** | 180 MHz | 1.2 GHz | ~2GHz Multicores
**RAM** | 96 KB SRAM | 1GB SDRAM | 4-16 GB 
**Operating Voltage** | 3.3 V | 3.3 V | 16-22 V

#### What is the best server to maintain a good performance??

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

### List of possible libraries we could use

* 2D-Grid-Slam https://github.com/toolbuddy/2D-Grid-SLAM
    > Working <br>
    > Testing
* Maptalks https://github.com/maptalks/maptalks.js
* Robot-Centric Elevation Mapping https://github.com/ANYbotics/elevation_mapping
* Grid_Map https://github.com/anybotics/grid_map
* Octomap https://github.com/OctoMap/octomap
* Slam Toolbox https://github.com/SteveMacenski/slam_toolbox
* rpg_svo https://github.com/uzh-rpg/rpg_svo
* Gmapping https://wiki.ros.org/gmapping
* Hector Mapping https://wiki.ros.org/hector_mapping
* Cartographer https://github.com/googlecartographer/cartographer
    > Working (in Ubuntu VM) <br>
    > Testing


### Libraries
#### BreezySlam
##### How does the library work?
Creating the map
The map is create using the map constructor which initializes a map_t located in coreslam. map_t contains the following data:
```
pixel_t * pixels;
int size_pixels;
double size_meters;
double scale_pixels_per_mm;
```
After initializing the struct it calls core_slam::map_init() which sets all the data of map_t. The size_pixels and size_meters are given to the map_init method and this data is used to allocated the required space to store the maps. size_meters is used to calculate the scale_per_pixel_per_mm using size_pixels.

The pixels are allocated on the heap using safe_malloc. Because we use safe_malloc we need to free the pixels on destruction of the map object. Otherwise there will be memory leak.
The map is stored as a one dimensional array which is not really easy to expand when the map is starting to get to small. You have to increase the size of the array and move the values of the map to other locations because the index will change if the width gets bigger. Width + 10 is the next row in the array if the width gets bigger the last 10 values of every row should be unknown hence this is not case if you don’t move the value to the correct indexes.
 
##### My thoughts about creating the map
Using malloc is a c style way of allocating heap object. I would recommend using new instead because we’re using c++.
New and delete could be a slower but because it is a wrapper around the malloc and free function. New and delete also calls the constructor or deconstructor of the allocated space resulting in a bit more overhead.

Using new and delete results in more type safe code, because the raw memory is turning into actual objects and you can use smart pointers to auto deconstruct the pixels.
I would recommend to use 2D array and if the heap is available vectors to make it easier to expand the maps at run time. You can create these containers on the heap if needed and available.

In this Implementation a pixel represents a given amount of millimeters in the grid. This might not be the most efficient way to store the map. Because unknown areas still costs memory. We might be able to implement this in another way to create smaller maps which are almost completely known and give them some meta data to connect the smaller maps together. We have to research if this is valid solution. Because implementing this might be to difficult and a total waste of time.

##### Destroying the map
The content(pixels) of the map is destroyed using the map_free function this happens in the deconstructor of the Map class. In this function free is called using map→pixels. The map is destroyed by calling delete in the Map class deconstructor. 

My thoughts about destroying the map
Because this libraries does not use smart pointers you have to free the memory yourself. For safety reasons I would recommend using new keyword to create and put it into a smart pointer to auto destruct the object. This reduces the chance of memory leaks.
Updating the map
Updating the map is done using scans and odometry if this option is enabled.
Odometry enabled
This option is enabled using argv[2] and is passed to the code using the makefile. The odometry data is stored in a *.dat file located in the examples folder. The values are passed to Rover::computePoseChange which passes it to WheeledRobot::computePoseChange. Here the data is used to compute the change in position using the known data about the wheels. The PoseChange is calculated and returned. This PoseChange is passed to the algorithms::update method with the PoseChange parameter. The steps which follow are the same as when the odometry is disables. The only difference is that the PoseChange is not zero.
Odometry disabled
Update is called without a PoseChange. The algorithms::update method without the PoseChange parameter is used. In that method there is a dummy PoseChange created with all values set to zero. Using that PoseChange the update with the PoseChange parameter is called. The steps which follow are the same as when the odometry is enabled. The only difference is that the PoseChange is zero.
I will give a brief description what happens next. Otherwise this will get really technical very quickly. The PoseChange of the algorithm class is updated, The map and pointcloud are updated using the given scan. The most important step is coreslam::map_update here the pixels are updated using map_lazer_ray.

My thoughts about updating the map
Updating the map is very readable although there is not much documented. I would like more documentation to make it easier to understand what is happening. The code seems like it’s written by an C programmer. Unnecessary use of this→, very pointer heavy programming instead of references, etc..

The implementation seems pretty good, but the way it is written is hard to understand when not familiar with the code. Parameter names like x1, y2, xp could be anything and heavy use of abbreviations. This obviously doesn’t match the way we want to design our code in the project.
Testing the efficiency
Code used to test in the update loop:
```
auto start = std::chrono::high_resolution_clock::now();
slam->update(lidar);
auto end = std::chrono::high_resolution_clock::now();
	auto elapsed = end - start;
cumulative += elapsed.count();
```
Code used to output the average outside the update loop:
```
std::cout << "\nAverage: " << cumulative / nscans << "\n";
```

Average: 12552832
~ 12 milliseconds

##### Should we use this library?
* The library is not well documented.
* The code is C like instead of c++. Some code isn’t type safe and minimal use of smart pointer or other memory management commonly used in modern c++.
I would recommend not using the library like it is now. We can use this library to implement our own version, but the way this is programmed is hard to maintain in the long run.


### Writing the library ourselves?
Original .doc file: 
https://docs.google.com/document/d/11-C_Oo0dINKAQr-dFJl7cYksmcmM-oQtC15KxfClw_Q/edit?usp=sharing

If we write the library ourselves we can make it precisely as we want. We will have complete control of the development and the updates. There won�t be any unforeseen patches that may break anything. 

However, if we make the library ourselves it will cost a lot of development time and the library will probably have a lot of first use issues that we may only find by using it. However we can not always afford any mistakes while it is in use.

If we use another library that has a good reputation and exists for some time now, the change of it still having a lot of bugs is small. But if we where to find any bugs in that library we would have to wait until the developer of that library fixes it, if this is our own library we can just fix it as fast as we need it to be fixed.

A lot of these issues can be fixed by making our own library from an existing library. We choose a good open course library and modify it to our needs and no longer update it from the original source. This may bring along some legal matters that have to be looked at depending on the license of the library we would use for this.

### Conclusion
It depends on the library options. If we can find a library that meets our requirements and has a license that we can work with, using an external library would be the way to go. 

But if that is not the case it would be better to make our own.

## Attachments

## Sources

OpenLogic Boulder, CO. (2013, December 10). What's keeping you from using open source software? Retrieved March 21, 2019, from https://opensource.com/business/13/12/using-open-source-software

Frequently Answered Questions | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/faq 
Licenses & Standards | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/licenses 

Dicanio, G. (2016, July 15). How to measure execution time intervals in C++. Retrieved March 15, 2019, from https://www.pluralsight.com/blog/software-development/how-to-measure-execution-time-intervals-in-c-- <br>
[Chrono high resolution clock](#Chrono)

Measuring execution time in UNIX? [Forum post]. (2007, August 8). Retrieved March 15, 2019, from https://arstechnica.com/civis/viewtopic.php?t=69995 <br>
[Unix measure code execution time](#Unix)

Using <sys/time.h> [Forum post]. (2017, May 15). Retrieved March 15, 2019, from https://ubuntuforums.org/showthread.php?t=444246 <br>
[Unix measure code execution time](#Unix)

Why are new()/delete() slower than malloc()/free()? [Forum post]. (2010, February 1). Retrieved May 16, 2019, from https://stackoverflow.com/questions/2570552/why-are-new-delete-slower-than-malloc-free <br>
[Creating the map memory usage](#My-thoughts-about-creating-the-map)