<p align="center">
  <img src="http://www.hu.nl/static/images/share.png" width="30%" height="30%">
</p>
<br>
<p align="center">Hogeschool Utrecht</p>
<p align="center">R2D2 2019</p>
<p align="center">2018_TCTI-R2D2-17_3_V</p>


***

<p align="center"><b>Sound Research Document</b></p>

***

<p align="center">
  <b><i>Authors:</i></b><br>
  Youri M<br>
  Olivier<br>
  <b><i>Proofreader:</i></b><br>
  Huib Aldewereld
</p>

# Reponsible Persons

>Youri M, Olivier
Huib Aldewereld (Provided vital input for the document)

## Management summary
To answer the main question:
> What is the best way to communicate with surrounding humans to inform them with as minimal hardware and expenses as possible. The problem we are trying to tackle is the need for information when a screen cannot be seen. We advise the use of tones for normal use made by the PWM chip on the arduino due and voice by the DFPlayer when clear information is needed. Not all robots of the swarm need the extended hardware to accomplish the voice sound that will be given by an Mp3 file on a microSD. The extra cost of sound will be around two euro per device. The sound should be 60 dB in normal use and 90 in emergency cases.

TODO: 
    Het probleem: wat is de aanleiding en waarom wordt het advies uitgebracht?
    Het advies: welke maatregelen worden voorgesteld om het probleem op te lossen?
    De argumentatie: waarom worden deze maatregelen voorgesteld?
    De consequenties: wat zijn de kosten en welke werkzaamheden moeten er verricht worden om de maatregelen door te voeren?


