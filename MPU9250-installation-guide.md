# Installation
## Test main

    
    auto bus = r2d2::i2c::i2c_bus_c(r2d2::i2c::i2c_bus_c::interface::interface_1, 400000);

    r2d2::gyroscope::mpu9250_c gyro(bus);

    for (;;) {

        r2d2::gyroscope::gyro_data_s gyro_data = gyro.get_gyro_xyz();
        hwlib::cout << "gx: "<< gyro_data.x << "\n" << "gy: "<< gyro_data.y << "\n"<< "gz: "<< gyro_data.z<< "\n\n";

        r2d2::gyroscope::accel_data_s accel_data = gyro.get_accel_xyz();
        hwlib::cout << "ax: "<< accel_data.x << "\n" << "ay: "<< accel_data.y << "\n"<< "az: "<< accel_data.z<< "\n\n";
        hwlib::wait_ms(1000);
    }

## Aansluitschema
![Aansluitschema mpu9250](http://i66.tinypic.com/14lst1v.png)

## Usefull documents
[MPU9250 implementatie van kdhansen](https://github.com/kdhansen/MPU9250)

[MPU-9250 Product Specification Revision 1.1](https://www.invensense.com/wp-content/uploads/2015/02/PS-MPU-9250A-01-v1.1.pdf)

[MPU-9250 Register Map and Descriptions Revision 1.4](https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU-9250-Register-Map.pdf)