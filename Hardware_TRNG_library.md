## Hardware TRNG library

### Why do I need this library?

Why do I need to use this library and not std::rand or another pseudo-random library? First as the name implies this is a "True Random Number Generator" so that means it uses some "physical phenomenon" to generate a random number instead of some "computational algorithms". And as this is a "Hardware True Random Number Generator" there is no need for a "seed/key" and will reliably generate a new random number every 84 clock cycles.

### Including the library

Currently this only works on the sam3x8e

When including the library you need to include the trng library

```cpp
#include <trng.hpp>

```

And you need to add this to the makefile. Where PATH the location to the library is.

```
trng = PATH
include $(trng)/Makefile.inc

```

## Using the library

The trng needs to be started to do this we can call the trng_c::init function. This is done in the internal_communication library as well so if you use that library there is no need to call the trng_c::init function

```cpp
// init the trng
r2d2::trng_c::init();

```

This will start the generation of new random numbers. To get a random number you can call the trng_c::get function.

```cpp
// get a random number
uint32_t random_number = r2d2::trng_c::get();

```

If you want to be sure that the random number is not the same as the previous requested number you can wait until a new value is generated using.

```
// wait until we have a new random number
while(!r2d2::trng_c::value_available()){}

```

This value is cleared when it is read. So you need to add this before all the trng_c::get calls. 

## Class diagram

![Class diagram](https://i.imgur.com/qQVCP14.png)

We have chosen for this structure so that no object needs to be created to get a random number.

## Tests

To make sure that the same random number is not generated after a startup, a test has been made.

For this test of the "true random number generator" the "main.cpp" was used. 

The current main.cpp prints a random number. For this test we can use the reset button to retrieve a value again. 

After you have pressed the reset buttons a few times you should get something like this:

![trng](https://i.imgur.com/HowFxvb.png)

There should be a 1 in 4'294'967'295 chance that the same number will be generated (1 in 2^32 as the trng returns a 32 bit value).