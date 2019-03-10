## Display

---
## Short description
The display module is responsible for handling the input of the other modules and displaying it on a display.

* Input from other modules
* Display drivers

## What screen's are available?
Currently we have these screens available in the TI-lab:

- 8 x 8 pixel ws2812 | price unknown | 
- 7 segment displays | price unknown
- 8 x 8 led hc595 x2 | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/led%20matrix%208x8.html)
- 8 x 7 segment display | 1,50€ | [link](http://technische-informatica.nl/ti-lab-shop/8%20digit%207%20segment%20display.html)
- 16 x 8 led | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/led%20matrix%208x16.html)
- 16 x 2 lcd | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%2016x2.html)
- 20 x 4 lcd | 4.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%2020x4.html)
- Lcd 84 x 48 | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd-84x48.html)
- e-ink 2.13 inch | 18.00€ | [link](http://technische-informatica.nl/ti-lab-shop/e-ink%202.html)
- 1.77 inch 160 x 128 RGB LCD | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%207.html)
- 1.8 tft 128 x 160 met sd kaart | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%202.html)
- 1.44 inch 128 x 128 | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%206.html)
- touch 176x220 LCD | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%205.html)
- 32 x 128 oled screen | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%203.html)
- 80 x 160 oled screen color | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%202.html)
- 64 x 128 oled screen | 3.00€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%201.html)
- 64 x 48 oled for nodemcu | 3.00€ | [link](http://technische-informatica.nl/ti-lab-shop/OLED%2064x48%20for%20nodemcu.html)

Not currently available screens but these are an option as well.
- Diymore 1.3" IPS HD TFT 240 x 240 display | 2.73€
- 2.8" TFT SPI 240 x 320 LCD | 5.90€
- 0.96" 80 x 160 IPS HD | 2.41€
- DFRobot 7" 1024 x 600 IPS (FPS cable) | 26.27€
- 2" 176 x 220 TFT LCD SPI | 6.67€
- 1.3" 240 x 240 OLED IPS RGB | 2.62€
- 1.46" RGB OLED 128 x 128 | 15.51€
- 3.5" TFT RGB LCD 320 x 240 | 16.32€

___
## What kind of interface are we using?

This depends on what screen we are using. Of all the screens we have available most screens use one of the next two interfaces:
- I2C
- SPI

Trade-off between the two:

```
| Type          | Wires            | Speed                       | Other limitations
| ------------- |:---------------- | --------------------------- | ------------------------:
| SPI           | 3 + 1 per slave  |                     10 Mbps+| you can only have as much devices 
|               |                  |                             | as chip select pins
| I2C           | 2                |       1Mbps (Fast Mode+) OR | a maximum of 126 devices if on
|               |                  |  3.4 Mbps (High Speed Mode) | 7 bit mode
```
___

## Are we using one display for each application or one size fits all?

At this moment it looks like "one size fits all" is the most convenient solution. A relative small color display should be enough for all the applications that have to be made on the robot.
___

## Are there displays that have an advantage over the other displays?

Except the size of some displays, resolution and the hardware interface, makes it little sense to buy new screens at the moment.
___

## Price comparison of the displays

see list of hardware
___

## Display we recommend

At this moment we recommend the "oled SPI display 80x160 full color" from the TI lab. 

If a module needs touch then we recommend the "176x220 color LCD LGPD4524 + touch" display. 

If the module doesnt need touch support but needs a higher resolution we recommend the "160 x 128 RGB LCD" or the "LCD ST7735 128x160".

If the module doesn't need any color but needs a high refresh rate then we recommend the ssd1306.

Since this is a module we can always start with a single display and add other displays later on down the road.
