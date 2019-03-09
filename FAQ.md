# FAQ
This page will contain all the frequently asked questions we encounter during the project. 
Most of them will be contained in category's

## Building and testing
**Compiler error after changing form native to arduino or backwards**<br>
After .o files are generated compiling voor arduino or for native they don't work with the other one, it is good practice to run a `bmptk-make clean` before building for a other target.

## HWLIB
**Error compiling using pin_out.set(), pin_in.get()**<br>
In this version of HWLIB pin_out.set() is changed to pin_out.write() and pin_in.get() is changed to pin_in.read().