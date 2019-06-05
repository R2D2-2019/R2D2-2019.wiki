# Module Manual Control

All robots need a type of controller to be given instructions. But we don't want to build a unique controller for every robot. So we are going to make universal controllers to manually control the robots.

| Index | Subject |
| -- | -- |
| 1 | [Description](#description) |
| 2 | [Interface](#interface) |
| 3 | [Research](#research) |
| 4 | [UML diagrams](#uml-diagrams) |
| 5 | [Development log](#development-log) |

---

## Responsible Persons
> Tony(Researcher) 

> Marty(Researcher)

> Jasper P(Researcher)

---

# Description
A module that reads what type of button is pressed from a PS2 controller and which direction the analog sticks are pushed. The module also read from a "Trust Formula race master" wheel which direction its pulled, which of its pedals is pressed and from a PC keyboard.

## User stories
As an operator I want to control the robot on the computer and on a controller.

As an operator I want to control different robots with the same controller.

As an operator I want no noise in sending data to the robot.

As an operator I want an easy to use controls for the robot.

As an operator I want to use different kinds of controllers.

---

# Interface

## **Input**

## PS2 controller
### Low level
A PS2 controller sends and receives bytes at the same time(full duplex).
The clock is held high until a byte is to be sent. It then drops low (active low) to start 8 cylces during which data is simultaneously sent and received. When the clock edge drops low, the values on the line start to change. When the clock goes from low to high, value are actually read. Bytes are transferred LSB (least significant bit) first, so the bits on the left (earlier in time) are less significant.

### High level
Packets exist out of 3 header bytes and then 2, 6 or 18 bytes for commands and controller.

#### 1. Command byte:
The first byte is always 0x01
The second byte is 0x41 to find out which buttons are included. only works when in config mode. 0x42 is the main polling command. 0x43 is to enter/exit config mode. 0x44 is to switch to analog or digital(The 4th byte is 0x01 for analog and 0x00 for digital. If the 5th byte is 0x03 locks the controller). 0x45 for more info which controller it is(Only in config mode).
Third byte is always 0x00

#### 2. Data byte:
The first byte always 0xFF
The second byte is 0xnm where n can be 4 for digital mode, 7 for analog and f for config/escape. m is how many 16 bit words follow the header
The third byte is always 0x5A

if the packet is 5 bytesthe post header bytes are only the buttons per bit.
if the packet is 9 bytesthe post header bytes are used for settings and info.
if the packet is 21 bytes the post header are first 2 bytes for vibration then 4 bytes for analog sticks then per byte one button.

### Wiring

https://www.instructables.com/id/PS2-Wire-Controller-and-Arduino-control-LEDs/ 
<a href="https://drive.google.com/uc?export=view&id=1OuE0sthQBkQcobmYOk6S39BYwn89IczX"><img src="https://drive.google.com/uc?export=view&id=1OuE0sthQBkQcobmYOk6S39BYwn89IczX" style="width: 500px; max-width: 100%; height: auto" title="https://www.instructables.com/id/PS2-Wire-Controller-and-Arduino-control-LEDs/" /></a> 

<a href="https://drive.google.com/uc?export=view&id=1yFjbkDBgv5ZVk58ldvXr9xWiDackt7Ro"><img src="https://drive.google.com/uc?export=view&id=1yFjbkDBgv5ZVk58ldvXr9xWiDackt7Ro" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a> <br>
The resistor in the circuit for the data line is a 1k ohm resistor. This is needed because because the data line is only able to connect to the ground. This way the state of the line is able to be changed to transfer the data.

Wiring | Usage
------ | --------------------------
Brown  | MOSI  data                     
Orange | MISO  command                   
Grey   | Vibration Motors 7-9 Volt 
Black  | Ground                    
Red    | Power 3.3- 5 Volt         
Yellow | Slave select             
Blue   | Clock 100-500 kH/z       
White  | Unknown                  
Green  | Acknowledge

### Test library
The wiring must be done correctly to get working PS2 controller output. The wiring given in the above diagrams are tested using the following library: https://github.com/madsci1016/Arduino-PS2X <br>
Keep in mind that the given library uses <avr/io.h> therefore the library is only usable on AVR chips. The library works using the arduino UNO, other chips/boards might work but are not tested yet. <br> 
[Download](https://drive.google.com/open?id=15HHlkwqIRM-1d5hh5VP6HDxy72f2vBoG) <br>
[Details](https://drive.google.com/open?id=1P_l-oY6SCnlBr6sXZydwzD24ZXC0zEvttKsjgb7_pp8)

## Trust Formula
### Connection of cables inside the steering wheel
Color inside connector | Game port pin | Button / Joystick                       | Gameport name
---------------------- | ------------- | --------------------------------------- | -------------- 
Black                  | 2             | Left upper button <br> Gear shift up    | Button 1   
Brown                  | 7             | Right upper button <br> Gear shift down | Button 2     
Red                    | 10            | Left down button                        | Button 3      
Orange                 | 14            | Right down button                       | Button 4      
Yellow                 | 3             | Wheel                                   | Joystick 1 X  
Green                  | Not connected | Not connected                           | Not connected            
Blue                   | 11            | Not connected                           | Not connected            
Purple                 | 6             | Pedals                                  | Joystick 1 Y  
Gray                   | 1             | VCC                                     | VCC           
White                  | 4             | Ground                                  | Ground        

### Connection of cables inside the game port connector
|    | Steering wheel |                | Pedals       |             |
|----|----------------|----------------|--------------|-------------|
|    | Color Cable    | Actuator       | Color Cable  | Actuator    |
| 1  | Black          | VCC            |              |             |
| 2  | Brown          | Button 1       |              |             |
| 3  | Red            | Steering wheel |              |             |
| 4  | Orange         | Ground         |              |             |
| 5  |                |                | Brown        | Ground      |
| 6  |                |                | Yellow/Green | Data Pedals |
| 7  | Yellow         | Button 2       |              |             |
| 8  |                |                | Blue         | VCC         |
| 9  |                |                |              |             |
| 10 | Green          | Button 3       |              |             |
| 11 | Blue           | Not connected  |              |             |
| 12 |                |                |              |             |
| 13 | Purple         | Not connected  |              |             |
| 14 | Gray           | Button 4       |              |             |
| 15 |                |                |              |             |

### Connection of pins on Arduino
| Gameport pin | Arduino pin |
|--------------|-------------|
| 1            | 3.3V        |
| 2            | 2           |
| 3            | A0          |
| 4            | Ground      |
| 5            | Ground      |
| 6            | A1          |
| 7            | 3           |
| 8            | 3.3V        |
| 9            | 3.3V        |
| 10           | 4           |
| 11           | A2          |
| 12           | Ground      |
| 13           | A3          |
| 14           | 5           |
| 15           | 3.3V        |

### Arduino shield diagram
![](https://drive.google.com/uc?export=view&id=1stWTiiJCIlS5UOg8LQmbriK_DiE7emu9)

Fritzing bestand: https://drive.google.com/file/d/1xDFCwHwfHwnv5H3i32u6ML6j-KRMsCbn/view

<img src="https://drive.google.com/uc?export=view&id=1KZ5Px8nDHRbHnWduMcPK6sxSMA5RnQTi" width="400" height="300" />

## **Output**

## Can bus packet

The current packet of the manual control contains every movement the moving platform can do, so this packet could/should be used by other modules to move the robot/moving platform. Manual Control and Moving Platform have there own frame, because of robOS between the 2 modules. However the frames are the same besides the name and id. <br>
The frame_id of the packet is:
```C++
MANUAL_CONTROL,
```

And the struct looks like this:
```C++
    struct frame_manual_control_s {
        // A value between -100% & 100% 
        int8_t speed;

        // A value between -90 & 90 (degrees)
        int8_t rotation;

        // state of the brake button
        bool brake;
    };
```
Currently the struct contains 3 attributes. If needed the struct could be extended with more attributes. <br>
**Attributes:**
+ **speed**
   + Should get data from a Axis/potmeter/slider. 
   + Is how fast the robot will move forward or backward. 
   + How fast a certain percentage is, will be decided by moving platform.
   + Negative values are for moving backwards and positive values for moving forward.
   + The values should be between -90 & 90.
+ **rotation**
   + Should get data from a Axis/potmeter/slider.    
   + Turn radius of the robot.
   + Negative values are for turning left and positive values for turning right.
   + The values should be between -100 & 100.
+ **brake**
   + Should get data from a button.
   + If pressed returns true.

**Formula**
The incoming data of the steering wheel can be converted to the correct format with the following formula: <br>

value = ((current_value - lowest_value) * range / (highest_value - lowest_value) - (range / 2)) <br>

+ current_value = incoming data of controller <br>
+ highest_value = highest value, when axis is moved to one side. <br>
+ lowest_value = lowest value, when axis is moved to the other side. <br>
+ value = value between the min and max range (e.g. between -100 & 100). <br>
+ range = is the length between the min and max range (e.g. between -100 & 100 is a range of 200). <br>

**Thresholds** <br>
Some thresholds are added to improve usage of the Trust wheel.

The inaccuracy of the Trust wheel: <br>
- You will almost never drive exactly straight. <br>
- Move slightly backward or forward while you are not pressing the pedals. <br>
- Going slightly above the chosen max or min value. <br>

When steering left or right the value will stay zero when it is between the range of -15 and 15. <br>
When the pedals are slightly pressed, between -5 and 5 the value will stay zero.

# Research

## Strust Formula 1 test

In these tests the steering wheel was tested on the following:

+ Accuracy of the steering wheel output.
    + buttons
    + pedals (axis)
    + wheel (axis)
+ If the used formula works correctly.
+ If the formula can be improved.

[Document of testing the steering wheel](https://docs.google.com/document/d/15ycRdl8y3MpueoPI0O52aFo5GHAjpxVm-L-kXFEuThk/edit)

## Why do we need to make an own controller?
The project owner told us to not make an controller, but to use an existing controller to connect with a
pc. More research and time are required for designing, creating and testing a custom-made
controller. With an existing controller you only need to research what the format of the output is and
decode the data on the pc. While you can make a controller with cheap components, you can buy
USB-controllers at web shops for a low prize.
## How do we make the data packages the same?
# TO DO

## Does libusb work with an Arduino Due?
We can't communicate with the Arduino Due using libusb. When you print the list of connected devices, you can find the Arduino Due However, Windows sees the Arduino Due as a COM-port. A solution for this is using a library for serial communication.
## PS2 controller
### How does a PS2 controller work?
For a handheld game controller all buttons have a tiny curved disk that is very conductive. It pushes against a strip which than raises the level of conductivity of the strip. With this technology it has a small sense of pressure-sensitivity. The input of a 2-axis joystick is how much the potentiometer resistance is measured with a 5k ohm as center. [1] 
## Trust Formula 1
### How are the buttons and steering wheel of the Trust Formula 1 steering wheel connected to the game port?
On internet is no information about the connection between the buttons and the controller, so we have to find out our self.
The first thing that was tried is connecting the game port following the scheme found on wikipedia [5]. This didn't work, the Arduino couldn't read the buttons and potentiometers properly. The next thing tried was opening the wheel and pedals, this dit work. With help of reverse engineering a table is constucted with all the connections.


# UML diagrams

![Controller interface](https://cdn.discordapp.com/attachments/555768357773901834/585784347064532992/controller_interface.png)

This diagram describes the controller interface. [click here](https://www.draw.io/?lightbox=1&target=blank&highlight=5C5C5C&edit=_blank&layers=1&nav=1&title=controller%20interface#R7Vxtb9s4Ev41BtwDUujFUuyPidPt3SG7G2wWu939YtASbbOhRJ1E1XZ%2F%2FZIiqTdStpLICXpQEdTiiKQozsNnZji0J%2B4yOnxOQbL7mYQQTxwrPEzcu4nj2P7MYh9cchQSx%2FLnQrJNUShrVYJH9B1KoWy4zVEIs0ZFSgimKGkKAxLHMKANGUhTsm9W2xDcfGoCtlATPAYA69I%2FUUh3Qjp3riv5vyHa7tSTbX8h7kRAVZZvku1ASPY1kftp4i5TQqi4ig5LiPnsqXkR7X7quFsOLIUx7dMA%2Bjj%2FAn%2F5mv3xa3x1%2B%2F2P8Ot%2FPl3JXr4BnMsXZhNJU4IxTFcopjDdgADKF6BHNSvZHkUYxKx0u2H1H%2BUdm5UBRtuYXQeQt2aCbzCliE3ojbxBScKkwQ7h8B4cSc4Hn1EQPKnS7Y6k6DvrFmDZJ7udUokNx2%2FUeOQtmdhi0hRmrM6DmhG7JfoZHBoV70FGpSBgLwySDK3L14hAukXxLaGURLKSPuFq9tgbwkNNJBXwGZII0vTIqsi7C0%2B0kKvhyp%2FNhGBfYcv1JGB2NVwxyElMSzxvy74rlbMLqfVnIMDREDBx2Kta65y9eswuJu4N%2Bx%2FGeTRhc%2B%2B4tpgLXifDbHGmp%2Bt8JceM6f%2FpdC26J6s9OK769AgCis6NDMVJTleiZlZWrUsn3q018e4aLVsoZ0qlBfpS8gSXBBMG57uYCNgjjFsihXwMN7QT91kCAhRv74s6d7NK8ptUNhcR1naDC7LYoTCEMccsoYACAVA%2B2oSw5VmAwbst3sVZWh%2B94o2WrGxXZfbHq6d0yeaCpgAV8IUM%2FXvIV4AB2Ce54jzaFdn7%2FcBtW7MLgds1gLulZIwK5QklK4q3X6ThiOkKw0qlv3ON313ZmtpdXe2uQcUYrCF%2BIBkq8OrepaJuS%2FXvpV3btfqp91LMNetgri2kq5K9puJqFYMIljwgZB%2BKMmtnWdUd5ltoZMI7LIlpKq6aHQqZqcM8zhg4YMhdlB1IjX3XKHKqrpv9K6npCWULMRFLZ3JjGR%2Bjcey0Ken7Sp3vURLztCDaGu3y6w9lWdaTIx1Jd%2BBlOe%2B3LBfW69clycPvSfaX9xv%2B27oP%2F5t8Xm9vrq41ncKQ%2BdSyyKZkR7YkBvhTJWUTncchDOU0V3XuScGhnEK%2FQkqP0gkEOSXcDaSRchFhHN5wd58V15hwl5CLfkJ86EWf8IDoF37N9CNKf9Xu3B3qhWPD4%2BOj7%2FS5pSgjeRrAE3qUjh9zZNlKOadvXbkpxICib81xDM6onsaoGYUwZQtltd9BiFe14CAYg4KBggK1OFVQ4HoLbQXbvmEFu5dym65Ht6kvP3u9td3tFBuVO4DXZGTn%2Bbuw8wvI9yyjD8jOix%2BBnRfaqkwyZ6TkS1CyM29t1PTmZH8Ar8oMva6NGuaKg4iriqNhnVe7HbJsgMXoYxsX1uAcruoNDwZ933a00ENp13Pe10IvfkALHSIQkTj8fYfihp2WoZl8rG0Pa7Ztt6fdXryn3bb1XciKmsUmiODrfI1RwEG2x2jNZe5NliDB6bXtlu4N69HcDxOBlVa8RgG%2BMS1jXWpz0zbtbrp1c59BzBOeytrXQJOgeMVVVkdKs2mAn17UMEIZ6WrIVn53O8b1L3ogQ1FM9pgnafs%2FlhmLONswhzgFtGpX24ktNiRHn%2BhkpOP2XkTdTpFxzSwutWth69tXo1M0mHptpycnXowRfWMAVBjQh0dpT6clo%2BhEueQTY7hdkKG6iWKd7zoaClIzN6zz1rK4ceYvF0kSnbqK3MsHLd%2ByTxGFKxCHqxSCcBpwOHCoMwO64hdxHq1X6yOFWVGh5yh6%2Fqmn8UHPi8eFDMrF%2FAiMDvq01lNQLB5S5ZO%2BEQYczQig4Gkq0nnl6KomWp7PFUAq559P3bR6ckCiiE121UF5azw%2BcEHK0VNZZsq52KaLaSfcx%2BKtxSebkpyzi7%2BVUvWpcNHMz66yFzjw1ms885ljxtuP6qz76mig8tZnvq0H7Ndv6nnMjaaJD7mRA%2B8VxI20YV6CvWljZti%2FMcHhcrtz%2Bk69gMNxhMPbw8HXjcjbwsExbdY%2B04jUTy6%2BgwmZ%2FZ%2BZEKd9DtfWz%2BHaM5MJuRhIutI7hqNUI0OcYohnwEEZjJ7KvxxDmM6pGo46q%2BIIgGEBoMzBuwHA1Xeq3jDno66LjE%2BZ%2F%2BnI%2BbDCA0wRe2%2BeRpB5IDYHX%2BoF0dPcvVaCqrOidKyX2t11EnwrZ%2FSKfI5s%2BkDErsuhCQNlFbz5otmFSEjJVpXKtY7aX%2FPwXK%2FZkUhYaR3dpCk41qrJtdM54HnHgLvGpdWX46qgK0ZQAbmc3Fdg29LIDaNys6rY4hFO0DpVjg%2FlSYY1vxdyXESo2LZv1zJJ2s7QDiT8MgApG%2BLtfocofExAkVTcpyBprofXeBalJ6FUXeMSk7dpW5c6fqt7mxEJcwz5OZB2pnENMriqbo%2FpRAUCTeMGXHS6l3Y7nzhXh3dqoHCufR0V8wEMjBEUundZnRsrYWH%2B6t8YmvaCRPdafE7GzIiKIdwO4%2FDGr0ddTrmGU0TmJX8h3XZ9OypJSQCzbNpOn4xre1D1G06QvO3a9t4loigjARFGlLHAuTigPH02m89r0YiKTPrHIsZI4ezpslMr6OKHws2%2BuhaN%2BO0vbHVEI88NIsoN0vJBc%2FdkFKGPrNng1WGEebmZcixthFcHEiUvNb8xUEfq2cXQi9JeBreT2xZn8eacdD6vrI%2B%2Brc4HlykyUXwlJH2rHT%2FO%2BkFS62k2O9dTR4Rc9aQqks0mg406gyFOT%2BPYHz%2F%2Bqx521sDn%2Fy%2Fnv%2BRRREpXRWRbGFfbSw4iVpX3O2PVIlypGbkaWM9AcS3jF%2BER8bMn24LJlY1mDvym%2BKcCOXka1yuHIX89RT59Uv5myYvs4vw0Pu1BsFhuK7QgfnlYqLl5t%2B%2B3Gqmtdci6rebSwD5jq29AbuvCxCtB4HltnrNa7lR%2FQmpv2c1aPQ20Zedr1CyPM3SNzPPbQH9uA8853UB%2F92aD59pzVqx%2B1UhUr34cyv30Dw%3D%3D) for the diagram

# Development log

## Sprint 12
Created a [diagram](https://drive.google.com/file/d/1vZuhMsqnRnA-Gt3jGXj3i7Q5JDefaiET/view) for the controller interface.

## Sprint 11
Updated information about the steering wheel formula. 
Added information in research about the steering wheel tests.
PS2 controller does not work yet.
In the interface research we have a concept table of output types and looks at other existing libraries

## Sprint 10
Updated can bus packet based on some changes, because of robOS. Manual control and Moving Platform now have there own frame and added the thresholds to the steering wheel. Wiki about can bus packet is updated.

## Sprint 9
Added frame type: Movement_control. The frame type is not really specific for manual control but more something between moving platforms,manual control and for potential modules that need to control moving platform. If needed the struct could be expanded with some extra items.
Demo between moving platform and manual control has been made and works.
Steering Wheel is done, Some changes are probably needed when the universal interface of manual control has been done.


## Sprint 8
Checked the current wiring of the PS2 controller and adjusted where needed. <br>
Added a circuit diagram and additional connection information to this wiki page. <br>
Tested the PS2 controller circuit using the following library: https://github.com/madsci1016/Arduino-PS2X <br>
Tried using hwspi, but with **no** succes!

Wrote code for the data of the steering wheel controller.

## Sprint 7
Entered development log in this wiki page. <br>
Added additional methods for the serial communication class. <br>
Wrote code for a SPI bus for the PS2 controller and wrote code for knowing what button is pressed. <br>
Soldering new connector to pedals so steer can be connected. <br>
Analyzing code previous team.

## Sprint 6
Shield for Trust Formula (game port) constructed. <br>
Soldering grounds to pot-meters and soldering game port connector.

## Sprint 5
Solder a connector for a PS2 controller to Arduino. <br>
Research about connection of Trust Formula and game port.

## Sprint 4
Entered research in wiki. <br>
Made a way to read information of a PS2 controller.  <br>
Added a layer on top of [this](https://github.com/manashmndl/SerialPort) library for easy serial communication between the Arduino and the PC.

## Sprint 3
PO chose we use PS2 controller and a Trust Formula gaming wheel and pedals. <br>
Research what input is of PS2 controller and Trust Formula.

## Sprint 2
Made a recomendation list. <br>
Added a USB-controller library for reading controller inputs. This library uses the [libusb](https://github.com/libusb/libusb) library. <br>
Researching polling/pushing of button press.

## Sprint 1
Checked for USB controllers. <br>
Made designs for self made controllers

---
## Sources
[1] Lu, W. (2003). Evolution of Video Game Controllers. Retrieved March 8, 2019, from https://web.stanford.edu/group/htgg/cgi-bin/drupal/sites/default/files2/wlu_2003_1.pdf

[2] Tyson, J. (2018, 28 June). How PlayStation 2 Works. Retrieved March 4, 2019, from https://electronics.howstuffworks.com/ps2.htm

[3] Anarion. (2010, 7 January). Introduction To Using LibUSB-1.0 - C++ Tutorials | Dream.In.Code. Retrieved March 9, 2019, from https://www.dreamincode.net/forums/topic/148707-introduction-to-using-libusb-10/

[4] Ada L0ve Lace & Djack. (2014, 9 February). DS4-USB - PS4 Developer wiki. Retrieved March 10, 2019, from https://www.psdevwiki.com/ps4/DS4-USB

[5] Wikipedia contributors. (2019, 4 March). Game port - Wikipedia. Geraadpleegd op 5 april 2019, from [https://en.wikipedia.org/wiki/Game_port](https://en.wikipedia.org/wiki/Game_port)