# Responsible Persons:
Gerrit(researching hardware implementations, combining into one document, making wiki-page ), <br>
Joost (researching input and output), <br>
Niels (researching input and output), <br>
Bryan(researching some hardware implementations), <br> 
Timo(researching some hardware implementations), <br>
Jasper Z (researching libraries), <br>
Ramon(researching libraries)<br>

# Management summary 
During the research of this sprint we have come to the conclusion there are 2 major ways to implement a voice interaction module. Using software and using hardware. Both have pros and cons regarding the context of the project. Using one of the two availability's does not exclude the use of multiple techniques, especially in the case of a hardware implementation. However, hardware does have other added benefits that cannot be overlooked. Below are some arguments for using either. 

## Software:
The software based option relies on using libraries or/and API’s such as google speech or microsoft speech. Using this method we rely on input from the microphone module in some sort of audio format. Below we will specify some pro’s and con’s for this method.

|Pro's   | Con's   |
|--|--|
| Flexible audio format | Possible loss of audio quality |
|Readily workable using more libraries| Licensing|
| Cheaper | Requires more effort | 
||Most require a stable internet connection|

## Hardware:
This option relies on using a separate chipset that connects to a microcontroller using UART for example. This method is self containing and requires only coding to be done to work with the external chip making it possibly completely modular and unreliable on other modules. Below we will specify some pro’s and con’s for this method.


|Pro's   | Con's   |
|--|--|
| Completely separate hardware | Difficult to add new commands (to some) |
|Can be made unreliable of other modules|Price(these modules add some extra cost) |
|Doesn’t require an internet connection |  Requires more interfacing| 
|Easily workable and modifiable||

# Context
Voice Interaction can be implemented in a few different ways, in this part of the research we discuss hardware implementations using separate modules and software implementations using API's and/or libraries. 

# Hypothesis
We expect to find a few software implementations mainly because these are widely used in modern day computing such as cortana, google home and amazon Alexa. On the other hand we expect to find some hardware chipsets that will handle voice interaction on their own. At the end we will present the pro's and con's of both methods 

# Research
we decided to make spreadsheets for both choices so 1 for library information and 1 for hardware implementations use the links below to check the spreadsheets with information.
- [Hardware](https://docs.google.com/spreadsheets/d/1pSSkxXs21PXJWX_YPozmB7qm0qaSPByM9Fqhp-ktzpE/edit?usp=sharing) 
- [Software](https://docs.google.com/spreadsheets/d/1rGCMWd891eq5iVB-rCsf8QwLe6USx-3z8HB5fknfpSw/edit?usp=sharing)

Based on the information in these spreadsheets we can now advise the best alternative of both options:
### Hardware: 
**Simple VR Module:**
We recommend using the Simple VR chipset. Not only is it a very affordable option, it offers great functionality regarding the adding/removing of detectable voice lines. It also can store and recognize up to 64 (categories) x 2000 (individual) commands. It is not speaker dependent and outputs is in UART format, creating a solid input for the module to work with.

Pros:
- Completely modular and unreliant on other modules
- Lots of commands
- Good mid range price
- Easily workable and customizable
- Able to work with other modules on one Arduino

Cons:
- Requires UART library / implementation

### Software:
**Google API:**
Our second recommendation is to use the google API. The Google API is one of the best speech recognition API there is to find out there. Paired with one of the best voice interaction databases out there. A possible challenge is to have the swarm robots have a constant internet connection to be able to use the Google API.

Pros:
- Lots of documentation
- Big database
- Reliable
- Multilingual

Cons:
- Requires a permanent internet connection

### Tested library's: 

**Voce library test.**

After some testing we came to the conclusion that the voce library does not meet the requirements of the product owner. We chose this library because it had a simple C++ interface and seemed easy to use. But the disadvantages of the library are as follows: 

 - Works only with microsoft visual studio or gcc compiler (in our project we use mingw). 
 - The application is very slow even on a windows machine.
	 Our robot is based on arduino due's or in some cases a raspberry pi, this hardware has lower specification                 than the windows machine we tested on. This will result in even lower performance. 
 - The library uses java under the hood. 
	 In our case we don't have a java programmer in our team so changing the library is a time consuming job. The library uses java virtual machine to run the library in C++, this solution however is inefficient. 

Eventually we found out that the voce library is a layer on top of the Sphinx toolkit. The sphinx toolkit exists of a java based library called sphinx4 and a lightweight C library called pocketsphinx. We want to test/reasearch if pocketsphinx fits our requirements. 

**PocketSphinx library test.**

This library runs on Unix and Windows. It is able to get input from a mic and also able to get input from an audio file. This file needs to be a 16-bit PCM sampled headerless 16000 hz wav file, saved with a .raw extension. 

For the purpose of this project the capability to use audio file input could be useful since the microphone module might not be on the same device or even robot. Using a file as data carrier is handy although it adds latency, because the file first needs to be recorded, then send to the decoder and finally decoded.

After all this library could be a viable option but is quite slow to respond since the file first needs to be recorded and then processed. Also the library is written in C and needs some kind of a Python shell around it since it needs to be  in Python on native. The other option is creating a C++ shell around it and using this but then the internal communication layer needs to be implemented on a Pi of some sort.

For now we will leave option open while researching other libraries.

