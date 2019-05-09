# Table of Contents
1. [Description module](#description-module)
2. [User story](#user-story)
3. [Input](#input)
4. [Output](#output)
5. [Why is this module relevant?](#why-is-this-module-relevant)
6. [Definition of Ready](#definition-of-ready)
6. [Definition of Done](#definition-of-done)
7. [Installing Pyaudio]
8. [Development Log](#development-log) 

## Description module

The microphone module is used to record audio and convert it to a digital stream.
The module should also manage to some degree or incorporate a chosen audio standard. The common consensus dictates that it would be best to make use of a widely used standard. Due to the nature of modularity that has been chosen within the R2D2 project, communication regarding the usage of the recorded audio is of vital importance. In large this has to do with the following few points:

- The Techleads have (at this time) expressed their intention to make use of the embedded development board [Arduino Due](http://www.geeetech.com/wiki/index.php/Arduino_DUE). For the purpose of storage and processing we need to be able to keep the processing time low, the file size small yet still be able to receive adequate results. **TL;DR** We aren't able to use large (data size) and processing intensive files
- Preliminary [research](https://www.researchgate.net/profile/Dominique_Vaufreydaz/publication/3922251_The_effect_of_speech_and_audio_compression_on_speech_recognition_performance/links/09e4150d06b6186de3000000/The-effect-of-speech-and-audio-compression-on-speech-recognition-performance.pdf?origin=publication_detail) has shown that the relation between the audio quality (bit rate & sampling size) needs to be of adequate quality in order to distinct words. The criteria of adequate quality increases (higher bit rate and higher sampling size) by the amount of words and the amount phonetic matches that a word has. **TL;DR** Voice detection: More words requires better quality to differentiate. 
 

## User story

As a robot operator I want to be able to record audio in order to make (if possible, automated) decisions based on the input I've received.

## Input
Analog sound
## Output
Depending on test result either WAV or OGG  
[motivation](https://docs.google.com/document/d/1IkTElqWdGjDohNwmGlqydMxy6M96In7snoBHfE4DPjw/edit#heading=h.9mk5fme161cj)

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

## Development Log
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
 