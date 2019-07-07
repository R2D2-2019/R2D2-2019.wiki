# Module Manual Control

All robots need a type of controller to be given instructions. But we don't want to build a unique controller for every robot. So we are going to make universal controllers to manually control the robots.

| Index | Subject |
| -- | -- |
| 1 | [Description](#description) |
| 2 | [Interface](#interface) |
| 3 | [Research](#research) |
| 4 | [UML diagrams](#uml-diagrams) |
| 5 | [Gettting Started](#getting-started) | 
| 6 | [(Unit) Tests](#unit-tests) | 
| 7 | [Development log](#development-log) |

---

## Responsible Persons
### Current team
> Jordy (Code & Research)

> Bas (Code & Research)

> Vera (Code & Research)

### Previous team
> Tony(Researcher) 

> Marty(Researcher)

> Jasper P(Researcher)

---

# Description
This module will make it easier for other modules to use controllers to manually control their module. We will support multiple types of controllers so the rescue workers can use whatever controller is most suitable for their task. 

We support multiple controllers by mapping them all to the same controller, [the "R2D2 controller"](https://github.com/R2D2-2019/R2D2-2019/wiki/Manual-Control#uml-diagrams), this controller is based on the buttons of a Xbox 360 controller. Every controller will act like it is the "R2D2 Controller", including steering wheels, joysticks and regular controllers.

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
![](https://cdn.discordapp.com/attachments/555469528843288626/590149162658430977/wiring.png)

Fritzing bestand: https://drive.google.com/file/d/1xDFCwHwfHwnv5H3i32u6ML6j-KRMsCbn/view

<img src="https://drive.google.com/uc?export=view&id=1KZ5Px8nDHRbHnWduMcPK6sxSMA5RnQTi" width="400" height="300" />

## Serial controller
Because of the lack of controllers for the demo a new controller was created. The serial controller. This controller has 2 parts. [The Python part](https://github.com/R2D2-2019/manual_control/tree/feature-serial/python_code) and the [Arduino part](https://github.com/R2D2-2019/manual_control/tree/feature-serial_controller/code). These communicate over the serial bus. 

The Python part takes the input from the users input and parses it into 8 bits that will be send to the Arduino part. The Arduino part reads these 8 bits and sets the button values according to these bits.

The order of the bits is the following. from most significant to least significant.
- Button_Y 
- Button_X
- Button_B
- Button_A
- Slider_R
- Slider_L
- Joystick_L (Left)
- Joystick_L (Right)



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
   + The values should be between -100 & 100.
+ **rotation**
   + Should get data from a Axis/potmeter/slider.    
   + Turn radius of the robot.
   + Negative values are for turning left and positive values for turning right.
   + The values should be between -90 & 90.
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

![Controller interface](https://cdn.discordapp.com/attachments/555768357773901834/590488314319077377/controller_interface_3.png)

This diagram describes the controller interface. [click here](https://www.draw.io/?lightbox=1&target=blank&highlight=363636&edit=_blank&layers=1&nav=1&title=controller%20interface#R7Vxtc5s6Fv41nknvTDK8GGx%2FTJy2u3fTbabp3O29XzwyKDYJIBZEHffXr4QkXiTZJjbE7V06mSk6SAJ0Hp3z6BzJI3sevXxMQbL%2BhHwYjizDfxnZtyPLMqf2hPxHJVsucScGk6zSwOeySvAQ%2FIBcKKrlgQ%2BzRkWMUIiDpCn0UBxDDzdkIE3RplntEYXNpyZgBRXBgwdCVfqfwMdrJp1ak0r%2BDxis1uLJpjtjdyIgKvMvydbAR5uayH4%2FsucpQphdRS9zGNLRE%2BPC2n3Ycbd8sRTGuE0D6Ib5N%2Fjvp%2ByPz%2FHlzY8%2F%2FKd%2Fvr%2FkvXwHYc4%2FmAwkTlEYwnQRxBimj8CD%2FAPwVoxKtgmiEMSkdPNI6j%2FwOyYpgzBYxeTag7Q1EXyHKQ7IgF7zGxglROqtg9C%2FA1uU05fPMPCeRelmjdLgB%2BkWhLxPcjvFHBuW26jxQFsSsUGkKcxInXsxIqYk%2BgReGhXvQIa5wCMfDJIsWJafEYF0FcQ3CGMU8UrqgIvRI18IX2oiroCPEEUQp1tShd%2BdOawFnw2X7njMBJsKW7bDAbOu48rlQsDxvCr7rlROLrjWX4EAS0HAlaJu8nW4UEOKnuEchYjo9TZGTP9BGEoiAYEQPuKdAMgS4AXx6q6oczuuJF%2F4V1MRIm0fw2LWrAPfhzFVHsIAA6YpqpYEEZwWo%2BLckD8yTnPjyhk55MXnpGxWZfJHq6d4jmLyLSAo9AgJDDaQQkGj4b2T5rDauZ4JZltp2R33pGRbUbKi4zAodMd0LEydeZSCI6KqEFYa%2FUoVfntpKlq3Va3bGg2HYAnDe5QFOEC0%2F5TVlTR%2FLuXOjHbKnfak27FGtzdUEKQ4B7T5CuLFMieWLCaFCzowlsHKi%2FgduS5aGUZxdU3vEQc7opi1TWb31O6ykLjltOqOlfXd5XFGcAF96qXXID3Q8xPaZgRNz1XfQqLvvbzLBmBuja6NxiNql4NZ6xb505ZmzTod%2Bij3fyTZn86X8C%2Fjzv89%2BbhcXV9OFJVCn7A3XiQjskYrFIPwfSUl45zHPvT5KFd17lBhpaiReoIYbzndADlGlHDgSJARGPvXlFiS4jJElHxQ0YeAvnrRJ3wJ8Dd6TdTDSn%2FW7ty%2B1AvbQ9yCftBeXaQwBDj43qSrupHmTe8Rm1VCw0JhgpLYjtRHhvLUg7xZnV9KPVkTqafx1Gn2RFgcmeFKT2Q0wbZWjSO%2F%2FSuP%2BWe3f7NmA3LB3qFCYjnAx9tlR7HLGYYwJaZgsVlDGC5qTNsbGHZHDFtWdWmQakaqJNN1I2X3xb0mA%2Fdq64Gc1treTay1yu2Ae2kd0PQsDugI%2F3LQae2cesz871Eaj3cw436YXnTn0E6alTNlViaZNZjkPkyyNZWiHrYzazdtewt6mGrUg61FyHIBRFRVFA3LPCuXGbysgcWwitBOrM5tuKjXPRjUIOjgobvSrmOd10PPfkEP7QcgQrH%2FdR3EDT%2FNV5%2F8saZ5kts27ZZ%2Be%2FZT%2BW1TDWVWppkFf5i9zpdh4FGQbcJgSWX2dZYEzKa3ig4N7v44dy%2BvzksvXjMBri5MZBl9hUhNXYzUrrv7DIY0eyi8fQ00SRAvqMrqSGk29cLnoxpGQYZ2NSQzf3c7YuuPeiBBUYw2Ic14tn8scRZx9kgIcQpw1a4W0xXRnIETHTZap5Ai7ZyZ9RW1MNXw1UCKOlOvabW0ib1ZRFe7ACoc6P0D96cXpUVRDeWcDozmdmEMxU1qTmR7t6MhM2r6hnW7NS9uHPjLWfhXNV1F6uidkoHapAGGCxD7ixQC%2F8KjcKBQJw50QS%2FiPFoullsMs6JCy7do%2BSeeRl96WjzOJ1AuxodhtNOnSU8hA1085F1p2b8jAhzFCQTe8wVLC5ZvVzVR8oU2A1I5%2FnToLqoneyiKyGBXHZS3hlxdjyZHzdbpTU5vQRddJNwN2Vez%2F8mQ5NS6uCsuFf8LXDSzvYvsCAJvnMLMx5Yeb78qWXfFPrsyNeaa6oJ9ooFJf8xjqnVN9JWFvSjM%2B5DiP8JsTFoDhANirInf6ODQX3ROjdQzOGwHOLw9HFzVibwtHCxdsPaVTiSIkxwvgEfXBmdwIeO%2FmQux5E2tItxSB8lY50J6A8mu9E6h%2BabdGCzEPgvxCjgIh9FS%2Bf1ZCN1mV6p8NuFL7YviAIBuASDcwVsA4Glt%2FWXZ%2Fifz2z26Sf%2B18czvdkkg33pbIHl3nvRxRJmmfS6NK8OYCUmV%2FClK23rpHqYBGQKaUZBTQl4IsizwRnI6aKf9rud%2FtIkxcZjmp922se%2Bta3M7Qn4eQpqXlzM%2FS5DBRXV7SO904u6V3ZdTsZmiNuGtiatO%2BGkHE14LCtXbV%2Ft4SljozzUNSwUVEnsn3ikZDC0qunAD2jcezrz0p1zNrg79lO9Jt7vOvCQp8mCWXcjh7GFud6p%2BTUb%2Fbee2NkYoc76KPXE9Nne81rnbQXrYCgKtyNheln2QjVkt2RhXI%2BGerin2t5UhXlY88eCIa0g8wBlLiYO2B0fG40M97Tg4UvUkKqLHxww26hxxmkOPODUMaV5d%2FSZiTsu0AT73vzk91l0wy8usYH3UGJlO8sJCUfx%2BFZySwFvQu5pRqIH1ABSXnO8xD0Jzp6tibSNsGiE8j8U%2FQXz5bjLnFfaCzz5%2B5p6%2F5qg86d6eTArTcyIWL205i9HsoT9YiE8%2B2xE0rWmTNgnKai63J45qmxPLrYqvPKB2eKPhtKXNOhEEjiPbOUNyP%2B0NkhTRdMZSTx2dZHMV08zTcbvezHFloL%2B2gWPtb6B%2Be7PByWfl7rLf%2FQ9RYn3Bq%2FnNeL6dfwi%2FavgcXVTyQ8pZ3cgye1kArzhyvOOmyBNrbqsScS6PMhp6Mo%2Fu%2BvcAjRQu6baRCCRJsdMNI6lntj0lXmaJtl%2FFNGRrkMBi0mI6aTfrAMOHBBTTZ5OCpDnLl6Xt%2FpxjtlQp5D5Inz9TbomLyXll0Jmb8dCCfeIqv1zVG5o8sKUJ45lWB4lgbRxPtwOtmemBcR7BFLA47s50D9uMUmHpZ9zxW%2Bwr%2BFVDQpfqiVxbgx7toQ67gyWiFj3qBjf%2BkwegBgEuWqqiF1W0rYn8BPiLPJElPtrEsqzgaZKMreYrYUSQLFcsZHLFZR4hmMpViTSh29ykygrA%2F3%2FXvXsNzEmbIXSoNqd9oXo4TNyfdi1bk7nq6aySPnHlnmcxIRJXo1rWiq8H9qas9i9CWq0YtOPQ9kTx%2BG0WFlPZuc3ahSeOIMf7hqMjHlTR5oEH9c6DykjWIZMy682mGAp6%2BG811bdsc1E6kIfW7uXVJ2Hbkodxb1AYzjn3p13Nr8C9LXdwzsMd%2BuIAYlNB3859NpEstjFp5dxfG%2BqTcxwuD07ujMPJnoS%2FV1dhuL2D3hHVqIfKBrLRO9lwHefKOTfdUHddlEd26oSjFA6Uo71TKqfnL8Q5dDs1Bs7RkXrPTjrO9AOcPGBR7KwtJSxqYU2tg3GL%2FVttOyYyPKbz9sGMHZolxeo35xlxqH66337%2FPw%3D%3D) for the diagram. This interface will be a standard controller and all controllers will be mapped to the standard controls. The standard controller looks like this:
![R2D2-controller](https://cdn.discordapp.com/attachments/555768357773901834/590104559075065867/R2D2_controller.png)

As shown in the image above, the controller has 10 buttons, 2 sliders (also know as triggers) and 2 joysticks. The idea is to bind all types of controllers to this layout. So if, for example, you have a steering wheel. You can bind the steering wheel to the x-axis of joystick_l. 

#### Decisions:
We chose to port all controllers to the virtual R2D2-controller(as shown in the image above) instead of porting all controllers to actions. This decision was because implementing the actions-method brought along a lot of implementing problems. In hindsight, the actions-method was too complex for what we needed from the R2D2-controller. The actions will be linked to the input in robOS because the actions depend on the output (e.g. moving platform or robot arm). 

We also decided that the virtual R2D2-controller looks like a Xbox controller. This is because this controller is very well known and a lot of controllers are based on those designs. Also, this controllers covers most of the input types. 

Also we used enums for input types to prevent magic numbers. This also looks cleaner in the code. 

# Getting Started

# (Unit) Tests
For the sprint transmission, we checked if the implemented functions are working correctly. We did this, because we want to be sure that we use correct code. We also want to be sure to push correct code to github (especially for release and master)
The output of our test is written below:

This feature is almost done. Hardware is working. Most functions are giving the output as expected. Steering wheel is giving an output of 10 too high. This should be an easy fix. The pedals are having a worse output. Left pedal is working correctly, but the right pedal is giving 91 instead of 100 when the pedal is fully pressed. This is probably the same error that is causing the -21 when both pedals are pressed, while this should be outputting 0. 

Full document can be found [here](https://docs.google.com/document/d/1exo1rwNhQQ39gPYBJDMRylF4CuWlHIZfgZvROe_HAkM/edit?usp=sharing)

## Strust Formula 1 Hardware Test
This test will focus on testing the quality/accuracy of hardware of the Trust Formula 1 Steering Wheel. This brand is a cheap brand and known for its mediocre quality, therefore this test is important to make sure the data from the hardware is reliable. 

The core code of the Trust Formula 1 steering wheel has been finished. However it could be slightly changed in the future based on the general/abstract interface of manual control that is yet to come. This hardware test is based on the code state up to following [commit](https://github.com/R2D2-2019/manual_control/commit/4249972d6a22c026957883914d8d4f608420d3a6).

<details><summary><b>What did we test</b></summary>
<p>

We observed the output data and checked if it is correct according to the input we gave, such as buttons pressed and how much degrees we rotated the steering wheel. We made an overview of the received data and its accuracy. This is important because the output of this steering wheel will be used to control the moving platform.
</p>
</details>

<details><summary><b>How did we test it</b></summary>
<p>
By doing this test we want to know how reliable the steering wheel hardware is. To answer this we need to do some measurements, which is best done using a quantitative research. Therefore, we need to collect sample data.

To collect these data we did some experiments with the steering wheel. We connected the steering wheel to an Arduino, and connected the Arduino to our computer. As we give input to the steering wheel by pressing a button, rotating the wheel and pushing the pedals, we sampled the output data that we received on our computer screen. How exactly we did the test for each part will be explained elow. We sampled the data multiple times to increase the quality of the data by avoiding noise.

From the collected data that we wrote in tables, we made some graphs. This would help us to be able to observe the data more easily. We observed and analysed the data and were able to find notable results on specific parts of the steering wheel.

</p>
</details>

<details><summary><b>Test Results</b></summary>
<p>

#### Wheel

The steering wheel can be rotated 180 degree, 90 degree to left and 90 degree to right. We tested the steering at 4 positions, 0, 30, 60 and 90 degrees. For each position we sampled the output data 5 times. The data in table below is the average of those 5 samples.

![wheel](https://user-images.githubusercontent.com/31691920/60339835-3093e680-99aa-11e9-9893-8c4ba893e083.png)

From table above we can see that the steering wheel deviation of the right direction tend to get bigger than it should be, while in the left direction the deviation values tend to be less than it should be. We can also see that the further we pressed the less deviation occurs.

#### Pedals

The steering wheel has 2 pedals, right pedal and left pedal. The right pedal values are positive, because they were designed to be the accelerate pedals. The values of the left pedals are negative, because this is supposed to be the brake.

We tested the pedals in by using 3 different usage speeds. With usage speed we mean how fast we pressed the pedals. For example, with the “fast usage” test, we went from not pressed to 100% pressed in an instant. For each usage speed test we tested 5 times. 


![pedals](https://user-images.githubusercontent.com/31691920/60339812-1ce88000-99aa-11e9-8658-6a6a606070c8.png)

As we can see from the data above, the right pedal 100% usage has the averaged the highest deviation. The average deviation is 3%, making the accuracy of the pedals of the steering wheel 97%. It appears the left pedal has some stronger input over the right pedal. When both pedals are pressed, the current value is lower than expected.

#### Buttons

The buttons datatypes are booleans, which means that they are either wrong or correct. We tested each button both in ilde and pressed state 20 times. The results are as shown in the following table.

![button](https://user-images.githubusercontent.com/31691920/60339794-122deb00-99aa-11e9-8d52-e657ae333dcc.png)

As seen in the table, the result of each test is correct. So the buttons have a 100% accuracy both in idle and pressed state.

From all the tests we did above, following are the results of each test:
- Button accuracy 100%
- Steering wheel accuracy 95%
- Pedals accuracy 97%

By totaling these results the Trust Formula 1 Steering Wheel hardware output by using the code mentioned before is 97.33%. 

</p>
</details>

<details><summary><b>Summary</b></summary>
<p>

There are some things that catch our attention. The steering wheel deviation to the right direction tend to get bigger than it should be, while in the left direction the deviation values tend to be less than it should be. These could be a software issue. We also think there is a similar issue in the code of the pedals. The right pedal to be specific, this pedal never reached its maximal value, which should be 100 when the pedal is 100% pressed.

We would recommend checking the source code of right pedal and the steering wheel. 

</p>
</details>

<details><summary><b>Evaluation</b></summary>
<p>

While testing the steering wheel by hand, we measured the input we gave using a normal ruler and a triangle geometry ruler. It was quite hard measuring the exact rotation of the wheel and the exact depth the pedals were pressed, so some deviation could occur in the test results. The accuracy of this test method could be improved with stable measure equipmed due to human error. 

The more data we sampled the higher the test result quality would be. However due to the limited time, we did not sample the data as much as we would like to.

</p>
</details>

<br>

More detail about this test can be found in the Steering Wheel Test document that can be found [here](https://docs.google.com/document/d/15ycRdl8y3MpueoPI0O52aFo5GHAjpxVm-L-kXFEuThk/edit).



# Development log

## Sprint 14
The canbus implementation for the controller interface has been made this sprint. This is almost finished, the only thing left to do is to write the code that sends frames. This isn't been done yet because the frames still need to be merged to master. Also steering wheel code has been rewritten to fit in the interface, but this is not yet tested. Also the controller interface code from release is merged to master. 

Hardware test for steering wheel now can be find on the wiki. Looked into the PS2 controller, but documentation was lean. Could not test the code since wiring did not have documentation and no engineer from the previous team was at school at that time. 

## Sprint 13
This sprint the UML diagram has been updated, and an explanation for the diagram is written. The interface is also implemented in code and tests for this code are written. Frames for manual control have also been made, so manual control is ready to be programmed for the canbus. 
The steering wheel has been tested, testresults are on google drive. This wil be updated as soon as possible on the wiki.

## Sprint 12
Created a [diagram](https://drive.google.com/file/d/1vZuhMsqnRnA-Gt3jGXj3i7Q5JDefaiET/view) for the controller interface.
With the PO has been discussed that we may look for a wireless implementation. This will be in combination with External Communication. 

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