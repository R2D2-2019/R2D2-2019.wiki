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

OpenLogic Boulder, CO. (2013, December 10). What's keeping you from using open source software? Retrieved March 21, 2019, from https://opensource.com/business/13/12/using-open-source-software

Frequently Answered Questions | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/faq 
Licenses & Standards | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/licenses 

Dicanio, G. (2016, July 15). How to measure execution time intervals in C++. Retrieved March 15, 2019, from https://www.pluralsight.com/blog/software-development/how-to-measure-execution-time-intervals-in-c-- <br>
[Chrono high resolution clock](#Chrono)

Measuring execution time in UNIX? [Forum post]. (2007, August 8). Retrieved March 15, 2019, from https://arstechnica.com/civis/viewtopic.php?t=69995 <br>
[Unix measure code execution time](#Unix)

Using <sys/time.h> [Forum post]. (2017, May 15). Retrieved March 15, 2019, from https://ubuntuforums.org/showthread.php?t=444246 <br>
[Unix measure code execution time](#Unix)

