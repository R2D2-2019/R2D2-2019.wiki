|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface Description](#2-Interface-Description)  |
| 3 |[Research](#3-Research)  |
| 4 |[Hardware](#4-Hardware)  |
| 5 |[Software tests](#5-Software-tests)  |
| 6 |[UML Diagrams](#6-UML-Diagrams)  |
| 7 |[Getting started](#7-Getting-started) |
| 8 |[Notes](#8-Notes) |
| 9 |[Development log](#9-Development-Log) |

# 1. Description

The modules sole responsibility is to be a platform that is able to move different modules from point 'A' to point 'B'. This module could be aerial, ground-based or a nautical vehicle. For ease of testing and chance of realization of the product, the CEO has chosen that the 'Moving Platform' module has to be a ground-based vehicle for now. In the next few weeks team 4 will be testing several different ground-based vehicles that are available from the 'Turing-lab'.

# 2. Interface description
The current interface for the canbus has been made. The module will listen to the frame MOVEMENT_CONTROL. This frame contains (currently, can be adjusted if more functions are available) the speed (-100%-100%), the rotation (-90 - 90 degrees) and a break (boolean). The moving platform is not sending any packages.

## Input:
### Frame struct:
- Speed (int8_t)
- Rotation (int8_t)
- Break (boolean)

### Functions
The functions that will be made on the end are:
- Set the speed of the platform.
- Set the steering of the platform.
- Turn the platform on the current location.
- The platform will also be able to receive requests to its current speed and steering.



## Output:

- The platform moves forward/backward
- The platform moves forward/backward and steers
Not implemented yet: 
- The platform turns
- The platform can send its current speed.
- The platform can send its current steering.

# 3. Research

# 4. Hardware
## Hardware

### Qik2s12v10
For the Beetle and the Rhino are the qik2s12v10 motorcontrollers used. They are communicating via usart to the board.
See figure below for the wiring scheme.
![Wiring scheme qik2s12v10](https://i.ibb.co/LpW52H6/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3535353436393532383834333238383632362f3538303438343437383033323431323638322f756e6b6e6f776e2e706e67.png)
For 2 engines, the other is on the other side on the board, with also the red cable to the top. 
The encoders were not properly connected to the board Probotis BV supplied. We soldered the ground and the 5 volts ourselves at the back of the board as you can see in the following [picture](https://drive.google.com/open?id=1K4JWM0nq5DL-dpNaeAats2l_pDCsijds).

### Turtle
![Wire scheme](https://i.ibb.co/F7rf0Dt/Turtle.png)
The wire scheme for the turtle.

### H-Bridge
The l9110 2-channel motor driver H-bridge witch is available in the ti-lab has been researched and tested. The H-bridge can control 2 dc motors with pulse width modulation. the pulse width modulation is used to control the speed.

## Comparison of different platforms

In this research, a comparison between different ground, marine and aerial platforms were done. The platforms were compared on different factors like speed, cost and deployability.

[Which type of platform is best for this project?](https://docs.google.com/document/d/1jOD8jfJ6-IHCHjUIqICIlPAuc4VlQVTYyELq6_njSkI/edit?usp=sharing)


## Beetle: Hardware test


The available code we are using is code from https://github.com/R2D2-2019/moving_platform/commit/c1c4a8f4459e0a6c390652ab37c064a8ab6439ac#diff-c13367945d5d4c91047b3b50234aa7ab. 

Functions to test:

|Testcase| Result | Test results |
|--|--|--|
| Both motors full speed forward.| Works | |
| Both motors full speed backwards. | Works | |
| M0 full speed forward | Works | |
| M0 full speed backward | Works | |
| M1 full speed forward | Works | |
| M1 full speed backward | Works | |
| Break | Works | |
| 90 degrees turn left | Works | [Test rapport](https://docs.google.com/document/d/1UpoVP3HYALHIjF5nL_CeCBFrwSqYlnrknfJqRw0wO3A/edit?usp=sharing) |
| 90 degrees turn right | Works|[Test rapport](https://docs.google.com/document/d/1UpoVP3HYALHIjF5nL_CeCBFrwSqYlnrknfJqRw0wO3A/edit?usp=sharing) |
| Straight line forward | Not straight enough | |
| Straight line backward| Not straight enough | |
| Move x centimeters forward | Works | [Test rapport](https://docs.google.com/document/d/1i7sX0xK7wS-0tNADxo5MOmpGk2NXvZ9m6-3hP09EZSA/edit?usp=sharing) |
| Move x centimeneters backward |  not yet implemented |

[Document of testing: BEETLE](https://docs.google.com/document/d/1X6yY_nGSQVP-2y89PQnrDox13UDaZom6HZAaJ0LtK8o/edit?usp=sharing)

[Beetle test video Turn 90 degrees forward and backward](https://drive.google.com/open?id=1twfhB8rRB8wNqgRQiF0WhM6V6hhMTR-7)
[Beetle Test video drive 100 cm forward](https://drive.google.com/file/d/1--nDDsnJ3L7BSMgXCFEVBS_1bPwUGblN/view?usp=sharing)
## Rhino

Functions to test:

|Testcase| Result |
|--|--|
| Both motors full speed forward.| Works   |
| Both motors full speed backwards. | Works    |
| M0 full speed forward | Works |
| M0 full speed backward | Works |
| M1 full speed forward | Works |
| M1 full speed backward | Works |
| Break | Works |
| 45 degrees turn left | Works |
| 45 degrees turn right | Works|
| 90 degrees turn left | Works |
| 90 degrees turn right | Works|
| 180 degrees turn left | Works |
| 180 degrees turn right | Works|
| Straight line forward | Not straight enough |
| Straight line backward| Not straight enough | 
| Move x centimeters forward | not yet implemented |
| Move x centimeneters backward |  not yet implemented |

[RHINO turn Test1](https://drive.google.com/file/d/1lXJkdVRAuTQec6OiS2mDRjKXy76CpZdk/view?usp=sharing)

[RHINO Turn Test2](https://drive.google.com/file/d/16RvaQPOko-NLFpaHB5nLmSjCjnfTf-RD/view?usp=sharing)

[RHINO Speed Test](https://drive.google.com/open?id=18b2Kg044nDf5zMMCas3K8xsQC-jp_pFa)

## Rhino turn test with encoders.
These tests use the encoders on the motors to make the turn as accurate as possible. This means it is not hardcoded in any way to turn or move for a specific time. The time to complete the turn depends on the surface(and resistance) its turning on. The revolutions of the encoder and the tracks will always be the same.

[RHINO Turn test 45 degrees](https://drive.google.com/open?id=1-7A8m12bjjGXBdNP3aGGgGOexnQ0L5E1)

[RHINO Turn test 90 degrees](https://drive.google.com/open?id=1-08xJDii6sPidNqlJq9NaoTZiROkvefG)

[RHINO Turn test 180 degrees](https://drive.google.com/open?id=1-CWNKWj-inXDurvFTiEl8XnNdlFlJBNE)

The code that was used to turn 90 degrees is in the below code block.

<details>
<summary> This is a testcode turn rhino 90 degrees left and right. </summary>
<p> This testcode can be run to turn the rhino 90 degrees left and right. You can copy and paste this. It will construct all the necessary objects. </p>

```cpp

#include <beetle.hpp>
#include <comm.hpp>
#include <hardware_usart.hpp>
#include <hwlib.hpp>
#include <rhino.hpp>

int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    // Bool to change between process function and rhino turn test.
    bool rhino_motor_test = true;

    // Create two encode pins for the motors.
    auto encode_m0 = hwlib::target::pin_adc(hwlib::target::ad_pins::a0);
    auto encode_m1 = hwlib::target::pin_adc(hwlib::target::ad_pins::a1);

    // Create reset pin for the qik board
    auto qik_2s12v10_reset_pin = hwlib::target::pin_out(2, 25); // digital pin 5

    // Create usart object.
    auto usart = r2d2::usart::hardware_usart_c<r2d2::usart::usart0>(11500);

    // Create qik_controller for robot
    r2d2::moving_platform::qik_2s12v10_c qik =
        r2d2::moving_platform::qik_2s12v10_c(usart, qik_2s12v10_reset_pin);

    // create internal commmunication
    r2d2::comm_c comm;

    // Construct rhino object
    auto rhino =
        r2d2::moving_platform::rhino_c(qik, comm, encode_m0, encode_m1);

    if (!rhino_motor_test) {
        while (1) {
            rhino.process();
            hwlib::wait_ms(100);
        }
    }

    if (rhino_motor_test) {
        hwlib::cout << "Testing the rhino to turn 90 degrees left and right.\n";
        hwlib::wait_ms(500);
        rhino.turn(90);
        hwlib::wait_ms(1'000);
        rhino.turn(-90);
        hwlib::wait_ms(1'000);
    }

    return 0;
}

```
</details>

## Turtle tests

In these tests the Turtle platform was tested on the following:

- Speed
- Turn rate
- Stability
- Efficiency
- Carrying capacity
- Action radius

[Is the Turtle platform viable as a platform for this project?](https://docs.google.com/document/d/1Wl8Jc8dQhgmvReSVAW0TXWP8dQDaPD5YwkMXFR2-Qu0/edit?usp=sharing)

## positioning
On a moving platform, you want to know at what degree you are. So you could command the moving platform to turn so many degrees. This research will tell you about all the methods and their pros and cons




## acceleration
On a moving platform, you want to know at which speed you are. So you could command the moving platform to move at a curtained speed. This research will tell you about all the methods and their pros and cons

## Universal way to keep track of position and orientation

**preface:**

As an engineer, I want to know the acceleration and orientation of the turtle robot so that I can track it's position, know what way it is facing and know it's speed.
 
I have researched methods to locate a robot indoors. The robot needs to drive in a straight line. My perception is that we have to use the simplest method. The simplest method might have a small fault percentage, but we do not need the most accurate measurements to complete our tasks

**Recommendation:**

After analyzing all the results, the recommendation is to use the odometry-sensors with heading sensors. 
It offers these advantages:
- It’s not complicated 
- the most mobile method of them all
- The moving platforms we uses have some odometry sensors
- Some of the sensors are at the ti-lab
And these disadvantages:
- It’s not that accurate as the others
- It needs a period absolute positioning update/reset.
- It could have a periodic margin of error


full research:
[Universal way to keep track of position and orientation](https://docs.google.com/document/d/1xfk4-lTBnbuziD8VGj2zYOtC2N1bZzzvF_q2NZpv1zs/edit?usp=sharing)

# 5. Software tests

---

# Unit tests Qik 2s12v10 functionality.

## introduction

The qik 2s12v10(also mentioned as **qik**) is a motor controller board. This board provides easy functionality to control 2 large brushed DC motors using a serial interface(USART in this case).
In these tests, USART tests library is also used exstensively.

---

## USART test library

The USART test library provides functionality for sending and receiving to a buffer.
The qik constructor requires a USART connection. In this case, a test_usart_c object will be constructed and passed to the qik constructor.

Instead of actually writing over USART with calling qik functions, all the bytes that would be sent, are written to a buffer of the test usart. 

Any values that the qik needs to receive after a certain write, can be received from the receive buffer of the USART. This receive buffer can be filled manually with correct or incorrect values for testing purposes.

Before and after each test, where command(s) will be written to the send buffer. There will be a check of the send buffer is actually empty. This is to make sure that there weren't any USART commands send besides the necessary and expected commands.

---

## Overview test cases of the Qik 2s12v10

- Get error tests
- Setting motor speed
- - Setting speed motor_m0 with positive value
- - Setting speed motor_m0 with negative value
- - Setting speed motor_m1 with positive value
- - Setting speed motor_m1 with negative value
- Testing brake functions
- - Testing general brake function with positive value
- - Testing general brake function with negative value
- - Testing brake on seperate motors with positive value
- - Testing brake on seperate motors with negative value

---

## Get Error tests:

This will test the following:
Through USART, the get_error register will be requested for any errors. This will be received in the receive buffer.

```cpp
// Qik motorcontroller tests
TEST_CASE("Get error tests", "[qik_2s12v10]") {
    hwlib::pin_out_test reset_pin_test;
    auto usart = r2d2::usart::test_usart_c();
    auto motor_controller =
        r2d2::moving_platform::qik_2s12v10_c(usart, reset_pin_test);

    uint8_t test_error_code;
    SECTION("No errors recieved") {
        test_error_code = 0;
    }

    SECTION("Single error") {
        test_error_code = 1;
    }

    // since the error is a byte and each bit identifies as a different error
    // this should be 0b00000011 aka 2 for 2 errors.
    SECTION("Multiple errors") {
        test_error_code = 2;
    }

    usart.add_receive_byte(test_error_code);
    REQUIRE(motor_controller.get_error_byte() == test_error_code);
}

```

---

# Setting Motor speed

## Set up code

This will set up the objects necessary for the specific sections.
The first test inside this, is the init function called by the constructor of the qik_2s12v10_c object. This init function checks the baudrate of the qik board.

Comment blocks inside code are for additional information.
```cpp
    hwlib::pin_out_test reset_pin_test;
    auto usart = r2d2::usart::test_usart_c();
    auto motor_controller =
        r2d2::moving_platform::qik_2s12v10_c(usart, reset_pin_test);

    std::vector<uint8_t> send_buffer = usart.get_send_bytes();

    // The init function will be called inside the constructor. This will write
    // the value of 0xAA in hex or 170 in decimal.
    REQUIRE(usart.get_send_byte() == 170);

    send_buffer = usart.get_send_bytes();
    // Testing if send buffer is empty.
    REQUIRE(send_buffer.size() == 0);

```
---

## Testing motor_m0 with positive value

A speed of 100 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.

```cpp
    SECTION("Testing motor_m0 with positive value") {
        // set variable for motorspeed.
        int speed = 100;

        // Testing if send buffer is empty.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.set_m0_speed(speed);
        // The first byte that has to be send on the usart bus, is the register
        // of the m0 motor forward. This corresponds to the value 0x88 in
        // hexadecimal or value 136 as a uint8_t
        REQUIRE(usart.get_send_byte() == 136);

        // Check second byte is equal to the speed
        REQUIRE(usart.get_send_byte() == speed);

        // Testing if send buffer is empty. Which should be since these are the
        // only USART commands that were sent.
        REQUIRE(send_buffer.size() == 0);
    }

```
---

## Testing motor_m0 with negative value

A speed of -100 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.

```cpp

    SECTION("Testing motor_m0 with negative value") {
        // Set the speed as a negative number, it should respond as going in
        // reverse.
        int speed = -100;

        send_buffer = usart.get_send_bytes();

        // Testing if send buffer is empty.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.set_m0_speed(speed);
        // The first byte needs to correspond to the register address of
        // m0_motor_reverse which is 0x8A(hex) or 138(decimal).
        REQUIRE(usart.get_send_byte() == 138);

        // Check if the correct speed byte is transmitted. The qik
        // implementation writes 100 instead of -100, thats why the speed is
        // inverted from negative to positive in this test.
        REQUIRE(usart.get_send_byte() == speed * -1);

        // Testing if send buffer is empty.
        REQUIRE(send_buffer.size() == 0);
    }

```
---

## Testing motor_m1 with positive value

A speed of 100 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.

```cpp
    SECTION("Testing motor_m1 with positive value") {
        // set variable for motorspeed.
        int speed = 100;
        send_buffer = usart.get_send_bytes();

        // Testing if send buffer is empty.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.set_m1_speed(speed);
        // The first byte that has to be send on the usart bus, is the register
        // of the m1_motor_forward. This corresponds to the value 0x8C in
        // hexadecimal or value 140 as a uint8_t
        REQUIRE(usart.get_send_byte() == 140);

        // Check second byte is equal to the speed
        REQUIRE(usart.get_send_byte() == speed);
    }

```

---

## Testing motor_m1 with negative value

A speed of 100 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.



```cpp
    SECTION("Testing motor_m1 with negative value") {
        // Set the speed as a negative number, it should respond as going in
        // reverse.
        int speed = -100;
        send_buffer = usart.get_send_bytes();

        // Testing if send buffer is empty.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.set_m1_speed(speed);
        // The first byte needs to correspond to the register address of
        // m1_motor_reverse which is 0x8E(hex) or 142(decimal).
        REQUIRE(usart.get_send_byte() == 142);

        // Check if the correct speed byte is transmitted. The qik
        // implementation writes 100 instead of -100, thats why the speed was
        // inverted from negative to positive in this test.
        REQUIRE(usart.get_send_byte() == speed * -1);

        // Testing if send buffer is empty. Which should be since these are the
        // only USART commands that were sent.
        REQUIRE(send_buffer.size() == 0);
    }
```

---

# Testing brake functions

## setting up code

This will set up the objects necessary for the specific sections.
The first test inside this, is the init function called by the constructor of the qik_2s12v10_c object. This init function checks the baudrate of the qik board.

Comment blocks inside code are for additional information.

```cpp

    hwlib::pin_out_test reset_pin_test;
    auto usart = r2d2::usart::test_usart_c();
    auto motor_controller =
        r2d2::moving_platform::qik_2s12v10_c(usart, reset_pin_test);

    // The init function will be called inside the constructor. This will write
    // the value of 0xAA in hex or 170 in decimal.
    REQUIRE(usart.get_send_byte() == 170);
    std::vector<uint8_t> send_buffer = usart.get_send_bytes();

    // Check if send buffer is empty, which should be after getting the init
    // byte.
    REQUIRE(send_buffer.size() == 0);

    SECTION("Testing general brake function with positive value") {
        int brake_amount = 50;
        motor_controller.brake(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m0_brake(0x86 or 134), then the brake amount, then the register
        // of motor_m1_brake(0x87 or 135) and again the brake amount.
        REQUIRE(usart.get_send_byte() == 134);
        REQUIRE(usart.get_send_byte() == brake_amount);
        REQUIRE(usart.get_send_byte() == 135);
        REQUIRE(usart.get_send_byte() == brake_amount);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);
    }

```

---

## Testing general brake function with positive value.

A brake value of 50 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.

```cpp
    SECTION("Testing general brake function with positive value") {
        int brake_amount = 50;
        motor_controller.brake(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m0_brake(0x86 or 134), then the brake amount, then the register
        // of motor_m1_brake(0x87 or 135) and again the brake amount.
        REQUIRE(usart.get_send_byte() == 134);
        REQUIRE(usart.get_send_byte() == brake_amount);
        REQUIRE(usart.get_send_byte() == 135);
        REQUIRE(usart.get_send_byte() == brake_amount);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);
    }
```

---

## Testing general brake function with negative value.

A brake value of -50 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

Comment blocks inside code are for additional information.

```cpp
    SECTION("Testing general brake function with negative value") {
        int brake_amount = -50;
        motor_controller.brake(brake_amount);
        // This should send 4 bytes over the usart bus. First the register
        // of motor_m0_brake, then with 127, because int -50 is
        // converted to a uint8_t, and limited to max 127m then the register of
        // motor_m1_brake and again the brake amount.
        REQUIRE(usart.get_send_byte() == 134);
        REQUIRE(usart.get_send_byte() == 127);
        REQUIRE(usart.get_send_byte() == 135);
        REQUIRE(usart.get_send_byte() == 127);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);
    }

```

---

## Testing brake on seperate motors with positive value

A brake value of 50 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

```cpp
        int speed = 0;
        int brake_amount = 50;
        motor_controller.brake_m0(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m0_brake(value of 134), then the brake amount. Then the
        // motor_m0_forward register(0x88 or 136), then speed 0.
        REQUIRE(usart.get_send_byte() == 134);
        REQUIRE(usart.get_send_byte() == brake_amount);
        REQUIRE(usart.get_send_byte() == static_cast<uint8_t>(136));
        REQUIRE(usart.get_send_byte() == speed);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.brake_m1(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m1_brake(value of 135), then the brake amount. Then the
        // motor_m1_forward register(0x8C or 0x8C), then speed 0.
        REQUIRE(usart.get_send_byte() == 135);
        REQUIRE(static_cast<char>(usart.get_send_byte()) == brake_amount);
        REQUIRE(usart.get_send_byte() == static_cast<uint8_t>(140));
        REQUIRE(usart.get_send_byte() == speed);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);
    }
```

---

## Testing brake on seperate motors with negative value

A brake value of -50 will be send towards specific registers.
All these registers end up in the send buffer. The get function checks if those values matches and pops them from the buffer.
After the test, the size of the buffer must be 0.

```cpp
    SECTION("Testing brake on seperate motors with negative value") {
        int speed = 0;
        int brake_amount = -50;
        motor_controller.brake_m0(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m1_brake(value of 134), then with 127, because int -50 is
        // converted to a uint8_t, and limited to max 127. Then the
        // motor_m1_forward register, then speed 0.
        REQUIRE(usart.get_send_byte() == 134);
        REQUIRE(usart.get_send_byte() == 127);
        REQUIRE(usart.get_send_byte() == 136);
        REQUIRE(usart.get_send_byte() == speed);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);

        motor_controller.brake_m1(brake_amount);

        // This should send 4 bytes over the usart bus. First the register of
        // motor_m1_brake(value of 135), then with 127, because int -50 is
        // converted to a uint8_t, and limited to max 127 Then the
        // motor_m1_forward register, then speed 0.
        REQUIRE(usart.get_send_byte() == 135);
        REQUIRE(usart.get_send_byte() == 127);
        REQUIRE(usart.get_send_byte() == 140);
        REQUIRE(usart.get_send_byte() == speed);

        send_buffer = usart.get_send_bytes();
        // Check if send buffer is empty, which should be after these 4 bytes.
        REQUIRE(send_buffer.size() == 0);
    }
```

---

## Outcome of tests and further actions done:

- The tests found some errors in the code. Especially the brake functions. Fixes were applied accordingly and everything works. The fixes that were applied are mentioned in the development log.




# 6. UML-Diagrams

![Class Diagram](https://cdn.discordapp.com/attachments/547761100926746624/597444884395196435/Copy_of_Classdiagram_Moving_platform_1.png)


## Class diagram explanation

### moving_platform_c
For this class we have chosen to make it abstract since some of the function can be different and some functions have to be a certain way regardless of what platform it is.

### rhino_c (example)
An example of an implementation of the above class is the Rhino class, the rhino has to move forward using the Qik motor controller. This is different from the Turtle and that is why this is why we have an abstract class.

### Qik2s12v10_c

The Qik2s12v10_c class contains all the functionalities of the chip it is meant for, it requires a usart connection to work and most of the commands for the motor controller are sent using usart.

The previous version of this class combined private variables and enums (not enum classes) since this can be seen as inconsistent we have chosen to use enum classes for type safety and no implicit conversions.
	There is some functionality not listed in this class diagram those functionalities are:
	A << operator that is used to cout qik_2s12v10_set_configuration_parameter_return to a readable string for the user.
	A << operator that converts qik_2s12v10_registers to uint8_t.
	A << operator that converts qik_2s12v10_configuration_parameter to uint8_t.
	A << operator that converts qik_2s12v10_error to a readable error string.

### qik_2s12v10_registers

This enum class contains all the callable registers needed to control the qik2s12v10 chip. One of the reasons why it has an own enum class is another chip, the 2s9v1, uses the same registers. To make our code and this enum class compatible with that chip little change is required.

### qik_2s12v10_error
	
For every error state of the chip, another bit is set in an error byte, to compare this to an error we have taken all the errors and put them in an enum class. We have also made some functionality to print the errors using << operator. This is all done using couts since it will only be read out by a computer connected to the Arduino for now.

### qik_2s12v10_set_configuration_parameter_return

There are some configurations parameters that can be set, these have some limitations checked by the chip. Whenever one of the things sent to the chip is wrong, an error code is sent back. This error code can have multiple we put this in an enum class and made the << operator. Again this operator can only be used when connected to a computer however the function to set a parameter should not be called often since this is on EEPROM and it has limited writes.

### qik_2s12v10_configuration parameters
	
This enum class contains all possible configuration parameters that can be set by the 2sv12v10 chip again these parameters have some overlap with the 2s9v1 chip so for reusability this has been set in an enum class.

### Update class Diagram
Updated class diagram with the following items:

These changes were made due to review of the current class diagram. We had an empty implementation of the move functions. These (implementations of) these functions will be added when the moving_platform can actually receive a coördinate and move there. This will not be ready until navigation, mapping and swarm activity are ready. Privates static variable also had to be added for the various functions to make the platform run straight.
Furthermore, there were some style errors: typo’s and inconsistency according to style guide.

Changes are listed below.
```
moving_platform_c: 
- speed & steering_angle are now private instead of protected.
- base_module_c was missing.
- set_speed is now pure virtual.
- set_steering is now pure virtual
- move(const int8_t &) is now virtual instead of pure virtual
- move(const int8_t &) is now virtual move(const uint16_t &)
- move(const int8_t &, const int8_t&) has been removed.

turtle_c:
- Added 2 motor_encoder pins to the constructor.
- Fixed typo's
- added _c postfix to class.
- move(const int8_t &, const int8_t&) has been removed.

beetle_c:
- added 2 motor_encoder pins to the constructor.
- Fixed typo's
- added _c postfix to class.
- move(const int8_t &, const int8_t&) has been removed.
- added 9 static variable.

turtle_encoder_c:
- renamed class from encoder to turtle_encoder
- Added return type of get_speed()
- Changed time to interval
- Change time type from int8_t to uint64_fast_t

rhino_c:
- added 2 motor_encoder pins to the constructor.
- added _c postfix to class.
- move(const int8_t &, const int8_t&) has been removed.
- added 3 static variable.
```
# 7. Get started 
Moving platform consists of several platforms: Turtle, Beetle and Rhino. 

## Turtle
The Turtle is a small moving platform. He is not very strong and still needs to be worked on to make it move in a straight line. It uses a l9110n motor contoller and RKI-3142 light encoder.
![pic](https://trello-attachments.s3.amazonaws.com/5c7923040d2e22250f3ea138/5cd43200640738720848b0b5/f13ba7e4db32a809c68c9daf96fe066f/IMG_20190508_114621.jpg) It is relatively slow compared to the other platforms,  The carry weight is not tested yet. The advantage is that he can one more than a flat terrain. it weighs 300 grams and is 15 cm by 25 cm and 7 cm high.

  ### Code for Rhino:
The basis code to create the beetle object .
~~~
auto pin_d2 = hwlib::target::pin_in(hwlib::target::pins::d2);
auto pin_d3 = hwlib::target::pin_in(hwlib::target::pins::d3);
// Motor left forward channel
auto pwm_channel_0 = pwm_c(0);
// Motor left backward channel
auto pwm_channel_1 = pwm_c(1);
auto direction_pin_0 = hwlib::target::pin_out(hwlib::target::pins::d38);
auto direction_pin_1 = hwlib::target::pin_out(hwlib::target::pins::d40);
auto turtle_motor_left =
r2d2::moving_platform::l9110(pwm_channel_0, direction_pin_0);
auto turtle_motor_right =
r2d2::moving_platform::l9110(pwm_channel_1, direction_pin_1);
auto left_rotary_encoder = r2d2::moving_platform::rotary_encoder_turtle(pin_d2);
auto right_rotary_encoder =
r2d2::moving_platform::rotary_encoder_turtle(pin_d3);
auto turtle = r2d2::moving_platform::turtle_controller(
turtle_motor_left, turtle_motor_right, left_rotary_encoder,
right_rotary_encoder); 
~~~
The different functions to controll the beetle
~~~
// Speed From -32,768 until 32,767.
turtle.set_speed(x);
// Turn in degrees. x in degrees to turn, y side -1 is right and 1 is left.
turtle.turn(x, y);
// The update the speed to the l9110.
turtle.update();
~~~

### How to connect 
[diagram](https://i.ibb.co/F7rf0Dt/Turtle.png)

### Parts 
- The moving platform: [Motor Smart Robot Car Chassis]([https://nl.aliexpress.com/item/32554236304.html?spm=a2g0o.detail.1000060.2.1bb75b97V7xBOZ&gps-id=pcDetailBottomMoreThisSeller&scm=1007.13339.99734.0&scm_id=1007.13339.99734.0&scm-url=1007.13339.99734.0&pvid=fac97265-0ba9-47ba-be56-9ff7211b150e](https://nl.aliexpress.com/item/32554236304.html?spm=a2g0o.detail.1000060.2.1bb75b97V7xBOZ&gps-id=pcDetailBottomMoreThisSeller&scm=1007.13339.99734.0&scm_id=1007.13339.99734.0&scm-url=1007.13339.99734.0&pvid=fac97265-0ba9-47ba-be56-9ff7211b150e)).
- Qik2s12v10  available in the lab R2D2 closet. [link]([https://nl.aliexpress.com/item/32829839431.html?spm=a2g0o.productlist.0.0.644e5f90xEqi0p&algo_pvid=0e904eee-b21e-4bbf-bb40-9cab8b40fb38&algo_expid=0e904eee-b21e-4bbf-bb40-9cab8b40fb38-0&btsid=ddf3a716-8d62-49b4-a046-740dfb565b50&ws_ab_test=searchweb0_0%2Csearchweb201602_8%2Csearchweb201603_55](https://nl.aliexpress.com/item/32829839431.html?spm=a2g0o.productlist.0.0.644e5f90xEqi0p&algo_pvid=0e904eee-b21e-4bbf-bb40-9cab8b40fb38&algo_expid=0e904eee-b21e-4bbf-bb40-9cab8b40fb38-0&btsid=ddf3a716-8d62-49b4-a046-740dfb565b50&ws_ab_test=searchweb0_0%2Csearchweb201602_8%2Csearchweb201603_55))
- motor with enocers available in the lab R2D2 closet.
- Arduino Due

## Beetle
The Beetle is a moving platfrom from the company probotics BV. The beetle needs 2 analog pins for the encoders and a Useart connection for de Qik2s12v10 that is the motor controller. ![pic](https://i.ibb.co/RgY3Sj3/Whats-App-Image-2019-06-24-at-13-18-28.jpg) It is relatively fast compared to the other platforms, It is manoeuvrable and can carry up to 5 kg. The disadvantage is that he can only drive on flat terrain. it weighs 6 kilos and is 40 cm by 40 cm and 20 cm high.

  ### Code for beetle:
The basis code to create the beetle object .
~~~
//pins and usart 
auto encode_m0 = hwlib::target::pin_adc(hwlib::target::ad_pins::a0);
auto encode_m1 = hwlib::target::pin_adc(hwlib::target::ad_pins::a1);
auto qik_2s12v10_reset_pin = hwlib::target::pin_out(2, 25); // digital pin 5
auto usart = r2d2::usart::hardware_usart_c<r2d2::usart::usart0>(9600);
//create the Qik2s12v10
r2d2::moving_platform::qik_2s12v10_c qik =
r2d2::moving_platform::qik_2s12v10_c(usart, qik_2s12v10_reset_pin);
// Create internalcommunication
r2d2::comm_c comm;
// Create The moving platform the Beetle
auto beetle =
r2d2::moving_platform::beetle_c(qik, comm, encode_m0, encode_m1); 
~~~
The different functions to controll the beetle
~~~
// Speed in percentage. From -100 until 100 percentage.
beetle.set_speed(x);
// Move x centimers forward. From 0 until 32,767 cm.
beetle.move(x);
// Turn in degrees. From -90 until 90 degrees.
beetle.turn(x);
// The canbus proccess function.
beetle.proccess();
~~~

### How to connect 
[diagram](https://camo.githubusercontent.com/da558a7f2bb5a8d06388adc107063ced1d16eea2/68747470733a2f2f692e6962622e636f2f4c7057353248362f36383734373437303733336132663266363336343665326536343639373336333666373236343631373037303265363336663664326636313734373436313633363836643635366537343733326633353335333533343336333933353332333833383334333333323338333833363332333632663335333833303334333833343334333733383330333333323334333133323336333833323266373536653662366536663737366532653730366536372e706e67)
There needs to be some soldering for the Qik2s12v10 [picture](https://drive.google.com/open?id=1K4JWM0nq5DL-dpNaeAats2l_pDCsijds)
These are the ground an 5 volt cabels for the encoders of the motors

### Parts 
- Rosbee platform available in the lab R2D2 closet.
- Qik2s12v10  available in the lab R2D2 closet. [link]([https://www.pololu.com/product/1112](https://www.pololu.com/product/1112))
- motor with enocers available in the lab R2D2 closet.[link](http://www.pololu.com/product/2824/resources)
- Connection board available in the lab R2D2 closet.
- Arduino Due

## Rhino
The Rhino is a moving platform with high torque but a it is very slow. This way it can move heavy objects. The Rhino needs 2 analog pins for the encoders and a Useart connection for de Qik2s12v10 that is the motor controller. ![pic](https://trello-attachments.s3.amazonaws.com/5c7923040d2e22250f3ea138/5cd4320c456f5d6ed10d2687/b3e93092e0c8ea43f9896ca64e6bb85f/IMG_20190508_115010.jpg) It is relatively slow compared to the other platforms,  The carry weight is not tested yet. The advantage is that he can one more than a flat terrain. it weighs 6 kilos and is 40 cm by 60 cm and 10 cm high.

  ### Code for Rhino:
The basis code to create the beetle object .
~~~
//pins and usart 
auto encode_m0 = hwlib::target::pin_adc(hwlib::target::ad_pins::a0);
auto encode_m1 = hwlib::target::pin_adc(hwlib::target::ad_pins::a1);
auto qik_2s12v10_reset_pin = hwlib::target::pin_out(2, 25); // digital pin 5
auto usart = r2d2::usart::hardware_usart_c<r2d2::usart::usart0>(9600);
//create the Qik2s12v10
r2d2::moving_platform::qik_2s12v10_c qik =
r2d2::moving_platform::qik_2s12v10_c(usart, qik_2s12v10_reset_pin);
// Create internalcommunication
r2d2::comm_c comm;
// Create The moving platform the Rhino
auto rhino =
r2d2::moving_platform::rhino_c(qik, comm, encode_m0, encode_m1); 
~~~
The different functions to controll the beetle
~~~
// Speed in percentage. From -127 until 127percentage.
rhino.set_speed(x);
// Turn in degrees. From -127 until 127 degrees.
rhino.turn(x);
// The canbus proccess function.
rhino.proccess();
~~~

### How to connect 
[diagram](https://camo.githubusercontent.com/da558a7f2bb5a8d06388adc107063ced1d16eea2/68747470733a2f2f692e6962622e636f2f4c7057353248362f36383734373437303733336132663266363336343665326536343639373336333666373236343631373037303265363336663664326636313734373436313633363836643635366537343733326633353335333533343336333933353332333833383334333333323338333833363332333632663335333833303334333833343334333733383330333333323334333133323336333833323266373536653662366536663737366532653730366536372e706e67)
There needs to be some soldering for the Qik2s12v10 [picture](https://drive.google.com/open?id=1K4JWM0nq5DL-dpNaeAats2l_pDCsijds)
These are the ground an 5 volt cabels for the encoders of the motors

### Parts 
- The moving platform (can't find link).
- Qik2s12v10  available in the lab R2D2 closet. [link]([https://www.pololu.com/product/1112](https://www.pololu.com/product/1112))
- motor with enocers available in the lab R2D2 closet.[link](http://www.pololu.com/product/2824/resources)
- Connection board available in the lab R2D2 closet.
- Arduino Due


# 8. Notes

# 9. Development log
## Sprint 14 
### Fixes made after unit-tests
- Fixes made:
- -  Due to the tests, we fixed the casting inside the brake function. There was some conversion happening from uint8_t, to int8_t, to a character. This was written towards USART and the incorrect value was written. The brake was unreliably there. [Link to hotfix](https://github.com/R2D2-2019/moving_platform/pull/28)
- -  Due to the tests, we found that the brake function was not limited to only write values from 0 to 127(which the register only accepts according to the datasheet). This was fixed in a patch. This was made a patch and not a hotfix due to the fact that the robot still brakes, and therefore not extremely vital that its implemented. [Link to patch](https://github.com/R2D2-2019/moving_platform/pull/32)

## Sprint 13
### Overall:
UML class diagram is changed. This means we had to refactor the code. Master branch has the most updated code with the beetle class operational. Rhino code is still in the works of merging with Master(but has a working version on release).

### Rhino:
Rhino is now able to turn accurately with the encoders. The Rhino will be able to turn accurately with 0 to 180 degrees in both directions. The turn is made stationary, so at the moment you can't drive and turn at the same time.

## Sprint 11
The qik-motor controller code has now been finished with all the required features. The qik code has also been edited so that most of the code duplication has been removed. We also made it easier to debug the motor controller with overloads of the << operator for the error codes.
Since there are many cables involved, especially when other arduinos and the canbus are connected. This is why I have made a design and a prototype board to click on the Arduino. Since there was Tuesday a strike, I was not able to finish this…

A lot of tests for the RHINO are performed. The following things are tested:

- The RHINO's turn function: this is done and works great.
- the RHINO's canbus implementation: this is done, the RHINO can be controlled with manual control using robOS.
- Speed tests for the RHINO on consistency and time. 

### Turtle:
To the turtle is a PID added so it can drive straight witch also can be used as a cruise control. There is a turn function added but does not work perfectly, It`s maybe a hardware failure because the motors are not always working fine. there is made a calculation for the turn function how much it a wheel must rotate to rotate a certain degree but it has to be recalculated. the calculation came from this [webiste](https://learn.parallax.com/tutorials/robot/activitybot/regular-polygons-and-circles/calculating-angles-rotation) and the measurements are done by the scrum team it self.
Also in the next sprints RTOS should considered to be added because now only 1 encoder can be read witch cost to much time. If rtos will be added there is a chance that the turn function will work beter.

## Sprint 10
For the qik-motor controller, we changed up how the variables were stored they now are contained within enum classes. We also added a brake function that uses the brake capabilities of the chip.

The qik-motor controller, does have added a break function. and we noticed that the break function stopped much more accurately / faster than setting the power to zero.

We have also a accurate for turning the moving platforms like a real car: the faster it drives, the harder it is to make a big turn. The implementations of it is done in the RHINO but we haven't test it because the problem with uart

We adjusted our usart code to the new standard. When testing the new code, sadly our code for the BEETLE broke down. 2 full days spent to find the error. This sprint we did not find the error. We resetted our code and the usart code to our demo commit, but weirdly enough this did not fix the problem. Hardware tests were done, hardware is fine. This is a mystery that still needs solvement. 

To control the turtle the l9110 class has been added witch controls the l9110 2-channel motor driver with pulse width modulation. Because dc motors of the same model can be different in speed there is an encoder used to measure the speed of the wheels. The encoder has a while loop with a time length of 100ms to measure. The limit to be in while loop is set at 50ms by the leads. A solution to this problem can be to use rtos but that has to be found out. with measurement of the encoder the turtle class can correct the motors so they have both the same speed. the algorithm to correct the motors is not perfect so for the next sprint there must be used a PID.

## Sprint 9
This sprint, a new moving platform is introduced: [the RHINO](https://trello-attachments.s3.amazonaws.com/5c7923040d2e22250f3ea138/5cd4320c456f5d6ed10d2687/b3e93092e0c8ea43f9896ca64e6bb85f/IMG_20190508_115010.jpg). This is a platform that's using tracks. This platform is tested but needs some more testing. Luckily it also is using the qik_2s12v10 board, so not much research is necessary.

This sprint we also made code for the BEETLE to communicate with the module "manual control". The BEETLE is now functioning with orders from manual control via the canbus and is driving around! The BEETLE has its first implemented turn function. It is not 100% accurate, but good enough to demo. More research is needed about this.

My arduino board has been fried during testing the qik_2s12v10. We are still not sure where this went wrong. We assume the wires on the qik_2s12v10 made a connection, so we soldered this again and put some hotglue on it so no connection can be made anymore.

Classdiagram was inaccurate (we faced some errors while programming), so we updated this. The substantiation and changes can be found here: https://docs.google.com/document/d/1jMpDIjQ81UkTE6w5JAHvLxOJS5qQrAVf7eO3rfy9-WM/edit?usp=sharing

## Sprint 8 (team switch) 

Code of qik_2s12v10_c has been adjusted. Many functions were made, but with no content. It was not written anywhere why this code should be implemented. For example, a function called brake_m0. It was empty and I did not see the benefit of this function. In my opinion, you could break with the function to adjust your speed to 0. This is why I have deleted these 3 functions. I did add a brake function, which calls the motor function with a speed set to 0. It is for the user logical to have a function "brake". Further, I have tested the functionality of the hardware. This was all fine.

The PR to master had a lot of problems. Some of those problems have been fixed, but there is decided that the code is not ready to go to the master branch. 

The Turtle could only move forward or backwards using the maximum speed, this, however, can be fixed by using a PWM signal. We have done research for the h-bridge and made sure the PWM library was capable of running the h-bridge the intended way.

## Sprint 6

During the final sprint of this period, we finished the uniform tests and are working on transitioning the entire module to a new group. This means that every piece of documentation has been accounted for and that the next team that will receive the ‘moving platform’ module can start their work easily by reading our improved documentation.


## Sprint 5

This week the team started working on a new ground moving platform, the so-called ‘Beetle’. The beetle is a somewhat bigger rover than the turtle. We started to test the Beetle with the Arduino code to see how well it performed and what we could expect from this rover.
Also due to feedback from the group and product owner, a start on uniform testing was made. 


## Sprint 4

This week the team started working on making a prototype of the Turtle. The team performed different kinds of tests to see how well the ‘Turtle’ would perform in the field. A test report of this was made to show the product owner how well this small rover would be useable.


## Sprint 3

This week the team were looking into and were researching different sort of motors and tires. 


## Sprint 2

This second sprint the team explored the three categories of moving platform deeper because the team had to make an advisory report to the CEO. We kept the subgroups that we used the week before so that every member of the team would not have to become familiar again with the material.

## Sprint 1

The first sprint we divided the different modules within the group. The module was a moving platform module that we broke down into three different categories, air, land and water drones/rovers. We split these three moving platform modules into groups of two within our own group.


# Archive

There is a click on design, so the qik2s12v10 does not need wiring. The prototype is not finished yet, it is in the TI-lab
![wiring](https://cdn.discordapp.com/attachments/555469528843288626/583205127456817162/wiring.png)

