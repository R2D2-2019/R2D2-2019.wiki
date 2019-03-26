# Description module
A module that retrieves the current position of the robot it is attached to from a GNSS. It then proceeds to modify this signal to the agreed format. And finally sends this to the central module. 

---

## User stories
As a drone pilot I want to be able to find my drone if it crashes.

As a rescuer, when mapping I want to know which part of the world my map corresponds to. 

As a rescuer I want a location to be sent with distress signals. 

----

## Input
The input can be interpreted in two ways. First the input from the system would simply be a request for the current location. The second is data from outside the system like a satellite or environmental information. 
### external Input
- GNSS signal 

### internal Input
- Request 

----

## Output
The output will be most likely at least a longitude and latitude position. This is enough for ground based vehicles but areal require also a altitude position. 
- Longitude position
- Latitude position
- altitude position 

---

## Why is this module relevant?
Location is used for a lot of applications within this project. Such as but not limited to mapping and navigation. Without a knowing the current location the robot would not know how to move to the next location. And a map is useless if you don't know where you are. Because this module has multiple use cases it is essential it is developed as flexible as possible so it is possible to add new features with the least amount of effort. 

---

# Preliminary research 
## [How does GPS work?](https://github.com/R2D2-2019/R2D2-2019/wiki/How-does-GPS-work%3F)

# Research

## [Which GNSS is best suited for rescue operations?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-GNSS-is-best-suited-for-rescue-operations%3F)

## [How reliable is GPS?](https://github.com/R2D2-2019/R2D2-2019/wiki/Which-GNSS-is-best-suited-for-rescue-operations%3F)
