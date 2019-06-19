# Vein Detection
|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Class diagram](#3-Class-diagram)  |
| 4 |[UML activity diagram](#4-UML-activity-diagram)  |
| 5 |[Research](#5-Research)  |

## 1. Description
The vein detection module will highlight veins detected in an image.

## 2. Interface description
### Output
This module will output a camera image with highlighted veins.

## 3. Class diagram
![vein_detection class diagram](https://user-images.githubusercontent.com/31623036/59756731-a0a7bb80-928a-11e9-96f5-499c04ae1477.png)

### Explanation
We decided to make a base vein detection class which processes the image and highlights the veins. We made a separate class for the camera to handle the incoming frames. For every feature that seemed to large to fit into 1 function we decided to make a separate class, in this case the HSV class. The HSV class is used to distinguish between the skin and background of the image. All features small enough to fit into 1 function such as CLAHE are a function inside the vein detection class.

## 4. UML activity diagram
[Activity diagram](https://drive.google.com/file/d/1_S4WCuqMYOP8Kv27CGp6GXdjzVMU4rig/view?usp=sharing)
The program starts in the camera class with turning on the camera. It then gets a frame of the camera and sends it to the display class. If you give it the command to check for veins then it will make a snapshot of the current frame and put a grey filter over it. We then follow the process of Vision to find if there are clear veins on the snapshot, if not it will return to just sending the frames to display. If the process of Vision is finished then it will overwrite the current result image which is by default black. Then it checks if the camera is on or off. If its on then it will continue the loop, else it will end the loop.

## 5. Research
### What kind of Multi spectral camera is needed 

#### What will the multis pectral camera be used for? 
We have looked at a variety of modules and have concluded that the spectral camera will be used for the detection of blood vessels. 

#### What spectrum is needed 
For the detection of blood vessels the red and NIRS  (Near-infrared spectroscopy, 2019) are most commenly used. The red spectrum is within the wavelengths of 620-750nm (Zichtbaar spectrum, 2018)￼. The NIRS spectrum is within the wavelengths of 780-2500nm (Near-infrared spectroscopy, 2019)￼. 
 
#### This can be made or ordered. 
There are multiple different systems available for vein detection. This research is limited to the three major options which are: 
- professional (blood vessels observation camera system, sd) 
- App (-, sd) 
- Diy (Myrijam, 2017) 
 

#### Prices 

##### Professional 
With the professional system there is one big provider which is Hamamatsu (blood vessels observation camera system, sd). Unfortunately you can only get prices by request. There has not been responded yet to this request so the price for this is not known. 

##### App 
The app we found is called veinseek and claims to be able to actually detec veins. The app has not been updated in a while. The app costs€3,29 on android. 

##### DIY   
The DIY solution we researched is a hackerday project (Myrijam, 2017). The biggest problem with DIY prjects is that the costs can varie. the estemated costs according to the hackerday project are about €100,- 

#### Advice 
We advice the DIY solution. This dissistion is based on the fact that the professional systems are very expensive. Furthermore, the app has varying outcomes and is very unreliable. 

#### What next 
Choosing for the DIY option means that we need to find out what camera an where we can get this specific IR filter. Furthermore, we need to test what range of wavelengths work best for detecting veins. 

#### Bronvermelding 

-. (sd). veinseek app. Opgehaald van veinseek: https://www.veinseek.com/ 

blood vessels observation camera system. (sd). Opgehaald van hamamatsu: https://www.hamamatsu.com/eu/en/product/life-science-and-medical-systems/blood-vessels-observation-camera-system/index.html 

Myrijam. (2017, 07 29). assistance system for vein detection. Opgehaald van Hackaday: https://hackaday.io/project/26158-assistance-system-for-vein-detection 

Near-infrared spectroscopy. (2019, 2 12). Opgehaald van Wiki: https://en.wikipedia.org/wiki/Near-infrared_spectroscopy 

Zichtbaar spectrum. (2018, 11 6). Opgehaald van Wiki: https://nl.wikipedia.org/wiki/Zichtbaar_spectrum 

# Development log:


## [12-06-19]

**Added class diagram to wiki page. See above "chapter 3.".**

**Enhanched camera class**

* Name conversions
* Some functions could be seperated
* get_current_frame didn't return a frame but was void and displayed a frame, now it returns a frame and a new function had been introduced show_current frame to display a given frame.

**Created vein_detection class**

* added all the needed functions (empty, return frame)
* Created and finished CLAHE function
