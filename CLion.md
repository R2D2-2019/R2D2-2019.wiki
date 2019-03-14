# CLion guide

## Enabling autocomplete
Under your module folder, create a `CMakeLists.txt`. Open it and CLion will ask you if you want to load the project. Agree to loading the project. Add the following to the file:
```
cmake_minimum_required(VERSION 3.2)
project(R2D2)

set(CMAKE_CXX_STANDARD 17)
add_executable(R2D2 ./code/main.cpp)
add_executable(R2D2-Test ./test/main.cpp)
add_definitions(-D__SAM3X8E__)
include_directories(./code/headers
        ../../libraries/hwlib/library
        ../../programs/bmptk/targets/cortex/atmel
)

target_include_directories(R2D2-Test PUBLIC ../../libraries/Catch2/single_include/catch2)
```
Reload the cmake definitions (Right mouse click on CMakeLists.txt and press "Reload CMake Project").

**Please make sure `CMakeLists.txt` is added to the module `.gitignore` file.**

## Using clang format
- First you need to install the File Watchers plugin.

- From there you need to go to File->Settings->Tools->File Watchers and create a custom template: 
![](https://i.stack.imgur.com/KnkaS.png)

- I use the following settings to execute clang-format when one of the currently open files is saved. You can tweak these settings to match your needs: 
![](https://i.stack.imgur.com/JlniY.png)

- For example, if you wish to execute clang-format automatically whenever the file changes (without needing to save) you can enable Advanced Options->Auto-save edited files to trigger the watcher.

