

<p align="center">Hogeschool Utrecht</p>
<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<p align="center">R2D2</p>

***

<p align="center"><b>(External) Communication</b></p>

***

|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Activity diagrams and class diagram](#) |
| 4 |[Research](#4-Research)  |
| 5 |[Recommendation](#5-Recommendation)  |
| 6 |[Development log](#6-Development-Log)  |


## 1. Description
The external communication module is responsible for the following communication types:

-   Robot to base station
-   Base station to robot

The external communication module is not (yet) responsible for the following communication type:

-   Robot to robot

#### Robot to robot communication

*The module should facilitate intercommunication between robots and provide a generic and reliable addressing mode.* (This is not applicable any more.)

#### Robot to base station communication

The module should provide a reliable method of communication to the base station. The base station aggregates data from multiple sources into one view. The module will be designed such that it has congestion handling to allow for the central collection (or relaying) of data.

#### Base station to robot communication

The base station support direct remote control of an individual robot. This means that it will issue control signals to robots. These signals are prioritized over generic communications since it is sensitive to latency.

### Use Case

Reasoning behind this use case is getting a good overview of the concept

<img src="https://i.imgur.com/1ti99en.png" width="50%" height="50%">

## 2. Interface description
#### Input from the can-bus
- An external frame to be send to over the esp. 
#### Output to the can-bus
- An external frame to the can-bus.

#### Input from the ether
- An External frame to be send over the can-bus.
#### Output to the ether
- An External frame send to the server


#### In code
The interface of the external communication module is integrated into the interface of the internal communication module. This combination provides a more powerful and natural interface. For sending frames to external destinations, please refer to the documentation of the internal communication module.

#### Deploy
##### ESP 8266 (outdated)
> For deploying the code for the ESP 8266 is the Arduino IDE used. You need to setup some things to get it working.
> 1. Install the Arduino IDE [Download link](https://www.arduino.cc/en/Main/Software)
> 2. Open the Arduino IDE
> 3. Go to preferences (File>Preferences) and paste `https://arduino.esp8266.com/stable/package_esp8266com_index.json` into the field "Aditional Boards Manager URLs".
> 4. Open "Boards Manager" (Tools>Board>Boards Manager...) and search for ESP
> 5. Install "esp8266 by ESP8266 Community"
> 6. Set your board type 
> 7. Try to run the blink example from the Arduino IDE to test your configuration*

#### ESP 32
For deploying the code for the ESP 32 the official esp idf was used. You need to setup some things to get it working.

1. Read the getting started page https://docs.espressif.com/projects/esp-idf/en/latest/get-started/ 
2. Check if you have all required hardware on hand.
3. Install the development environment. 
    - Setup the Toolchain
    - Get the ESP-IDF https://github.com/espressif/esp-idf 
    - Set Eniviroment Variables
    - Installl the required python packages
4. To flash the esp
    - Copy the tcp-example to next to the esp-idf directory 
    - Replace tcp-client.c in the example with the tcp-client.c in this repository 
    - Set target access point with password with `make menuconfig`.
    - Set target host with port with `make menuconfig`.
    - Connect the esp with an usb-cable to your pc.
    - Set target usb-port with `make menuconfig`.
    - Use `make flash` to flash your esp.
    - It should work now, contact Patrick if things are not working.

## 3. diagrams 

### 3.1 Activity diagrams 

This is a diagram of the code running on the esp, roughly. As told once by a wise man, a model is only an abstract view of reality. 

activity diagram of esp_code

![](https://i.imgur.com/PM5EvEl.png)

Activity diagram of esp_32_c: 

#### outdated 

>The diagram begins with starting up the Arduino Due. Then it will setup the Arduino Due so it can know what pin is for the ESP and set in the password and SSID of the ESP. It then checks if it connects. If it is not connecting it will retry it until it succeeds. It will then try to connect with the client and only continues if it succeeds. Then it will check again for the connection for the ESP and it will try to connect until it succeeds. If the client is gone it will try to connect again. If the due is available for reading it will read what the due wants to send and goes to check for the client, else it skips reading the due. It will do the same for the client.
After checking for messages it will check if there is a message from the due and if the client is available. if it is available it will send the message to the client. Then it will check if the client has send a message and check if the due is available. If it is available it will send the message to the due. Afterwards it will check if the client is still connected and will make the same path again.
We chose that we want to be sure that the connection is good before we try sending data for safety and/or sending data to nothing. If the due or client is not available we will skip them a loop. Otherwise we stand too long waiting to be available and are going to miss inputs

<img src="https://i.imgur.com/fgLjFX8.png" width="50%" heigth="50%">

Due to the changes within the architecture this is not applicable to the currents state of the code. 

Activity diagram of esp_32_c.send():

![](https://i.imgur.com/h3mlg1w.png)

Activity diagram of esp_32_c.receive():

![](https://i.imgur.com/XQ4AEXJ.png)

Activity diagram of external_communication_c:

#### outdated 

> The diagram starts with reading the CAN_bus. If there is data from the CAN-bus it will send it to the ESP and then it will read the ESP. If there is no new data on the CAN it will go straight to reading the ESP. Then it will check if there is new data on the ESP and will send it to the CAN-bus if there is new data and it will start over the diagram, Else it will immediately start the diagram over. We chose to do it in a serial manner. The reason is because we want to minimalize the chance that the ESP is too busy with reading or writing and then skips a read or write. 

<img src="https://i.imgur.com/s3TXAuy.png" width="15%" heigth="15%">

This feature was scrapped because it was determined that external connection should be incorporated within RobOs. So external communication will not read from the can-bus itself but will be included as a library by RobOs and will send frames over WiFi directly via SPI.  

### 3.2 Class diagrams

The esp_32_c extends from a pure virtual external_connection_c class. We also made a mock external class so a working esp can be simulated within a test for modules reliant on this feature. 

![](https://i.imgur.com/LTFnagg.png )

### 3.3 Connectivity diagram 

This diagram's purpose is to show how to connect the esp 32 to the arduino due. To clarify we have used another esp in our test but the software used to create this diagram did not contain this board. Pin 15 on the esp is used as a spi handshake this is connected to pin 5 on arduino. Pin 23 on the esp functions as MOSI of SPI and is connected to the MOSI pin on the arduino due. Pin 19 on the eps functions as MISO of the SPI and is connected to MISO on arduino due. Pin 18 functions as SCLK and is connected to SCLK on arduino due. Chip select on the esp is pin 2 and we have consistently used pin 4 on arduino due as chip select though other pins can be used as well. We have used hardware SPI in our implementation but it is possible to use bit banged SPI on arduino as wel. 

![](https://i.imgur.com/7yEgJdg.png)

## 4. Research

**4.1. Selected available wireless protocols**
1.  IEEE 802.11 b/g/n (Wifi)
2.  LoRa
3.  Enhanced ShockBurst (ESB)

**4.2. Why these protocols?**<br>
These protocols have been selected because the hardware is "on-hand" and available. The product owner requested that we move fast and use already-bought hardware to keep costs low, so these have been selected.

**4.3. Research question**<br>
**4.3.1. Main question**<br>
Which of the selected available wireless protocol provides the most bandwidth, smallest amount of packet loss and the least amount of latency when communicating 50 meters or further on an embedded device?

**4.3.2. Sub questions**
1.  Which of the selected available wireless protocols provides the most bandwidth when communicating 50 meters or further on an embedded device?
2.  Which of the selected available wireless protocols provides the smallest amount of packet loss when communicating 50 meters or further on an embedded device?
3.  Which of the selected available wireless protocols provides the least amount of latency when communicating 50 meters or further on an embedded device?

**4.3.3. Field tests**

1.  IEEE 802.11 b/g/n (Wifi)<br>
 "**What is the maximum range of the ESP8266 while maintaining no packet loss?**" ([Measurement report](https://drive.google.com/open?id=1VM1M4yqs7OQBlBe_0exeZ8eW2mgkKjXX4OmHkfrJxMo))<br>
The maximum range of the ESP8266 is around 150 meters. Increasing the range further will result in huge delays, packet loss and even connection loss. This however can be increased with an external antenna, since this ESP8266 module uses an PCB antenna.

2.  Enhanced ShockBurst (ESB)<br>
**What is the maximum range of the NRF24L01 while maintaining packet losses below 40%? ([Measurement report](https://drive.google.com/open?id=1aTC5qk_C4MwuxpVKJ4HR_R5y227OdYptUusE0p6N-O4))**<br>
The maximum range of the NRF24L01 is around 80 meters. Increasing the range further will result in huge delays, packet loss and even connection loss.

### 4.4. More research documentation [link](https://drive.google.com/open?id=1YEv0rRthWBPvho3einJ44LrPwxoyvZtkPtMgxCMLkpQ)

## 5. Recommendation

Considering the different protocols and test results, we recommend that the 802.11 b/g/n protocol is used during the project for intrasystem communication.

## 6. Development Log

#### Target functionality
- Communication between Arduino Due and an ESP8266 module


#### Current functionality
[SPISlave](https://github.com/esp8266/Arduino/tree/master/libraries/SPISlave) can recieve messages, but there seems to be an issue where all the 4 byte messages we tried to send got buffered into an array of 32 bytes. Even though the functionality states that if a message is recieved smaller than 32 bytes the rest should be filled with 0's which it does not. We can recieve but the functionality right now is not practical and does not meet the requirements for this module.

#### Required Hardware
- Arduino Due
- ESP32 (Wifi kit 32)

### Sprint 6
- Tried using the [SPISlave](https://github.com/esp8266/Arduino/tree/master/libraries/SPISlave) library for ESP8266. Has some issues with receiving the data. Used a logic analyzer to check if the data has been send correctly which it does.

### Sprint 7
- 2 members continue trying to get the [SPISlave](https://github.com/esp8266/Arduino/tree/master/libraries/SPISlave) library working.
- Looking into Espressif SDK and I2C.

### Sprint 8
- SPISlave is a bust. Looking into using the ESP-01 with AT-commands over a serial connection (UART).
- Created test code using the USART library [test code](https://drive.google.com/file/d/1etyeK6Q0kw0uJIdIoeO5FKgUmQ-B6cYP/view?usp=sharing). **NOTE:** code doesn't work yet. There is a problem in the USART library, problem has been submitted.

### Sprint 12
- Product owner made this module a first priority
- Planned for 3 things to get fast prototypes to make sure there is something to demonstrate and work with.
-- 1. Create system that connects two points wireless, this allows for example separate manual control and moving platform
-- 2. Create multipoint system that allows multiple points to be connected, there is no filter or selection about who gets which message.
-- 3. Create a system in which a central system decides which modules are communicating, this allows for more or less multiple can-busses on the same wireless network
- Started with research about difference between ESP8266 and ESP32
- Started research on peer to peer and client-server

### Sprint 13
- Found while iterating on existing code that esp 8266 spi slave skips the first two bytes and can only receive 32 bytes. 
- Started looking into the esp 32 
- Installed the ESP-IDF
- Created a working prototype with esp 32

### Sprint 14 
- Created a working version 
- got code on master 
- Almost finished with the research document 

### Sprint 15 
- New fixes for the demo
- This is all on the master branch by now
- created a conectivity diagram
- updated existing diagrams
