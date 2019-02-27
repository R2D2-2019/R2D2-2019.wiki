# CLion guide

## Using clang format
- First you need to install the File Watchers plugin.

- From there you need to go to File->Settings->Tools->File Watchers and create a custom template: 
![](https://i.stack.imgur.com/KnkaS.png)

- I use the following settings to execute clang-format when one of the currently open files is saved. You can tweak these settings to match your needs: 
![](https://i.stack.imgur.com/JlniY.png)

- For example, if you wish to execute clang-format automatically whenever the file changes (without needing to save) you can enable Advanced Options->Auto-save edited files to trigger the watcher.

