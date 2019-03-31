# What is the best method to use for detecting sinkholes?

## Responsible Persons
Bas E

## Management Summary
The best way to implement detection for holes in the surface is to combine the thermal camera, visual light camera and distance sensor method. Depending on the budget, sensors can be added to the swarm. Most of the robots will have a distance sensor, some will have a visual light camera and a few will have a thermal camera. This way every robot helps to scout for holes. Robots can communicate the found holes so that all robots can avoid them.

---

## Hypothesis
The expected outcome is that using computer vision will be the best solution for detecting sinkholes.

---

# Research 

### Introduction
Sinkholes can appear on the surface after an earthquake or after random surface collapses(often on wel hydrated locations). Holes in for example burning building will also need te be detected. 
There are multiple ways to detect those (sink)holes for a robot. This research will compare the possibilities and give an advice on which possibility is best to use.

---
### Possibilities
Sinkhole detection can be implemented in multiple ways. In this section, all the possibilities will be listed with a short explanation. 

The first possibility is to detect sinkholes by using vision with a neural network. You can find a description of how a neural network works at the [Neural network](#neural-network) section. This works with [visible light images](#visible-light-camera), but according to [[2](Lee, E. J., Shin, S. Y., Ko, B. C., & Chang, 2016)](#references)  sinkholes can also be detected by using an [thermal camera](#thermal-camera) because the temperature of a sinkhole is different from his surrounding. 

The second possibility to detect depths is by using a [distance sensor](#distance-sensor). By checking the distance to the ground, a map can be created on which those sinkholes can be detected.

The third possibility to detect sinkholes is by using ground penetrating radar (GPR).  In [[3](Jol, H. M. (Ed.), 2008)](#references) 1.1 and 1.2 can be found that GPR is a very advanced way of detecting the infrastructure of the entire soil. This method uses radio waves to get a detailed representation of the structure of the soil. Detecting the entire soil is way more then needed for detecting sinkholes, so this method is out of scope. 

---
 
### Neural network
A neural network is a complex machine learning system that can be trained to recognize objects. This system is trained by giving the system a lot of data. The data are pictures that do or do not contain the object that the neural network needs to detect. [[4](Ripley, B. D. 2007)](#references) section 2 "statistical decision theory" has an advanced explanation about how a neural network works. A neural network consists of a big hierarchic network of nodes that processes the data. While processing, the nodes learn about the data, making the system smarter and more accurate. This is why a network like this need a lot of data to become highly accurate. 

---
### Thermal camera
##### thermal image
A thermal camera records thermal images. These images show heat signatures. This means that this module will get an thermal image as input and will use that to find sinkholes.
##### sinkhole detection
The temperature in a sinkhole strongly varies from the temperature of the surrounding area. So when scanning a surface, a sinkhole can be found by detecting deviant temperature compared to the average surface temperature. This works even when a small layer of the surface is visible but a big hole is underneath. 
##### Pros and cons
|pros|cons  |
|--|--|
| Efficiënt in big area | does not detect small sinkholes |
| effective on both drones and ground robots | Relatively expensive |
| can 'see' sinkholes that aren't visible to the eye yet | hard to detect holes in for example burning buildings |

On a small scale for testing this would be needed: [Adafruit AMG8833 IR Thermal Camera Breakout](https://www.adafruit.com/product/3538) for $39.95
On a big scale this would get more expensive because the sensor has to 'see' at a long range. Small scale testing will be a challenge because it is hard to recreate temperature difference on small scale. 
example of [long range thermal camera](https://www.sparkfun.com/products/13233)  for $229.95

 
---
### Visible light camera
On a normal picture, sinkholes are dark holes on a surface. This means that, by using a neural network, sinkholes should be distinguishable from the surface. This can be done by detecting the surface and checking it for extreme dark spots. This will ask for quite an advanced neural network and is not as efficiënt as a thermal camera. 
##### pros and cons
|pros|cons  |
|--|--|
| cheap compared to a thermal camera | images need a lot of processing |
| effective on both drones and ground robots |  | 


---
### Distance sensor
A distance sensor can give the distance from the robot to the ground. Sinkholes can be detected when this distance drastically changes. This works best on a drone because for a ground robot the detection would be too late. This can be used on a ground robot to find the exact edges of a sinkhole. 

|pros|cons  |
|--|--|
| can be used to find exact edges | smaller range to check for holes, thus less efficiënt |
| really cheap because most robots need a distance sensor anyway |  |



---
### Conclusion

**Ground penetrating radar**
Detecting sinkholes can be done in different ways. The ground penetrating radar gives a very detailed representation of the soil. However, this method would need a lot of research and gives way more information that needed.

**Thermal camera**
The thermal camera method looks very promising and is the most efficiënt, but also an expensive method. This method will work very well with drones.  On ground robots it will not be as efficiënt, but it will still do the job.

**visual light camera**
The visual light camera method is very similar to the thermal camera method. This method will also perform best with drones, but still work with ground robots. It works almost the same as the thermal camera method, only the pictures will need more time to process. This means that this method be less efficiënt. Although it's not as efficiënt, it is cheaper to implement because a visual light camera is cheaper than a thermal camera.

**Distance sensor**
The distance sensor method used the difference in distance between the robot and the ground to find sinkholes. This method is easily the cheapest, because almost all robots will need a distance sensor anyway. It is a lot less efficient though, because this method can only check at a certain point.

**Advice**
The best way to implement sinkhole detection, is to combine the thermal camera, visual light camera and distance sensor method. Depending on the budget, sensors can be added to the swarm. Most of the robots will have a distance sensor, some will have a visual light camera and a few will have a thermal camera. This way every robot helps to scout for sinkholes. Some faster then others, but the robots can communicate the found sinkholes so that all robots can avoid them. 

---

### References
1
 : [Gopalakrishnan, K., Khaitan, S. K., Choudhary, A., & Agrawal, A.
   (2017). Deep Convolutional Neural Networks with transfer learning for
   computer vision-based data-driven pavement distress detection.
   _Construction and Building Materials_, _157_, 322-330.](https://www.sciencedirect.com/science/article/pii/S0950061817319335)
  
  2 
: [Lee, E. J., Shin, S. Y., Ko, B. C., & Chang, C. (2016). Early sinkhole detection using a drone-based thermal camera and image processing. _Infrared Physics & Technology_, _78_, 223-232.](https://www.sciencedirect.com/science/article/pii/S1350449516303966)

3
: [Jol, H. M. (Ed.). (2008). _Ground penetrating radar theory and applications_. elsevier.](https://books.google.nl/books?hl=nl&lr=&id=y__uIi-5RvgC&oi=fnd&pg=PP1&dq=ground+penetrating+radar&ots=kJw8Yb7WJt&sig=pv4XYO46S0G6E9eJYgibQ7MDgdU#v=onepage&q=ground%20penetrating%20radar&f=false)

4
: [Ripley, B. D. (2007). _Pattern recognition and neural networks_. Cambridge university press.](https://books.google.nl/books?hl=nl&lr=&id=m12UR8QmLqoC&oi=fnd&pg=PR9&dq=neural+network+recognition+method&ots=aOMmeH_JZf&sig=AHfVin0LAAIfqVUiEWMlDWeu8Bg#v=onepage&q=neural%20network%20recognition%20method&f=false)


---
<!--stackedit_data:
eyJwcm9wZXJ0aWVzIjoidGl0bGU6IHNpbmtob2xlIGRldGVjdG
lvblxuYXV0aG9yOiBCYXMgdmFuIEVja1xuZGF0ZTogNi0zLTIw
MTlcbiIsImhpc3RvcnkiOls2NDA3OTg2ODUsMzQ2NzQ0OTE2LC
0xMzI2MDc4MjgzLC0xNTQ2MjQ4OTcxLC05NTE3NzY4OTAsMTA4
NzE1NjEyOSwxMjkzNjc0MzI1LDYyMjQ0ODc4NCwtMzY5MjY1OT
g3LC0yMTM0NzY3OTUsMTcwNjI1MjU3NywtMTE0MjM3NDM3Mywt
MzEzMzQ1Nzk2LC0xMzk2NTg2NTc0LDgzMjY5NDA3Niw1NjE5Mj
Q4MjksMTk1NzA0MDVdfQ==
-->