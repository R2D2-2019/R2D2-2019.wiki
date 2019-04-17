
## Comparison Table for Modules

| Module        | Chipset    | Supported GNSS                | Correlators | Price     | Advise  | Notes 
|---------------|------------|-------------------------------|-------------|-----------|---------|-------------|
| **GG-1802**[1]    | M8030[5]   | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | No      |             |
| **GN-2630G**      | M8030[5]   | GPS, GALILEO, GLONASS, BEIDOU | 72          | ~ 6 euro  | No      | ✔ Flash mem.<br>✗ Compass <br> ✗ Active Antenna|
| **BN-180**        | M8030[5]   | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | No      | ✗ Flash mem. <br>✗ Compass <br> ✗ Active Antenna|
| **BN-220**[2]     | M8030[5]   | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | Yes     | ✔ Flash mem. <br>✗ Compass <br> ✗ Active Antenna |
| **BN-280**        | M8030[5]   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 6 euro  | Yes     | ✔ Flash mem. <br>✗ Compass <br> ✗ Active Antenna
| **BN-800**        | U-Blox 8   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 17 euro | No      | ✔ Flash mem. <br> ✔ Compass <br> ✗ Active Antenna |  
| **BN-880**        | U-Blox 8   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 17 euro | Yes     | ✔ Flash mem. <br> ✔ Compass <br> ✔ Active Antenna |
| BS-280        | G7020[6]   | GPS, SBAS, QZSS               | 56          | ~ 6  euro | No      | Outdated |
| GN-701[4]     | G7020[6]   | GPS, SBAS, QZSS               | 56          | ~ 6  euro | No      | Outdated |
| GN-1801[3]    | G7020[6]   | GPS, SBAS, QZSS               | 56          | ~ 7  euro | No      | Outdated |
| GY-NEO6MV2    | NEO-6      | GPS                           | 50          | ~ 4  euro | Yes     | Only GPS, but fairly cheap |

Reasons for the not advisable modules is because of the chipset, it's outdated, not supported anymore and most importantly, replaced with the better M8030 chipset. Instead of 56 Channels you get 72. This is why all of the G7020's are out of the picture, even though they cost less.

The compass isn't really needed in the module, but we would like to test out if it would be a good extra. And since the BN-880 has an extra antenna, it could be a better option. For these reasons (and the fact that there is no price difference as of 17-04-2019) we chose the **BN-880** over the BN-800.

The **BN-220** is chosen over the BN-180 because of the fact that it has flash memory on it. The price is the same, the specs are the same. So it was an easy choice. We also probably don't need the flash memory, but it's always good to have, right?

The **GY-NEO6MV** is used because it is the cheapest of all, We already had this module since day one so it was obvious to use this one. It uses only GPS, which we had to focus on as said by the CEO (Jorn). But it has only gotten 56 correlators, so that's why we want to use one of the above modules.

After reading the other location detection wiki's, I hope you understand why we made the decisions that we made.

