

## Display
|index| subject |
|--|--|
| 1 |[Description](#Description)  |
| 2 |[Interface Description](#Interface-Description)  |
| 3 |[Research](#Research)  |
| 4 |[Getting Started](#Getting-Started)  |
| 5 |[UML Diagrams](#UML-Diagrams)  |
| 6 |[Tests](#tests)|
| 7 |[Notes](#Notes) |
| 8 |[Development log](#Development-Log) |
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
###### Pin Table:
| arduino pin | Display pin |
|-|-|
| GND | GND |
| 5V | Vcc |
| SCL1 | SCL | 
| SDA1 | SDA |

###### Diagram:
![SSD1306 Wiring](https://i.imgur.com/LsShQQd.png)

#### ST7735 
##### Maximum writing speed
The [Datasheet](https://drive.google.com/open?id=15CX9dVvp_CWnMEFkyJ9yooRxt77y5hI4) on page 25 tells us the minimum time for a TSCYCW(Serial clock cycle) is 66ns. When we calculate this back to mhz we get a theoretical speed of 15.15Mhz
##### Wiring of the ST7735:
###### Pin Table:
| arduino pin | Display pin |
|-|-|
| GND | GND |
| 5V | Vcc |
| 3.3V | LED | 
| D8 | Reset |
| D9 | A0/(D/C) |
| D10 | CS |
| SCK* | SCK | 
| MOSI* | SDA |

*These pins are located on the hardware spi header in the middle of the board
###### Diagram
![ST7735 Wiring](https://i.imgur.com/avhDtdD.png)
**Warning: We weren't able to get the correct part, so the display in the picture has 2 unconnected wires. On the actual ST7735 ONLY `BLK` should remain unconnected. The ST7735 has different naming for the mosi and sck. They are called sda for mosi and scl for sck. Also for the ST7735, the D/C pin is the same as the A0 pin, so if you don't have a D/C pin on your display chip, try the A0 pin instead.The Led pin/LCD or backlight pin has to be connected to 3.3V of the arduino**

## Getting started
To get this module up and running you need to first wire up the according to display as shown above in the diagrams. Beware of the warning above to make sure you connect the display correctly. Once that is done, you need to git pull this module as you would with every module. **Ensure that you truly have the display that you think you do, we've come across multiple ST7735 screens considering the name is of the controller**.

### Code example
To use the code to display something you first have to include the file that matches the display, afterward, we have different functions to display different things, here is an example with the st7735 display:
<details><summary>Click to view code example</summary>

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
</details>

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
<a href="https://ibb.co/zPN4PZk"><img src="https://i.ibb.co/L9vZ91G/Display-c.jpg" alt="Display-c" border="0"></a><br />

## Tests
## software tests:
All software tests currently available are testing functionality of the cursor part of the display, for these tests a display_dummy_c was used since the display implementations itself use hardware I2C. At this point in time there is no way to create a "mock" I2C interface so all classes relying on the use of I2C can only be tested using hardware tests. Since only the cursors can be tested this section will only contain a few tests. below follows an explanation for each test. The test code can be found [here](https://github.com/R2D2-2019/display/blob/master/test/main.cpp) also for each test the part of code used will be available on this page. In the following part coordinates and color values will be displayed using (x,y) for positions and (red,green,blue) for colors. For all tests the `st7735_128x160_s` is used this means that the display_dummy_c has a width of 128 pixels and a height of 160 pixels. Since it is good practice to test functionality of a certain part of code all functions of the cursor are tested here. These tests include all possibility of wrong user input and correct user input. For example giving negative positions will result in compile errors so there are no tests for this.

### Cursor initialization:
When a cursor is first created its position is set to (0,0) and its color to (0,0,0) meaning black.
This can be tested by creating a cursor and getting the before mentioned values. 

<details> <summary>Code</summary>

```C++
/*
* Tests the default initialization of the cursors.
* The cursor used is the open_cursor
*/
TEST_CASE("Default cursor initialization", "[cursor]") {
	// Dummy display does nothing in set_pixel
	// The chosen screen defines the dimensions it has
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
	auto curs =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(curs.cursor_x  ==  0);
	REQUIRE(curs.cursor_y  ==  0);
	REQUIRE(curs.cursor_color  ==  hwlib::color(0, 0, 0));
}
```
</details>

### Manipulating the cursor position:
This test focuses  on changing the cursor position around on the screen, it starts at at (0,0) in this test 2 positions are tested which are the following, (50,75) and (125,30) both positions are tested using the same cursor first setting it to (50,75) then checking if the cursor is at the correct position, then setting it to (125,30) and checking again if the cursor is at the correct position. **Note:** these test only include moving the cursor around within the screen bounds. The out of bounds check is tested in another test.

<details> <summary>Code</summary>

``` C++
/*
* Testing the cursor position manipulation using the set_cursor_position frame
* The cursor used is the open_cursor
*
* The test will move the cursor to 50,75 and then to 125,30
*/

TEST_CASE("Manipulate cursor position", "[cursor]") {
	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s>	test_display;

	SECTION("To 50,75") {
		test_display.set_cursor_position(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), 50, 75);  

		auto cursor_first =  test_display.get_cursor(static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

		REQUIRE(cursor_first.cursor_x  ==  50);
		REQUIRE(cursor_first.cursor_y  ==  75);
	}

	SECTION("To 125,30") {
		test_display.set_cursor_position(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), 125, 30);
		
		auto cursor_second =  test_display.get_cursor(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
		
		REQUIRE(cursor_second.cursor_x  ==  125);
		REQUIRE(cursor_second.cursor_y  ==  30);
	}
}
```
</details>

### Manipulating the cursor position out of bounds:
This test focuses on the behavior of cursors when they are moved to a out of bounds position, since a user might not know the size of the display or just accidentally puts in a to high number for the position. The cursor has the functionality to keep its current position when a new positions is out of the screen. If only one (x or y) is out of bounds the other will be set to the new position but the out of bounds one will remain the same as the current position. This test consists of three parts.
* Testing only X out of bounds and Y within bounds.
*  Testing only Y out of bounds and X within bounds.
* Testing both out of bounds.
These tests use the same dummy display so this is constructed first, see code below. Each test section sets the start position of the cursor again to prevent the earlier position change from affecting the test results.

<details><summary>Code</summary>

``` C++
/*
* Testing the cursor position manipulation using the set_cursor_position frame
* The cursor used is the open_cursor
* The test consists of 3 parts testing both X,Y out of bounds and each seperatly.
*
* The test will try to move the cursor to (130,50),(50,180),(130,180)
* since either X,Y or both are out of bounds the cursor,
* will remain on the start position for the out of bounds position
*/
TEST_CASE("Manipulate cursor position out of bounds",
"[cursor, position, internal_communication]") {
	// The bus itself doesn't take any constructor arguments
	r2d2::mock_comm_c mock_bus;

	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
 
	r2d2::display::module_c module(mock_bus, test_display);

```
</details>

#### Only X out of bounds.
This test uses a X out of bounds value namely 130 the screen is only 128 pixels wide so this X is out of bounds. This means the X should remain at the start_x value. The Y value of 50 is within bounds so the Y position should be new_y.

<details><summary> Code</summary>

``` C++
SECTION("X out of bounds"){
	constexpr  uint8_t start_x =  50;
	constexpr  uint8_t start_y =  75;

	// Send the cursor to 50,75
	auto frame_start_pos =  mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), start_x, start_y});

	// Actually place the frame on the bus, so the module
	// can see and process it.

	mock_bus.accept_frame(frame_start_pos); 

	module.process(); 

	//send cursor to 130,50
	//130 being out of bounds 50 is within bounds.

	constexpr  uint8_t new_x =  130;
	constexpr  uint8_t new_y =  50;  

	auto frame_pos =  mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), new_x, new_y});

	mock_bus.accept_frame(frame_pos); 

	module.process();

	auto cursor_post =  test_display.get_cursor(static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(cursor_post.cursor_x  == start_x);
	REQUIRE(cursor_post.cursor_y  == new_y);
}
```
</details>

#### Only Y out of  bounds:
This test uses a Y out of bounds value namely 180 the screen is only 160 pixels wide so this Y is out of bounds. This means the Y should remain at the start_y value. The X value of 50 is within bounds so the X position should be new_x.

<details><summary>Code</summary>

``` C++
SECTION("Y out of bounds"){
	constexpr  uint8_t start_x =  50;
	constexpr  uint8_t start_y =  75;
	// Send the cursor to 50,75
	auto frame_start_pos =  mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), start_x, start_y});
 
	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_start_pos);

	module.process();

	//send cursor to 50,180
	//180 being out of bounds 50 is within bounds.
	constexpr  uint8_t new_x =  50;
	constexpr  uint8_t new_y =  180;

	auto frame_pos =  mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), new_x, new_y});

	mock_bus.accept_frame(frame_pos);
	module.process(); 

	auto cursor_post =  test_display.get_cursor(static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(cursor_post.cursor_x  == new_x);
	REQUIRE(cursor_post.cursor_y  == start_y);
}

```
</details>

#### X and Y out of bounds:
This test uses a Y out of bounds value namely 180 the screen is only 160 pixels wide so this Y is out of bounds. This means the Y should remain at the start_y value. The X value of 130 is also out of bounds so the X position should remain at start_x.

<details><summary>Code</summary>

``` C++
SECTION("X and Y out of bounds"){
	constexpr  uint8_t start_x =  50;
	constexpr  uint8_t start_y =  75;
	// Send the cursor to 50,75

	auto frame_start_pos = mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), start_x, start_y});

	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_start_pos);
	module.process();

	//send cursor to 130,180
	//130 and 180 being out of bounds.
	constexpr  uint8_t new_x =  130;
	constexpr  uint8_t new_y =  180;

	auto frame_pos =  mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), new_x, new_y});

  
	mock_bus.accept_frame(frame_pos);
	module.process();
 
	auto cursor_post =  test_display.get_cursor(static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(cursor_post.cursor_x  == start_x);
	REQUIRE(cursor_post.cursor_y  == start_y);
}
```
</details>

### Manipulating the cursor position through character writing:
The previous test focused on setting the cursors position through giving it specific values, this test checks if the cursor moves the correct amount after writing a character. The font used for writing characters is 8 pixels wide, so after each character the cursor should have moved 8 pixels.
The test is made up out of two parts, one checking the cursor movement within the screen bounds and the other out of the screen bounds. The string used to test the cursor placement is the following `Test!` this sting has a length of 5 characters and the cursor should move 5*8 = 40 pixels to the right  after writing the string. While writing characters the Y position is not manipulated. Both tests use the same test display the below code is shared for both tests:

<details><summary>Code</summary>

``` C++
TEST_CASE("Manipulate cursor position through character writing",
"[cursor, internal_communication]") {
	// The bus itself doesn't take any constructor arguments
	r2d2::mock_comm_c mock_bus;
	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
 
	r2d2::display::module_c module(mock_bus, test_display);
```
</details>

#### within bounds:
In this part of the test the cursor starts at (50,75) this results in 128-50=78 remaining pixels on the right side of the cursor, so after writing the string the cursor should still be within the screen bounds and at the position (90,75).  

<details><summary>Code</summary>

```C++
SECTION("Within bounds") {
	constexpr  uint8_t start_x =  50;
	constexpr  uint8_t start_y =  75;
	constexpr  uint8_t string_length =  5;
	// Send the cursor to 50,75
	auto frame_pos = mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),start_x, start_y})

	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_pos);

	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();
 
	// Sanity check
	auto cursor_pre =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
 
	REQUIRE(cursor_pre.cursor_x  == start_x);
	REQUIRE(cursor_pre.cursor_y  == start_y);

	auto frame_char =  mock_bus.create_frame<
	r2d2::frame_type::DISPLAY_8X8_CHARACTER_VIA_CURSOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),
	{'T', 'e', 's', 't', '!'}});

  	mock_bus.accept_frame(frame_char);
	module.process();
	auto cursor_post =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
	
	REQUIRE(cursor_post.cursor_x  == start_x + (string_length *  8));
	REQUIRE(cursor_post.cursor_y  == start_y);
}
```
</details>

#### out of bounds:
This test focuses on testing if the cursor behaves correctly when writing more text then fits on the screen. Also know as running out of bounds. The start position for this test is (100,75) meaning only 28 pixels are left for writing characters. The string size is 40 so it won't fit as whole. The cursor will try to write as many characters as possible which will result in only writing `Tes` after writing the `s` the cursor is at position 124 of 128 so there is no more room for writing another character and the function stop writing. The test checks if the cursor is at position 124 and not overflowed to 132 for example.

<details><summary>Code</summary>

``` C++
SECTION("Out of bounds") {
	constexpr  uint8_t start_x =  100;
	constexpr  uint8_t start_y =  75;
	// Send the cursor to 100,75

	auto frame_pos = mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),start_x, start_y});
	
	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_pos);

	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();

	// Sanity check
	auto cursor_pre = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(cursor_pre.cursor_x  == start_x);
	REQUIRE(cursor_pre.cursor_y  == start_y);
	
	auto frame_char = mock_bus.create_frame<

	r2d2::frame_type::DISPLAY_8X8_CHARACTER_VIA_CURSOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),
	{'T', 'e', 's', 't', '!'}});
 
	mock_bus.accept_frame(frame_char);
	module.process();

	auto cursor_post = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

  	REQUIRE(cursor_post.cursor_x  ==  // should result in 124
	(start_x + ((r2d2::display::st7735_128x160_s::width - start_x) /  8) *  8));

	REQUIRE(cursor_post.cursor_y  == start_y);
}

```
</details>



### Changing the cursor color:
Each cursor has the possibility of changing its color, each following object drawn with this cursor has this color. The color is set using the red,green and blue values given for each test. After setting the color using the `CURSOR_COLOR` frame, the color are checked by getting the cursor and the color values for each channel(r,g,b)
This is a four part test, each test sets the cursor to another color starting with only single changes to only one color and after that a test setting it to white which requires a change to all the color parameters.
all tests use the same dummy display which is constructed in the code block below.

<details><summary> Code</summary>

``` C++
/*
* The cursor also stores color, and thus has to be be able to be changed.
* The test will take a color, change it to red, green, blue and white.
*/  
TEST_CASE("Change cursor color", "[cursor, internal_communication]") {
	// The bus itself doesn't take any constructor arguments
	r2d2::mock_comm_c mock_bus;
 
	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
 
	r2d2::display::module_c module(mock_bus, test_display);
```

</details>

#### setting color to red:
This part of the test sets the color of the cursor to red this will result in the following values (255,0,0).

<details><summary>Code</summary>

``` C++
SECTION("To red") {
	uint8_t red =  255;
	uint8_t green =  0;
	uint8_t blue =  0;
	// Change the color to red
	auto frame_color =
	mock_bus.create_frame<r2d2::frame_type::CURSOR_COLOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),red, green, blue});

	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_color);
	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();

	// Sanity check
	auto cursor = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	auto cursor_color = cursor.cursor_color;

	REQUIRE(cursor_color.red  == red);
	REQUIRE(cursor_color.green  == green);
	REQUIRE(cursor_color.blue  == blue);
}
```
</details>

#### setting color to green:
This part of the test sets the color of the cursor to green this will result in the following values (0,255,0).

<details><summary>Code</summary>

``` C++
SECTION("To green") {
	uint8_t red =  0;
	uint8_t green =  255;
	uint8_t blue =  0;
	// Change the color to green

	auto frame_color =
	mock_bus.create_frame<r2d2::frame_type::CURSOR_COLOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), red, green, blue});

	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_color);
	
	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();

	// Sanity check
	auto cursor = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));  

	auto cursor_color = cursor.cursor_color;

	REQUIRE(cursor_color.red  == red);
	REQUIRE(cursor_color.green  == green);
	REQUIRE(cursor_color.blue  == blue);
}

```

</details>

#### setting color to blue:
This part of the test sets the color of the cursor to blue this will result in the following values (0,0,255).

<details><summary> Code</summary>

```C++
SECTION("To blue") {
	uint8_t red =  0;
	uint8_t green =  0;
	uint8_t blue =  255;

	// Change the color to blue
	auto frame_color =
	mock_bus.create_frame<r2d2::frame_type::CURSOR_COLOR>({static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),red, green, blue});

  	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_color);.
	
  	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();

	// Sanity check
	auto cursor = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

  	auto cursor_color = cursor.cursor_color;
	REQUIRE(cursor_color.red  == red);
	REQUIRE(cursor_color.green  == green);
	REQUIRE(cursor_color.blue  == blue);
}
```
</details>


#### setting color to white:
This part of the test sets the color of the cursor to white this will result in the following values (255,255,255). 

<details><summary>Code</summary>

``` C++
SECTION("To white") {
	uint8_t red =  255;
	uint8_t green =  255;
	uint8_t blue =  255;
	// Change the color to white

	auto frame_color =
	mock_bus.create_frame<r2d2::frame_type::CURSOR_COLOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),red, green, blue});
	
	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_color);

	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();
	
	// Sanity check
	auto cursor = test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	auto cursor_color = cursor.cursor_color;

	REQUIRE(cursor_color.red  == red);
	REQUIRE(cursor_color.green  == green);
	REQUIRE(cursor_color.blue  == blue);
}

```
</details>

## Hardware tests:

#### Connection diagram
The hardware is connected as shown above in chapter harware. 
The wiring diagram for the **SSD1306 display** can be found [here.](https://github.com/R2D2-2019/R2D2-2019/wiki/Display#ssd1306-oled)
The wiring diagram for the **ST7735 display** can be found [here.](https://github.com/R2D2-2019/R2D2-2019/wiki/Display#st7735)
#### Link to a specific commit on which the test was run
The test code can be found in the [display module](https://github.com/R2D2-2019/display) on the [R2D2 github](https://github.com/R2D2-2019). 
#### General instructions on how to perform the test.
The test can be performed by everyone with in possession of the above mentioned screens. The hardware has to be connected like in the diagram in the chapter hardware. The hardware can be perfomed by flashing a arduino due with the code in the folder hardware_test_[type of screen] and running the main file of the folder. 

#### Expected outcome

##### ST7735 
After flashing the arduino the screen will perfome a test sequence which loops througt test sequences. 

 1. At first the screen is filled with ascii characters and loops throught the characters. Starting with a '!' (ascii 33) and ending with '~' (ascii 126). The characters will be white. 
 2. The screen wil draw a line which gets bigger and grows till the end of the screen. First horizontal, then vertical. The lines will be white.
 3. A color test will be perfomed the whole screen will be red, green, blue and then white. 

With this test code we can determine if the screen shows characters, lines and colors correctly. 
In the video below the test code is perfomed correctly. 

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/8tMBXQv6_VE/0.jpg)](http://www.youtube.com/watch?v=8tMBXQv6_VE)

 

## Notes
- When drawing multiple characters, the cursor automatically moves 8 pixels per character written in the x-axis.
- Before a cursor is about to go beyond the width of the screen, it will stop drawing characters. This means that it currently does not continue on the next line.

## Development Log
- ### Sprint 15
    - Worked on demo using color screen st7735
    - Created hardware tests for st7735
- ### Sprint 14
    - Updated some small wiki problems
    - further work on viewing angle/light intensity research
- ### Sprint 13
    - Added software test for cursor out of bounds check
    - Added descriptions for software tests to wiki
    - Started work on research regarding text color and viewing angle/light intensity
- ### Sprint 12
    - Merged all earlier code into master
    - changed some code based on PR feedback
    - Updated class diagram based on the PR feedback
    - [link to pr](https://github.com/R2D2-2019/display/pull/36)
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
