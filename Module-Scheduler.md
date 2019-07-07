# **Module Scheduler** 
A module that handles the processes of multiple modules on a arduino.

|Index| Subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface](#2-Interface)  |
| 3 |[Research](#3-Research)  |
| 4 |[UML Diagrams](#4-UML-Diagrams)  |
| 5 |[Unit tests](#5-Unit-Test) |
| 6 |[Development log](#6-Development-Log) |

## 1. Description
The robot consists of many, often small modules. Requiring each module to have their own Arduino Due is quite wasteful of space, electricity and processing power. When it comes to processing power, many modules would nicely fit on a single Due without any issue. The module scheduler allows for that. This module has two main tasks:
 - Provide an RTOS environment that integrates with the generic module interface to facilitate modules.
 - Examine all Arduino modules and make a schematic of what modules can go together on an Arduino, such that the least amount of Arduino's is used while providing enough processing power.


## 2. Interface 
The module facilitates; it doesn't directly have "input" or "output".

## 3. How to add a module to the Module Scheduler

### 3.1. adding the module to the build-environment

In order to add a module to the scheduler, we first need to make sure we can access the code of the module from the scheduler:
First clone the module into the modules folder, then add the following code to the Makefile and change the name of the module:
```
#add moving-platform
MOVING	:= ../../moving_platform/code
SEARCH  += $(MOVING)/headers $(MOVING)/src
SOURCES += $(wildcard $(MOVING)/src/*.cpp)
HEADERS += $(wildcard $(MOVING)/headers/*.hpp)
```

Now we have to tell travis we need this module, open the `.travis.yml` in the root folder of the scheduler, find the following line of code and add the name of the module to it, this must be **exactly** the same as the latest part of the github link:
```declare -a needed_modules=("test_module" "moving_platform");```

Now that’s is all fixed, we can start writing the actual code

### 3.2. integrating a module into the scheduler

In order to add a module to the scheduler you first need to add a new class for this module.
In this example we will be adding the button module from the can-bus demo

1. Inside `code->headers` create a new header file, we will name it `button_module_task.hpp`
2. The bare-metal module class looks like this and will be the same for all future modules:

```c++
#pragma  once
#include <hwlib.hpp>
#include <module_task.hpp>
#include <rtos.hpp>

#include <hwlib.hpp>
#include <module_task.hpp>
#include <rtos.hpp>
namespace r2d2::module_scheduler {
    class button_task_c : public module_task_c<r2d2::button::module_c> {
    private:
        /**
         * Create a hwlib::target::pin_in, enable the pullup resistor and return the pin
         */
        static hwlib::target::pin_in & allocate_pin_with_pullup(alloc_c &alloc, hwlib::target::pins pin) {
            auto &pin_in = alloc.alloc_object<hwlib::target::pin_in>(pin);
            pin_in.pullup_enable();
            return pin_in;
        }

    public:
        // first initialize the input pin, then initialize the module-task with
        // this pin
        // the input pin must be initialized using the allocator, because the
        // pin must be initialized before the module-task
        button_task_c(alloc_c &alloc)
            : module_task_c(
                  allocate_pin_with_pullup(alloc, hwlib::target::pins::d53)) {
        }
    };
} // namespace r2d2::robos
```
**Note:** We added a static function to this class to create the input pin. This is needed because we need to enable the pullup resistor for this input pin. In most cases this function is not needed.

Now change the template-parameter of `module_task_c` to the module you want to add to the scheduler and change the parameters of the constructor of `module_task_c` to the parameters that are needed by the module.
The base_comm_c doesn't need to be created here, this is done automatically by the module-task.

Now you will need to start the task from the main:
First include the file you created, then add the following code in the main, but be sure to add it after:
```c++
// initialize the controller task, that checks for frames on the
// communication bus and set the flag for the modules that have to run
auto can_task = r2d2::module_scheduler::can_bus_pending_task_c<32>();
// this allocator is used to initialize hardware interfaces and I/O pins
// this is needed because the interfaces need to be initialized before the
// module-task
r2d2::module_scheduler::arena_alloc_c<1024> interface_allocator;
```
Add the following code:
```c++
// initialize the task for the button-module
r2d2::module_scheduler::button_task_c task(interface_allocator);
can_task.add_task(&task);
```
Change the type of the task to the class you created and change the name of the task.
Extra waitables can be added to the task by adding the following code:
```C++
task.create_waitable<rtos::clock>(100'000);
```
This created a clock that will release the task every 1/10 second.
Other waitables are also possible, just change the template parameter and the function parameters to match the constructor, the first argument of the waitable doesn't need to be supplied, this is automatically done.


## 4. UML Diagrams
This is the UML class diagram for the module scheduler:
[![Module-Scheduler-V5.png](https://i.postimg.cc/9QPYY9Qy/Module-Scheduler-V5.png)](https://postimg.cc/G42DcHYp)

This diagram represents the core of the scheduler. This is the part that does the stuff every module needs. 
Every module gets its own task, an instance of module-task. This class inherits from module-task-base, this is needed because the can-bus-pending-task has an array of all running module-tasks to check for pending frames on the can-bus and unlock the tasks that need to process frames. The module-task cannot be supplied to this array itself, because this class has some template-parameters that are different for every module. Because of this a superclass is made to access the communication-bus to check for frames and to access the waitables (flags, clocks, timers, etc) of a task to unlock it, this is the function of module-task-base. To easily add waitables to a task, a function is made that is supplied with the type of waitable to be created and the needed arguments and then creates the waitable using the alloc class and adds the pointer to this waitable to the array of waitables.

## 5. Unit Tests
Because this module uses rtos, it isn't possible to write unit tests. Because of this an example is made to test the functionality of the scheduler. For this example only an arduino and a button are needed.
If this example runs, the built-in led of the arduino should turn on when the button is pressed and turn off when the button is released.

The example can be found in the examples folder. It is very important the makefile is copied too, if the makefile isn't copied, the demo files from internal-communication cannot be found.
The example exists of 3 modules and 4 tasks:
- A task to monitor the communication bus and unlock the modules when there are frames available
- A task for the led-module of the internal-communication demo
- A task for the controller-module of the internal-communication demo
- A task for the button-module of the internal-communication demo

The task for the controller-module has an additional clock to request button frames every 100 milliseconds and the button-module uses I/O pin d53.

## 6. Development Log
### Sprint 15
- Created Pull request to master
- Added some extra documentation for the module-task, the can-bus-pending-task and the allocator

### Sprint 14
- Started on intergration of modules, mainly Moving-platform for now
- Fixed some allignment bugs in the allocator, causing the processor to stall

### Sprint 13
- Added a flag to the scheduler to make it possible to only call the process function when there are frames available on the can-bus
- Started with gathering information about the requirements for the modules, asked other teams to fill in the sheet

### Sprint 12
- Created Git repository
- Filled backlog with items
- Added RTOS ot the build-enviroment
- Created the base classes for the scheduler

### Sprint 11
Asked leads what was already done for this module. The leads also gave us suggestions how to make this module.

### Sprint 10
- Created this module, as requets of the PO. <br>
- Created wiki page, trello board and google drive folder.


