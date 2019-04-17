# Location Detector


## 1. Description 
A module that retrieves the current position of the robot it is attached to from a GNSS. It then proceeds to modify this signal to the agreed format. And finally sends this to the central module. 

### 1.1. User stories
As a drone pilot I want to be able to find my drone if it crashes.

As a rescuer, when mapping I want to know which part of the world my map corresponds to. 

As a rescuer I want a location to be sent with distress signals. 

## 2. Interface description 
**Input**
- request for location
This module only input for now is a request for location. In later iterations we could take more input such as reference points to achieve better accuracy. 

**Output**
- Longitude position
- Latitude position
- altitude position 
The output will be most likely at least a longitude and latitude position. This is enough for ground based vehicles but areal require also a altitude position. 

## 3. Research
### [How does gps work?](https://docs.google.com/document/d/1W9s4B678PHo3NiWmAu9BbL52W16JpuAuHeHCn0eWNuI/edit)
### [Which GNSS is best suited for rescue operations?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-GNSS-is-best-suited-for-rescue-operations%3F)
We can conclude that Galileo is the most suited GNSS for rescue operations when money is not taken in consideration. GPS is the most accurate free GNSS and for this project it is recommended we use it.
### [What is the best NMEA sentence format for our project?](https://docs.google.com/document/d/1MJnU0VIl27_yZjVd8knz7H6J6tDVe_De9yM7yQ6JnyQ/edit#heading=h.1hyojxrx2svo)

