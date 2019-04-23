
## Responsible persons
> Twan (write page about research documentation)

## Management summary
We made a list of 3 modules so far that would be considered 'the best', but since these are not in yet, we cannot test it. The list is as follows:
- NEO-6M
- BN-280
- BN-880


## Context
As an engineer I want to know what GNSS module to use in my project.

## Hypothesis
There are a lot of GNSS modules out there, with a lot of differences. We suspect that the ones with more correlators will be better, but there are more differences that could make one better.

## Research

| Module        | Chipset    | Supported GNSS                | Correlators | Price     | Advise  | Notes 
|---------------|------------|-------------------------------|-------------|-----------|---------|-------------|
| **GG-1802**    | M8030   | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | No      |             |
| **GN-2630G**      | M8030   | GPS, GALILEO, GLONASS, BEIDOU | 72          | ~ 6 euro  | No      | ✔ Flash mem.<br>✗ Compass <br> ✗ Active Antenna|
| BN-180       | M8030   | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | No      | ✗ Flash mem. <br>✗ Compass <br> ✗ Active Antenna|
| BN-220     | M8030  | GPS, GLONASS, BEIDOU GALILEO  | 72          | ~ 6  euro | Yes     | ✔ Flash mem. <br>✗ Compass <br> ✗ Active Antenna |
| BN-280        | M8030   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 6 euro  | Yes     | ✔ Flash mem. <br>✗ Compass <br> ✗ Active Antenna
| BN-800        | U-Blox 8   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 17 euro | No      | ✔ Flash mem. <br> ✔ Compass <br> ✗ Active Antenna |  
| BN-880        | U-Blox 8   | GPS, GLONASS, GALILEO, BEIDOU | 72          | ~ 17 euro | Yes     | ✔ Flash mem. <br> ✔ Compass <br> ✔ Active Antenna |
| BS-280        | G7020   | GPS, SBAS, QZSS               | 56          | ~ 6  euro | No      | Outdated |
| GN-701     | G7020   | GPS, SBAS, QZSS               | 56          | ~ 6  euro | No      | Outdated |
| GN-1801    | G7020   | GPS, SBAS, QZSS               | 56          | ~ 7  euro | No      | Outdated |
| GY-NEO6MV2    | NEO-6      | GPS                           | 50          | ~ 4  euro | Yes     | Only GPS, but fairly cheap |

Reasons for the not advisable modules is because of the chipset, it's outdated, not supported anymore and most importantly, replaced with the better M8030 chipset. Instead of 56 Channels you get 72. This is why all of the G7020's are out of the picture, even though they cost less. We did keep the NEO-6, this is because we already had one laying around & because of the fact that it is the cheapest. But more on that is below.

The compass isn't really needed in the module, but we would like to test out if it would be a good extra. And since the BN-880 has an extra antenna, it could be a better option. For these reasons (and the fact that there is no price difference as of 17-04-2019) we chose the **BN-880** over the BN-800.

The **BN-220** is chosen over the BN-180 because of the fact that it has flash memory on it. The price is the same, the specs are the same. So it was an easy choice. We also probably don't need the flash memory, but it's always good to have, right?

The **GY-NEO6MV** is used because it is the cheapest of all, We already had this module since day one so it was obvious to use this one. It uses only GPS, which we had to focus on as said by the CEO (Jorn). But it has only gotten 56 correlators, so that's why we want to use one of the above modules.

After reading the other location detection wiki's, I hope you understand why we made the decisions that we made.

## Conclusion
Conclusion can only be taken after a few of the receivers have been tested.

The team has ordered more GNSS modules, but these are not available yet, since AliExpress isn't that fast. We will give the modules to the team that takes over the module as soon as possible. 

We can conclude from the comparison table and pure facts that the M8030 chip is better than the other ones, since it has more correlators,

## Sources
• 1. GG-1802 technical specifications for comparison table. Retrieved 03-04-2019 from http://www.stotoncn.com/gnssmodule/showproduct.php?lang=en&id=63

• 2. BN-220 technical specifications for comparison table. Retrieved 03-04-2019 from https://droneshop.nl/beitian-bn-220-gps-module

