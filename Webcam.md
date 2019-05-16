
# Table of Contents
1. [Description module](#description-module)
2. [User story](#user-story)
3. [Input](#input)
4. [Output](#output)
5. [Why is this module relevant?](#why-is-this-module-relevant)
6. [Definition of Ready](#definition-of-ready)
7. [Definition of Done](#definition-of-done)
8. [Development Log](#development-log) 

## 1. Description module

The Webcam module consists out of two main parts

-  Camera 
Pretty straightforward, you want to be able to use the camera to capture light and convert it to a images or video.

- Network implementation
A big part of the usage of the camera is to allow the operator to see what is happening around the robot and make decisions based on it.

## 2. User story

As a robot operator I want to be able to record video or images in order to assist my decision making.

## 3. Input
Light

## 4. Output
All of the output is returned as a path (local or external)
- Image Format, when a single image has been taken
- URL, when stored elsewhere and only a link
- Video Format, when a video has been recorded

## 5. Why is this module relevant?
Being able to see is a requisite for usage in the field when it comes to 
- Operator involvement, the operator can only get so much information from other sensors before it becomes too abstract for the operator.
- Object recognition

## 6. Definition of Ready
- Assigned to a team

## 7. Definition of Done
- Approval from the executive board based on the presented usage (does it do what it should?)
- Tested by developers
- Peer Reviewed
- Merge approval by leads

## 8. Development Log
### Sprint / Week 15
* Started with testing the camera
  * Wrote [test script](https://github.com/R2D2-2019/rgb_camera/commit/c175fbd5d0ba25d7c9e15b5dfcaff447634d94dc)
  * Ran first test

### Sprint / Week 14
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

 