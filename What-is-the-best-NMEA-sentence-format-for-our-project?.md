## Responsible Persons
> Patrick D (write page and do research)

## Management summary 
The outcome of this research is that GPGGA and GPRMC are our prefered formats. 

## Context 
The outcome of this research is that GPGGA and GPRMC are our prefered formats. 

## Hypothesis
Personally I have no knowledge about the different kinds of nmea sentence except it's what a gps receiver outputs. 

## Research
We used the literature study method and we compared the outcome of this study to reach a conclusion.This method was used because it is the most efficient method to learn about nmea sentences.

| Nmea-sentence | short description |relevant data|
|--|--|--|
| GPBOD | Bearing Origint to Destination  | None |
| GPBWC |Bearing and distance to waypoint, great circle|None |
|GPPGA|Global Positioning System Fix Data|Latitude, Longitude, Altitude |
|GPGLL|Geographic position, latitude / longitude|Latitude, Longitude |
|GPGSA|GPS DOP and active satellites| None |
|GPGSV|GPS Satellites in view|None|
|GPHDT|Heading, True|None|
|GPROO|List of waypoints in currently active route|None|
|GPRMA|Recommended minimum specific Loran-C data|Latitude, Longitude|
|GPRMB|Recommended minimum navigation info|None|
|GPRMC|Recommended minimum specific GPS/Transit data|Latitude, Longitude|
|GPRTE|Routes|None|
|GPTRF|Transit Fix Data|None|
|GPSTN|Multiple Data ID|None|
|GPVBW|Dual Ground / Water Speed|None|
|GPVTG|Track made good and ground speed|None|
|GPWPL|Waypoint location|None|
|GPXTE|Cross-track error, Measured|None|
|GPZDA|Date & Time|None| 

[Baddeley, G. (2001). GPS - NMEA sentence information. Geraadpleegd op 1 april 2019](http://aprs.gids.nl/nmea/ )

To supply the longitude, latitude and altitude the best format would be GPGGA, which supplies these requirements. Though there are other sentences supplying like GPGLL, GPRMA, and GPRMC. GPRMC and GPGGA are commonly used in most cheap gnss receivers. 
## Sub questions
### What is a nmea sentence?
NMEA is a protocol used on board of ships to exchange data. This protocol, or rather standard is developed by the national marine electronics association. [The NMEA FAQ. (z.d.-b).](https://web.archive.org/web/20140215150802/http://www.kh-gps.de/nmea.faq)
### What are the Requirements of the project
The project requires a longitude, latitude and altitude. Though for land vehicles only longitude and latitude comply. The module mapping requires the highest accuracy which GPS might not be able to deliver.
What is the best NMEA sentence format for our project?

### Next steps
The next step is to figure out how to set the gy-neo chips
 



 The NMEA FAQ. (z.d.-b). Geraadpleegd op 1 april 2019, van https://web.archive.org/web/20140215150802/http://www.kh-gps.de/nmea.faq
 Baddeley, G. (2001). GPS - NMEA sentence information. Geraadpleegd op 1 april 2019, van http://aprs.gids.nl/nmea/ 