# Table of contents
1. [Preface](#1-preface)
1. [Main question](#2-Main-question)
    1. [Description module](#Description-module)
    1. [Why is this module relevant?](#Why-is-this-module-relevant?)
1. [How loud should the device be](#3-How-loud-should-the-device-be)
1. [What sound output is desired](#4-What-sound-output-is-desired)
1. [What hardware can be used](#5-What-hardware-can-be-used)
1. [Input and Output and it's commands](#6-Input-and-Output-and-it's-commands)
1. [Final decision](#7-Final-decision)
1. [Sources](#8-Sources)

# 1. Preface
As the abstract has clarified us, this research paper is about sound for swarm robotics. The main question of the research is how can we use sound to improve the use of the robots during but not limited to “rescue operations”. Rescue operations have many different dynamics form the regular world. This module is most effected by the background noise to interrupt the message. For this reason the importance of loudness and the clearness wil be amplified.

## Description module
The sound module is responsible for playing sounds. The module should be able to play some sort of file like mp3 or something as simple as to output a frequency. 

## Why is this module relevant?
During a rescue operation it is important to be able to communicate with humans.
We want to give it's surrounding awareness without the need of reading in an emergency situation

# 2. Main question
> What is the best way to communicate with surrounding humans to inform them with as minimal hardware and expenses as possible.

## Theoretical Framework:
Scope research: R2D2 2019 swarm robotics
Humans: Anyone with or without knowledge of the project.
Minimal hardware: As less hardware without compromising the functionality of the desired product.

## Sub questions
* How loud should the device be?
* What sound output is desired?

## User story
-----
* As a Developer I want to know what the robot is doing and if it needs somthing (Battery low).
* As a User I want to be informed on helpful information

# 3. How loud should the device be
Sound is measured using decibels. This is a logaritmic scale, this means the measurement is based on orders of magnitute instead of a linear scale.
If the amount of decibels is twice as much as some other amount then this doesn't mean the sound or strenght is twice as loud.

Depending on the situation the module should be able to output the right loudness. In a noisy situation the output of this module should overrule the other sounds.
In a silent situation the volume should not be as loud as in the noisy situation. So there should be a range where this module should be able to ouput.

The dB scale
<details>

| dB  | Power ratio     | Can be compared with | Measured by ear |
|-----|-----------------|-----------------------|-----------------|
| 140 | 100000000000000 | Gunshot               | Pain            |
| 130 | 10000000000000  | Jet engine            | Pain            |
| 120 | 1000000000000   | Car horn              | Pain            |
| 110 | 100000000000    | Airport               | Very noisy      |
| 100 | 10000000000     | Nightclub             | Very noisy      |
| 90  | 1000000000      | Piano                 | Loud            |
| 80  | 100000000       | Alarm clock           | Moderate        |
| 70  | 10000000        | Vacuum cleaner        | Moderate        |
| 60  | 1000000         | Normal conversation   | Quiet           |
| 50  | 100000          | Quiet office          | Quiet           |
| 40  | 10000           | Whisper               | Faint           |

https://boomspeaker.com/noise-level-chart-db-level-chart/
</details>

As we can see in the table above the sound pressure level of a normal conversation is 60 dB. This is the minimum we want to achieve.
We should be able to output noise as loud as a normal conversation so we can for example have a computer talk to a human. During the rescue oprations the sound should be more than 15 bD over the background noise. 
[Source](https://myllu.llu.edu/newsoftheweek/story/?id=13032) the sound level of a louder situation will be around 75 dB. 

## Advice
We advice 60 dB ( normal conversation ) for regular use and 90 dB ( piano ) for emergencies. 

# 4. What sound output is desired

## Pitch
When it comes to hearing pitch plays an important role. The human ear can hear some frequencies better than others. For example the bass is much harder to hear than the range of our voices. 

![](https://www.researchgate.net/profile/Mariana_Alves-pereira/publication/330369141/figure/fig1/AS:715024192516101@1547486460550/Frequency-response-curve-for-the-dBA-metric-applied-to-the-range-of-highest-human.png)
(source: Acoustics and Biological Structures)

The use of a frequency between 800 and 7000 Hz for tones will appear more clearly to the ear. 

### Voice
The sound we produce is to inform the surrounding humans. But what do we want to inform them of? When you get out of your car and you hear a simple beeping, we know that the lights are still on. We get information from our surroundings that isn’t always spoken text. If someone is starting to drive, that someone will not know what the beeping means. That someone will understand that something is wrong and that the car is trying to tell something. If you get a notification on your phone, you check your phone and see what is going on. We can tell the difference between a call and a message. In general we use the screen to get our information. There are use cases where a voice is not   We want our product to be clear as can desired. Maybe some of the swarm robots have a different function and fine with just a battery low beep. 

|                   | Beeps | Tones | Sound / Voice |
|-------------------|-------|-------|-------|
| Warn              | X     | X     | X     |
| Inform known users |       | X     | X     |
| Inform everyone   |       |       | X     |

For this reason the use of a voice can be useful for occasions such as instructions how to get out of a building. 

## Advice
We recommend the use tones between 800 and 7000Hz and a voice in case a clear instruction is needed. We recommend using a female voice since the hearing is better with a slightly higher pitch. 

# 5. What hardware can be used
The product owner demanded direct results. Because of this we used a mp3 player we had in stock. before any real research was done,

## The mp3 player in stock

![r2d2_mp3_wires](https://user-images.githubusercontent.com/22635990/55038904-9460e900-5022-11e9-8714-5d2dc7ac1d7f.PNG)

This particular module has no pin support for arduino. So the board was measured for input. 
The buttons work by a pulldown, meaning if the voltage from 3.3v drops to 0. The button is pressed. The way to trigger this is by connecting the grounds and connect the button pin to an open collector pin on on the arduino.

### Dynamics
When the board is connected to power and playable file can be found on the USB or SD card, the board will directly start playing. This is not preferred. The rest of the settings have a memory function so here’s a list of dynamics:
* Auto start when powered on
* Volume is always set to 50% after restart
* It remembers what track it was playing last and start from the beginning of that track
* There is no way to tell when a songs over (The reason why there is no song select)
* Volume 60 makes the loudest noise without any distortion
* Volume up is triggered by next and back button at the same time

These are not the ideal functions for this scope. We don’t want to play a track of battery low instead of is somebody stuck in a fire?

## DFplayer
![](https://www.dfrobot.com/wiki/images/thumb/a/ab/Miniplayer_pin_map.png/550px-Miniplayer_pin_map.png)
The DFPlayer Mini MP3 Player For Arduino is a small and low price MP3 module with an simplified output directly to the speaker. The module can be used as a stand alone module with attached battery, speaker and push buttons or used in combination with any other with RX/TX capabilities (Source: www.dfrobot.com).

![dfplayer_bb](https://user-images.githubusercontent.com/22635990/55036438-ee5db080-501a-11e9-9a63-d185d2a3f7fc.png)

This board has an extended interface over the other board we had in stock but loses the amplifier. With this module sound can be controlled and be use to send the right message at the right time. 

The development will be based of an arduino library made by the manufacturer (Source: DFrobot github).This will have to be changed to the library to work with hwlib but there’s no need for a research in what the device can do and how to interact with it. (full chipset documentation)

## Arduino DUE
Buzzer
The arduino can be used to power a buzzer. This is not much harder than to set the output of a pin to high. This can only beep on one frequency but is the most simple and cost effect way to warn its surroundings.
Interval on / off
We could also use a speaker (with amplifier) to set 
PWM Chip
The arduino DUE as a Pulse-width modulation chip that can handle 8 channels. Meaning that the board is not using any processing power during the use of the chip as long as there isn’t more than 8 different frequencies used. To make it a bit more complicated is that the pins on the board that are marked PWM are not PWM at all.  

The following pins can be used where the H is standard high and L low. The number behind H or L is the channel number. The rest indicates the pin how it’s marked on the board (Source: Old code of Stein Bout & Olivier):

### Supported pinout

<details>

| Channel | Ports                                               |
|---------|-----------------------------------------------------|
| PWM_CH0 | H0_RX0, H0_SDA, H0_D35, L0_LEDTX, L0_DAC1, L0_D34   |
| PWM_CH1 | H1_D42, H1_SCL, H1_D37, L1_RX2, L1_A8, L1_D36       |
| PWM_CH2 | H2_TX2, H2_D53, H2_D39, L2_D43, L2_A9, L2_D38       |
| PWM_CH3 | H3_TX0, H3_DAC0, H3_D41, L3_CANTX0, L3_PB19, L3_D40 |
| PWM_CH4 | H4_PC20 (No Physical pinout), L4_D9                 |
| PWM_CH5 | H5_D44, L5_D8                                       |
| PWM_CH6 | H6_D45, L6_D7                                       |
| PWM_CH7 | L7_D6                                               |

More on this can be found here https://forum.arduino.cc/index.php?topic=453208.0 
</details>

## Advice
I would advice better hardware for a part of the devices that have to actively interact with surroundings to help. A DFPlayer seems to be the best option since it was designed for spoken messages for information and to be combined with external hardware such as an arduino. This module can be purchased on [aliexpress](https://nl.aliexpress.com/item/LEORY-DFPlayer-Mini-MP3-Speler-Module-voor-Arduino-24-bit-DAC-Output-Voice-Module-Ondersteuning-MP3/32849088916.html?albbt=Google_7_shopping&isdl=y&slnk=&albslr=226267550&src=google&acnt=494-037-6276&aff_platform=google&crea=nl32849088916&netw=u&plac=&albcp=1706100219&mtctp=&aff_short_key=UneMJZVf&gclid=CjwKCAiA_P3jBRAqEiwAZyWWaMl7cMt-1bQvWsR3hhOt3h3fiTQzWkYU8iNePNwRfwBRENVCC0M0mhoCJ6kQAvD_BwE&albag=73428776544&albch=shopping&albagn=888888&trgt=296904914040&device=c&gclsrc=aw.ds) and [hobbyelectronica](https://www.hobbyelectronica.nl/product/mini-mp3-player-module/).


# 6. Input and Output and it's commands
## Input
The sound input is output dependent.<br>
If the output is only a high or low pitch with a duration the input will be the pitch and the duration.<br>
Is the output a song/voice the input should be a file or some kind of data which contains the song data.

### Audio files and differences
Using a speaker a bot could be able to play a basic sound based on a pitch and duration. Creating a tone could be done using PWM or any other way to turn set a pin low and high quickly. Using this pitch you can create basic recognizable sound patterns.

You could for example take a look at RTTTL this is a Ring Tone Text Transfer Language used to create ringtones of old Nokia phones.
A RTTTL file looks like this: 
`HauntHouse: d=4,o=5,b=108: 2a4, 2e, 2d#, 2b4, 2a4, 2c, 2d, 2a#4, 2e., e, 1f4, 1a4, 1d#, 2e., d, 2c., b4, 1a4, 1p, 2a4, 2e, 2d#, 2b4, 2a4, 2c, 2d, 2a#4, 2e., e, 1f4, 1a4, 1d#, 2e., d, 2c., b4, 1a4`
http://merwin.bespin.org/t4a/specs/nokia_rtttl.txt 

This file format is very small and easy to use. I would recommend using this over a different audio format, because this cost way less memory than other options.
http://www.nomad.ee/micros/rtttl.shtml <br>

The researches for the different formats like: `ACC, MP3, FLAC`  is put here in the details since the hardware mentioned earlier can only support MP3.

https://www.arduino.cc/en/Tutorial/SimpleAudioPlayer

### Compressed
---
#### Lossy compression
Lossy compression mean the compressed file is **NOT** able to return to it's original state. Some data will be lost in the compression. That's why lossy compressed audio files contain lower quality audio. For example the AAC file format uses a algorithm that detects frequencies that a human shouldn't be able to hear and removes these.
Because these files contain less data the sizes will be smaller. This could be an advantage when you don't have much room but still want to be able to play a song or voice.
A lossy compressed MP3 audio file consumes 4-5MB of space while a lossless compressed WAV takes 30MB. This is close to 6 times larger.
An well known example of a lossy compressed audio file is MP3. The file format MP3 is one of the most popular/used lossy audio formats on the world. 

#### Lossless compression
Lossless compression means the compressed file is able to return to it is original state using decompression. Different file types have different compression ratios, this is the difference in size between the original file and the compressed file.

As you can see in the figure 1 the compression ratio of a WAVE is 100.0%, this means the file is uncompressed. 
FLAC is a open-source lossless audio codec. That’s why it’s great for software developers. The downside of FLAC is that the files are very big compared to lossy compressed audio files such as mp3.

---

### File comparison

Classic Vivaldi <br>

| Filetype  | Settings  | Size(MB) | Decoding sec  |
|-----------|-----------|----------|---------------|
| WAVE      | Audio CD  | 56.02    | 0             |
| FLAC      | q6        | 29.92    | 0.41          |
| WavPack   | "normal"  | 29.81    | 1.2           |
| APE       | "normal"  | 29.09    | 2.89          |
| OptimFROG | preset=2  | 27.22    | 5             |
| Vorbis    | q7.0      | 8.02     | 1.04          |
| Opus      | br=192    | 7.67     | 1.61          |
| MPEG-1    | V2        | 7.39     | 0.57          |
| AAC LC    | br=224    | 8.95     | 1.62          |

## Output



## Summery of Input and Output as code
* A Frequency for a certain time
```
void play(unsigned int hz, unsigned int duration_in_ms)
void play_rtttl(hwlib::string RTTTL)
```
* An input for an external driver 
```
        void set_time_out(unsigned long time_out_duration);
        void next();
        void previous();
        void play(int file_number = 1);
        void volume_up();
        void volume_down();
        void volume(uint8_t volume);
        void eq(uint8_t eq);
        void loop(int file_number);
        void output_device(uint8_t device);
        void sleep();
        void reset();
        void start();
        void pause();
        void play_folder(uint8_t folder_number, uint8_t file_number);
        void output_setting(bool enable, uint8_t gain);
        void enable_loop_all();
        void disable_loop_all();
        void play_mp3_folder(int file_number);
        void advertise(int file_number);
        void play_large_folder(uint8_t folder_number, uint16_t file_number);
        void stop_advertise();
        void stop();
        void loopFolder(int folder_number);
        void random_all();
        void enable_loop();
        void disable_loop();
        void enable_dac();
        void disable_dac();
        int read_state();
        int read_volume();
        int read_eq();
        int read_file_counts(uint8_t device);
        int read_current_file_number(uint8_t device);
        int read_file_counts_in_folder(int folder_number);
        int read_file_counts();
        int read_folder_counts();
        int read_current_file_number();
```

# 7. Final decision
https://trello.com/c/b5lEgvUF/72-brandon-kroes asked us what the input of our module will be. Brandon is looking for the best way to store recorded samples using the https://trello.com/c/gWzkgR5t/164-microphone. Our input should support the recorded samples of the https://trello.com/c/gWzkgR5t/164-microphone. So we will wait for further information about the way they'll store their data.

We chose to start prototyping using a mp3 module which we had in stock because the product owner wanted to see quick results as fast as possible to keep the costs low. 

# 8. Sources
<details>

1. Harris, M. (2019, February 18). What Makes an Audio Format Lossy? [Blog post]. 
Retrieved February 26, 2019, from https://www.lifewire.com/what-makes-an-audio-format-lossy-2438561 <br>
[Lossy compression](#Lossy-compression)

1. Zolin, S. (2017, August 29). Audio Formats Comparison. 
Retrieved February 18, 2019, from http://fmedia.firmdev.com/audio-formats <br>
[File comparison table](#File-comparison)

1. Moore, C. (2017, June 26). Audio Codecs: What They Are and Why They Matter. 
Retrieved February 18, 2019, from https://www.tomsguide.com/us/what-are-audio-codecs,review-4469.html <br>

1. Alves-pereira, M., Rapley, B., H. C. Bakker, H., & Summers, R. (2019a, January). Acoustics and Biological Structures. Retrieved March 26, 2019, from https://www.researchgate.net/publication/330369141_Acoustics_and_Biological_Structures

</details>