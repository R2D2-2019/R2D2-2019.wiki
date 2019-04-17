What is a nmea sentence?
NMEA is a protocol used on board of ships to exchange data. This protocol, or rather standard is developed by the national marine electronics association[1].
Requirements of the project
The project requires a longitude, latitude and altitude. Though for land vehicles only longitude and latitude comply. The module mapping requires the highest accuracy which GPS might not be able to deliver.
What is the best NMEA sentence format for our project?
To supply the longitude, latitude and altitude the best format would be GPGGA, which supplies these requirements. The gy-neo chips support this format but the GPGMC format is way more easy to approach.
Next steps
The next step is to figure out how to set the gy-neo chips
 



 The NMEA FAQ. (z.d.-b). Geraadpleegd op 1 april 2019, van https://web.archive.org/web/20140215150802/http://www.kh-gps.de/nmea.faq
 Baddeley, G. (2001). GPS - NMEA sentence information. Geraadpleegd op 1 april 2019, van http://aprs.gids.nl/nmea/ 
