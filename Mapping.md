## Description module
-----

This module create a map using incoming data. This map is stored and is easily readable by humans. 2D mapping visualisation handles the visual representation of this map.

## User story
-----

As a user, I want to be aware of my surroundings so I know where to go.

## Responsible Persons

> Youri M,
Jalu,
Mark,
Olivier,
Gregory,
Bart,
Huib Aldewereld (Provided vital input for the document)

## Input
-----

* Distance data
* Direction
* https://trello.com/c/xBOSmvo6/6-what-input-do-we-support4

## Output
-----

* Mapped representation of a space
* https://trello.com/c/TDM8BsuF/4-what-is-the-best-output6

## Why is this module relevant?
-----

This module is relevant for robots that need to find there way through areas.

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

### How do we save the map inside this module?

original .doc file: https://docs.google.com/document/d/13AGG8FmTJ0Luw_m7Jf484FBKUMH4slGhUZiaVNmHt88/edit?usp=sharing

#### Is mapping also going to store environment data?

At first the only map data that is stored will be the state of each cell in the 2d grid. The cell can be occupied, unoccupied or unknown. Later this might be expanded with extra information types, like where other robots are in case of a server map that will be shared with multiple robots or maybe the route from point A to B from the navigation module could be stored in this map.

#### What data types store the data most efficiently internally?

The data in each cell of the grid can be stored as integer or enum. Where integers are useful for compression which we’ll look at in the next section. When using integers for map data we’ll have in the basic map three types that can be stored like: 1 for a occupied cell, 0 for a unoccupied cell and 2 for a unknown cell. Furthermore this can be stored in a array or a vector depending on the type of map that is required.

#### What format yield information most efficiently?
A method to store the data as efficient as possible is compression. When compressing the data the 2d grid will be smaller and less memory heavy. In the following section two methods of compression will be explained. Both the SM & VLB method will be used for arrays [1].

##### The Supreme Minimum (SM)

In the SM method allocating memory will be normal,  only the data will be stored in chunks of 64-bits[1]. So multiple integers (data of cells in the grid) can be stored in a chunk of 64-bits. The size of each integer depends on the size of the maximum integer, according to this method an integer will take 10 bits at most [1]. In the mapping module only a few integers are required foreach state of a grid cell. This amount will start with only three options and will probably need no more than 10 options so we only need chunks of 4 bits long foreach cell. The maximum number will be 1111(15). A string of 64 bits can than hold a total of 16 numbers of 4 bits what can represent 16 cells. This string can then be stored in one cell. 

In the example below we take a 4 x 4 grid, where A the normal grid is and AA the compressed grid. In this example we are using 4 bits foreach number so the largest number is 15.

