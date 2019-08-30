# Module Servo Interface
A module that can control all kinds of servo's using a simple interface

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |UML Diagrams  |
| 4 |Getting Started  |

## 1. Description
This module is an abstract interface for servo's which can easily be expanded to use any servo of your needs.<br>
It will be able to:
* set the angle
* get the angle
* add to the current angle
* subtract to the current angle


## 2. Interface description
#### Input
value in degrees to the desired angle or the amount to rotate in degrees.

#### Output
The angle can be get which will return a value in degrees.
When the angle is set the servo while rotate to the given angle.
When a angle is added/subtracted the servo will move to the new position.

## 3. UML diagrams
https://www.draw.io/?lightbox=1&highlight=0000ff&layers=1&nav=1&title=Servo%20Interface#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1ucqkBKKDfr35G6V1_cl8lkXxkJKtPIQK%26export%3Ddownload

![](https://media.discordapp.net/attachments/283335957787312129/610752821800992781/Servo_Interface.png?width=1350&height=676)

### pwm_s struct
For the pwm struct I choose to save the following variables/information for the following reasons:

* **frequency:**
the frequency is being a saved for ease of use in the pwm call from the [R2D2 PWM library](https://github.com/R2D2-2019/PWM_library)

* **duty_cycle:**
the percentage that the signal needs to be on. Saved in a value between 0 - 255 for ease of use with the [R2D2 PWM library](https://github.com/R2D2-2019/PWM_library)

* **time_on_us:**
the time the signal is high in the frequency (kind of like the duty_cycle). This is done for the pca9685 where the chip uses a time on and off for controlling pwm signals. more on this in **pca9685_c class**


### servo_c interface
The interface that all servos implement. Inside an angle is saved along a pwm which holds the current angle of the servo.
During design there where thoughts about using maximum and minimum range for the servo to be saved here, however some servos are continuous servos which have no maximum range and can turn unlimited.<br><br>

The functions get_angle and get_pwm are implemented but made virtual, so the decorator class can make adjustments to any of these calls.

### sg90_c class
An implementation for the sg90 servo ([Datasheet](http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf)).
Some basic information is stored in here as protected consts, the reason behind this is that a rtos implementation was going to be made of this same servo. This prevented redundant information.

### pca9685_c class
I will be referring to a lot of things from the datasheet, so for more/extra information consult [this datasheet](https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf). The PCA9685 works via an i2c bus and has up to 16 channels that can be used to control up to 16 different servos. A pointer array of servo interfaces is used to store servo information, this is done because the interface is abstract. The amount of servos is held track of via the servo_index.<br><br>

The led_cmd is a command that is build up of these three components [LEDn_OFF_L register, LEDn_OFF_L value, LEDn_OFF_H value]. the first one is the register of the selected LED (since the PCA9685 is originally used as a led controller all the registers are called LED) called the LED OFF register for the least significant bits. then the value of this register and then the value of the next register (this can be done because on startup of the program the chip is being put in a state called AI (auto increment) which automatically make the chip move a register up after writing). the rest of the variables are some register addresses and standard commands.<br><br>

The class has a function to add servos using parameter packing, This means that you can add as many servos in one function call as you like. the unpack_add_servo overloaded functions are responsible for unpacking and adding the servos. The reason for choosing parameter packing is that you can easily add as many servos in your program where you like.

### sg90_rtos_c class
This class implements the sg90_c class for rtos purposes. the set and add angle have been made into interfaces.

### servo_decorator_c class 
The servo decorator class uses [the decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern) for decorating the functionalities.
The following decorators where added (many more can easily be added):
* **servo_mirror_c:** mirrors the input given to the set and add function
* **servo_logger_c:** sends the current angle of the servo to the console when set or add function is called
* **servo_led_c:** blinks a led right before activating the servo

## 4. Getting started
There needs to be a small introduction of how people can start using your module for development. The following criteria under advisement when setting up your page:

- Code example
- Wiring tips
- Advice for acquiring parts (are they in the lab? do you need to place an order?)

Ensure that your user has all the information to actually get started that is specific to this module.

