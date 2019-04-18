# Installation
In order to use the uArm Swift Pro we connect it through hardware UART with the Arduino Due. Shown in the image is how to connect the wires. The RX1 from the Due is connected with the TX from the Arm, and the Due TX1 with the arm RX. 

**Important note: the 30-pin port needs an adapter as seen in the image. Without it you'll need a new Due.**
 ![](https://i.imgur.com/CNz3aS3.png)

# Programming the uArm
As seen in the previous chapter, the uArm works with UART. So first, create an UART bus connection. Then pass the bus into the uArm constructor. It is always necessairy to call the `.init()` function in order to move the uArm. For an example, see the code below.
```cpp
#include <uarm_swift_pro.hpp>
#include <hwlib.hpp>
#include <hardware_usart.hpp>

int main() {
    WDIT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1'000);
    r2d2::uart_ports_c uart_port = r2d2::uart_ports_c::uart1;
    r2d2::hardware_usart_c usart_bus(9'600, uart_port_one);
    r2d2::robot_arm::uarm_swift_pro_c uarm(usart_bus);
    
    // driver code
    uarm.init();
    uarm.move_head_to_coordinate(r2d2::robot_arm::vector3i(100, 100, 100)); 
    // You can add an extra parameter after the vector for speed if you'd like
    // i.e. uarm.move_head_to_coordinate(r2d2::robot_arm::vector3i(100, 100, 100), 500);
    return 0;
}
```