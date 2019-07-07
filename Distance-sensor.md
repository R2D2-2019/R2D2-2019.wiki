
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
- SONAR (*Sound Navigation and Ranging*): Sonar offers a wide variety of distance measuring, both single direction and in a 360° direction. 


## 2. Interface description
### Input
- sensor data


### Output
- distance in milimeters for LIDAR
- distance in centimeters for SONAR //can be adjusted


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
![Distance sensor class diagram](https://trello-attachments.s3.amazonaws.com/5c7a5941e45bf6154bce5cbc/5cc01ec30275be7d168a8b42/0b85070cecdf00904196331ea87d428a/Class_diagram_Distance_new.png)


The diagram above describes how the code of this module is structured. The ```module_c``` class is, as with all modules, the class that controls the rest of the module. It processes the input and sends the output of this module on the canbus.
The module_c class has a ```IDistance_sensor_c``` that represents the distance sensor that the module uses. In the ```process()``` function this module checks if a request of type DISTANCE is received, if such a request is received the module will use its distance sensor to measure the distance in as many directions and send it over the canbus in a ```frame_distance_s``` frame. The distance sensor this module uses can be easily replaced with another distance sensor, as this class has a reference to an IDistance_sensor_c for its distance sensor, which is an interface.

The ```lidar_distance_sensor_c``` is a class that implements the ```IDistance_sensor_c``` interface and therefore has a ```fill_distance_frame(frame_distance_s frame)``` function. In this function the class will instruct the lidar to measure the distance in 360 degrees, the class will use the data from the lidar to fill a ```frame_distance_s``` frame.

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

The diagrams also shows how the sonar sensor and the interfaces it uses are structured. ```single_direction_struct_building_c``` is the specific class that fills the frame with data from a ```HC_SR04_C```. Both ```HC_SR04_C``` & ```sonar_array_c``` implement the interface from ```IUnidirectional_distance_sensor_c```. ```sonar_array_c``` is a templated class consisting out of a dynamic number of ```HC_SR04_C```, the amount must be decided before compiling since it is a templated class. ```HC_SR04_c``` has a ```hwlib::pin_in``` for the ```echo_pin``` that is high while receiving the pulse, and ```trigger_pin``` is a ```hwlib::pin_out``` that sends out the pulse.

## 5. Getting started
**requisites**

The Distance sensor module uses a delta2b to measure distances. To get started using/testing this module you will need the following hardware:
- A delta2b lidar module, two are available at the Turing lab.
- Five male-male jumper wires, available at the Turing lab.
- A breadboard, available at the Turing lab.
- An Arduino Due, available at the Turing lab.
- usb to micro usb cable, cheaply available in the Netherlands on sites like [allekabels.nl](https://www.allekabels.nl/)
- A computer with at least one usb port.

The following software needs to be installed on your computer:
- R2D2 Build Environment, see [this](https://github.com/R2D2-2019/R2D2-2019/wiki/Build-environment) installation guide.
- In the R2D2 build environment you will need to download [this](https://github.com/R2D2-2019/distance_sensor/tree/release) module to ```<path-to-your-repo>/R2D2-build/modules```.

**Code**

As discussed in the UML diagrams section, this module has a ```module_c``` class which controls the rest of the module and processes the input and sends the output of this module on the canbus. The ```module_c``` class required a ```comm_c``` and ```lidar_c``` to work. Therefore instances of these classes will have to be made as well. You can create a working lidar module main.cpp with the following code for the Arduino due:

```c++
#include "module.hpp"
#include <comm.hpp>
#include <hardware_usart.hpp>
#include <lidar.hpp>

int main(void) {

    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    
    // Wait for the program to start
    hwlib::wait_ms(1000);
    
    // Create a comm_c for the distance module
    r2d2::comm_c comm;

    // We use baudrate of 224400 because the operating baudrate of the lidar
    // module has to be 230400. But because the usart lib rounds wrong in the
    // code because of unsigned int rounding (22.75 becomes 22), to get the best
    // value (23) we have to put a wrong baudrate that rounds to the good
    // register value 23. 5241600 / 230400 = (int)22.75 = 22 -> 0.75 away from
    // actual lidar baudrate value 5241600 / 224400 = (int)23.36 = 23  ->  0.25
    // away from actual lidar baudrate value This means that 224400 is the best
    // value to put in the constructor.
    auto usart = r2d2::usart::hardware_usart_c<r2d2::usart::usart0>(224400);
    
    // Create a lidar_c that will represent the delta2b
    auto lidar = r2d2::distance::lidar_c(usart);
    
    // Create the module
    r2d2::distance::module_c module(comm, lidar);

    for (;;) {
        // The process() function allows the module to process input and send its output over the canbus.
        module.process();
    }
}
```

**Hardware setup**

Connect all the hardware as shown in the wiring diagram below:

*TODO: wiring diagram, for now one can use [this](https://drive.google.com/file/d/1p8dHeSFTrzzO2L1gD4lvhTBrvB8Yh3gr/view)*

Note: the delta2b has a servo that it uses to turn its turret, the delta2b can be directly powered by the Arduino due as the detla2b uses 600mA starting current and 500mA working current.

### Next part is for the HC-SR04

**Requisites**


The HC-SR04 uses a pulse and a high signal to give the user the ability to calculate distances from the sensor. To get started using/testing the HC-SR04 the user needs:

- An Arduino, it is likely that all Arduino's are powerfull enough, though the due is recommended.
- Four Male to female wires, ```Ground```, ```Power```, ```Trigger pin```, ```Echo pin```.
- A micro-USB cable capable of data transfer.
- A computer with at least one USB-port
- A programming environment (Arduino IDE for beginners) with C++.

The following software needs to be installed on your computer:
- R2D2 Build Environment, see [this](https://github.com/R2D2-2019/R2D2-2019/wiki/Build-environment) installation guide.
- In the R2D2 build environment you will need to download [this](https://github.com/R2D2-2019/distance_sensor/tree/release) module to ```<path-to-your-repo>/R2D2-build/modules```.

**Wiring setup for the HC-SR04**
![wiring setup hc-sr04](https://cdn.discordapp.com/attachments/493792178951421965/593049822366531585/unknown.png)

**Hardware setup**

- Red cable is 5v power
- Yellow cable is trigger_pint  --> output.
- Green cable is echo_pin --> input.
- Black cable is ground.

**Code**

To start of with the HC-SR04 one needs to set up his/her main folder correctly:

```c++
#include <hwlib.hpp>
#include <HC_SR04_c.hpp>

int main(){
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    hwlib::cout << "this works via arduino" << hwlib::endl;
    // creating the pins
    auto echo_pin = hwlib::target::pin_in(hwlib::target::pins::d7);
    auto trigger_pin = hwlib::target::pin_out(hwlib::target::pins::d8);
    // constructing the sonar class
    R2D2::Distance::HC_SR04_c sensor(echo_pin, trigger_pin);

    while(1){
        hwlib::wait_ms(100); //arbitrary wait
        hwlib::cout << sensor.get_distance()  <<"\n";
    }
}
////////////////////////////////////////////////////////////////////
#pragma once
#include <hwlib.hpp>

namespace R2D2::Distance
{
        /**
     *  \brief
     *  This class is for reading the data from the HC-SR04 ultrasone sensor
     * 
     *  \details
     *   This class return the distance measured with the HC-SR04 ultrasone sensor, accurate up to 400 centimeters.
     *   After 400 centimeters measurements are unuseable and should be disgarded.
     */
    class HC_SR04_c
    {
    private:
        hwlib::pin_in & echo_pin;       //Listens to a high value from returning ultrasone sounds
        hwlib::pin_out & trigger_pin;   //Triggers the sensor to send out a ultrasone frequency
    public:
        HC_SR04_c(hwlib::pin_in & echo_pin, hwlib::pin_out & trigger_pin)
        :   echo_pin(echo_pin), trigger_pin(trigger_pin)
            {}
        /**
        * return measured distance in centimeters.
        */
        int16_t get_distance();
    };
}

////////////////////////////////////////////////////////////////////

#include <HC_SR04_c.hpp>

int16_t R2D2::Distance::HC_SR04_c::get_distance(){
    trigger_pin.write(0); // Forcing the pin down
    hwlib::wait_us(2); //wait is not needed, 2 microseconds nonetheless.
    trigger_pin.write(1); //sending out a high frequency pulse.
    hwlib::wait_us(10); //pulse has to be 10 microseconds long
    trigger_pin.write(0); //forcing pin down

    while(!echo_pin.read()){
        hwlib::wait_us(5); //waiting for the echo to return
    }

    uint32_t ticks_start = hwlib::now_ticks(); //timing the return of the pulse

    while(echo_pin.read()){
        hwlib::wait_us(5); // listening to the length of the pulse
    }

    uint32_t tick_counter = hwlib::now_ticks() - ticks_start; // removing the start pulse timer from total
    tick_counter = tick_counter / (hwlib::ticks_per_us() * 2) * 0.035 * 10; // formula to change ticks into centimeters.
    // if(tick_counter > 399) {
    //     return -1;
    // }
    return tick_counter; //this is now the amount of centimeters calculated
}
```
For more detailed information on how LIDAR could benefit from SONAR:

 - [sonar research](https://docs.google.com/document/d/1KqM79PJk-lxbxQryC-F8l40blxVcPJU-6g6o-PpL7uA/edit?usp=sharing)

For the HC-SR04 datasheet:

 - [HC-SR04 datasheet](https://www.mpja.com/download/hc-sr04_ultrasonic_module_user_guidejohn.pdf)


## 6. Unit tests
To test the software of the module, five testcases have been made:
- ```Lidar - receive valid error packet```: This testcase sends a valid error frame to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks if the ```lidar_c``` accepts the frame and then checks the header to see if the error frame was parsed correctly.
- ```Lidar - receive valid packet with invalid checksum```: This testcase sends an error frame with an incorrect checksum to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - invalid frame type```: This testcase sends a frame with an incorrect frame type to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - unknown command word```: This testcase sends a frame with an incorrect command to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks whether the frame is rejected or not.
- ```Lidar - receive valid data packet```: This testcase sends a valid data packet with some measurement data to the ```lidar_c``` class using the ```test_usart_c``` usart connection. The testcase checks if the header has been parsed correctly and if the measurements have been parsed and stored correctly.

These five testcases check the core functionality of the lidar_c class, including the parsing of measurement data and errors, the parsing of frame headers and the rejection of invalid frames.

## 7. Development log



### Sprint 17

Prepared demo, continued and finishing sonar research. Merging branches on ```Distance Sensor``` and finishing Wiki

### Sprint 16
Continued sonar research and worked on sonar array features, made a new class diagram 

### Sprint 15
This sprint we have been working on finishing the 'lidar', improving on the past results and implementing the HC-SR04 ultrasone distance sensor. Besides the technical implementations of these two modules, we have started researching sonar, and how sonar could be used next to 'lidar'.


### Sprint 13
This sprint the code has been updated to use the new usart library, the feature-interpret_data branch has been finished and merged with the feature-canbuspacket branch. Furthermore, the unit tests and the class diagram have been updated. 
We also started working on an implementation of the HC-SR04 ultrasonic sensor, to provide an alternative to the lidar when placing a lidar module is not possible because of, for example, the power usage or size of the lidar module.