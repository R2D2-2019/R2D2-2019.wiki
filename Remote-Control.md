# Description module
A module that sends what type of button is pressed from the controller or keyboard. It then convert it to the agreed format to the central module

---

## User stories
As a operator I want to control the robot on the computer and on a controller.

As a operator I want to control different robots with the same controller.

As a operator I want no noise in sending data to the robot.

As a operator I want an easy to use controls for the robot.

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
### How does a potentiometer work?

### How does the buttons work?

---
## Sources