• 3. GM-1801 technical specifications for comparison table. Retrieved 03-04-2019 from http://www.stotoncn.com/gnssmodule/showproduct.php?lang=en&id=61

• 4. GN-701 technical specifications for comparison table. Retrieved 03-04-2019 from http://www.stotoncn.com/gnssmodule/showproduct.php?lang=en&id=25

• 5. UBX-M8030  technical specifications for comparison table. Retrieved 03-04-2019 from https://www.u-blox.com/en/product/ubx-m8030-series

• 6. UBX-G7020  technical specifications for comparison table. Retrieved 03-04-2019 from https://www.u-blox.com/en/product/ubx-g7020-series

• 7. GG-1802  technical specifications for comparison table. Retrieved 03-04-2019 from [some ebay seller's page.](https://www.ebay.com/itm/GG-1802-Dual-GNSS-Receiver-GPS-GLONASS-Module-Antenna-NEO-M8N-Solution-UART-TTL-/323674976768)

• 8. BN-* series technical specifications and pricing for comparison table. Retrieved 03-04-2019 from [some Aliexpress page](https://nl.aliexpress.com/item/Beitian-GPS-BN-180-BN-220-BN-280-BN-800-BN-880-Dual-Module-Kompas-voor/32871011395.html)

• 9. BN-800 technical specifications for comparison table. Retrieved 03-04-2019 from [RCPAPA](https://www.rcpapa.com/products/beitian-bn-800)

• 10. BN-880  technical specifications for comparison table. Retrieved 03-04-2019 from [Banggood](https://www.banggood.com/BN-880-Flight-Control-GPSModuleDual-Module-p-974361.html?cur_warehouse=CN)

• 11. BN-* series technical specifications and pricing for comparison table. Retrieved 03-04-2019 from [Aliexpress](https://www.aliexpress.com/item/Beitian-GPS-Module-BN-180-BN-220-BN-800-BN-880-GLONASS-with-Antenna-for-Pixhawk/32853587391.html)

• 12. BN-280 technical specifications for comparison table. Retrieved 03-04-2019 from [Banggood](https://www.banggood.com/Beitian-BN-280-RS232-GPS-Module-GPSGLONASS-Dual-Mode-With-Antenna-p-1335444.html?cur_warehouse=CN)

• 13. BN-220 technical specifications for comparison table. Retrieved 03-04-2019 from [the datasheet ](https://surehobby.com/desc/HR/HR5512/BN_220_GPS_Antenna_datasheet.pdf)

• 14. Differences in modules. Retrieved 03-04-2019 from [a drone forum](https://intofpv.com/t-differences-between-bn-180-bn-200-bn-220-bn280-and-bn-880)

• 15. BN-280 technical specifications for comparison table. Retrieved 03-04-2019 from [AliExpress](https://nl.aliexpress.com/item/UART-TTL-niveau-GPS-chipset-GPS-Module-met-antenne-met-FLASH-BS-280/32981772589.html?spm=2114.search0104.3.8.44c0352bD3cAKJ&ws_ab_test=searchweb0_0%2Csearchweb201602_4_10065_10068_10843_319_10059_10884_317_10887_10696_321_322_453_10084_454_10083_10103_10618_10304_10307_10820_10301_10821_537_536%2Csearchweb201603_54%2CppcSwitch_0&algo_pvid=4ffab0de-e6e8-46d3-a760-1db9e123a61c&algo_expid=4ffab0de-e6e8-46d3-a760-1db9e123a61c-4)

• 16. BN-* series technical specifications for comparison table. Retrieved 03-04-2019 from [eBay](https://www.ebay.com/itm/Beitian-BN-180-BN-220-BN-280-BN-800-BN-880-Dual-GPS-Receiver-Navigation-Module-/183050546646)

• 17. Information about concurrenct GNSS receivers. Retrieved 03-04-2019 from [blox forum ](https://portal.u-blox.com/s/question/0D52p00008HKCHpCAP/concurrent-gnss-gps-beidou-glonass-with-neom8n-possible)







