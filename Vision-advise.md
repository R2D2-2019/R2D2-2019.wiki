# Vision advise

## Purpose
The purpose of this document is to represent the advises made, based on research.

## Camera


### Time of flight camera
We advise the Sterolab Zed camera as the Time of flight camera(TOF), this is because this is the best camera according the specs compared to other TOF camera’s. The Zed camera has multiple options when it comes to the areas of resolution and depth range. There is also the option of a cheaper alternative which is the Pico zense DCAM710 camera. This camera has less options, no variable resolution and a lower range, however the Pico zense does have build in depth algorithms.

### RGB Camera
We advise to not buy specific rgb camera’s, this is because TOF camera’s already have a normal camera build in. There is also the option that a normal camera will be used with vein detection, this can be done by removing a specific filter which allows you to see the veins within someone’s body, however once this is done you won’t be able to get the normal output of the rgb camera.

### Thermal vision

We reccomend the following two camera’s for the thermal vision application. We have chosen to use these because they are easy to communicate with and there are good developments platforms in place.

#### FLIR Lepton 3

|Property|Value|
|---|---|
|Resolution|160x120|
|Range|-10 to 140 °C|
|Sensitivity|0.05°C|
|FOV|57|
|Interface|I2C|
|Pricing|€290|
##### Description
The FLIR leption is a camera with a build in development board. The FLIR does interal processing which makes the output independable regardless of the tempeture of the camera and it allows us to choose if we want the output to be in C° or K°.
The FLIR lepton is made by a dependable and trustworthy company with internal knowledge of thermal camera’s as well as that there is extensive documentation of the lepton.
This part is available on: [anatrek](https://www.antratek.nl/flir-radiometric-lepton-dev-kit-thermal-camera-breakout)
#### MLX90640
|Property|Value|
|---|---|
|Resolutie|32x24|
|Range|-40 to 300 °C|
|Sensitivity|~1°C|
|FOV|55|
|Interface|I2C|
|Pricing|€46|
##### Description
The MLX90640 is a breakout board for the MLX90640ESF sensor series. The MLX sensor series is made by FLIR and is by default included with the 4 lead To39 packet. There is no internal processing on this chip, because of this it lacks the previously mentioned advantages.
This camera is available on most DIY webshops. For example: [opencircuit](https://opencircuit.nl/Product/14204/MLX90640-Thermische-Camera-Breakout-Standaard-55)

## Detection hardware
### Raspberry Pi 3B
We do not recommend the raspberry pi, it has not enough power compared to the Orange Pi which is available for the same price.

 
### Orange Pi 3
The Orange Pi is extremely suitable to work as a simple unit on which the images will be streamed to a central node where they will be processed. The Orange pi is less suited toward the purpose of image recognition when compared to the NVIDIA Jetson. The main problem with the Orange Pi is that by using this there would be and heavy load on the network because the data would need to be constantly transmitted.

 
### Nvidia Jetson 1
The NVIDIA Jetson is suitable for processing all input locally. The main advantage that comes with this is that the central node would not have to be nearly as powerful and that it scales with the number of robots within the swarm.
### Advice
We advise to use the NVDIA Jetson, mainly because it is powerful enough to do image recognition on its own without an external node. This comes with the added benefit on less network load and scalability along with the size of the swarm. It also has a CAN bus. 
Should budget take priority we recommend the Orange Pi 3, it is both faster and more powerful than the Raspberyy Pi. Its main disadvantage is that we would need an external node to do image recognition. 


