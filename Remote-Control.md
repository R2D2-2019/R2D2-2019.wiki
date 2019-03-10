# Description module
A module that sends what type of button is pressed from the controller or keyboard. It then convert it to the agreed format to the central module

---

## User stories
As an operator I want to control the robot on the computer and on a controller.

As an operator I want to control different robots with the same controller.

As an operator I want no noise in sending data to the robot.

As an operator I want an easy to use controls for the robot.

---

## Input


---
## Output
The controller sends which button is pressed. If the 2-axis controller is pressed it sends how far and in which direction the joystick is pushed through a potentiometer.
- Value of potentiometer in voltage
- Which button is pressed

---
# Why is this module relevant?
All robots need a type of controller to be given instructions. But we don't want to build a unique controller for every robot. So we are going to make a universal remote control so that it works on every robot.

---
## Research
### How does a controller work?
For a handheld game controller all buttons have a tiny curved disk that is very conductive. It pushes against a strip which than raises the level of conductivity of the strip. With this technology it has a small sense of pressure-sensitivity. The input of a 2-axis joystick is how much the potentiometer resistance is measured with a 5k ohm as center. 
###Why do we need to make a own controller?
The project owner told us to not make a controller, but to use an existing controller to connect with a
pc. More research and time are required for designing, creating and testing a custom-made
controller. With an existing controller you only need to research what the format of the output is and
decode the data on the pc. While you can make a controller with cheap components, you can buy
USB-controllers at web shops for a low prize.



---
## Sources
Lu, W. (2003). Evolution of Video Game Controllers. Consulted on 8 March 2019, from https://web.stanford.edu/group/htgg/cgi-bin/drupal/sites/default/files2/wlu_2003_1.pdf

Tyson, J. (2018, 28 June). How PlayStation 2 Works. Consulted on 4 March 2019, from https://electronics.howstuffworks.com/ps2.htm