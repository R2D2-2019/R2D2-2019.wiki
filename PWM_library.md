# PWM library
## General
This library uses the hardware PWM interface of the atmel sam3x8e chip used on the Arduino due. The chip gives the flexibility to reroute PWM channels to several different pins. In this library we decided to chose 1 board pin for each channel. At this moment the library uses 8-bit PWM this means the dutycycle is dived in 255 steps. In the future more precise might be possible but the more bits used for precision the lower the frequency possible. This library uses left-aligned PWM instead of center-aligned PWM. 

## Including it

include this library by adding the following lines to the makefile.due in your module.
```Makefile
#add PWM_library
PWM		              ?= ../../../libraries/PWM_library
include               $(PWM)/Makefile.inc
```

**Note:** This needs to be done before the following block in your makefile.due
``` makefile
# defer to the Makefile.link
include           $(RELATIVE)/Makefile.link
```

then include it by adding `#include <pwm.hpp> ` to your files


## PIN layout
The table below specifies the pins used for each PWM channel. Each channel has a inverse and an 'normal' channel pins are in the table below. Enabling the inverse pin can be done in the constructor or by calling `set_inverse(inverse_enable_disable)`

|PWM ch|Arduino board pin  | inverse pin|
|--|--|--|
| 0 | d34 | d35 | 
| 1 | d36| d37 |
| 2 | d38 | d39 | 
| 3 | d40 | d41 |
| 4 | d9 | N.A. |
| 5 | d8 | d44 |
| 6 | d7 | d45 |
| 7 | d6 | N.A.|

## Important functionality 
### Default frequencies
This function also sets CLOCKA to 50hz and CLOCKB to 200hz since these are common frequencies used in servo control.
 
### Constructing a PWM channel
Each channel can easily be constructed by simply giving the ch number as a parameter in the constructor. By default the constructor sets a channel to 50% duty cycle and to use the frequency of CLOCKA.

``` C++
#include <pwm.hpp> 
int main(){
	auto pwm_0 = R2D2::pwm_lib::pwm_c(0) //construct PWM channel
}
```

### Change the duty cycle of a channel
For each constructed PWM channel you are able to change the duty cycle by calling the `change_duty_cycle(new_duty_cycle)` function this is a member function so used in the following way(see example below). **Note:** the new_duty_cycle is an 8-bit value so ranging from 0-255.
the image below shows a basic PWM signal with varying duty cycles.
**Note:** 50% duty cycle means a 8-bit value of 127.
![enter image description here](http://i67.tinypic.com/s5lpgm.gif)

``` C++
#include <pwm.hpp>
int main(){
	auto pwm_0 = R2D2::pwm_lib::pwm_c(0); //construct a pwm channel
	pwm_0.change_duty_cycle(127); //change duty cycle of pwm_0 to 50%
}
```

### Change frequency of a certain channel
![](http://i64.tinypic.com/9r2l1k.jpg)
Each channel can use a variety of frequencies the table below specifies the frequencies that can be used. The frequencies are specified in the similarly named enum class this enum is used to set the frequencies using the `select_frequency(new_frequency)` the new frequency uses one of the available frequencies from the enum class.(also see code example below)
**Note:** If CLOCKA or CLOCKB are selected for the frequency of a channel all channels using CLOCKA have the same frequency, same goes for CLOCKB of course. To set the frequency of CLOCKA and CLOCKB refer tot the set clocks part. 


| frequency | enum name |
|-------------------|------------------|
| user defined(default 50hz) | CLOCKA |
| user defined(default 200hz)  | CLOCKB |
| 327.680hz(327khz) | f_327680hz |
| 163.840hz(163khz) | f_163840hz |
| 81.920hz (81khz)  | f_81920hz  |
| 40.960hz (40khz)  | f_40960hz  |
| 20.480hz (20khz)  | f_20480hz  |
| 10.240hz (10khz)	| f_10240hz  |
| 5120hz (5khz)		| f_5120hz   |
| 2560hz (2.56khz)	| f_2560hz   | 
| 1280hz (1.28khz)	| f_1280hz	 |
| 640hz				| f_640hz	 |
| 320hz				| f_320hz	 |


``` C++
#include <pwm.hpp>
int main(){
	auto pwm_0 = pwm_c(0); //construct a pwm channel
	auto pwm_1 = pwm_c(1); 
	pwm_0.select_frequency(frequencies::CLOCKB) //set pwm_0 to use CLOCKB
	pwm_1.select_frequency(frequencies::f_1280hz)//set pwm_1 to use 1280hz frequency.
}
```

### Change polarity
By default the polarity is set to positive this means if duty cycle is 70% the channel will be 70% of the period time high and 30% low. Changing the polarity to negative will result in 70% being low and 30% high. This can be achieved by using the following function.
`pwm.set_polarity(new_polarity)`

### Set clocks
Both CLOCKA and CLOCKB can be set to any user defined frequency, since the frequency selector is based on division some frequencies can't be precisely calculated. The code will implement the closest possible frequency. 
Setting the frequency is for the whole PWM controller and is done by calling the `set_global_pwm_clock(frequency, clock)`. Also see the code example below. **IMPORTANT:** As the name already implies this is global so all pwm channels using one of these clocks is affected by the change. it does not matter on what ch you call the function. it is in all cases applicable for all ch's using CLOCKA or CLOCKB


``` C++
#include <pwm.hpp>
int main(){
	auto pwm_0 = R2D2::pwm_lib::pwm_c(0);
	pwm_0.set_global_pwm_clock(1200, clocks::CLOCKB) //set CLOCKB to 1200hz
}
```

> Written with [StackEdit](https://stackedit.io/).