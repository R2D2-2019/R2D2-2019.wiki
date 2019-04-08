# Responsible Persons:
Niels(What methods exist to extract a word from an audio stream?) <br>
Niels & Joost(Theoretical Context) <br>
Niels(Context / Introduction) <br>
Gerrit(In what manner does noise influence voice recognition?, creating wiki pages, little bit of help with Niels) <br>
Bryan & Joost(In which ways can the system be activated by voice?) <br>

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

- **Zero crossing rate:**
The zero crossing rate is the rate at which the signal changes.

- **Vocoder:**
a category of voice codec in which you analyze and synthesize a human voice signal for a variety of things, such as: voice encryption, audio data compression, multiplexing and voice transformation. 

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

These three approaches are not the only ones, however they categorize most of the approaches and methods to voice recognition.

### Results:

Simply said there are a few approaches to speech recognition, these include:

- Acoustic Phonetic
- Template Based
- Stochastic
- Artificial Intelligence
- Connectionist
- Dynamic Time Warping
- Vector Quantization

**Signal Processing:**

In order to accurately extract features from the signal and be able to create an acoustic model, the incoming signal first needs to be processed to workable data. There are several ways of approaching the processing of your samples or being able to get to the point of where you can successfully extract data from your samples. Three common approaches are the: Acoustic Phonetic- , Pattern Recognition- and Artificial Intelligence approach. These approaches differ in the way the features are extracted and stored and how these are processed into words ranging from simple phonetic models to complete prototypical model comparisons.

**Normalizing:**

Often, recorded audio comes spoken in different frequencies as humans do not all have the same voice. Other factors include whether the speech is continuous or not and the volume at which the speech is recorded. However when a person articulates certain sounds, the distance between formants remains roughly the same.
The frequency at which the formants can occur may differ. When formants can be detected in your samples, you can calculate an offset which you can then utilize to compare it with individual phoneme or translate the recorded audio sample into a normalized model. 

When trying to detect formants there are several ways you can approach the problem, the two common methods include techniques described as: “Peak Picking”. Two methods used to detect such peaks are as follows:

- Method 1: Creating a visual spectrum image and processing the imagery to detect formants around frequential peaks where they can occur. (Libraries such as OpenGL can be used for these applications)

- Method 2: Using buffers or temporary data containers to save and structure sample data, applying                    formulas to detect peaks of volume (dB) around frequencies. This method is otherwise closely related to Vector Quantization. 

Method 1 features a more visual approach. It is in some regards an extension from method 2. Benefits to this method are that it is easier for humans to control and track progress in the program or see how the program is functioning. Method 2 is more resource efficient. When applications use voice detection as background processes, such an implementation can be more desired.

Within these methods, often detecting the first 2 formants is enough to distinguish which vowel or phoneme the computer is dealing with. When you have detected your formants you can work with your data to normalize the samples into temporary model(s) used to extract features from the audio model.

**Feature Extraction:**

The main goal of feature extraction within speech recognition is to locate features within the audio sample to represent the important features of this sample, and to mold the audio sample into a new usable format which is used to store all the useful information in a much more compact form.  
Once the audio has been normalized and processed the features can be extracted from the audio model generated. There are again multiple approaches to how the features are extracted and how the data containing these features is saved. Some commonly used methods include:

- Principal Component Analysis (PCA)
- Linear Discriminant Analysis (LDA)
- Independent Component Analysis (ICA)
- Linear Predictive Coding
- Cepstral Analysis
- Mel-frequency scale analysis
- Filter bank analysis
- Mel-frequency cepstrum (MFFCs)
- Kernel based feature extraction method
- Wavelet
- Dynamic feature extractions i(LPC) ii(MFCCs)
- Spectral subtraction
- Cepstral mean subtraction
- RASTA filtering
- Integrated Phoneme subspace method 
(IJCSIS) International Journal of Computer Science and Information Security, Vol. 6, No. 3, (2009)

The above listed features have individual feature extraction methods, which are often composed of three major stages. 

Stage 1:

In this stage (which can often be combined with the signal preprocessing step) the audio samples are processed to have the raw features be extracted (formants and other prominent and easily measurable data) from the speech sample at a regular interval. The lower the interval the more of a detailed raw model you end up with. However this is often redundant as it costs more processing power and storage it costs to store and work this data. 

Stage 2:

In the second stage is often where the most important features are extracted. It compiles these into a more detailed feature vector. These features can be static features (formants) or dynamic features (often speaker dependant features).

Stage 3:

The last stage in the feature extraction process picks the most important features detected in stage 2 and summarizes the features found. It combines these into a more compact vector containing the vital information required for the modelling phase of speech recognition. This step is not always present in feature extraction and is dependant on which method or variation you are using. There is no general consensus on what the most optimal presentation of data looks like, however it is important that these vectors should allow for the creation of acoustic models.

