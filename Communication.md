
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
| 1 |[Description](#1.-Description)  |
| 2 |[Interface description](#2.-Interface-description)  |
| 3 |[Research](#3.-Research)  |
| 4 |[UML Diagrams](4.-UML-diagrams)  |

## 1. Description
The external communication module is responsible for the following communication types:

-   Robot to robot
-   Robot to base station
-   Base station to robot

#### Robot to robot communication

The module should facilitate intercommunication between robots and provide a generic and reliable addressing mode.

#### Robot to base station communication

The module should provide a reliable method of communication to the base station. The base station aggregrates data from multiple sources into one view. The module will be designed such that it has congestion handling to allow for the central collection (or relaying) of data.

#### Base station to robot communication

The base station support direct remote control of an individual robot. This means that it will issue control signals to robots. These signals are prioritized over generic communications since it is sensitive to latency.

## 2. Interface description
#### Input
-   When receiving: A message from the ether.
-   When sending: A message to send.
#### Output
-   When receiving: The received message is given to the internal communication system.
-   When sending: A message is send out to the ether.


## 3. Research

### Management summary
TODO: create management summary

### Table of contents
1. [Selected available wireless protocols](#1.-Selected-available-wireless-protocols)
2. [Research question](#2.-Research-question)
        2.1. [Main question](#2.1.-Main-question)
        2.2. [Sub questions](#2.2.-Sub-questions)
3. [Methods](#3.-Methods)
4. [Researched technologies](#4.-Researched-technologies)
5. [Theory](#5.-Theory)
6. [Field](#6.-Field)
7. [Results](#7.-Results)
8. [Summary and Conclusion](#8.-Summary-and-Conclusion)

### 1. Selected available wireless protocols
1.  IEEE 802.11 b/g/n (Wifi)
2.  LoRa
3.  Enhanced ShockBurst (ESB)

### 2. Research question
#### 2.1. Main question
Which of the selected available wireless protocol provides the most bandwidth, smallest amount of packet loss and the least amount of latency when communicating 50 meters or further on an embedded device?

#### 2.2. Sub questions
1.  Which of the selected available wireless protocols provides the most bandwidth when communicating 50 meters or further on an embedded device?
    
2.  Which of the selected available wireless protocols provides the smallest amount of packet loss when communicating 50 meters or further on an embedded device?
    
3.  Which of the selected available wireless protocols provides the least amount of latency when communicating 50 meters or further on an embedded device?

### 3. Methods
**Datasheets:**
In order to find the specifications for each module we will use, and reference the datasheet as supplied by the manufacturer.

**Prototyping:**
In order to find, as an example the maximum range of an certain module it is best to do some tests in the field. Since most datasheets specify the maximum range based on the best possible conditions, which you can almost never replicate in the field.
Tests such as:
-   Maximum range in a line of sight    
-   Maximum range without line of sight

will be performed in order to have a reliable comparison

### 4. Researched technologies
There are many different technologies that allow wireless communication within an embedded context. To limit the scope of this document, three technologies are chosen for research. These three technologies could answer the main question.

**IEEE 802.11 b/g/n**
802.11 describes a family of protocols that allow for half-duplex modulated communication using the same basic protocol. 802.11 employs a technique called carrier-sense multiple access with collision avoidance (CSMA/CA) to avoid mid-air collisions of packets in-transit.

This protocol is a prime candidate because of its wide use in many different industries. The protocol is well developed and understood, and many specializations of the protocol exist for specific use cases.

**ESB (Enhanced ShockBurst)**
This protocol is a enhancement over the older ShockBurst (SB) protocol. ESB is

developed by Nordic Semiconductor. It offers dynamic payload lengths, acknowledgements and automatic resending on error. It also mandates the use of CRC for error detection ("Timing Enhanced Shock Burst protocol nRF52 - Nordic DevZone", 2017).

**LoRa**
LoRa is a wireless protocol that utilizes the license-free sub-gigahertz frequency bands, such as 169, 433 or 868MHz to send long range transmission (over 10 kilometers) without using too much power (Sanchez-Iborra, 2017). "LoRa is an abberviation [sic] of "Long Range", which also summarizes the key advantage of the wireless technology." ("LoRa Gateways and Concentrators", z.d.)

### 5. Theory
### 5.1. IEEE 802.11 b/g/n
#### 5.1.1. Reliability
Protocol reliability with 802.11 b/g/n is measured in the amount of frame errors (the frame error rate). A frame (or datagram) is a basic transfer unit within a packet switched network. The protocol tries to reduce the frame error rate by implementing error detection and recovery mechanisms such as:

-   Automatic Repeat reQuest (ARQ); also known as automation repeat query, is a error-control mechanism that requires receivers to respond with an "ACK" (acknowledgement) packet (Fairhurst & Wood, 2002). 
-   Forward Error Correction (FER); also known as channel coding, tries to reduce the frame error rate by using an error-correcting code. This allows the receiver to detect and repair a limited amount of errors. This mechanism makes the trade-off of a larger frame against requiring a reverse channel to require retransmission (Davis, 1998).
    
Murray, Koziniec, en Dixon (z.d.) describe multiple causes of packet loss in a 802.11 wireless network:
- **Head-on Collisions**
802.11 networks use a CSMA/CA (Carrier-Sense Multiple Access / Collision Avoidance) protocol called Distributed Coordination Function (DCF) where, when a collision is detected, all stations seeking access to the medium will pick a random number and count down to zero. When two stations pick the same random number, no sensible data will arrive at the destination. 

- **Hidden nodes**  
 Transmission errors can, theoretically, occur due to two stations not being able to overhear each other's transmissions. Because the carrier sense range if often higher than the effective transmission range, this is generally not an issue in practice.  
      
-   **Background interference**  
    Background interference can occur by other non-802.11 networks that coexist on the same radio spectrum, like Bluetooth or Zigbee. There are also many other interference sources, like microwaves or cordless phones ("20 Myths of Wi-Fi Interference: Dispel Myths to Gain High-Performing and Reliable Wireless", z.d.).
    
-   **Aggressive rate control**
    Wireless links modify the transmission rate by changing the Modulation and Coding Scheme (MCS). The modulation describes the number of bits per symbol and the coding determines the amount of FER. While there are multiple open source rate control algorithms like Onoe (Pal, R Kundu, Basu, & K Das, z.d.) and Minstrel (Fietkau & Smithies, 2016), many algorithms are not publicly available. It's difficult to know what the precise usage is in current 802.11 networks, it is likely most algorithms will allow or cause a degree of packet loss (Murray, Koziniec, en Dixon (z.d.).

These causes of packet loss are highly implementation and situation dependent. The only way to find if this protocol is truly reliable is by trying it in practice.


#### 5.1.2. API
The 802.11 standard uses so called frames to send data, each frame consists of a MAC header, payload and frame check sequence.

![](https://lh3.googleusercontent.com/kP_C5hBA8Qjm1BRReVSCuQd_biT0P8Kydcb0ebk7tiGpFS4u2H1-FeCfnjkkfH5-u-xqlZz2syUrC3TYqlM8T9ceB9vSDRpMu_Vb0CfO7_QtnApz8FOWjl6iv8rO4LaFnn7OwC8w)
The first two bytes of the frame consists form the frame control this specifies the form and function of the frame, this part is broken down in the following sections:

**Protocol version**  Two bits which represent the version, currently set to 0
**Type**  Two bits identifying the type of frame.
**Subtype**   Four bits which provide extra identification for which type it is. Type and subtype are always used together.
    **ToDS**  1 bit indicates if a frame is headed for a distribution system.
    **FromDS**  1 bit indicates if a frame is coming from a distribution system.
    **More Fragments**  1 bit indicates when a packet is divided into multiple packets for transmission.
    **Retry**  1 bit is set when a packet is being retransmitted, for as an example packet loss. This aids in the elimination of duplicate frames.
    **Power Management**  1 bit indicates the power management state of the sender after completing a frame exchange.
    **More Data**  1 bit is used to buffer frames which are received in an distribution system.
    **Protected frame**  1 bit, is set when the frame uses an encryption algorithm like for example the most common one WPA2.
    **Order**  1 bit is only set when the strict ordering delivery method is being used.

The next two bytes are reserved for the Duration ID. This field can have one of three options: Duration, Contention-Free-Period or Association ID.

The 802.11 standard can have up to 4 addresses. Each field can have a MAC address, which are 6 bytes in length.
**Address 1:** The receivers address.
**Address 2:** The transmitters address.
**Address 3:** Used for filtering by the receiver.
**Address 4:** Used for frames transmitted between access points or intermediate nodes.

  The **Sequence Control field** is two bytes in length and identifies the message order. The first four bits are used for the fragmentation number. The last 12 bits for the sequence number.

  The (optional) two byte **QoS Control** field are used in Quality of Service frames. This field is introduced in the 802.11e standard.

The **Frame Body**, also known as the payload is a field of variable size (between 0 to 2304 bytes) and contains information from the higher layers in for example the OSI model.

The (optional) four byte **HT Control** field is always present in a Control Wrapper frame, QoS Data and management frames. This field is introduced in the 802.11n standard.
 
The **FCS** (Field Control Sequence) frame is 4 bytes in length is used for integrity checks in frames. This field is calculated when frames are about to be send. When receiving a frame, the FCS will be recalculated, if they match it is assumed that the frame is not distorted during transmission.

#### 5.1.3. Speed
The speed of the 802.11 depends on the version that is being used. The speeds can vary from 11Mbps for the 802.11b, 54Mbps for the 802.11g and 130Mbps for the 802.11n. The speed of the three 802.11 versions can also be turned down to counteract quality deterioration.

#### 5.1.4. Latency
The latency of the 802.11 standards can vary from the 2.4GHz mode used by 802.11b, 802.11g and 802.11n. And the 5GHz mode used by the 802.11n. The average latency on 99.5% of the occasions for 2.4GHz is less than 10ms. And for the 5GHz it is less than 5ms.

#### 5.1.5. Range
The maximum range for the 802.11b and 802.11g is 38m indoors and 140m outdoors, while the 802.11n has a maximum range of 70m indoors and 250m outdoors.

#### 5.1.6. Frequency
The 802.11b, 802.11g and 802.11n use the 2.4GHz frequency but the 802.11n has the option to use 5GHz frequency.

#### 5.1.7. Bandwidth 
The 802.11b and 802.11g uses 20MHz bandwidth but the 802.11n can use 20MHz or 40MHz bandwidth depending on the frequency with higher frequency meaning higher bandwidth.

### 5.2. ESB
#### 5.2.1. Reliability
ESB supports supports a couple mechanisms that improve reliability over the basic SB protocol:

-   Auto Acknowledgement; the protocol implementor (e.g. the hardware) will take care of responding with an acknowledgement packet to the senden upon correct reception.
   -   Auto retransmit; if the sender doesn't receive an acknowledgement from one or more receivers, the packet will be re-transmitted automatically.
    
Both of these features can be enabled or disabled on a packet-by-packet basis. Packets contain a CRC that the receiving side will check. If the CRC doesn't match, a acknowledgement is not send, triggering the sender to retransmit if configured to do so. The amount of times the protocol can retransmit a given message is also configurable (Nordic Semiconductor, z.d.).

#### 5.2.2. API
The Enhanced ShockBurst protocol (ESB) uses the following structure:
![](https://lh5.googleusercontent.com/SG3vdcT_Y-m26HrXfglbJFW0hyWRz6SaN1hZppBUcRTo6uiYeGmJ4Ybc6HcuxMMo9lXHNWwha7o50YnRE7UmQTzyiRPDlhLeumX__u4fCPP8jWUqXA0C_h0S8smLOoYMniHqaN6W)
The PCF (Packet Control Field) brakes down into the following:
![](https://lh6.googleusercontent.com/SMm9B4S15Lc1Y93vM4f4UIIA7HtvltIskb8AfiamWtOB8TFSAEjGDNRHzIa4IVR61UZazWp9TWJ42uMGfcuuNfzIkqjU2g28d4Zk20gRo0P4eYppSmLiTYhuYYOFT9WpKMZCrsSQ)
The main difference between Enhanced Shockburst (ESB) and ShockBurst (SB) is that ESB can have an dynamic length payload whereis the by SB both the sender and receiver needed to have the same packet length configured.

#### 5.2.3. Speed
Enhanced Shockburst (ESB) has the ability to be switched to three different speeds. 250Kbps, 1Mbps and 2Mbps.

#### 5.2.4. Latency
Enhanced Shockburst (ESB) has a maximum latency of 1.5ms.

#### 5.2.5. Range
Enhanced Shockburst (ESB) can reach ranges of more than 800m.

#### 5.2.6. Frequency
Enhanced Shockburst (ESB) operates on a frequency of 2.4GHz

#### 5.2.7. Bandwidth
Enhanced Shockburst (ESB) has 1 or 2 MHz of bandwidth depending on the speed with 250Kbps and 1Mbps having 1Mhz bandwidth and 2Mbps having 2Mhz bandwidth.

### 5.3. LoRa
#### 5.3.1. Reliability
LoRa's primary use case is supporting many simple sensors in a wide area. LoRa can be considered if losing 5% - 85% of all data is okay. LoRa doesn't have a acknowledgement system by default; implementing such a mechanisms would severely impact LoRa efficiency en effectiveness. This is due to distance covered and due to the fact that most LoRa modules are half-duplex.

#### 5.3.2. API
LoRaWAN is a media access control protocol for wide area networks. It operates in a unlicensed radio spectrum for each region LoRa operates on a different frequency

**Europe:** 863-870 MHz
**US:** 902-928 MHz
**Australia:** 915-928 MHz
**China:** 779-787 and 470-510 MHz

LoRaWAN specifies three device types, Class A which all devices must implement and Class B and C which are extensions on Class A which are to the specifications to Class A.

“**Class A** devices support bi-directional communication between a device and a gateway. Uplink messages (from the device to the server) can be sent at any time (randomly). The device then opens two receive windows at specified times (1s and 2s) after an uplink transmission. If the server does not respond in either of these receive windows (situation 1 in the figure), the next opportunity will be after the next uplink transmission from the device. The server can respond either in the first receive window, or in the second receive window, but should not use both windows.” (LoRa Alliance. (2019, March 8). LoRaWAN)

“**Class B** devices extend Class A by adding scheduled receive windows for downlink messages from the server. Using time-synchronized beacons transmitted by the gateway, the devices periodically open receive windows.” (LoRa Alliance. (2019, March 8). LoRaWAN)

“**Class C** devices extend Class A by keeping the receive windows open unless they are transmitting, as shown in the figure below. This allows for low-latency communication but is many times more energy consuming than Class A devices.” (LoRa Alliance. (2019, March 8). LoRaWAN)

**Addressing:**
“Devices and applications have a 64 bit unique identifier (DevEUI and AppEUI). When a device joins the network, it receives a dynamic (non-unique) 32-bit address (DevAddr).” (LoRa Alliance. (2019, March 8). LoRaWAN)

#### 5.3.3. Speed
LoRa reaches speeds of up to 0,03 Mbps. With this tradeoff in lower speed LoRa achieves very high ranges and low power consumption.

#### 5.3.4. Latency
Due to LoRa being slow and working over long ranges the latency is pretty high compared to other communication methods sitting at 2000ms.

#### 5.3.5. Range
LoRa makes up for its low speed and high latency with its very high range being able to reach up to 100km.

#### 5.3.6. Frequency
LoRa operates on the frequency of 868MHz.

#### 5.3.7. Bandwidth
LoRa has a bandwidth of 7MHz.

### 6. Field
**TODO: Field tests, pictures etc**

### 7. Results
**Need to be filled in**

### 8. Summary and Conclusion
 Considering the different protocols and test results, we recommend that the 802.11 b/g/n protocol is used during the project for intrasystem communication.

## 4. UML diagrams
To be made in a later stage