![.](https://github.com/MarkGasse/image/blob/master/1.PNG) 

![.](https://github.com/MarkGasse/image/blob/master/compressed.png)

##### Variable Length Blocks (VLB)

In the previous method smaller numbers won’t use all bits that are available for a number. The VLB method only uses the needed space and won’t waste a bit, which gives an opportunity to store more integers depending on the previous integers [1]. This brings the problem that the sizes of each integer can variable so some bits need to be used to store the length of each integer. So assuming the max integer will be 10 bits long, we need a max of 4 bits to store the length of a integer [1]. This way the bits required to store the same data in a array as the SM method  can be larger or smaller, this depends however on the size difference of each number.

In the example below we take a 4 x 4 grid, where B the normal grid is and BB the compressed grid. In this example where using  a maximum of 4 bits foreach number so the largest number is 15 and the bit size required for giving the length of each number is 3 bits long.

![.](https://github.com/MarkGasse/image/blob/master/2.PNG) 

The strings are read from right to left. First the length of the integer will be given and after that the integer is given.

![.](https://github.com/MarkGasse/image/blob/master/3.PNG) 

##### Compressing efficiency

The efficiency of compressing the 2d grid data depends on the what for data is stored. This can be calculated with the following formula:

e=(bits allocated-bit used)/(bits allocated)
*Bits allocated* is the total bits required for storage of data and *bit used* is the total bits required after storage. The efficiency in this formula is *e*, where the number 1 is most efficient and 0 is least efficient [1].

With the SM method the efficiency only depends on the max bit size, while the VLB method efficiency depends on the size of each integer.

SM formula [1]:

e=(64 ×rc-maxS ×rc)/64


The size of the grid/matrix (row x column) is *rc* and the size of the largest number is *maxS*.

VLB formula [1]:

e=(64 × rc - ∑_(i=1)^g▒〖(b_i+k)× f_i 〗  )/(64 x rc)
	
##### Conclusion compression

For mapping is the SM method the most efficient compression, because mapping does not require a wide range of numbers. Since where only using small numbers, (roughly the same bit length) the benefits of the VLB method are inapplicable. This is proofed when we fill in an example in the formulas of the two methods.

If we take a grid of 100 x 100 and the max integer length is 4 bits. The efficiency with the SM method:  
(64 ×10000-4 ×10000)/(64 ×10000)=0,9375 


The compression will make the 2d grid considerable smaller and each number will be 2, 3 or 4 bits long depending on the required data for the mapping module.

#### How will the map data be as accurate as possible?

When creating map you are almost certain to get some noise from incoming data like sensors and current location. While making the map these errors become greater and the map becomes less accurate. To prevent as much noise as possible we’ll need to use a filter. In the table we will have a small summary of some filters [2][3][4][5][6]. 

| - | Kalman | EM | Occupancy grids |
| --- | --- | --- | --- |
| **representation** | Landmark location | obstacles mark| Occupancy grids |
| **uncertainty** | Posterior poses and map | Most likely map | Posterior map |
| **Sensor noise** | Gaussian |	any| any |
| **Map cycles** | yes| yes | - |

##### Future research
	* Research vector compression 
	* Map saving multiple robots
	* In depth noise filter research

### Where will mapping module be deployed?

original .doc file : https://drive.google.com/open?id=16cZD7pOMRSPiOa732exqk1AtgB3gVG_4

#### If we choose server, what will be used as a server?

Looking at the available sources and purpose, a laptop/computer is good enough. It can also easily be carried to any location. 

#### What is the 'bot' used for mapping the location?

Again, looking at the available sources and purpose of this module, the bot will be an Arduino Due. 

#### How much compute power does the server has?

We will be using a computer/laptop as the server. Therefore, the faster the computer is the better. The minimal we would like to recommend is a 2 GHz (gigahertz) processor and 8 GB (Gigabyte) of RAM.

#### How much compute power does the bot has?

table template
| - | Kalman | EM | Occupancy grids |
| --- | --- | --- | --- |
| **representation** | Landmark location | obstacles mark| Occupancy grids |
| **uncertainty** | Posterior poses and map | Most likely map | Posterior map |
| **Sensor noise** | Gaussian |	any| any |
| **Map cycles** | yes| yes | - |

#### If we use sever, is it possible to get more input sources for one map in real-time?

Yes, it is possible to use more input sources (multiply inputs). However, it is not possible to generate the map in real time, except if all moving platforms start form the same position. The reason for this is because moving platforms don’t know their starting location and orientation. Moving platforms use a technique called Odometry. 
“Odometry is the use of data from moving sensors to estimate change in position over time. Odometry is used by some robots, whether they be legged or wheeled, to estimate (not determine) their position relative to a starting location. This method is sensitive to errors due to the integration of velocity measurements over time to give position estimates. Rapid and accurate data collection, equipment calibration, and processing are required in most cases for odometry to be used effectively.” 
Therefor if multiple moving platforms move from the same location/position it is possible to make the map in Realtime.
But sometimes is this option not fast enough or not efficient enough. Another method of doing it is with multiple pairs of moving platforms. In this method it is not possible to generate the map in real-time. Multiple moving platforms starting from different locations are estimated to bump into each other later, when this happens, they can calculate each other relative positions (assuming the moving platforms can recognize each other). Then the data the multiple moving platforms can be fused to generate one map. 
So, it is theoretically possible in real-time if all bots start from the same location.

#### Do we compute on the bot, server or both?

#####Server
Fast (+)
Possible to use multiple bots (+)
The output from the bot needs to be transferred first (-)
#####Bot
The data can be used directly (+)
Slow (-)
Only one bot at a time (-)

Viewing the points above, computing at the server has more benefits than computing on the bot. Beside that, the map will be used by the Navigation Module which also runs on the server side. So, we will run this module on the server.

#### Do we save the map on the bot?

The bot has the space to save the map on it, but if we save the map on the bot there will be several disadvantages. First, the map will have a certain size limit. Second, we need to send the data to the server anyway for other modules, so if we save it on the bot as well it will be double. Third and last, this is only an option if we only want to use one bot for 1 area, this limits the system to be using multiple bots for 1 area. We also decided that we will be using a server to compute the map. So, we don’t save the map on the bot. 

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

### How to measure library code execution time?
#### C++
##### Chrono
std::chrono::high_resolution_clock::now(); can be used to get a value representing the current time. If you do this before and after the executed code you can subtract the end from the start like this.

```
#include <chrono>
int main() {
	auto start = std::chrono::high_resolution_clock::now();
	// execute the code you want to time.
	auto end = std::chrono::high_resolution_clock::now();
	auto elapsed = end - start;
}
```

elapsed.count(); could be used to return the amount of seconds the execution lasted. This is very useful when comparing different results.

https://en.cppreference.com/w/cpp/chrono

##### Ctime
```
#include<ctime> 
int main() {
	auto start_s = clock();
	//the code you wish to time goes here
	auto stop_s = clock();
	auto elapsed = (stop_s - start_s) / double(CLOCKS_PER_SEC) * 1000;
}
```

##### Windows time stamps
Using the windows API you could measure the executing time. Because our project runs on multiple platforms I would not recommend using this method. For the curious readers I will explain how this works. First you need to include the Windows header, note that this is platform specific. This code won’t run on for instance Linux platforms because of this header. After including the header you can use PerformanceCounter(); to get a high resolution timestamp.

```
#include <Windows.h>
BOOL WINAPI QueryPerformanceCounter(
	_Out_ LARGE_INTEGER *lpPerformanceCount
);

inline long long PerformanceCounter() noexcept {
	LARGE_INTEGER li;
	::QueryPerformanceCounter(&li);
	return li.QuadPart;
}

int main() {
	auto start = PerformanceCounter();
	// execute the code you want to time.
	auto end = PerformanceCounter();
	auto elapsed = end - start;
}
```
https://github.com/GiovanniDicanio/StopwatchWin32

In this case the elapsed time is in amount of ticks. To get the elapsed 

```
BOOL WINAPI QueryPerformanceFrequency(
	_Out_ LARGE_INTEGER *lpFrequency
);

inline long long PerformanceFrequency() noexcept {
	LARGE_INTEGER li;
	::QueryPerformanceFrequency(&li);
	return li.QuadPart;
}

auto frequency = PerformanceFrequency();
double elapsedMilliseconds = ((end - start) * 1000.0) / frequency;
```
https://github.com/GiovanniDicanio/StopwatchWin32

##### Unix
Just like the windows specific implementation this could method is only usable on one platform, but this time the platform is Unix systems. Gettimeofday receives a pointer to a timeval struct. This struct is filled in the function and can be used to calculate the difference in time after execution shown in de code below. The elapsed time is in milliseconds.

```
#include <sys/time.h>

struct timeval start, end;
int main() {

	gettimeofday(&start, NULL);
	// execute the code you want to time.
	gettimeofday(&end, NULL);
	auto elapsed = ((end.tv_sec - start.tv_sec) * 1000)
	+ (end.tv_usec / 1000 - start.tv_usec / 1000);
}
```
http://man7.org/linux/man-pages/man2/gettimeofday.2.html

##### Embedded microcontrollers
On embedded platforms there is a common practice to use GPIO pins to measure the time and hook this pin up to a oscilloscope. 

##### Advice
I would advice writing a wrapper around the chrono time code. Chrono is one of the most used methods to measure the execution time and is cross platform. Because you write a wrapper you can implement different time measurement methods within this wrapper when a certain platform is not supported like some micro controllers. For further information about chrono: https://en.cppreference.com/w/cpp/chrono 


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

## Definition of Ready
-----

* Input data is known.
* Output data is known.

## Definition of Done
-----

* Accurate representation of a area
* Storing map data
* Operable map for robots

## Attachments

## Sources

[1] Crysttian A. Paixão (2015, 23 February). Matrix compression methods. retrieved op 22 March 2019, from https://peerj.com/preprints/849/

[2] Thrun, S.(2002, February). Robot Mapping: A Survey. retrieved op 24 March 2019, van https://pdfs.semanticscholar.org/cbe0/46f24f31aace8b61b36e41392a93225029e0.pdf

[3] Gamini Dissanayake, M.W.M. , Newman, P., Clark, S., Durrant-Whyte, Hugh F., & Csorba, M.(2001, June). A Solution to the Simultaneous Localization and Map Building (SLAM) Problem. retrieved op 24 March 2019, from https://roboticsclub.org/redmine/projects/colony/repository/revisions/1635/raw/branches/scout/SLAM/IEEEXplore.pdf 

[4] A. Wan, E.(2000, February). The Unscented Kalman Filter For Nonlinear Estimation. retrieved op 24 March 2019, from https://www.researchgate.net/publication/3873439_The_Unscented_Kalman_Filter_for_Nonlinear_Estimation

[5] Thrun, S.(2003, September). Learning Occupancy Grid Maps with Forward Sensor Models. retrieved op 24 March 2019, from https://roboticsclub.org/redmine/projects/colonyscout/repository/revisions/master/raw/docs/Research/nps424A.pdf 

[6] Welch, G., & Bishop, G.(1995). An introduction to het Kalman Filter. retrieved op 24 March 2019, from http://byron.soe.ucsc.edu/projects/SeaSlug/Documents/Publications/Kalman%20Filtering/An%20Introduction%20to%20the%20Kalman%20Fiter2.pdf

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