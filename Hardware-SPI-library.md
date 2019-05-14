## This library is included in the R2D2 hwlib library and only works on the sam3x8e.

### Including the library.

When including the library you need to include hwlib

```cpp
#include <hwlib>

```

And have the arduino due selected as target in a Makefile.

```
TARGET = arduino_due

```

### Instantiate the library.

Instantiate the library like so:

```cpp

// set pin d10  as chip select
auto cs_pin_id = 0;

// use spi mode 0
auto spi_mode = hwlib::target::hwspi::SPI_MODE::SPI_MODE0;

// set the clock divider to 21 for a 4 Mhz spi bus 
// (84 Mhz / clock_divider == spi bus speed)
auto clock_divider = 21;

auto spi_bus = hwlib::target::hwspi(cs_pin_id, spi_mode, clock_divider);

```

If you want to have a different chip select pin you can use 0...3 in the field. Chip select id 2 and 3 are not connected to a hardware pin so you can use them in combination with a software pin in the transaction. Id 0 is connected to d10 and id 1 is connected to d4. 

The hardware spi MOSI, MISO and SCK are on the SPI header in the middle of the arduino due

![due pinmap](http://www.robgray.com/temp/Due-pinout-WEB.png)

### Using the library.

Once you have a instantiation you can use the hardware spi bus like the bitbanged implementation.

for writing:

```cpp

auto dummy = hwlib::pin_out_dummy;

auto size = 10;
uint8_t data[10] = {};

for (;;) {
    auto transaction = spi_bus.transaction(dummy);
    
    transaction.write(size, data);

    hwlib::wait_ms(100);
}

```

for reading:

```cpp

auto dummy = hwlib::pin_out_dummy;

auto size = 10;
uint8_t data[10] = {};

for (;;) {
    auto transaction = spi_bus.transaction(dummy);
    
    transaction.read(size, data);

    hwlib::wait_ms(100);
}

```

for reading and writing:

```cpp

auto dummy = hwlib::pin_out_dummy;

auto size = 10;
uint8_t data_out[10] = {};
uint8_t data_in[10] = {};

for (;;) {
    auto transaction = spi_bus.transaction(dummy);
    
    transaction.write_and_read(size, data_out, data_in);

    hwlib::wait_ms(100);
}

```