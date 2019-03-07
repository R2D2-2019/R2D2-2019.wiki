# Visual studio code (vs code)

## Installation:
Go to the Microsoft vs code [download page](https://code.visualstudio.com/download) select the for your machine appropriate package to install and install with the default settings.
**Note:** check if the add to PATH option is checked this will enable you to run vs code from a terminal. (available after restart) 

To use Clang-format you need to install Clang-format on linux this can be done by your package manager.  On windows you can either run the "LLVM-7.0.1-win64.exe"  in the install folder of the build repo.  Or by visiting the [Download page](http://releases.llvm.org/download.html) and installing it via here.



## Extensions:
In this project it is best to use a few extensions you can install these via VS code for installation help with extensions visit [this page](https://code.visualstudio.com/docs/editor/extension-gallery). 

Install the following Extensions:

- C/C++  (from Microsoft)
- Clang-format 
	

## Working/opening a project:

 1. Open cmd  use `cd` to go to the following directory  "< path-to-your-repo >/R2D2-build/modules/< module-name >"
 2. type in `code .`, VS code will open with the directory in the work space on the left all the modules you cloned will be visible.
 3. While working on a module you can use the following shortcut:
    - **CTRL+SHIFT+B**: building your project

## Formatting your code:

Clang-format will help you to format your code in the same style as the [style  guide](https://github.com/R2D2-2019/R2D2-2019/wiki/Style-Guide). 
This extension can be used by pressing "ALT-SHIFT-F" or alternatively by right clicking in your editor and click "Format document" 

> Written with [StackEdit](https://stackedit.io/).