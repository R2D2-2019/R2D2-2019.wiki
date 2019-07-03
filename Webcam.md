
# Webcam

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Good to know |
| 3 |Interface description  |
| 4 |Research  |
| 5 |Getting Started |
| 6 |UML Diagrams |
| 7 |Unit tests |
| 8 |Development log |

## 1. Description
As a robot operator I want to be able to record video or images in order to assist my decision making.

The Webcam module consists out of two main parts:

-  Camera 
Pretty straightforward, you want to be able to use the camera to capture light and convert it to a images or video.

- Network implementation
A big part of the usage of the camera is to allow the operator to see what is happening around the robot and make decisions based on it.


## 2. Good to know 
When a new edge case has been introduced it's imperative one understands how the camera works. I won’t be getting into the detailed ins-n-outs of how it works however I do feel obligated to highlight two misconceptions:

#### “The camera gets all the light on the sensor at a single moment”
It simply doesn’t. The 'problem' is in the [shutter](https://en.wikipedia.org/wiki/Shutter_(photography)). 

As a point of reference, see it as a pointer to an index of 2d Array. Here’s a simple code example:
```python
sensor_data = [[0,0,0,0], [0,0,0,0], [0,0,0,0]]
shutter_row = sensor_data[0]
```
Most readers might already see an issue happening when the sensor_data is mutated (i.e. it’s currently changing). Imagine I wish to loop through all values and getting the following situation:
```python
sensor_data = [[0,0,0,0], [0,0,0,0], [0,0,0,0]]
shutter_row = sensor_data[0]
sensor_data = [[0,0,0,0], [1,0,0,0], [0,0,0,0]]
shutter_row = sensor_data[1]
```

You will end up with an image that is not what you expected, because the light on the sensor has changed. This can become a big issue when there are two objects who are moving at a different pace. [Take a helicopter, when you are filming a helicopter and are only focused on the cabin the rotors will look very odd.](https://www.youtube.com/watch?v=jQDjJRYmeWg ) This is because the image data is already manipulated when the shutter has reached it. 

A solution to this problem is using a so called “Global shutter”, as the name implies it does what you originally might have expected. The downside is these are usually more expensive and are not available in Raspberry PI camera format. If the image is not what you expect it to be and there is motion in play, safe bet this issue has a lot to do with it. Increasing the FPS is a possible solution or even an entirely different camera.

#### Idle state
The camera is never “idle”. 

You are not requesting data, that is something entirely different. What does this mean? 
It means that the camera is still processing data in the background! Auto-exposures, contrast ratios, white balance, and a host of other processes are still running in the background. 

What does this mean for the end user? It means that when you ask the camera for a frame, you are asking the current values regardless if the camera intended to use it for background processes. The odds are small that you will experience this, but there is the possibility the image looks blurry and odd, because the camera did not have any time to fix the image.

For more information I recommend reading the [official documentation]( https://picamera.readthedocs.io) of the library


## 3. Interface description

#### Input
- Image sensor data
#### Output
What we have:
  - .h264 video output
There have been attempts to use .mp4. While this is possible, .h264 is a codec while .mp4 is a file container. Keep in mind that .h264 is too heavy for processing on the Raspberry Pi so if you wish to play it back copying files to a PC is preferable. The codec .h264 has been chosen, because it is the default from the library, [avidly used for video recording](https://en.wikipedia.org/wiki/H.264/MPEG-4_AVC) and easily usable 
  - .JPEG picture output
JPEG is a lossy image file format that is often used by digital cameras and other image capture devices. Once again the library has native support for it. The use of JPEG as main image output also goes hand in hand with the streaming output mentioned underneath. 

  - .MJPEG streaming output
Used in the streaming capability. MJPEG stands for Motion JPEG and is as you might expect a sequence of JPEG images. The reason this mode has been used is because MJPEG is easy to implement. The downside of MJPEG is the lack of audio, however we didn't have that at the time. 


## 4. Research
We researched the workings of the Pi Camera by studying the following source:
  - [python library documentation](https://picamera.readthedocs.io/en/release-1.13/)
  - [Pi camera documentation](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera)
  - [GPAC multimedia](https://gpac.wp.imt.fr/)


## 5. UML diagrams
> Higher resolution image can be found on the Drive folder.

[![Camera-Class-Diagram.jpg](https://i.postimg.cc/Y9S7rd1n/Camera-Class-Diagram.jpg)](https://postimg.cc/CZ9XJHrk)

## Class diagram explanation
### CameraHandler
The CameraHandler has the duty of handling the camera communication with the can bus, which entails the following:
-	Registering the present cameras.
-	Redirecting commands to the corresponding camera.
-	Managing the status of cameras.
-	Communicating outbound messages.

Currently we are only using the PiCam class for cameras, however keep in mind this has been designed to be usable without those cameras too.

As is the standard with all the python build modules there will be a process function where the actual frame types will be delivered, an init function which will initialize all the local variables and a stop command to stop module. For now, all these functions are not implemented yet. Time constraints have limited progress in this.

### PiCam
The PiCam implementation takes care of the basic functionality of the picamera. The basic functionality is (as one might expect) everything that isn’t camera specific. This means setting the blocked modes that are not supported, initializing the possible camera resolutions and calling some initializer functions. The reason that this class doesn’t contain specific logic or calculations with settings is because these depend on the specific picamera revision and taken care of in the child classes.

### PiCamV1_3
Is the first implementation that features the camera specific modes that include ranges to limit settings based on the scope of the camera. For instance, the brightness and ISO need specific calculations to stay uniform and the contrast has its own condition too. The PiCamV1_3 has its own recording resolutions that are taken care of in the class. Essentially everything for the revision 1.3 that is required for the webcam that is specific to revision 1.3 is ported here.

### PiCamV2_1
While the picamera revision 2.1 doesn’t contain that many unique features, there are some. Mainly how the ISO values are calculated, and the available recording resolutions. Therefore, these are the only functions that implemented. Keep in mind that revision 2.1 is very similar to 1.3, however a different revision (for example 2.2) could contain a lot of different logic. PicamV2_1 inherits from V1_3 not from the PiCam. 


### Important notice regarding the PiCam implementation classes
I have not had the time to implement _ALL_ of the features. The reason for this is:
- There are simply way too many features, some which are too complicated for me to understand (for example: lens refraction corrections).
- Time constraints, I simply did not have the time for it.

Due to this approach I've implemented a way to call native functions of the picamera class, however and pay attention, **know what you're doing.** You can actually break the camera with improper use and they aren't cheap.


### VideoResolution
The VideoResolution class is used to register a video resolution for a camera (for example 1920x1080). The class will be instantiated by a PiCam instance to validate if a resolution is a video resolution. Multiple of these will be instantiated for let’s say the PiCamV1.3 and the validate function call is set to check if the camera can record. More of a utility class than anything. 

### BasePiCameraConfiguration
The base implementation that stores a specific camera ‘profile’. The child classes are the implementations which means you have access to the following:
-	Low light camera mode, the LowLightCameraConfiguration class.
-	Default camera mode (that the PiCamera would ordinarily instantiate) , the DefaultConfiguration class.
-	Custom camera mode, which can be set to whatever you wish to and is validated upon entry, the CustomPiCameraConfiguration class.

### PiCameraConfigurator
The PiCameraConfigurator is a manger for the different camera configurations and has the functionality of applications. A camera profile can be applied via the constructor using a value of an implementation index and a key of ‘configuration’.
Keep in mind that a PiCameraConfiguration IS NOT a requirement. The reason it would be wise to implement one is because it is common not to switch camera modes and just desire basic imagery.



## 6. Getting Started
Setting up the Raspberry Pi camera isn't that difficult. There's two parts, the hardware (easiest) and software (takes longer).

In order to get started you will need the following:
[![Requirements](https://i.postimg.cc/Qxr0ZBkP/required.jpg)](https://postimg.cc/LhNzz8WB)

- A PiCamera (using the 1.3 revision).
- A Raspberry Pi 3 (using the B+ variant)
> It should be possible to use a Raspberry Pi Zero, However you will need a [smaller ribbon cable](https://www.kiwi-electronics.nl/image/cache/data/products/raspberry-pi/zero/KW-1794-1-684x456.jpg) and I don't know if the [python build](https://github.com/R2D2-2019/r2d2-python-build/) works on it. 
- Power cable (basic Micro-USB cable) to power the Raspberry Pi.
- SD-card with Raspbian-like OS (the one supplied by the HU should suffice)
> Depending on how you connect to your Raspberry Pi, you might need a Ethernet Cable.


### Hardware
1. Find the camera port, on the Pi 3 B+ it is between the 3.5mm Jack and the HDMI port.
[![photo-2019-06-25-12-12-41-LI.jpg](https://i.postimg.cc/qBQXSmqt/photo-2019-06-25-12-12-41-LI.jpg)](https://postimg.cc/YjGWmz1k)
1. Open the camera release.
[![opened](https://i.postimg.cc/5NhHRvBY/open.jpg)](https://postimg.cc/6yh5781t)
2. Insert the ribbon cable as shown on the images.
> I've memorized the line 'grey to grey', meaning the side where you see the pins will be facing the grey HDMI port.


[![Open Front](https://i.postimg.cc/j5zjJkwR/in-open.jpg)](https://postimg.cc/S2x4BdfP)
[![Back](https://i.postimg.cc/s2znPM17/backjpg.jpg)](https://postimg.cc/tsrtpC34)
3. Press the Camera release downwards until both of the black corners are aligned with the white center.
[![Closed](https://i.postimg.cc/KzkJxBWX/in-closed.jpg)](https://postimg.cc/Kkbn5kFQ)

### Software
> Before doing any of the tasks, boot op the Pi and go the desktop.
1. On the home menu go to **Preferences** and select the option **Raspberry Pi Configuration**
[![pi-menu.jpg](https://i.postimg.cc/BbSqyTN3/pi-menu.jpg)](https://postimg.cc/jw10nJG3)
[![Screenshot-33.jpg](https://i.postimg.cc/0NG1s6zy/Screenshot-33.jpg)](https://postimg.cc/XZvzKYKR)
2. You will now with a Pi configuration modal. On this modal, Find Camera and set it to **enabled**.
> If it is already enabled, someone already did it so you can stop here.

[![Screenshot-34,.jpg](https://i.postimg.cc/hP20N2Cy/Screenshot-34.jpg)](https://postimg.cc/cr8YnBGw)
3. Reboot the Pi and you are done.

## 7. Work-state Test
This is a basic test to validate if everything is in order and working accordingly.
I did not have the time to write a thorough test so use it as a basic indication if you have everything you need to start developing.

```python
from modules.rgb_camera.module.pi_cam import pi_camera_factory

"""This is a small test to verify if operations work as expected

- The initialisation of the camera class
- The capturing of an image
- Video recording for 20 seconds

"""

print("Welcome to the PiCamera rgb_camera test case")

print("Step 1 of 3: First we'll instantiate the class")

pi_cam_instance = pi_camera_factory(resolution=(640, 480),
                                    contrast=80,
                                    brightness=80,
                                    iso=200)

print("Step 2 of 3: Next we will capture a still image")

file_name = pi_cam_instance.capture()

print("The time stamp is: " + file_name + " validate if it looks okay")
print("Step 3 of 3: Lastly we will record for 5 seconds")

video_file_name = pi_cam_instance.timed_record(10)

print("The time stamp is: " + video_file_name + " validate if it looks okay")

print("This is the end of the basic picamera test.")
```

## 8. Development Log


### Sprint 17

- Wrote the default test
- Streaming implementation for the demo

### Sprint 16
- Massive overhaul of the wiki
  - Getting started guide, interface description and the good to know.
- Created the UML diagrams

### Sprint 15
- Implemented the main features
- Stored the resolutions for different picam versions
- Writing a lot of docs
- Implemented the base configurations


### Sprint 14

- Created the CameraHandler
- Reformatted the present code to allow abstraction of different cameras
- Reformatted the present code to use the imports of the r2d2 python build
- Reading up on the camera configurations

### Sprint 13

We started expanding the concrete class to match the picamera docs and initialized the base configurations. A basic sense of architecture was created and discussions regarding the actual goals of the module. Only one person was assigned so not that much would be done before the end of R2D2. Lastly there was the transmission review.


### Sprint 12
On this sprint we started to implement the canbus into the webcam class. A start was also made on the converter script to automatically convert h264 files to mp4 files. A few changes must be made in the webcam class to make it easier. Videos and pictures need to be saved separately. 
### Sprint 11
* Continue testing camera
  * Implement [concrete camera class](https://github.com/R2D2-2019/rgb_camera/commit/cf3040f0cb6af0cf8bdbdf59d3618bc9d6175c6c)
  *  Continued testing camera output (720p60fps capable)

### Sprint 10
* Started with testing the camera
  * Wrote [test script](https://github.com/R2D2-2019/rgb_camera/commit/c175fbd5d0ba25d7c9e15b5dfcaff447634d94dc)
  * Ran first test

### Sprint 9
* Begin writing the base (abstract) class for RGB camera

### Sprint 6
We wanted to start development on the camera, however we needed to create the interface in collaboration with the other vision teams. Given the fact that we are supposed to switch modules in sprint 7 and we were not allowed to start up new modules, we did not get a chance to do so. During this sprint we have only managed to clean the Trello board, create the wiki page and made the minutes for the requirements meeting. 

### Sprint 5
We've received the module, in cooperation with Sjoerd (Scrum master Team #5). On the 15th of April (2019) we had our requirements analysis with the PO. The following requirements have been decided:

- [Raspberry Pi Camera](https://www.raspberrypi.org/documentation/usage/camera/) will be our camera of choice (initially)
- 720p/60fps (resolution / frame rate) for recording
- A single interface for all the modules (in collaboration with the other vision modules)
- Should have the option of a live-stream.
- Basic functionality should be implemented in 3 sprints.
- Usage of PiCamera or OpenCV is allowed.
- The Raspberry Pi will be used not the Arduino (for now).
