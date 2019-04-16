# Loadsensor advise
## Purpose
The purpose of this document is to show the outcome of the loadsensor research

## Document
The following 4 load sensors are the ones we advise within the scope of the project.
These 4 are all useful for different purposes and things, the tables hold the relevant information for each sensor. To easily get the data from a load cell and turn it in to information you can use a load cell amplifier. A load cell amplifier costs around 10 euro’s a piece with bulk prices often cheaper than that. The amplifier returns the data to pressure in KG.
### Useful load sensors

 
|Type  |Capacity|Precision|Creep (30 min)|Price (estimates)|
|------|--------|---------|--------------|-----------------|
|[TAL220](####TAL220)|10 kg|0.03%|0.5%|FS	7|
|[TAL221](####TAL221)|100 g|0.03%|0.5%|FS	9|
|[CZL635](####CZL635)|20 kg|0.05%|0.1%|FS	8|
|[TAS606](####TAS606)|5 - 500 kg|0.1%|0.1% FS|60 (200kg)|



#### TAL220
This is a relatively heavy load sensor that can measure up to 10kg, a possible application of this would be to measure the weight currently being carried by the drone on its platform.
a key note is that this load sensor along with a few others is a straight bar load sensor, meaning that it will measure pressure that is being exerted on its membrane, which is a flat surface. 

 
#### TAL221

A smaller flat surface load sensor, this can be used to measure smaller forces, its use would be the same as the tal220 but then if you want to measure lesser forces and get a more accurate reading.
 
#### CZL635

This sensor can weight up to 20kg, this could be used depending on how big the robot is to measure the force being exerted on the suspension, with this information you could be able to monitor if a tire is damaged or being able to monitor how much punishment the equipment is taking to and prevent damage from being done.


 
#### TAS606
This type can measure from 5kg up to 500kg, note that it is not a standard load sensor but one with a rounded membrane, this makes it useful for different scenarios, you can for instance easily measure how much force the robot arm is exerting with one of these. The price goes up along with the maximal force. 
### Niet nuttige loadcellen

|Type  |Capacity|Precision|Creep (30 min)|Price (estimates)|
|------|--------|---------|--------------|-----------------|
|[FSR03CE-ND](####FSR03CE-ND)|5 kg|0.03%|0.5% FS|11,21|
|[RDE915](####RDE915)|5,000 to 25,000 lbf|0.25%|0.25% FS|On request|
|[AL6N-C3-50kg-3B6](####AL6N-C3-50kg-3B6)|50 kg|0.023 %|2.0% FS|76,35|
|[200KG Electronic Platform Scale Load Cell Pressure Balanced Cantilever Load Weight Sensor](####200KG-Electronic-Platform-Scale-Load-Cell-Pressure-Balanced-Cantilever-Load-Weight-Sensor)|200kg|0.02% |0.02% F.S|€17.95|
#### FSR03CE-ND

This type of rounded flat membrane is not suited for the robots, also because it is not supported in anyway it can easily be damaged and would be more difficult to properly implement within a robot.
 


The same argument applies with this load sensor, it does not offer any advantages versus the recommended ones.

 
#### RDE915

A custom made load sensor is an option, indeed they are the best at what they do, however within the scope of this project one such as this would be gross overkill and the pricing would be unsustainable thus we do not recommend a custom made steel load sensor like the one shown above. The implementation of one of these would also be substantially harder than the earlier examples.



 
#### AL6N-C3-50kg-3B6

The reason we do not recommend this is because its maximum capacity is overkill for what is envisioned within the project. The price is also not comparable with a much higher price for each kg, coupled with the fact that the overall performance is comparable on most fronts with the others.

 

#### 200KG Electronic Platform Scale Load Cell Pressure Balanced Cantilever Load Weight Sensor	200kg	0.02% 	0.02% F.S	€17.95 EUR

A high max capacity, indeed so high that we would not make use of it. However this model aslo breaks easily according to the producer and it can not withstand shocks of force and or sudden impacts. When we look at the type of actions the robots are going to be performing and the environment in which they will be in it is ill advisable to how such a fragile load sensor with a robot. This type of load sensor is more commonly used within a kitchen scale or the like. 
