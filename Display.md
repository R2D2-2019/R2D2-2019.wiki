## Display
|index| subject |
|--|--|
| 1 |[Description](#Description)  |
| 2 |[Interface Description](#Interface-Description)  |
| 3 |[Research](#Research)  |
| 4 |[Getting Started](#Getting-Started)  |
| 5 |[UML Diagrams](#UML-Diagrams)  |
| 6 |[Notes](#Notes) |
| 7 |[Development log](#Development-Log) |
---
## Description
The display module is responsible for handling the input of the other modules and displaying it on a display.

* Input from other modules
* Display drivers

## Interface description

### **Input:**  
#### Rectangle:
```
location x and y
width and height 
color
```
```cpp
// Draws a 150x75 filled rectangle starting from 0,0 in the color red
display.set_pixels(0,0, 150,75, display.color_to_pixel(hwlib::red));

// The frame that is required (x,y, width,height, red,green,blue)
frame_display_filled_rectangle_s frame{0, 0, 150, 75, 255, 0, 0);
```

#### Set cursor color:
```
cursor target
red
green
blue
```
```cpp
// Set color of a claimed cursor to red (255, 0, 0)
display.set_cursor_color(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR), hwlib::red);

// Set cursor color frame (cursor_id, red,green,blue)
frame_cursor_color_s frame{claimed_display_cursor::YOUR_CURSOR, 255, 0, 0};
```
#### Set cursor position:
```
cursor target
x and y
```
```cpp
// Set position of a claimed cursor to x = 15, y = 50
display.set_cursor_position(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR), 15, 50);

// Set cursor position frame (cursor_id, x,y);
frame_cursor_position_s frame{claimed_display_cursor::YOUR_CURSOR, 15, 50);
```

#### Text:
```
location x and y
color
length
text
```
```cpp
// set_character can set the desired characters, it can set multiple at once using an array.
display.set_character(0, 0, 'H', display.color_to_pixel(hwlib::red));

// Write a character to the display (x,y, red,green,blue, text[]) 
// The text can at most be 243 chars
frame_display_8x8_character_s frame{0, 0, 255, 0, 0, 'h'};
```
**or**
```
cursor target
text
```
```cpp
// Write characters to the display through a cursor
// This will write "R2D2" starting from x = 15 and y = 50 in the color red.
display.set_character(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR), "R2D2");

// Write cursor characters frame (cursor_id, text)
frame_display_8x8_character_via_cursor_s frame{claimed_display_cursor::YOUR_CURSOR, "R2D2"};
```
#### Circle:
```
location x and y of center
radius of a circle
color
```
```cpp
// Draws a hollow circle, with 15, 15 as the center point and a radius of 10 pixels in the color blue
display.set_pixels_circle(15, 15, 10, false, display.color_to_pixel(hwlib::blue));

// Frame type
frame_display_circle_s frame{15, 15, 10, true, 0, 0, 255};
```
or
```cpp
// Assuming that the cursor is set at 15, 15 and the color is blue, this call will draw a filled
// circle at that position in the color blue.
display.set_pixels_circle(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR, 10, true);

// Frame type. This frame still requires RGB, this should be removed soon.
frame_display_circle_via_cursor_sframe{claimed_display_cursor::YOUR_CURSOR, 10, true, 0, 0, 255};
```
For more information about character cursors, [click here](#cursor-usage).

## Research  
### Hardware

### Product owner decision

After a conversation with the product owner, he has decided we will proceed using the "oled SPI display 80x160 (IPS) full color" display as well as the "128x64 OLED". The latter will be tested/implemented with both I2C and SPI.
#### SSD1306 oled
##### Maximum writing speed
On the [datasheet](https://drive.google.com/open?id=1glSM3ANWPg4TSE0tGYDeylv-LMIhN6eE), page 52 the minimum clock cycle time is set at 100ns. When we calculate this back to mhz we get a theoretical speed of 10Mhz

##### Wiring of the SSD1306:
![SSD1306 Wiring](https://i.imgur.com/LsShQQd.png)

#### ST7735 
##### Maximum writing speed
The [Datasheet](https://drive.google.com/open?id=15CX9dVvp_CWnMEFkyJ9yooRxt77y5hI4) on page 25 tells us the minimum time for a TSCYCW(Serial clock cycle) is 66ns. When we calculate this back to mhz we get a theoretical speed of 15.15Mhz
##### Wiring of the ST7735:
![ST7735 Wiring](https://i.imgur.com/avhDtdD.png)
**Warning: We weren't able to get the correct part, so the display in the picture has 2 unconnected wires. On the actual ST7735 ONLY `BLK` should remain unconnected. The ST7735 has different naming for the mosi and sck. They are called sda for mosi and scl for sck. Also for the ST7735, the D/C pin is the same as the A0 pin, so if you don't have a D/C pin on your display chip, try the A0 pin instead.**

## Getting started
To get this module up and running you need to first wire up the according to display as shown above in the diagrams. Beware of the warning above to make sure you connect the display correctly. Once that is done, you need to git pull this module as you would with every module. **Ensure that you truly have the display that you think you do, we've come across multiple ST7735 screens considering the name is of the controller**.

### Code example
To use the code to display something you first have to include the file that matches the display, afterward, we have different functions to display different things, here is an example with the st7735 display:

```cpp
#include <hwlib.hpp>
#include <st7735_unbuffered.hpp>

int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    // this starts the sysclock
    hwlib::wait_ms(0);

    // hardware spi
    auto spi_bus = due::hwspi(0, due::hwspi::SPI_MODE::SPI_MODE0, 3);
    auto pin_dummy = hwlib::pin_out_dummy;
    auto dc = hwlib::target::pin_out(hwlib::target::pins::d9);
    auto rst = hwlib::target::pin_out(hwlib::target::pins::d8);

    // use pin_dummy becouse chip select(cs) is controlled by the hardware spi
    // There are several screens we can use, for this example the st7735128x160 is chosen
    r2d2::display::st7735_unbuffered_c<
	static_cast<std::size_t>(r2d2::claimed_display_cursor::CURSORS_COUNT),
	r2d2::display::st7735_128x160_s
	> display(spi_bus, pin_dummy, dc, rst);
	
    // Set color of a claimed cursor to red (255, 0, 0)
    display.set_cursor_color(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR), hwlib::red);

    // Set position of a claimed cursor to x = 15, y = 50
    display.set_cursor_position(static_cast<uint8_t>(claimed_display_cursor::YOUR_CURSOR), 15, 50);
	
    // Set_character can set the desired characters, it can set multiple at once using an array.
    display.set_character(0, 0, 'H', display.color_to_pixel(hwlib::red));

    // Write characters to the display through a cursor
    // This will write "R2D2" starting from x = 15 and y = 50 in the color red.
    display.set_character(claimed_display_cursor::YOUR_CURSOR, "R2D2");

    // To use the display as a module add the following code
    r2d2::comm_c comm;

    // Once again we pass the cursor count and the screen we want to use as template parameters
    r2d2::display::module_c<
	static_cast<std::size_t>(r2d2::claimed_display_cursor::CURSORS_COUNT),
	r2d2::display::st7735_128x160_s
	> module(comm, display);
	
    for(;;){
	module.process();
    }
}
```

### Cursor usage
If you have looked at the frame types, or the interface, you will notice the term cursor being used. What we mean with a cursor is a way to store information. When you want to work with display, you have to claim your own cursor (related to a module) in the internal communication library. Specifically in the "_claimed_display_cursor_" enum. Then, you can use that value as your cursor target (or cursor id, the terms are interchangeable).

This way, once you set your own cursor, you can keep writing to it and you can assume that your module is the only one that can modify its content. For now, cursors are only used with characters.

Due to the fact that claimed cursors are stored in an enum class they can't be converted implicitly, and thus have to be manually cast to uint8_t's

### Screen usage
One of the template parameters is a screen struct, in the example this is the st7735_128x160_s. This is so that the screen size and screen offset are not hardcoded, but can be given to the chip as a template parameter. 

At this moment there are three different screen structs:

- st7735_128x160_s
- st7735_80x160_s
- ssd1306_128x64_s

For now, only the st7735_80x160_s has an offset. 

These screen structs make sure that the screens and the chip itself are not the same. A display consists of a screen and of a chip. That is why these two factors have been pulled apart.

### Different displays
There are a few displays available at the moment and some have their colors inverted. For now we support two chips: the ssd1306 and the st7735.

If you are using the ssd1306 you can choose one of the following classes to use:

- r2d2::display::ssd1306_oled_buffered_c
- r2d2::display::ssd1306_oled_unbuffered_c

These are the buffered and the unbuffered versions respectively.

If you are using the st7735 you have a few more options because of the color inversion:

- r2d2::display::st7735_buffered_c 
- r2d2::display::st7735_unbuffered_c 
- r2d2::display::st7735_inverted_color_buffered_c
- r2d2::display::st7735_inverted_color_unbuffered_c

To use these simply change this piece of the code example:
```
r2d2::display::[change this]<
		static_cast<std::size_t>(r2d2::claimed_display_cursor::CURSORS_COUNT),
		r2d2::display::[change this to the screen struct you want to use]
		> display(spi_bus, pin_dummy, dc, rst);
```

## What screens are available?
The product owner wanted us to look up different screens. These screens have to meet the following criteria:

* Controllable by an Arduino Due
* Small
* Generally applicable

Based on those criteria we set out to build a list of the displays that are currently available in the lab-shop and displays we could potentially order. We have tried to include as many displays as possible that fit the general criteria without including duplicates. This list is also not exhaustive.

<details><summary>Display's</summary>

### Currently available displays:

name | price | link
--- | --- | ---
8 x 8 pixel ws2812 | price unknown | 
7 segment displays | price unknown
8 x 8 led hc595 x2 | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/led%20matrix%208x8.html)
8 x 7 segment display | 1,50€ | [link](http://technische-informatica.nl/ti-lab-shop/8%20digit%207%20segment%20display.html)
16 x 8 led | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/led%20matrix%208x16.html)
16 x 2 lcd | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%2016x2.html)
20 x 4 lcd | 4.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%2020x4.html)
Lcd 84 x 48 | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd-84x48.html)
e-ink 2.13 inch | 18.00€ | [link](http://technische-informatica.nl/ti-lab-shop/e-ink%202.html)
1.77 inch 160 x 128 RGB LCD | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%207.html)
1.8 tft 128 x 160 met sd kaart | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%202.html)
1.44 inch 128 x 128 | 4.00€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%206.html)
touch 176x220 LCD | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/lcd%205.html)
32 x 128 oled screen | 2.00€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%203.html)
80 x 160 oled screen color (IPS) | 3.50€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%202.html)
64 x 128 oled screen | 3.00€ | [link](http://technische-informatica.nl/ti-lab-shop/oled%201.html)
64 x 48 oled for nodemcu | 3.00€ | [link](http://technische-informatica.nl/ti-lab-shop/OLED%2064x48%20for%20nodemcu.html)

### Not currently available screens but these are an option as well.

name | price | link
--- | --- | ---
Diymore 1.3" IPS HD TFT 240 x 240 display | 3.33€ | [link](https://www.aliexpress.com/item/1-3-inch-240x240-Digital-LCD-Display-Module-240-240-65K-SPI-Serial-Full-Color-RGB/32968097601.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=8a101e79-5935-4244-a378-0e1e0546b540-0&algo_pvid=8a101e79-5935-4244-a378-0e1e0546b540&transAbTest=ae803_3) 
2.8" TFT SPI 240 x 320 LCD | 5.90€ | [link](https://www.aliexpress.com/item/2-8-2-8-inch-TFT-SPI-240X320-LCD-Serial-Port-Module-PCB-Adapter-Micro-SD/32901553864.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=0fa0662e-b7e0-4c1a-9967-f393feb9dcf2-2&algo_pvid=0fa0662e-b7e0-4c1a-9967-f393feb9dcf2&transAbTest=ae803_3)
0.96" 80 x 160 IPS HD | 2.41€ | [link](https://www.aliexpress.com/item/IPS-0-96-inch-80X160-IPS-SPI-HD-65K-LCD-Full-Color-Display-LCD-Module-ST7735/32969347685.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=9fc544ca-ef38-4078-ac62-73d40bb9786a-1&algo_pvid=9fc544ca-ef38-4078-ac62-73d40bb9786a&transAbTest=ae803_3)
DFRobot 7" 1024 x 600 IPS (FPS cable) | 26.27€ | [link](https://www.aliexpress.com/item/DFRobot-100-Genuine-7-inch-high-resolution-1024x600-IPS-Display-for-LattePanda-with-FPC-extension-cable/32697652443.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=02cc285e-49e8-4427-81e5-7a0f55321d06-3&algo_pvid=02cc285e-49e8-4427-81e5-7a0f55321d06&transAbTest=ae803_3)
2" 176 x 220 TFT LCD SPI | 6.67€ | [link](https://www.aliexpress.com/item/2-2-inch-serial-port-TFT-SPI-Color-module-176X220/32862454871.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=0ca21d9f-d988-4193-8096-57eb2230dc6a-1&algo_pvid=0ca21d9f-d988-4193-8096-57eb2230dc6a&transAbTest=ae803_3)
1.3" 240 x 240 OLED IPS RGB | 2.62€ | [link](https://www.aliexpress.com/item/1-3-inch-240x240-Digital-LCD-Display-Module-240-240-65K-SPI-Serial-Full-Color-RGB/32953842376.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=064500ef-d388-4ba4-910b-99e174580aa5-0&algo_pvid=064500ef-d388-4ba4-910b-99e174580aa5&transAbTest=ae803_3)
1.46" RGB OLED 128 x 128 | 15.51€ | [link](https://www.aliexpress.com/item/1-5-inch-7PIN-Full-Color-OLED-module-Display-Screen-SSD1351-Drive-IC-128-RGB-128/32850261706.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=accc4cc9-2ae7-44ff-913a-dee169b9ed3c-2&algo_pvid=accc4cc9-2ae7-44ff-913a-dee169b9ed3c&transAbTest=ae803_3)
3.5" TFT RGB LCD 320 x 240 | 16.32€ | [link](https://www.aliexpress.com/item/3-5-TFT-LCD-Display-RGB-LCD-Display-Module-Kit-Monitor-320x240-Screen-for-car-AV/32891740014.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_10301_537_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_58,ppcSwitch_0&algo_expid=4decd680-bdd4-47bd-909f-416070e20ce3-1&algo_pvid=4decd680-bdd4-47bd-909f-416070e20ce3&transAbTest=ae803_3)
</details>

___
### What kind of interface are we using?

This depends on what screen we are using. Of all the screens we have available most screens use one of the next two interfaces:
- I2C
- SPI

The trade-off between the two:


| Type | Wires| Speed | Other limitations
| :---: | :---: | :---: | :---:
| SPI| 3 + 1 per slave| 10 Mbps+|you can only have as many devices as chip select pins
| I2C | 2 |1Mbps (Fast Mode+) OR 3.4 Mbps (High-Speed Mode)| a maximum of 126 devices if on 7-bit mode

___

### Are we using one display for each application or one size fits all?

At this moment it looks like "one size fits all" is the most convenient solution. A relative small color display should be enough for all the applications that have to be made on the robot.

The product owner has instructed us to implement a few displays to be able to make a better decision based on lab tests that we can only execute with an implementation. 
For now, the PO has chosen to have us implement one OLED display and one LCD (IPS) display.

___

### Are there displays that have an advantage over the other displays?

Except for the size of some displays, resolution and the hardware interface, it makes little sense to buy new screens at the moment.

The main difference would be display technology, OLED versus LCD. The advantages will be made clear once we conclude our testing phase.

___

### Price comparison of the displays

see list of hardware
___

### Display we recommend

At this moment we recommend the "oled SPI display 80x160 (IPS) full color" from the TI lab. 

If a module needs touch then we recommend the "176x220 color LCD LGPD4524 + touch" display. 

If the module doesn't need touch support but needs a higher resolution we recommend the "160 x 128 RGB LCD" or the "LCD ST7735 128x160".

If the module doesn't need any color but needs a high refresh rate then we recommend the ssd1306.

Since this is a module we can always start with a single display and add other displays later on down the road.


## UML Diagrams

The class diagram. This diagram is available on the drive.
<a href="https://ibb.co/zPN4PZk"><img src="https://i.ibb.co/L9vZ91G/Display-c.jpg" alt="Display-c" border="0"></a><br /><a target='_blank' href='https://nl.imgbb.com/'>vww forum</a><br />

## Notes
- When drawing multiple characters, the cursor automatically moves 8 pixels per character written in the x-axis.
- Before a cursor is about to go beyond the width of the screen, it will stop drawing characters. This means that it currently does not continue on the next line.

## Development Log
- ### Sprint 11
    - Made display templates.
    - Separated the display and chip, added an option to set the offset and screen size.
    - Added the funcions and frametypes to display hollow and filled circles.
    - Added the unit tests for manipulating the cursor position and the cursor color.
- ### Sprint 10
    - Added frames for the display
    - The display can display characters from can bus
    - A cursor system has been implemented
- ### Sprint 9
    - Made a UML of the display module (WIP)
    - Worked on being able to display characters
- ### Sprint 8 New Team
    - Assessed the situation and figured out what to do before finishing up this module
    - Fixing some issues with the display code not being able to run directly
- ### Sprint 7
    - WIP - Text interface for the displays
    - WIP - Transferability of the module
    - Made a release of the buffered and unbuffered drivers of the ST7735
- ### Sprint 6
    - Made a release of the buffered and unbuffered drivers of the SSD1306
    - Made a few examples in the `examples/` folder to run the displays locally