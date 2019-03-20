# FAQ
This page will contain all the frequently asked questions we encounter during the project. 
Most of them will be contained in category's

## Building and testing
**Compiler error after changing form native to arduino or backwards**<br>
After .o files are generated compiling voor arduino or for native they don't work with the other one, it is good practice to run a `bmptk-make clean` before building for a other target.

**UPDATING build repo**<br>
It is recommended to update your build repo everyday:
Do this by running `git pull` and `git submodule update --recursive` if it is the first time you update and don't have the submodules yet you might need to rung `git submodule update --init --recursive`


## HWLIB
**Error compiling using `pin_out.set()`, `pin_in.get()`**

In this version of HWLIB `pin_out.set()` is changed to `pin_out.write()` and `pin_in.get()` is changed to `pin_in.read()`.


**hwlib::spi_bus doesn't have a function `write_and_read`**

In this version of HWLIB, you must first create a transaction:
```cpp
auto transaction = bus.transaction(cs); // cs is the clock select pin
transaction.write_and_read(...)
```