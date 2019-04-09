# Tests
It's evident that working on this large of a project every step of the way needs to be tested, we will specify 2 kinds of tests: *Software tests* and *Hardware tests*. On this page we will describe both of them.

## Software tests:
Software tests include testing of your classes and functions etc. behave the way you intended and don't show singes of unintended behavior. In this case we decided to use the "CATCH2" library, in theory all of us know this library from one of the first year courses. For more information about catch you can visit this [page](https://github.com/catchorg/Catch2/blob/master/docs/tutorial.md#top).

Catch being a native application only functions/classes with the possibility to have simulated in/output can be tested using this method. It is important to make classes and functions as hardware independent as possible. This way we will be able to test classes and functions running native. 

This results in tests that will mostly contain conversion/calculation functions etc. Classes or functions that depend heavily on hardware should be tested with a hardware test. 

**Note:** If you have a function that requires sensor data for example you can simulate this in catch by giving your own value. Also hwlib now offers hwlib::pin_in_test or hwlib::pin_out_test these can be used to test functions that expect pins. More information on the example page.

For examples and a more detailed explanation on the technical aspect of writing a test visit this [page](https://github.com/R2D2-2019/R2D2-2019/wiki/Writing-a-catch-test).

## Hardware tests:
The part of your module that needs to be tested with hardware, for example reading sensor input or check if a motor is turning after a certain command can't be simulated(at this point). In the case of necessary hardware tests it is important there is good documentation, on the basis of this documentation it should be possible to recreate the test.

The documentation of a hardware test should contain at least the following:

- Connection diagram 
- Link to a specific commit on which the test was run
- General instructions on how to perform the test.
- Expected outcome 

All hardware test documentation wil be available on the wiki of the module.

> Written with [StackEdit](https://stackedit.io/).