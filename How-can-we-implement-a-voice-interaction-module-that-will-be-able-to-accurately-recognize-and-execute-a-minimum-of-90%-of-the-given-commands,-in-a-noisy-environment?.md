# Responsible Persons:
Niels(What methods exist to extract a word from an audio stream?) <br> 
Gerrit(In what manner does noise influence voice recognition?, creating wiki pages, little bit of help with Niels) <br>
Bryan(In which ways can the system be activated by voice?) <br>

# Management summary 

# Context
To get a grip on voice interaction it is necessary to do some research. Only then can one make an educated choice whether to develop their own system, use an already developed one or a combination of both. Through this research we mean to answer in what way a voice interaction module can be implemented without the use of third party solutions.

# Theoretical context 
- Formant
A formant is a audio spectral shaping resulting from acoustic resonance in the human vocal tract. In other words formants are concentrations of acoustic amplitude around certain frequencies in the speech sound wave. Different formants exists where these are alone or in combination responsible for different sounds. 


# Hypothesis

# Research
This Research contains information about creating our own implementation of voice interaction, we divided the whole process into sub questions, in the end all sub questions will answer the main question. For the convenience below a diagram of the process of voice interaction.
![](https://www.mupload.nl/img/x8ssya.png)
# Sub questions
## In what manner does noise influence voice recognition?
The effect of noise on voice recognition systems vary wildly, it mostly depends on the kind of noise that is introduced to the clean signal. A clean signal is described as having a SNR of 30db, although in most situations this is not realistic. In most cases the influence of noise will either cause a shift in the sample, or change the shape of it. Resulting in the recognition system not being able to make a choice if the sample is recognized. 
In general all degradation on a clean speech signal is considered to be bad for the accuracy, although the kind of degradation and the severeness of the degradation have a impact on how much the accuracy is influenced. The closer your SNR is to the 30db is the better your accuracy will become. 

**Signal-to-noise ratio:**
(abbreviated SNR or S/N) This term is used to give an impression of the proportion clean signal compared to the noise in a signal. If for example the SNR is 30db the clean signal is 30db louder than the background noise.

## What methods exist to extract a word from an audio stream?
For all the information look at this [document](https://docs.google.com/document/d/1bu1xSBANk6y15Tq1egFJk19OXBGGR70rEpUsuIXEg8M/edit?usp=sharing)
### Management summary

## In which ways can the system be activated by voice?
**Classic VAD Methods:** <br>
When someone speaks in to a microphone the sound that enters the microphone goes up in level. This level can be registered. if the registered level is above a above a certain threshold. than we can be said that someone is talking. 
- **Energy Threshold Method** <br>
One of the earlier VAD methods where the energy of a signal is monitored and compared to a set threshold. This is assuming that the energy levels in the presence of speech is a lot larger than that of the background noise.
- **Zero Crossing Rate Method** <br>
In this method the zero crossing rate(The rate at which a signal changes) fore each analysis window is calculated and compared with a set threshold. This is assuming that the zero crossing rate of noise is considerably larger than that of the speech signal. This is accurate at high signal to noise ratios(SNR, which is a measure that compares the level(often in decibels) of a desired signal to the background noise) values. However, this has problems at low SNR’s, especially in the presence of periodic noise and speech with high zero crossing rates.