**Modelling:**

The modelling phase of speech recognition is one that exists of two parts:

- Acoustic Modelling
- Language Modelling

Though methods used in either of these parts can be applied to the other as well there are noticeable differences which must not be neglected.

Acoustic modelling is the term used to describe the transition from workable feature data (as described in phase 4 of speech recognition) to actual words or acoustic models. 

Language modelling is a term used to describe the transition from single detected words into a grammatically correct sentence. Though each acoustic model or word has its own impact on how the language model comes to shape, the language model can change the way the acoustic models for some words are interpreted. Some language models forbid the combination of certain grammatically incorrect phrases or sentences forcing the recalculation of plausible words to fit into the sentence.
As described before the three most common approaches: Acoustic Phonetic, Pattern Recognition and Artificial Intelligence each differ in the way they model the acoustics, the data is saved and the process that calculates which word(s) are present in the recorded audio sample. 

Acoustic Phonetic Approach:

The acoustic phonetic approach is very much focussed on labelling the appropriate features detected in the audio models. It is based off of a concept that within the limited amount of phonemes present within each language, these in theory can be detected by a machine. Which it can use these to structure phonetic units using the labels generated by the feature extraction. These are then used to create words or strings of words. However in practise it is found that this method is not widely used.

Pattern Recognition Approach:

The pattern recognition approach is an approach which is known for its well formulated mathematical and structural approach. It has been found to work consistently and is built around a templating concept. Within the pattern recognition approach it is common to use techniques such as HMM or Hidden Markov Model. The flexibility of this approach also allows for similar techniques to be reused as the method applied, or the structuring of words using features which can also be used for words as a whole or even entire phrases. The two most common approaches within pattern recognition approach are the stochastic approach and template based approach.

Artificial Intelligence Approach:

The artificial intelligence approach is somewhat of a hybrid approach between the acoustic phonetic approach and the pattern recognition approach. It aims to use the best of either named approaches as it focuses on the knowledge and mathematical based approach as described in the pattern recognition approach. Furthermore it also uses information regarding linguistic and the study of phonetics to develop a set of rules used for classification. 
There is a lot of freedom in choice of methods regarding the AI approach. However it is structurally more difficult to implement and document since the artificial intelligence coupled to the speech 

### Sources:
**Research Sources:**
- https://person2.sol.lu.se/SidneyWood/praate/whatform.html
- https://arxiv.org/ftp/arxiv/papers/1001/1001.2267.pdf
- http://hyperphysics.phy-astr.gsu.edu/hbase/Sound/intens.html#c1
- http://hyperphysics.phy-astr.gsu.edu/hbase/Sound/loud.html
- http://delivery.acm.org/10.1145/1080000/1075885/p307-young.pdf?ip=84.104.211.41&id=1075885&acc=OPEN&key=4D4702B0C3E38B35%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35%2E6D218144511F3437&__acm__=1552583358_2946e9caba30a7f1ac085601e18f09fd
- https://arxiv.org/ftp/arxiv/papers/1207/1207.5104.pdf

**Wikipedia pages used for orientation:**
- https://en.wikipedia.org/wiki/Diphone
- https://en.wikipedia.org/wiki/Phonetics
- https://en.wikipedia.org/wiki/Phoneme
- https://en.wikipedia.org/wiki/Phone_(phonetics)
- https://en.wikipedia.org/wiki/Markov_chain
- https://en.wikipedia.org/wiki/Hidden_Markov_model


****

## In which ways can the system be activated by voice?
**Classic VAD Methods:** <br>
When someone speaks in to a microphone the sound that enters the microphone goes up in level. This level can be registered. if the registered level is above a above a certain threshold. than we can be said that someone is talking. 
- **Energy Threshold Method** <br>
One of the earlier VAD methods where the energy of a signal is monitored and compared to a set threshold. This is assuming that the energy levels in the presence of speech is a lot larger than that of the background noise.
- **Zero Crossing Rate Method** <br>
In this method the zero crossing rate(The rate at which a signal changes) fore each analysis window is calculated and compared with a set threshold. This is assuming that the zero crossing rate of noise is considerably larger than that of the speech signal. This is accurate at high signal to noise ratios(SNR, which is a measure that compares the level(often in decibels) of a desired signal to the background noise) values. However, this has problems at low SNR’s, especially in the presence of periodic noise and speech with high zero crossing rates.
- **G.729** <br>
This is actually a vocoder. It is an algorithm that uses a 10 millisecond frame length. G.729 is extended in Annex B (also called G.729b) which gives it a silence compression method which enables voice activity detection.