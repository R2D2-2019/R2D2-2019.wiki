# Table of Contents
1. [Description module](#description-module)
1. [User story](#user-story)
1. [Input](#input)
1. [Output](#output)
1. [Why is this module relevant?](#why-is-this-module-relevant)
1. [Definition of Ready](#definition-of-ready)
1. [Definition of Done](#definition-of-done)
1. [Installing Pyaudio](#installing-pyaudio)
1. [Power usage](#power-usage)
1. [Wiring Schematic](#wiring-schematic)
1. [Class diagram](#class-diagram)
1. [Internal workings](#internal-workings)
1. [Development Log](#development-log) 

## Description module

The microphone module is used to record audio and convert it to a digital stream.
The module should also manage to some degree or incorporate a chosen audio standard. The common consensus dictates that it would be best to make use of a widely used standard. Due to the nature of modularity that has been chosen within the R2D2 project, communication regarding the usage of the recorded audio is of vital importance. In large this has to do with the following few points:

- The audio should be clear enough to understand spoken word
- The audio can be exported (server side) to a format that can be used by the voice recognition module.
- Research can be found [Here](https://docs.google.com/document/d/1h88VErjuzaRWg_SYTYdKHk5XrEwxishMVMQHdxZkZyY/edit#)
 

## User story

As a robot operator I want to be able to record audio in order to make (if possible, automated) decisions based on the input I've received.

## Input
Analog sound
## Output
Depending on the need in the Voice recognition. This will most likely be WAV

## Why is this module relevant?
Being able to record audio and convert it to a digital stream is a requisite for usage in the field when it comes to 
- Recording for the purpose of voice commands
- Recording for the purpose of streaming

## Definition of Ready
- Assigned to a team

## Definition of Done
- Approval from the executive board based on the presented usage (does it do what it should?)
- Tested by developers
- Peer Reviewed
- Merge approval by leads

## Installing Pyaudio
This module needs Pyaudio to make usb mics work. The installation process is not that difficult. To install it you need to do the following within your Raspberry Pi terminal:

```
sudo apt-get install libportaudio0 libportaudio2 libportaudiocpp0 portaudio19-dev
sudo pip3 install pyaudio
```

Once you have Pyaudio installed and you want to use a usb mic, you need to know which index the microphone you're using has. Once the microphone is plugged in, type the following command in a terminal of your Raspberry Pi: 
```
lsusb -t
```

You will see a list of connected usb devices, the one that contains “Class=Audio, Driver=snd-usb-audio”, is the microphone and thus has the index that you will need to use.

## Power Usage
| Volt | mAmp | Wattage | circumstances                           |
|------|------|---------|-----------------------------------------|
| 4.9  | 160  | 0.78    | Peak (startup)                          |
| 4.9  | 140  | 0.68    | Heavy-load (full operation)             |
| 4.9  | 110  | 0.54    | Normal / standby (no traffic requested) |
| 4.9  | 90   | 0.44    | lowest (when sleep)                     |

## Wiring schematic
![revisited wiring schematic for microphone](https://i.imgur.com/oXPkLzB.png)

## Class Diagram
![class diagram for module and microphone_controller_c classes](https://i.imgur.com/fFYjOaG.png)

## Internal workings
The ```module_c``` class inherits from ```base_module_c``` as provided by the R2D2-build team.
```module_c``` overrides the ```process()``` function so we can handle how we want to answer
requests on the CAN bus. Inside of the ```process()``` function we make use of a 
```microphone_controller_c``` object which ```module_c``` has a reference to.

```microphone_controller_c``` uses the abstract ```hwlib::adc``` class so users can 
decide to use which class can be used to implement it's functionality. We use ```hwlib::target::pin_adc```
which can control an analog Arduino Due pin. This pin is used to take a measurement (sample) from
the KY-038 module. Of course this happens with the hardware configuration as shown in the 
wiring schematic above.

The option to mute the microphone is implemented in the controller class, however it is a function
that is not used in the application we are using it for.

The sample function makes sure that the entire buffer is filled with samples read from the analog
pin (```hwlib::adc or hwlib::target::pin_adc```) as fast as possible. This buffer is 63 16-bit 
values long. Using 1 byte (8 bits) for our samples would reduce the quality of the input data too much
and we are already losing resolution since the microcontroller adc collects at a 10-bit resolution at maximum.

The internal data size for a CAN bus frame is 248 bytes. Internally however they are treated as 128 byte blocks so we have to divide that by our sample size; since we use a ```uint16_t``` type for our samples we have to divide it by 2 (it is 2 bytes), leaving us with 64 samples per buffer. Except we still have to substract 1 sample because we need that for the length of the buffer. This is why we use a static buffer size value of 63.

## Development Log
### sprint 22
Fixed my namespace issues, since i had to use the abstract classes
for the analog to digital converter in my class declarations and overload
them whenever i got to instatiate my class with the implemented arduino 
adc pin class.

Made a Pull Request from the ```feature-due-adc``` branch to ```release```.
Review by a collegue mentioned that I shouldn't have magic numbers in my 
source files (the size of the internal communications buffer in 16 bits).
I created a function ```get_buffer_size()``` to get the size from my microphone
controller class. Now the size is only statically (and const) defined in
the controllers private variables.

Made a Pull Request to master from release. A technical lead, Lex, requested the following changes:
 * make the buffer size constexpr instead of const (determine during compile time).
 * the ```get_buffer_size()``` function should also be const.
 * Run clang format on my source files
 * change ```sample_buffer``` from C-style array to a C++ std::array

These changes where implemented and Lex approved my changes and PR.

Second technical lead, Nico, requested the use of < and >
in my preprocessor include statements instead of quotes. This has been 
done and I am awaiting approval to merge to master now.

### sprint 21
Adding a buffer to take multiple sample's from the analog input. 
This buffer is the same size as the buffer used internally for the
internal communication module. This is done with optimalization
of the array frame in mind

Adapted the wiring schematic (and in real life) to use the PAM8403 amplifier
circuit. See above for updated version.

Wrote the ```process()``` function for the module, it now waits for microphone
frame requests and sends a full buffer of samples to the CAN bus.

Had a compile time bug about trng.h (the true RNG module) can't be found.
This was a submodule issue so a recursive submodule include from the
repository quickly solved this problem. Also use a constant value for
the buffer length in module.hpp, this value should not be calculated at
runtime since it always stays the same.

The code as it is now compiles and works for arduino on my system, I know
that is a known mantra ("It works for me!") but the weird thing is it seems to be
about the namespaces. Now I'm not sure if my hwlib version is the new one that we
should use for the R2D2 project because my compiler doesn't warn me about the issues
locally. The toolchain should be the same however. Need to fix this fast.

### sprint 20
Figured out that the module I received isn't the one that was in working order.
So now I'm stuck with a suboptimal module (KY-038) that I have to get working somehow.

Researched how audio sampling works with this module, since it isn't really designed
for that. Came to conclusion that we have to implement FFT (Fast Fourier Transforms).

Wiring the module in a variety of ways, data that I am getting back either always
stays the same even with varying sound levels, or it are weird values that cannot
be correlated with the input (sound) I am giving the module.

The wiring I came up with after writing a test binary for the arduino has to be updated
in the wiring diagram...

### sprint 19
Researched how the microphone has to be wired (hardware) to the arduino.
Last team used an amplifier.

Got the frame for sending the raw audio data approved and merged to master,
it uses the R2D2 optimised array for speed and is calculated to have the best
length for the internal buffer.

Refactored the ```module_c``` class to use a reference to the ```microphone_controller_c``` class.

[Refactored the ```microphone_controller_c``` class](https://github.com/R2D2-2019/microphone/commit/3dbf3d12abd7167590a7f9417078e0d4809e0b4a) to use checks whether to mute or not,
Also really implemented the mute function so it blocks the reading of audio data.

### sprint 12
Continued working on the [reseach] and added apa with a handy tool called paperpile.
The research is updated on almost every aspect
(https://docs.google.com/document/d/1h88VErjuzaRWg_SYTYdKHk5XrEwxishMVMQHdxZkZyY/edit#heading=h.w81nffgbwyah)

The code has been started to use the arduino as a microphone. This has not been tested due to the location of the 

### sprint 11
Continued working on the [reseach](https://docs.google.com/document/d/1h88VErjuzaRWg_SYTYdKHk5XrEwxishMVMQHdxZkZyY/edit#heading=h.w81nffgbwyah) The research sould need a tiny bit of work since the references aren't apa yet
### sprint 10
We continued the research and made a prototype of the microphone working with just an arduino. The file read by the data can be stored in a WAV format

### sprint 9
We decided to rewrite the research since there are no conclusions or connections made. 

### sprint 8 new team
The received research was not sufficient enough to make decision what hardware and code should be used. We are working out what to do with it all 

### sprint 7 [week 16 - 17]
This sprint we prepared the module to be moved from team 2 to another team. We finished some researched and tested our code that uses Pi audio.

### sprint 6
In sprint 6 we did some research on Pi audio and tried to implement this.

### sprint 4
So far we started using a 'trial and error' method. We are using the MAX9814 electred microphone with amp, at first we were using an arduino due but after some hwlib problems with the adc_pins we have decided that we will switch to the raspberry Pi. The raspberry pi has more processing power so we will run into less problems, however it lacks analog pins so we will have to get an external adc chip. We are currently working on figuring out what chip would be best for this.
 