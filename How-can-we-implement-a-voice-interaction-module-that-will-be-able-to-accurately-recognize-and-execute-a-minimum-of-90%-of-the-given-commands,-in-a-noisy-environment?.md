# Responsible Persons:
Niels(What methods exist to extract a word from an audio stream?) <br> 
Gerrit(In what manner does noise influence voice recognition?, creating wiki pages, little bit of help with Niels) <br>
Bryan(In which ways can the system be activated by voice?) <br>

# Management summary 

# Context
Voice interaction is inevitably a big part in modern day robotics. Having robots be as humanlike and compliant as possible has been a big goal set for the tech industry. For R2D2 voice interaction takes a similar approach and strives to create hands-free robot control adding a whole new level of efficiency to working with robots in disaster struck areas. 

This research page touches on the implementation possibilities of voice interaction within R2D2 robotics as a whole and how this would be most efficiently implemented taking into consideration hardware implementations, software implementations using readily available libraries and API’s and lastly self implementation and development of said software.
This includes a detailed description of possible self implementation and how we plan to achieve this, broken down into 6 major stages of voice interaction followed up by an advice and conclusion we find to be most suitable for the project.

For R2D2, we strive to find a suitable implementation that we can use to detect at least 90% of given commands in a somewhat noisy environment building further on the idea of creating robots using voice in noisy environments such as disaster areas.

# Theoretical context 
- **Formant:**
A formant is a audio spectral shaping resulting from acoustic resonance in the human vocal tract. In other words formants are concentrations of acoustic amplitude around certain frequencies in the speech sound wave. Different formants exists where these are alone or in combination responsible for different sounds. 

- **Sampling Rate:**
A sampling rate is a term used in analog to digital audio conversion. A sampling rate describes the amount of samples of audio, recorded by the system every second displayed in hertz (Hz) or kilohertz (kHz). The higher the sampling rate for an audio recording, the higher quality the recording is. 

- **Sound Intensity:**
Sound intensity is the amplitude of a sound wave for a certain frequency. In human speech multiple frequencies are combined together to create a more complicated sound wave. The bigger the amplitude for a certain frequency (measured in dB) the higher the intensity of that frequency is in comparison to the other present frequencies. 
Sound intensity is often used in autonomously detecting formants and extracting useful data from sound waves. 

- **Phone:**
Within speech recognition a phone is any kind of distinguishable sound, regardless of the contribution to the definition of the word. Phones are not language specific as each language contains their own phones, however phonemes can only be discussed if it is clear to which specific language they refer.

- **Phoneme:**
Phonemes are single units of sound within words used to distinguish one word from the other. A good example is the difference between: thumb and dumb implying that the phoneme which differentiates these two words is the “th” - /θ/ sound and the “d” - /d/ sound. Phonemes are language specific as these two phonemes would be considered the same in many other languages.

- **Triphone:**
A triphone is a three long sequence of single phonemes. Triphones are often used in natural language processing and speech recognition to analyze and differentiate the contexts wherein a phoneme can occur in a particular language.

- **Diphone:**
A diphone is considered an adjacent pair of phones. Often the term is used to describe the transition between the two phones. If a chosen language has P amount of phones, in theory the language can contain a P2 number of possible diphones, however a language naturally has restrictions to what sounds can appear next to each other. In context to speech recognition this can be used to determine possible combinations of formants and phones.

- **Markov Model:**
A Markov Model is a term used to describe and understand randomly changing systems. It categorizes as a stochastic model, meaning that the probability of a future state only depend on the current state the system is in, not the states that occurred before it. 

- **Markov Chain:**
A Markov Chain is a process in which a sequence of possible events is mapped/modelled out depending solely on the state attained in the previous event. A Markov Chain can only be a Markov Chain if the state of the future and past states have no influence of the outcome from each individual state going from first to last. This property, going by the name of the Markov Property describes a process in which a prediction of the future state is solely based on the current state and is identical to the prediction if one knew the process’ entire history hence its future and past states are independent.

- **Hidden Markov Model:**
The Hidden Markov Model describes a system in which it can go through a Markov process/chain with unobserved or hidden states. The Hidden Markov Model is often used in context with statistical processes or statistics processing having close relations to deep learning, machine learning and artificial intelligence (AI). 
The adjective “Hidden” refers directly to the states through which the model passes, not the parameters of the model. Even though the parameters might be known exactly, the model is still addressed as “Hidden”.
The main difference between the: Hidden Markov Model and the Markov Chain is that in the Markov Chain the states are visible to the observer and thus the state transition probabilities are the only parameter. In the Hidden Markov Model the states are not directly visible however the output in the form of data or “token” dependent on the state is visible. 

- **Speaker dependant:**
Used to fine-tune the robots speech recognition to that of one person often resulting in increased accuracy and the possibility to add a level of security. Common usage of this technique requires the robot to be trained or “enrolled” by the user reading out preset lines of text or isolated vocabulary into the system.

- **Speaker Indepentent:**
The robot can analyze and process speech regardless of the voice it is spoken in. The robot is not dependant on learning the users voice patterns. Speaker independent voice recognition is often harder to create.

# Hypothesis
We expect the outcome of this research to be very indifferent from what we expected beforehand. We believe that a self made implementation for voice interaction requires too much research, expertise and iterary work to be done before a suitable solution is found.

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
[Full document](https://docs.google.com/document/d/1bu1xSBANk6y15Tq1egFJk19OXBGGR70rEpUsuIXEg8M/edit?usp=sharing)

**Research Methods**:

- Interview
- Literature study

The reason these methods were chosen was because research on speech recognition requires a lot prerequisite knowledge. By interviewing a person with experience (Rik) we managed to create a solid foundation of basic terminology and methodology used in speech recognition. 
A literature study was also used to research on the topic because the information in other research documents is still relevant today. Methods used in voice interaction have not changed too much since early development within speech recognition with the exception of different approaches to the problem such as AI and machine learning being added.

**Management summary:**
In short the research conducted has showed us what is necessary to create a functional and suitable speech recogntition implementation. Though we know a lot more on the subject we still believe self implementation will be too hard and time consuming to continue working on the matter. 

In short we have found different approaches to voice recognition:
- Acoustic Phonetic approach
- Statistical approach
- Artificial intelligence approach

All three of these approaches have pros and cons, however there is a stong similarity between all three of them.

****

## In which ways can the system be activated by voice?
**Classic VAD Methods:** <br>
When someone speaks in to a microphone the sound that enters the microphone goes up in level. This level can be registered. if the registered level is above a above a certain threshold. than we can be said that someone is talking. 
- **Energy Threshold Method** <br>
One of the earlier VAD methods where the energy of a signal is monitored and compared to a set threshold. This is assuming that the energy levels in the presence of speech is a lot larger than that of the background noise.
- **Zero Crossing Rate Method** <br>
In this method the zero crossing rate(The rate at which a signal changes) fore each analysis window is calculated and compared with a set threshold. This is assuming that the zero crossing rate of noise is considerably larger than that of the speech signal. This is accurate at high signal to noise ratios(SNR, which is a measure that compares the level(often in decibels) of a desired signal to the background noise) values. However, this has problems at low SNR’s, especially in the presence of periodic noise and speech with high zero crossing rates.

