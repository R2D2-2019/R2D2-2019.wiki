# FAQ
This page will contain all the frequently asked questions we encounter during the project. 
Most of them will be contained in category's

## Building and testing
**Compiler error after changing form native to arduino or backwards**<br>
After .o files are generated compiling voor arduino or for native they don't work with the other one, it is good practice to run a `bmptk-make clean` before building for a other target.

**UPDATING build repo**<br>
It is recommended to update your build repo everyday:
Do this by running `git pull` and `git submodule update --recursive` if it is the first time you update and don't have the submodules yet you might need to rung `git submodule update --init --recursive` do this in the main directory of R2D2-build<br>
It is **important** to check if the makefile.(link,due,pi) or .travis.yml in the template folders has changed if so you should paste the new version from the template into your module.

**changing serial port for flashing**<br>
the default serial port on windows is *COM2* on linux this is */dev/ttyACM0* some arduino's have other serial ports or for some reason you used these ports for something else, you can change the serial port in the Makefile.due on the line that says `SERIAL_PORT ?= COM2` change the COM2 to your desired comport.
**NOTE** if you change the serial port do not push the Makefile.due

**Terminal error on linux after flashing**<br>
![](https://media.discordapp.net/attachments/547757276086403074/558253205667184671/unknown.png?width=720&height=246)
On some Linux platforms you might see this error this is easily solved by going to the following directory: <br>
R2D2-build/programs/bmptk/tools/ipc21isp_197 and running `nmake /f Makefile clean all` 
sometimes it is needed to chmod the lpc21isp_hr_linux.exe do this by running `sudo chmod 775 lpc21isp_hr_linux.exe.

> On some linux distros (Ubuntu for example) in stead of nmake, use: make clean all


## HWLIB
**Error compiling using `pin_out.set()`, `pin_in.get()`**

In this version of HWLIB `pin_out.set()` is changed to `pin_out.write()` and `pin_in.get()` is changed to `pin_in.read()`.


**hwlib::spi_bus doesn't have a function `write_and_read`**

In this version of HWLIB, you must first create a transaction:
```cpp
auto transaction = bus.transaction(cs); // cs is the clock select pin
transaction.write_and_read(...)
```