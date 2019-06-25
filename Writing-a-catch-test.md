
# Writing a Catch test

Every module contains a `test` folder alongside the `code` folder. 
This folder contains only a main.cpp and a Makefile. This Makefile knows where to find the code you have written in the `code/scr` and `code/headers` folders. Also this will run native since catch cant run on a arduino. 
As specified earlier only hardware independent functions etc. can be tested via this method.  
**Note:** Before building or running the tests a `bmptk-make clean` needs to be performed.

# Example testing with hwlib::pin_adc_test:
adc test pins can be set to a maximum of 4096 since the due has a 12bit adc.
example code: 
``` c++
TEST_CASE("adc_pin"){
    auto test_adc = hwlib::pin_adc_test();
    test_adc.set_pin_value(1000);
    REQUIRE(test_adc.read()==1000);
} 
```
# Example testing with hwlib::pin
below are 2 classes one for a button and one for a led, both of which require hwlib::pin variants first we will display the class code after that the main.cpp used for testing.

**led.hpp**
``` c++
#pragma once
#include <hwlib.hpp>

namespace R2D2::LED{
	class led_c {
		private:
			hwlib::pin_out & led_pin;
		public:
			led_c(hwlib::pin_out & led_pin);
			void set_led_state(bool on_off);
	};
}
```
**led.cpp**
``` c++
#include <hwlib.hpp>
#include <led.hpp>
namespace R2D2::LED{
	
	led_c::led_c(hwlib::pin_out & led_pin):
		led_pin(led_pin)
		{}
	
	void led_c::set_led_state(bool on_off){
		led_pin.write(on_off);
	}
}
```

**button.hpp**
```C++
#pragma once
#include <hwlib.hpp>

namespace R2D2::button{
	class button_c {
		private:
			hwlib::pin_in & button_pin;
		public:
			button_c(hwlib::pin_in & button_pin);
			bool is_pressed();
	};
}
```
**button.cpp**
``` C++
#include <hwlib.hpp>
#include <button.hpp>
namespace R2D2::button{
	
	button_c::button_c(hwlib::pin_in & button_pin):
		button_pin(button_pin)
		{}
	
	bool button_c::is_pressed(){
		return button_pin.read();
	}
}
```
**main.cpp used to test**
``` C++
#include <ostream>

#define CATCH_CONFIG_MAIN
#include <catch.hpp>

#include <led.hpp>
#include <button.hpp>
#include <hwlib.hpp>

TEST_CASE("led on","[led]"){
	hwlib::pin_out_test test_led;
	auto test_led_class = R2D2::LED::led_c(test_led);
	test_led_class.set_led_state(1);
	REQUIRE(test_led.get_value() == 1);
}

TEST_CASE("led off", "[led]"){
	hwlib::pin_out_test test_led;
	auto test_led_class = R2D2::LED::led_c(test_led);
	test_led_class.set_led_state(0);
	REQUIRE(test_led.get_value() == 0);
}

TEST_CASE("button_pressed", "[button]"){
	hwlib::pin_in_test test_button;
	auto test_button_class = R2D2::button::button_c(test_button);
	test_button.set_value(1);
	REQUIRE(test_button_class.is_pressed() == 1);
}

TEST_CASE("button_not_pressed", "[button]"){
	hwlib::pin_in_test test_button;
	auto test_button_class = R2D2::button::button_c(test_button);
	test_button.set_value(0);
	REQUIRE(test_button_class.is_pressed() == 0);
}
```
# Example native functions:
 Below an example of testcases for a vector class that can store a x and y coordinate and perform calculations with it. 
 **main.cpp**
 ```cpp
 #include "ostream"
#include <vector.hpp>

#define CATCH_CONFIG_MAIN
#include "catch.hpp"

TEST_CASE("Equality, equal") {
  vector v(3, 4);
  REQUIRE(v == vector(3, 4));
}

TEST_CASE("Equality, unequal") {
  vector v(4, 4);
  REQUIRE(!(v == vector(3, 4)));
}

TEST_CASE("Constructor, zero_parameters") {
  vector v;
  std::stringstream s;
  s << v;
  REQUIRE(s.str() == "[0/0]");
}

TEST_CASE("Constructor, two_parameters") {
  vector v(3, 4);
  std::stringstream s;
  s << v;
  REQUIRE(s.str() == "[3/4]");
}

TEST_CASE("Add two vectors") {
  vector v(4, 4);
  vector x = v + vector(5, 4);
  REQUIRE(x == vector(9, 8));
}

TEST_CASE("Add one vectors") {
  vector v(4, 4);
  REQUIRE(v == +v);
}

TEST_CASE("Add vector into vector") {
  vector v(4, 4);
  vector x(5, 8);
  REQUIRE(vector(9, 12) == (v += x));
}

TEST_CASE("Multiply vector by int") {
  vector v(4, 3);
  vector x = v * 3;
  REQUIRE(x == vector(12, 9));
}

TEST_CASE("Multiply int by vector") {
  vector v(4, 3);
  vector x = 3 * v;
  REQUIRE(x == vector(12, 9));
}

TEST_CASE("Multiply int into vector") {
  vector v(4, 11);
  REQUIRE(vector(12, 33) == (v * 3));
}
```

**Note:** each TEST_CASE has a name in the brackets, make sure this name is representative of the test, in case it failed you can easily track down which test failed.


> Written with [StackEdit](https://stackedit.io/).