## Description module
-----

This module create a map using incoming data. This map is stored and is easily readable by humans. 2D mapping visualisation handles the visual representation of this map.

## User story
-----

As a user, I want to be aware of my surroundings so I know where to go.

## Responsible Persons

> Youri M,
Jalu,
Mark,
Olivier,
Gregory,
Bart,
Huib Aldewereld (Provided vital input for the document)

## Input
-----

* Distance data
* Direction
* https://trello.com/c/xBOSmvo6/6-what-input-do-we-support4

## Output
-----

* Mapped representation of a space
* https://trello.com/c/TDM8BsuF/4-what-is-the-best-output6

## Why is this module relevant?
-----

This module is relevant for robots that need to find there way through areas.

## Research
-----

* What form of output will this module have? Which dimensions will it use?
   https://trello.com/c/TDM8BsuF/4-what-is-the-best-output6
* Which module is responsible for keeping record of the current location of the robot on the map?
   https://trello.com/c/NvbBwCeV/8-which-module-is-responsible-for-keeping-record-of-the-current-location-of-the-robot-on-the-map
* Will we use real-time communication with navigation or will we generate one set route?
   https://trello.com/c/Y6V88TmR/9-will-we-use-real-time-communication-with-navigation-or-will-we-generate-one-set-route
* What input do we support?
https://trello.com/c/xBOSmvo6/6-what-input-do-we-support4
* How do we save the map inside this module?
https://trello.com/c/QS8GwU79/3-how-do-we-save-the-map-inside-this-module7
* Writing the library ourselves?
https://docs.google.com/document/d/11-C_Oo0dINKAQr-dFJl7cYksmcmM-oQtC15KxfClw_Q/edit?usp=sharing

## Writing the library ourselves?
Original .doc file: 
https://docs.google.com/document/d/11-C_Oo0dINKAQr-dFJl7cYksmcmM-oQtC15KxfClw_Q/edit?usp=sharing

If we write the library ourselves we can make it precisely as we want. We will have complete control of the development and the updates. There won’t be any unforeseen patches that may break anything. 

However, if we make the library ourselves it will cost a lot of development time and the library will probably have a lot of first use issues that we may only find by using it. However we can’t always afford any mistakes while it is in use.

If we use another library that has a good reputation and exists for some time now, the change of it still having a lot of bugs is small. But if we where to find any bugs in that library we would have to wait until the developer of that library fixes it, if this is our own library we can just fix it as fast as we need it to be fixed.

A lot of these issues can be fixed by making our own library from an existing library. We choose a good open course library and modify it to our needs and no longer update it from the original source. This may bring along some legal matters that have to be looked at depending on the license of the library we would use for this.

### conclusion
It depends on the library options. If we can find a library that meets our requirements and has a license that we can work with, using an external library would be the way to go. 

But if that is not the case it would be better to make our own.

## Definition of Ready
-----

* Input data is known.
* Output data is known.

## Definition of Done
-----

* Accurate representation of a area
* Storing map data
* Operable map for robots

## Attachments

## Sources

OpenLogic Boulder, CO. (2013, December 10). What's keeping you from using open source software? Retrieved March 21, 2019, from https://opensource.com/business/13/12/using-open-source-software

Frequently Answered Questions | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/faq 
Licenses & Standards | Open Source Initiative. (n.d.). Retrieved March 21, 2019, from https://opensource.org/licenses 