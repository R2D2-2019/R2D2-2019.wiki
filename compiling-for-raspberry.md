
# Compiling for raspberry

There are multiple solutions for compiling your programs to work on the raspberry pi. The first method is to compile it directly on your raspberry although this works fine most of the time it is quite slow and annoying. The other option is to compile on your windows/Linux pc and move the executable to your raspberry. This way compiling is much faster. 


## Windows:

For windows there is a compiler in the install folder follow steps below to use it:

1. Download the following [file](http://www.itzandroidtab.nl/gcc_rpi3.zip)
2. Unpack the contents of gcc_rpi3.zip\HOST-x86_64-w64-mingw32\armv8-rpi3-linux-gnueabihf  to the following location < path-to-your-repo >/R2D2-build/programs/rpi_gcc **(if this folder does not exist make it beforehand)**
3. This should be everything you can test this by compiling the template-pi/code folder.

## Linux:
For Linux the installation is very straight forward follow the steps below:

 - `Wget  'https://sourceforge.net/projects/raspberry-pi-cross-compilers/files/Raspberry%20Pi%20GCC%20Cross-Compilers/GCC%208.3.0/Raspberry%20Pi%202%2C%203/cross-gcc-8.3.0-pi_2-3.tar.gz/download`
 - `tar xf download`
 - `sudo mv cross-pi-gcc-8.3.0-1 `
 - add this compiler to your path:
  ```
   echo 'export PATH=/opt/cross-pi-gcc-8.3.0-1/bin:$PATH' >> .profile  
   echo 'export LD_LIBRARY_PATH=/opt/cross-pi-gcc-8.3.0-1/lib:$LD_LIBRARY_PATH' >> .profile
   source .profile
```
- after this you should be able to run the following command `arm-linux-gnueabihf-g++ --version`


## Building your project for raspberry:
On Linux systems you can just type `make build` in the < your-module-name >/code folder.

On windows you need to type `bmptk-make` just as with other projects

## Running your project on the raspberry:
After building there will be a main.out file in the code folder this can be copied to the raspberry via usb or ssh. On the raspberry place the file somewhere you want to run it and use the `chmod +x` command to make it executable. After this you can run your program on your raspberry.