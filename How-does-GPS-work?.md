## Responsible persons
> Twan (Initial research)
> Patrick D (Adding research to the wiki in the correct format )

## Management summary
GPS is a network of 27 satellites orbiting earth. By the use of trilateration a GPS-receiver can determine what it's location is on the earth. 

## Context 
As a developer I want to a short summary of the technology I'm working with so I can better understand it's workings. 

## Hypothesis
Gps is a system to detect location.

## Research
[link to file] ( https://docs.google.com/document/d/1W9s4B678PHo3NiWmAu9BbL52W16JpuAuHeHCn0eWNu/edit#heading=h.672k9amdupfh ) 

The reason this research was done is because we wanted a quick overview of what this technology we were going to use is.

Literature study because all the information we wanted to document was already largely documented online

GPS is a network of 27 satellites orbiting earth at an altitude of around 20.000 km and their ground stations. 

All of the satellites circle the earth 2 times every 24 hours. 24 of these satellites are in use, while 3 are backups. At least 4 GPS satellites are ‘visible’ at any time, at least they need to be for GPS to work correctly. Each satellite transmits information about it’s position and the current time at intervals. These signals travel at the speed of light and are intercepted by your GPS receiver of choice. The receiver calculates how far each satellite is based on how long it took for the signal to arrive. 

 Knowing how far away you are from satellite A, informs you that you’ll be somewhere in the red circle (Satellites don’t use circles, they use spheres instead). Doing the same for the other connected satellites generates more circles. You can work out the location by getting the intersection of all the circles. This algorithm is called [trilateration](https://en.wikipedia.org/wiki/True_range_multilateration). 

**The more satellites, the more accurate the location is.**

At a particular time, the satellite begins a long digital pattern called a pseudo-random-code. The receiver begins running the same pattern at the same exact time. When the satellite reaches the receiver, its transmission of the pattern will lag a bit behind the receiver’s playing of the pattern. 

The length of the delay is equal to the signal’s travel time. The receiver multiplies this time by the speed of light to determine how for the signal has travelled. Assuming the signal travelled in a straight line, this is the distance from the receiver to satellite.

In order to make this measurement, both the receiver and satellite need a clock that can be synchronized down to the nanosecond. Since Atomic clocks are between 50.000 and 100.000 dollars there had to be another solution for the receiver side.
Each satellite has one of this atomic clocks in it, while the receiver has not. The receiver has an ordinary quartz clock in it. This clock resets constantly. The receiver looks at incoming signals from 4 or more satellites and gauges its own inaccuracy. In other easier words, the time signals of all of the satellites are ‘combined’ and the receiver sets its own time to this time. So you receive the atomic clock accuracy for “free”.

## Sources 

- How Does GPS Work? (2015, May 6). Retrieved February 25, 2019, from https://spaceplace.nasa.gov/gps/en/
- Brian, M., & Harris, T. (2006, September 25). How GPS Receivers Work. Retrieved February 25, 2019, from https://electronics.howstuffworks.com/gadgets/travel/gps.htm
- How does GPS work? (n.d.). Retrieved March 7, 2019, from http://www.physics.org/article-questions.asp?id=55
- McClelland, C. (2018, August 6). How Does GPS Work? – 6 Things You Didn’t Know. Retrieved February 25, 2019, from https://www.iotforall.com/how-does-gps-work-6-things-you-didnt-know/
- Woodford, C. (2018, December 27). How does GPS satellite navigation work? Retrieved February 25, 2019, from https://www.explainthatstuff.com/howgpsworks.html 
- Bertagna, P. (2010, 26 oktober). How does a GPS tracking system work? Retrieved 7 maart 2019, from https://www.eetimes.com/document.asp?doc_id=1278363#  