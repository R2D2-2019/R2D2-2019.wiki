# Installation
In order to use the uArm Swift Pro we connect it through hardware UART with the Arduino Due. Shown in the image is how to connect the wires. The RX1 from the Due is connected with the TX from the Arm, and the Due TX1 with the arm RX.
For both the Arduino due and the arm to know what low is a common ground connection is necessary, this is a vital part of the communication without this the USART won't work.

To instantly use the 2nd UART port on the uArm swift pro and not have to change the UART port via USB every time u restart the uArm. The arduino in the uArm needs to be flashed. Instructions on how to do this u can find [here](http://download.ufactory.cc/docs/en/uArm-Swift-Pro-Develper-Guide-171013.pdf) on page 18.

**Important note: the 30-pin port needs an adapter as seen in the image. Without it you'll need a new Due.**
 ![](https://drive.google.com/uc?export=view&id=1b3N53OK0FnvB_xpznIpfuQtl4VsEKtrU)


# Programming the uArm
As seen in the previous chapter, the uArm works with UART. So first, create a UART bus connection. Then pass the bus into the uArm constructor. It is always necessary to call the `.init()` function in order to move the uArm. For an example, see the code below.
```cpp
#include <uarm_swift_pro.hpp>
#include <hwlib.hpp>
#include <hardware_usart.hpp>

int main() {
    WDIT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1'000);
    r2d2::uart_ports_c uart_port = r2d2::uart_ports_c::uart1;
    r2d2::hardware_usart_c usart_bus(112500, uart_port);
    r2d2::robot_arm::uarm_swift_pro_c uarm(usart_bus);
    
    // driver code
    uarm.init();
    uarm.move_head_to_coordinate(r2d2::robot_arm::vector3i(100, 100, 100)); 
    // You can add an extra parameter after the vector for speed if you'd like
    // i.e. uarm.move_head_to_coordinate(r2d2::robot_arm::vector3i(100, 100, 100), 500);
    return 0;
}
```