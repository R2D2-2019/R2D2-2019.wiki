
<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>


***
<p align="center"><b style="font-size:30px;">Measuring distance</b></p>

***


|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Research](#3-Research)  |
| 4 |[UML diagrams](#4-UML-diagrams)  |
| 5 |[Getting started](#5-Getting-started)
| 6 |[Unit tests](#6-Unit-tests)  |
| 7 |[Development log](#7-Development-log)


## 1. Description
This module will be used to read the distance to objects in a direction. This module will have multiple implementations to provide a distance sensor for most situations and applications. All of these implementations will use the same interface on the canbus so they can be easily switched.
The following implementations will be available:
- LIDAR (*Laser Imaging Detection And Ranging*): LIDAR offers 360 degrees distance detection. However, because of module limitations the LIDAR implementation will only send the smallest detected distance.


## 2. Interface description
### Input
- sensor data


### Output
- distance in milimeters


## 3. Research
**3.1. Selected available distance measure protocols**

| Index | Protocol |
|--|--|
| 1 |Time-of-Flight (ToF) laser-ranging module |
| 2 |Laser Imaging Detection And Ranging (LIDAR) |
| 3 |Ultrasonic ranging |

**3.2. Field tests**

1. VL53L0X-V2 (ToF laser-ranging module) ([Measurement report](https://drive.google.com/file/d/1klhpRe3NHHWAjiSF5ciIgLApnV6ot7JV/view))<br>
We tested the VL53L0X-V2 sensor in different circumstances varying in distance, surface colours & external light sources. According to the measurements we can derive that the sensor is accurate to approximately 180cm. Farther than 180cm the distance sensor becomes too inaccurate for one measurement. It is possible to take the average from more than one measurement and take that value to work with, but the measurement will become a lot slower. We also found out that an external IR source can easily disturb the signal to get non usable results.<br>
Read the measurement report for more information and viewing the testresults.
2. Delta2B (LIDAR) ([Measurement report](https://drive.google.com/file/d/1n_RahZ7wPBZL-nWl2d3Zhq86YAqWKZW7/view))<br> We did various tests with the lidar module to get an idea of the possible uses of the module in the project. We quite quickly discovered that the lidar module is far better than the VL53L0X-V2 (ToF laser-ranging module). Because the lidar has a longer range of up to 8 meters and samples distances in 360 degrees. This means that we only need one module to get the distance to degree x and wont need any more modules. According to the datasheets the lidar module is more accurate in measuring distance than the VL53L0X-V2. It is also possible to detect the shapes of objects to, for example, make a distinction between rectangular and round bottles. The lidar can detect objects that reflect 80% light or more. When the object reflects less than 80% light it gets quite hard to detect the object (see the example with the plastic bottle in the measurement report). <br>
We did the testing with [the code/program the lidar comes with](ftp://www.3irobotics.net/lidar.rar). <br>
We also used the datasheet that comes with the lidar [(datasheet)](https://drive.google.com/drive/folders/1IdHxN_ebq6Zh0LkSxd9I7DSiUq-SVSUD).
3. HC-SR04 (Ultrasonic ranging) ([Measurement report](https://drive.google.com/file/d/1tPgFghCavugIBBuwgqelmy0s6NS9csn8/view))<br>
We tested the HC-SR04 sensor in distances up to 4 meters, with different circumstances. Focusing mainly on the effect of wind and the shape of objects. From the tests we can derive that the sensor is accurate (1% deviation) up to 4 meters with normal circumstances (low-medium wind, flat object). High wind and a smaller/rounder object will cause the sensor to be less accurate. (up to 7.5% deviation).<br>
Read the measurement report for more information and the test results.

**3.3. Recommendation**

Because we tested the lidar and the ToF sensor we know for sure that the lidar is more usefull for the project, because it has a longer range, is more accurate and it scans in 360 degrees. The lidar is also able to detect shapes because it could make an image of different measurement points. <br>
The ultrasone sensor also has a shorter range than the lidar and detects objects in a wider angle than the lidar so it can be handy in some circumstances.<br>
<br>
By reviewing all the measurements and the datasheets of the modules we came to the conclusion that we would recomend the lidar module to use as main distance detecting module and if needed we can add ultrasone sensor(s) to detecht objects like glass (objects with less than 80% light reflectiness).


## 4. UML diagrams
![Distance sensor class diagram](https://trello-attachments.s3.amazonaws.com/5c7a5941e45bf6154bce5cbc/5cc01ec30275be7d168a8b42/a10601f42e053236f9931719a7d7eae2/Class_diagram_Distance.png)

The diagram above describes how the code of this module is structured. The ```module_c``` class is, as with all modules, the class that controls the rest of the module. It processes the input and sends the output of this module on the canbus.
The module_c class has a ```lidar_c``` variable ```lidar``` that represents the lidar module. In the ```process()``` function module_c will check for a distance request on the canbus. If such a request has been received it will check for lidar input, detect what the smallest detected distance is and send this over the canbus.

The ```lidar_c``` class represents a delta2b lidar module. It is responsible for parsing the delta2b output and make it accessible for other classes. Because waiting for and parsing lidar input takes rather long, it has been decided that the ```lidar_c``` class only updates its data on request. This is done by calling the ```receive_packet()``` function.
The ```lidar_c``` class has five private const static variables: ```frame_type_value```, ```error_protocol_version_value```, ```data_protocol_version_value```, ```error_command_word_value``` and ```data_command_word_value```. These are message values specific to the delta2b and are used to check input messages.
The ```lidar_c``` class also has a private ```usart_connection_c``` variable named ```usart```. This ```usart_connection_c``` is used for the serial communication between the distance module and the lidar.
```lidar_c``` has two public variables: ```header``` and ```measurements```. ```header``` is used to store the header information of the last received message. ```header``` is a ```lidar_packet_header_s``` struct, where one can retrieve the following data:
- ```frame_length```: The length of the last frame excluding the checksum
- ```protocol_version```: The protocol version of the last frame, which will be 0x00 for an error or 0x01 for a data packet.
- ```frame_type```: This should always be 0x61.
- ```command_word```: This is 0xAE when the last frame was an error or 0xAD when a data packet
- ```data_length```: The length of the last frame in bytes excluding the header and checksum
- ```radar_speed```: Turning speed of the lidar when the last frame was send.
- ```zero_offset```: The absolute angle offset of the last frame. This is 0xFFFF if the last frame was an error.
- ```starting_angle```: The angle offset of the lidar when the last frame was send. This is 0xFFFF if the last frame was an error.

The variable ```measurements``` is a ```measurement_data_s``` array with a length of 720 that saves the measurements every half degree. Here, the indexes have steps of half angles starting at zero offset at index 0. So index 20 is angle offset 10 and 21 is angle offset 10.5.

A ```measurement_data_s``` struct has the following two variables:
- ```signal```: The strength of the signal when the measurement was made.
- ```distance_value```: The distance in millimeters.

## 5. Getting started
The lidar can easily be connected to the Due directly by connecting the coloured wires in the following way: 
[image](https://drive.google.com/file/d/1p8dHeSFTrzzO2L1gD4lvhTBrvB8Yh3gr/view) <br>
The code for the lidar is avaiable at [this github repo](https://github.com/R2D2-2019/distance_sensor/tree/master). [This class diagram](https://drive.google.com/file/d/1dTIUdaE67EWEu5KUVIcLmHjUDIHP2TRj/view) matches the code.


## 6. Unit tests
To test the software of the module, five testcases have been made:
- ```Lidar - receive valid error packet```: This testcase sends a valid error frame to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks if the ```lidar_c``` accepts the frame and then checks the header to see if the error frame was parsed correctly.
- ```Lidar - receive valid packet with invalid checksum```: This testcase sends an error frame with an incorrect checksum to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - invalid frame type```: This testcase sends a frame with an incorrect frame type to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - unknown command word```: This testcase sends a frame with an incorrect command to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - receive valid data packet```: This testcase sends a valid data packet with some measurement data to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks if the header has been parsed correctly and if the measurements have been parsed and stored correctly.

These five testcases check the core functionality of the lidar_c class, including the parsing of measurement data and errors, the parsing of frame headers and the rejection of invalid frames.

## 7. Development log

### Sprint 13
This sprint the code has been updated to use the new usart library, the feature-interpret_data branch has been finished and merged with the feature-canbuspacket branch. Furthermore, the unit tests and the class diagram have been updated. 
We also started working on an implementation of the HC-SR04 ultrasonic sensor, to provide an alternative to the lidar when placing a lidar module is not possible because of, for example, the power usage or size of the lidar module.