# Webcam

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description
As a robot operator I want to be able to record video or images in order to assist my decision making.

The Webcam module consists out of two main parts:

-  Camera 
Pretty straightforward, you want to be able to use the camera to capture light and convert it to a images or video.

- Network implementation
A big part of the usage of the camera is to allow the operator to see what is happening around the robot and make decisions based on it.

## 2. Interface description

#### Input
Light
#### Output
All of the output is returned as a path (local or external)
- Image Format, when a single image has been taken
- URL, when stored elsewhere and only a link
- Video Format, when a video has been recorded


## 3. Research
No research has been done for this module as it is not needed yet.


## 4. UML diagrams
![Webcam](https://i.imgur.com/4jdZPSX.png)


## 5. Unit tests



## 6. Development Log
### Sprint 10
* Started with testing the camera
  * Wrote [test script](https://github.com/R2D2-2019/rgb_camera/commit/c175fbd5d0ba25d7c9e15b5dfcaff447634d94dc)
  * Ran first test

### Sprint 9
* Begin writing the base (abstract) class for RGB camera

### Sprint 6
We wanted to start development on the camera, however we needed to create the interface in collaboration with the other vision teams. Given the fact that we are supposed to switch modules in sprint 7 and we were not allowed to start up new modules, we did not get a chance to do so. During this sprint we have only managed to clean the trello board, create the wiki page and made the minutes for the requirements meeting. 


### Sprint 5
We've received the module, in cooperation with Sjoerd (Scrum master Team #5). On the 15th of April (2019) we had our requirements analysis with the PO. The following requirements have been decided:

- [Raspberry Pi Camera](https://www.raspberrypi.org/documentation/usage/camera/) will be our camera of choice (initially)
- 720p/60fps (resolution / frame rate) for recording
- A single interface for all the modules (in collaboration with the other vision modules)
- Should have the option of a live-stream.
- Basic functionality should be implemented in 3 sprints.
- Usage of PiCamera or OpenCV is allowed.
- The Raspberry Pi will be used not the Arduino (for now).
