# Installation
The MLX90640 works with I²C. See the image below for installation.
![MLX90640 installation](https://i.imgur.com/VqrdbCh.jpg)

The `int` pin does not have to be connected.

# Code example
In order to print the temperatures of the camera, import the code below.

```cpp
#include <mlx90640.hpp>

int main() {
    using namespace r2d2::thermal_camera;
    using namespace r2d2::i2c;

    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    i2c_bus_c bus(i2c_bus_c::interface::interface_1, 400'000); // Max clock speed is 400kHz for EEPROM readout

    float emissivity = 1.f;
    int reresh_rate = 2;
    mlx90640_c thermal_cam(bus, emissivity, refresh_rate);

    while (true) {
        thermal_cam.set_frame();
        for (const auto &row : *thermal_cam.get_frame_ptr()) {
            for (const auto pixel : row) {
                hwlib::cout << hwlib::setw(5) << static_cast<int>(pixel) << ' ';
            }
            hwlib::cout << hwlib::endl;
        }
        hwlib::cout << hwlib::endl << hwlib::endl << hwlib::endl;
    }
}
```