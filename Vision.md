|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Getting Started  |
| 6 |Unit tests |
| 7 |Development log |

## 1. Description
The Vision module is responsible for detecting QR codes in video frames (probably from the Camera module) and extracting their data so that other modules can react to/use it.

## 2. Interface description

#### Input
The module needs to receive a video feed frame-by-frame.

Technical input:
> TODO: Describe how we are receiving video frames.

#### Output
Our output will be a CAN bus frame type that describes the data we extracted from the QR code.

Technical output:
> TODO: describe the exact data our frame type holds.


## 3. Research
> Empty for now.

## 4. UML diagrams

### Class Diagram
The class diagram shows how the code works together. The vision class uses a VideoFeed, a QrReader and CameraProperties. The VideoFeedCV2 class is an "abstract" class as far as python knows those. From the VideoFeed it can get the frames it needs to decode. The vision class uses the QrReader to check whether the frame has Qr codes, which are saved in a QrCode object. The QrCode doesn't need CaperaProperties to work, but it does use the class to calculate the distance between the camera and the QR code.
![Class Diagram](https://imgur.com/kwZZGPx.jpg)

### Activity Diagram

This activity diagram describes how our class structure interacts with each other and shows the 'flow' of our module.
It describes the process it goes through at setup and each update. The module class creates a video feed and QR reader objects. it then gets a video frame from the video feed and passes it to the QR reader, which finds all barcodes in the frame and generates an instance of the QrQcode using the barcode data. The vision module takes the QrReaders' list of QR codes, generates a CAN frame type using the QrCodes' data and puts it on the bus. When we have sent the entire list we are done. Class structure decisions can be found in the class diagram description. 

![Activity Class Diagram](https://i.imgur.com/hMn4A3B.png)



## 5. Getting started
> TODO: Put a code example with explanation here.

## 6. Unit tests

### Video Feed tests
These test if our VideoFeed class correctly connects to a USB webcam, correctly disconnects and if we're able to set and get the resolution of the camera.

> More to follow.

## 7. Development log
### Sprint 14
- Had a conversation with Camera and SMM about our in- and output.
- Sliced our work into different classes (QRCode, QR_Reader).
- Implementing these classes.
- Created a sequence diagram.

### Sprint 13
- Claimed this wiki and cleaned up/organized trello board from the old owners.
- Quickly mocked up a couple Python scripts for detecting QR codes.
