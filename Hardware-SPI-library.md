## This library is included in the R2D2 hwlib library and only works on the sam3x8e.

### Including the library.

When including the library you need to include hwlib

```
#include <hwlib>

```

And have the arduino due selected as target in a Makefile.

```
TARGET = arduino_due

```

### Using the library.

Instantiate the library like so:

```cpp

// set pin d10  as chip select
auto cs_pin_id = 0;

// use spi mode 0
auto spi_mode = hwlib::target::hwspi::SPI_MODE::SPI_MODE0;

// set the clock divider to 21 for a 4Mhz spi bus 
// (84Mhz / clock_divider == spi bus speed)
auto clock_divider = 21;

auto spi_bus = hwlib::target::hwspi(cs_pin_id, spi_mode, clock_divider);
```

