# Installation guide MLX90615

### Installation

In order to install the MLX90615, make sure to connect it to the following pins via the i²C library of `R2D2-build\libraries\I2C-library`. The sensor has to be connected with a voltage supply of 3.3V.
![](https://i.imgur.com/l75svha.png)

### Driver code

```cpp
#include <comm.hpp>
#include <temperature_module.hpp>

int main() {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    r2d2::comm_c comm;
    r2d2::i2c::i2c_bus_c i2c_bus(r2d2::i2c::i2c_bus_c::interface::interface_1,
                                 50'000);
    r2d2::temperature_sensor::mlx90615 mlx90615(i2c_bus);
    r2d2::temperature_sensor::module_c module(comm, mlx90615);
    
    while (true) {
        // To send the relevant modules
        module.process();
        // In order to get the data
        int ambient_temp = static_cast<int>(mlx90615.get_ambient_temperature());
        int object_temp = static_cast<int>(mlx90615.get_object_temperature());
    }
}
```