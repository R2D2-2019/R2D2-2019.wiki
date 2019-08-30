# Module Servo Interface
A module that can control all kinds of servo's using a simple interface

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |UML Diagrams  |
| 4 |Getting Started  |

## 1. Description
This module is an abstract interface for servos, which can easily be expanded to use any servo of your needs.<br>
It will be able to:
* set the angle
* get the angle
* add to the current angle
* subtract off the current angle


## 2. Interface description
#### Input
The desired angle in degrees or the amount the servo needs to rotate in degrees.

#### Output
The angle can be get which will return a value in degrees.
When the angle is set the servo while rotate to the given angle.
When an angle is added/subtracted the servo will rotate to the new position.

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
The interface that all servos need to implement. A PWM is saved along with an angle which holds the current angle of the servo.
During design there where thoughts about using maximum and minimum range for the servo to be saved here, however some servos are continuous servos which have no maximum range and can turn unlimited.<br><br>

The functions get_angle and get_pwm are implemented but made virtual, so the decorator class can make adjustments to any of these calls.

### sg90_c class
An implementation for the sg90 servo ([Datasheet](http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf)).
Some basic information is stored in here as protected consts, the reason behind this is that a rtos implementation was going to be made of this same servo. This prevented redundant information.

### pca9685_c class
I will be referring to a lot of things from the datasheet, so for more/extra information consult [this datasheet](https://cdn-shop.adafruit.com/datasheets/PCA9685.pdf). The PCA9685 works via an i2c bus and has up to 16 channels that can be used to control up to 16 different servos. A pointer array of servo interfaces is used to store servo information, this is done because the interface is abstract. The amount of servos is held track of via the servo_index.<br><br>

The led_cmd is a command that is build up of these three components [LEDn_OFF_L register, LEDn_OFF_L value, LEDn_OFF_H value]. the first one is the register of the selected LED (since the PCA9685 is originally used as a led controller all the registers are called LED) called the LED OFF register for the least significant bits. then the value of this register and then the value of the next register (this can be done because on startup of the program the chip is being put in a state called AI (auto increment) which automatically make the chip move a register up after writing). the rest of the variables are some register addresses and standard commands.<br><br>

The class has a function to add servos using parameter packing, This means that you can add as many servos in one function call as you like. the unpack_add_servo overloaded functions are responsible for unpacking and adding the servos. The reason for choosing parameter packing is that you can easily add as many servos as you want in your program wherever you like.

### sg90_rtos_c class
This class implements the sg90_c class for rtos purposes. the set and add angle have been made into interfaces.

### servo_decorator_c class 
The servo decorator class uses [the decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern) for decorating the functionalities.
The following decorators where added (many more can easily be added):
* **servo_mirror_c:** mirrors the input given to the set and add function
* **servo_logger_c:** sends the current angle of the servo to the console when the set or add function is called
* **servo_led_c:** blinks a led right before activating the servo

## 4. Getting started

### Expanding the interface
The interface can easily be expanded by implementing the servo_c interface.
the two functions that need to be implemented are the set_angle and add_angle.
#### example sg90_c:
```C++
class sg90_c : public servo_c {
    public:
        sg90_c();
        virtual void set_angle(const int16_t &new_angle) override;
        virtual void add_angle(const int16_t &adding_angle) override;
};
```
The set_angle and add_angle need to set the internal pwm.

```C++
void sg90_c::set_angle(const int16_t &new_angle) {
        if (new_angle >= min_rotation && new_angle <= max_rotation) {
            angle = new_angle;

            pwm.time_on_us =
                (angle - min_rotation) * rotation_time_ratio + min_time_on_us;

            /*
            calculate the frequency in us
            by dividing 1 through the frequency results in seconds
            multiply by 1 000 000 to get to micro seconds
            multiply by number of steps 255
            */
            pwm.duty_cycle =
                pwm.time_on_us / (1.f / pwm.frequency * 1'000'000) * 255;
        }
    }

    void sg90_c::add_angle(const int16_t &adding_angle) {
        if (((adding_angle + angle) <= max_rotation) &&
            ((adding_angle + angle) >= min_rotation)) {
            set_angle(adding_angle + angle);
        }
    }
```
Optional:
you can implement the get_pwm and get_angle if you need these to perform extra/other functionalities.

### Using the module
The module has the following three concrete implementations:
* Direct
* Via the PCA9685
* Via RTOS

#### Direct
To use the servo directly you need to include the [R2D2 PWM library](https://github.com/R2D2-2019/PWM_library).
next you need to create the servo object and your done. You can now simply call the set/add servo command and send out the PWM signal.
##### example
```C++
int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    auto sg90_servo = r2d2::servo_interface::sg90_c();
    r2d2::servo_interface::servo_c *servo = &sg90_servo;

    auto pwm_0 = r2d2::pwm_lib::pwm_c(0);
    pwm_0.set_global_pwm_clock(servo->get_pwm().frequency,
                               r2d2::pwm_lib::clocks::CLOCKA);
    pwm_0.select_frequency(r2d2::pwm_lib::frequencies::CLOCKA);

    for (;;) {
        servo->set_angle(90);
        pwm_0.set_duty_cycle(servo->get_pwm().duty_cycle);
        hwlib::wait_ms(1000);

        servo->set_angle(-90);
        pwm_0.set_duty_cycle(servo->get_pwm().duty_cycle);
        hwlib::wait_ms(1000);
    }
}
```
![](https://cdn.discordapp.com/attachments/283335957787312129/617098751605211139/Untitled_Sketch_2_bb.png)

#### Via the PCA9685
Create the PCA9685 object and up to 16 servo objects. Next add the servos using the add_servo function.
The servos will receive an id upon adding. The id will start at 0 so the first servo will be 0 the next 1 and so on.
##### example
```C++
int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    auto sg90_servo = r2d2::servo_interface::sg90_c();
    auto sg90_servo2 = r2d2::servo_interface::sg90_c();
    auto sg90_servo3 = r2d2::servo_interface::sg90_c();
    auto sg90_servo4 = r2d2::servo_interface::sg90_c();
    auto sg90_servo5 = r2d2::servo_interface::sg90_c();

    auto bus = r2d2::i2c::i2c_bus_c(
        r2d2::i2c::i2c_bus_c::interface::interface_0, 100000);

    r2d2::servo_interface::pca9685_c servos(bus, 0x40);

    servos.add_servo(sg90_servo, sg90_servo2, sg90_servo3, sg90_servo4,
                     sg90_servo5);

    for (unsigned int i = 0; i < 5; i++) {
        servos.set_angle(i, -90);
    }

	

    for (;;) {
        hwlib::cout << servos.get_angle(1) << "\n";
        for (unsigned int i = 0; i < 5; i++) {
            servos.add_angle(i, 1);
            hwlib::wait_ms(20);
        }

    }
}
```
#### Via RTOS
For the RTOS Simply create the sg90_rtos_c object with a pin_out and run RTOS.
##### example
```C++
int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    auto pin = hwlib::target::pin_out(hwlib::target::pins::d7);

    char one[] = "one";

	auto my_sg90 = r2d2::servo_interface::sg90_rtos_c(pin, one);
    (void)my_sg90;

	r2d2::servo_interface::servo_c *my_servo = &my_sg90;

	my_servo->set_angle(90);

	rtos::run();
}
```
#### Using the Decorators
De decorators can all be added on each other in any order you like.
Simply create a decorator object and give that object the servo you like to decorate.
##### example
Make two servos rotate in mirror to each other, make them log to screen and let a led blink
```C++
int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);

    auto sg90 = r2d2::servo_interface::sg90_c();

    auto servo0 = r2d2::servo_interface::servo_mirror_c(sg90);
    auto servo1 = r2d2::servo_interface::sg90_c();

    auto logger0 = r2d2::servo_interface::servo_logger_c(servo0);
    auto logger1 = r2d2::servo_interface::servo_logger_c(servo1);

    auto pin0 = hwlib::target::pin_out(hwlib::target::pins::d2);
    auto pin1 = hwlib::target::pin_out(hwlib::target::pins::d3);

    auto led0 = r2d2::servo_interface::servo_led_c(logger0, pin0);
    auto led1 = r2d2::servo_interface::servo_led_c(logger1, pin1);

    auto bus = r2d2::i2c::i2c_bus_c(
        r2d2::i2c::i2c_bus_c::interface::interface_0, 100000);

    r2d2::servo_interface::pca9685_c servos(bus, 0x40);

    servos.add_servo(led0, led1);

    for (unsigned int i = 0; i < 2; i++) {
        servos.set_angle(i, -90);
    }

    for (;;) {

        for (unsigned int i = 0; i < 2; i++) {
            servos.set_angle(i, 90);
            hwlib::wait_ms(700);
        }
    }
}
``` 

### acquiring parts
All parts can easily be acquired in the Turing Lab.

