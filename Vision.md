|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Research](#3-Research)  |
| 4 |[Getting Started](#4-Getting-Started)  |
| 5 |[UML Diagrams](#5-UML-Diagrams)  |
| 6 |[Unit tests](#6-Unit-tests)|
| 7 |[Development log](#7-Development-Log) |

## 1. Description
The Vision module is responsible for detecting QR codes in video frames (probably from the Camera module) and extracting their data so that other modules can react to/use it.

## 2. Interface description

#### Input
The module needs to receive a video feed frame-by-frame.

**Technical input:**

Our `VideoFeedCV2` class is a wrapper class around the opencv VideoCapture class that we use to setup an object
that can get video content frame-by-frame from a capture device. Opencv supports all kinds of capture devices
such as webcams, cameras and URLs. To get the video contents from the robots' video livestream provided by
the Camera module we simply do `video_feed = VideoFeedCV2("http://145.89.76.60:8000/stream.mjpg")` which passes
the URL to the opencv object. We can then call `video_frame = video_feed.get_frame()` every update to get a frame.

#### Output
Our output will be a CAN bus frame type that describes the data we extracted from the QR code. 
We will also be building a small demo for the final day.

**Technical output:**

We have created a CAN bus frame (as of writing has not been converted to Python yet) that holds all our QRCode information, like how far away it is from the camera, the size, and its tag data. This tag will be received as a  `string` for python modules and is formatted so you can easily extract the data as a  `dict` .

<details><summary>C++ Frame code</summary>

```C++
R2D2_PYTHON_FRAME
struct frame_qrcode_data_s {
     char message[200];
     uint16_t width;
     uint16_t height;
     uint16_t x_offset;
     uint16_t y_offset;
     uint16_t distance_in_mm;
};
```
</details>

<details><summary>Python Frame code</summary>

```Python
R2D2_PYTHON_FRAME
class FrameQrcodeData(Frame):
    MEMBERS = ['message', 'width', 'height', 'x_offset', 'y_offset', 'distance_in_mm']
    DESCRIPTION = ""

    def __init__(self):
        super(FrameQrcodeData, self).__init__()
        self.type = FrameType.QRCODE_DATA
        self.format = '200s H H h h H'
        self.length = 210

    def set_data(self, message: str, width: int, height: int, x_offset: int, y_offset: int, distance_in_mm: int):
        self.data = struct.pack(self.format, message, width, height, x_offset, y_offset, distance_in_mm)
```

</details>
A thing to note here, when trying to create the Python frame and pass the `set_data` a Python `str` you have to convert the python `str` to a `bytes` object by calling `bytes_string = bytes(some_string, 'utf-8')` and giving that to the `set_data` method. When receiving a Python frame in python you extract the data as usual but again, you get the string back as a byte object. In order to use it as a Python `str` you have to call `.decode()` on it. As of writing the string is filled up with empty bytes to get to 200, this is a bug in the Python build and will be fixed in the future.

## 3. Research
> Empty for now.

## 4. Getting started

Using our interface is straight forward, in order to initialize the vision module class we'll need 3 things:
- `VideoFeed` object
- `QrReader` object
- `CameraProperties` object

You can initialize a `VideoFeed` by passing the constructor a value (follows the opencv `VideoCapture` parameter types) for identifying your device. You can use integers like 0, 1, 2 to connect to a USB webcam or a string to a URL for a livestream. `QrReader` does not take any parameters. `CameraProperties` takes a focal length and sensor height, these are the physical properties of the camera you are trying to use. Its third argument is a bool to let the class know you're using a PiCam or not. Finally you'll need a `Comm` object for dealing with the CAN bus, this can be instantiated simply by calling `Comm()`. You can then construct the Vision class passing all four objects to it.
Call `.process()` when you want to update the internal state of the module.
<details><summary> Code Example </summary>

``` python
SHOULD_STOP = False
def main():
    print("Starting application...\n")
    
    comm_object = Comm()
    live_feed = VideoFeedCV2("https://www.website.com/stream.mp4")
    reader = QrReader()
    picam_properties = CameraProperties(4.3, 4.2)
    vision = Vision(comm_object, live_feed, reader,
                    picam_properties)
    print("Module created...")

    while not SHOULD_STOP:
        vision.process()
        sleep(0.05)
    vision.stop()
```
</details>

## 5. UML diagrams
### Class Diagram
The class diagram shows how the code works together. The vision class uses a `VideoFeed`, a `QrReader` and `CameraProperties`. The `VideoFeed` class is an "abstract" class as far as python knows those. From the `VideoFeedCV2` it can get the frames it needs to decode. The `vision` class uses the `QrReader` to check whether the frame has Qr codes, which are saved in a `QrCode` object. The `QrCode` class doesn't need `CameraProperties` to work, but it does use the class to calculate the distance between the camera and the QR code.
![Class Diagram](https://imgur.com/MFGVCD8.jpg)

### Activity Diagram

This activity diagram describes how our class structure interacts with each other and shows the 'flow' of our module.
It describes the process it goes through at setup and each update. The module class creates a `VideoFeedCV2` and `QrReader` object. it then gets a video frame from the video feed and passes it to the QR reader, which finds all barcodes in the frame and generates an instance of the `QrQcode` using the barcode data. The vision module takes the QrReaders' list of QR codes, generates a CAN frame type using the QrCodes' data and puts it on the bus. When we have sent the entire list we are done. Class structure decisions can be found in the class diagram description. 

![Activity Class Diagram](https://i.imgur.com/hMn4A3B.png)

## 6. Unit tests

### Module tests
These tests check if we are able to correctly send a `QRCODE_DATA` frame on the bus and retrieve it again. Since a module can not receive frames it has sent, we opted to run a seperate python script that puts the frames on the bus. The Python bus looks at the unique id of the process running, so calling a seperate Python script bypasses this.

now we can setup the our Vision class like this:
``` Python
module = Vision(Comm(), VideoFeedCV2(0), QrReader(), CameraProperties(0, 0))
module.comm.listen_for([FrameType.QRCODE_DATA])
``` 
We then call the file that puts a frame on the bus using:
``` Python
subprocess.call(['python', 'test/frame_helper.py'])
```
And finally, we while loop until there's data on the bus of type `QRCODE_DATA`, extract that data and assert it against the frame we sent:
``` Python
data = None
while data is None:
    data = catch(module.comm)
module.comm.stop()
assert data[1:] == FRAME_TUPLE[1:]
```

### Video Feed tests
These test if our VideoFeed class correctly connects to a USB webcam, correctly disconnects and if we're able to set and get the resolution of the camera.

<details><summary>Code Example</summary>

```python
    def test_resolution(self):
        """ Tests if we are able to get and set the resolution correctly. """
        w, h = 640, 480
        vf = VideoFeedCV2(0)
        vf.set_resolution(w, h)
        res = vf.get_resolution()
        assert(res[0] == w)
        assert(res[1] == h)
```
</details>

### CameraProperties Tests

#### Constructor
The CameraProperties class has default values when constructing. This test tests if those default values are constructed properly. The test also checks if the properties are correct when values have been given.

<details><summary>Code</summary>

```python
def  test_camera_constructor():
	# First part of the test
	camera1 = CameraProperties()
	assert camera1.focal_length is  None
	assert camera1.sensor_height is  None
	assert camera1.is_pycam is  False
  
	# Second part of the test
	camera2 = CameraProperties(4, 6, True)
	assert camera2.focal_length is  4
	assert camera2.sensor_height is  6
	assert camera2.is_pycam is  True
```
</details>

#### Getters

The CameraProperties class has getters. First, a CameraProperies object is constructed and then the getters are tested.  The class is constructed with the value 4 for focal_length, 6 for sensor_height, and True for is_pycam.
<details><summary>Code</summary>

```python
def  test_camera_getters():
	camera = CameraProperties(4, 6, True)
	assert camera.get_focal_length() is  4
	assert camera.get_sensor_height() is  6
	assert camera.get_is_pycam() is  True
```
</details>


#### Setters

The CameraProperties class also has setters. First, an empty CameraProperties object is constructed and then the setters are called. The setters set the following values: 4 for focal_length, 6 for sensor_height, and True for is_pycam. Using the getters tested before we then check whether the values have been set correctly.
<details><summary>Code</summary>

```python
def  test_camera_setters():
	camera = CameraProperties()
	camera.set_focal_length(4)
	camera.set_sensor_height(6)
	camera.set_is_pycam(True)
	assert camera.get_focal_length() is  4
	assert camera.get_sensor_height() is  6
	assert camera.get_is_pycam() is  True
```
</details>


## 7. Development log
### Final Sprint
- Improved the QR code, we can now draw the exact shape around a QR code.
- Wrote a simple demo application for demo day.

### Sprint 14
- Had a conversation with Camera and SMM about our in- and output.
- Sliced our work into different classes (QRCode, QR_Reader).
- Implementing these classes.
- Created a sequence diagram.

### Sprint 13
- Claimed this wiki and cleaned up/organized Trello board from the old owners.
- Quickly mocked up a couple of Python scripts for detecting QR codes.
