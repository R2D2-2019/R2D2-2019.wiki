# Flame sensor

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |
| 7 |Sources |

## 1. Description

This page is for the flame sensor module. This module is part of [Hazard Detection](https://github.com/R2D2-2019/R2D2-2019/wiki/Hazard-Detection). The sensor should detect flames near the robot and be able to roughly tell where the flame is (in relation to the robot).

The flame sensor has two pins for each IR-led: one for digital output and one for analog output. (Arduino automotive, z.d.) We decided to use the digital pins at first, because it’s easy to check if the sensor works properly that way. In the future, the plan is to use the analog pins to get more precision. 

The digital pins just send a 1 or a 0 whether (respectively) an object is in front of the sensor or not. In the context of the flame sensor whether it detects a flame or not. In the schematic image is seen how to connect it to the Arduino Due. If you turn on the power of the Arduino/sensor you might notice that the leds will respond on sunlight, to adjust the sensitivity you can turn the potentiometer on the breakout board of the sensor. It might take a few turns before it responds correctly.

![Schematic Arduino Due & flame sensor with digital pins](https://i.imgur.com/zKIPKnq.png)

The analog pins are set up to the analog pins on the Arduino due. On the due the pins get a value between 0 and 4095. This value correspond to the intensitie of infrared light gathered by the infrared receivers. 

## 2. Interface description

#### Input

Flames/light.

#### Output

A boolean if there is a flame near and if so, where it is.

## 3. Research

Research on _"Which sensors can effectively detect nearby fire?"_ can be found [here](https://docs.google.com/document/d/1gJORhnu0tAPUwcMNJfwe31GzsHw075QeyMpjdMqVsk0/edit?usp=sharing). 


## 4. UML diagrams

# Class diagram:
![class diagram for flame sensor](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Flame%20sensor%20class%20diagram#R7Vxtc%2BI2EP41zCQf0vEbDnwM5JJ27nqTNmmv6RdG2AKrJ1vUFgHu13dlS35BIkCOl7R1JpNIa0nI%2Bzxa7a5lOu4wXt6naBb9zEJMO44VLjvubcdxbN%2F14J%2BQrArJtScF05SEslEleCTfsBRaUjonIc4aDTljlJNZUxiwJMEBb8hQmrJFs9mE0eanztAUa4LHAFFd%2BoWEPJJS27KqCz9iMo3kR%2Fe68sIYBV%2BnKZsn8vM6jjvJf4rLMVJjyfZZhEK2qIncDx13mDLGi1K8HGIqdKvUVvS723C1nHeKE75Lh%2Bte37ftbn9i%2Bbjfw70r2%2BoVY7wgOpfamFAU41GGk4ylctp8pVSVLUhMUQK1QcRjCkIbihOW8EfZSNQRJdMEygHMC6cgeMEpJ6DwG3mBsxlIg4jQ8BNasbmYfcZBm6o2iFhKvsGwSH0GXE655I7jN1o8ip4gtkCa4gzaPCiV2KXoE8q4bBMwStEsI%2BNywjFKpyQZMM5ZLBupO70jlA4ZBV0IBSh8YVQBOw5Va4VsMX5MAlmmaIzpoOSJGilhuQ4znrKvuDa8lf%2BUVxQdcyXXJiK7C73foZhQsfB%2Bx2mIEqTgKDRlO7Ju%2BgydPpJRAi68rIkkne4xizFPV9BEXnVtudTl0nf7kuqLaiF5iv5RbQ15ri8XsFy803LsisBQkBzemc99jc9XUKU4zDrdQbfTBQnc%2Bo2YzYKSsSi6N0CtKeZFeUaSEQoDjfmgEN5kfRM8BYmOkloNFE%2F4xrWQzVBAkumnvM2tV0l%2BlToTokVEOH4EuZjTAowxyBiMN6E59yIShjjJuckRRwW9BdAzRhKe67k7gF%2BAY2j9UChjCHW7qsOvaJ4CXxK4P0RyZmBYOwss1o%2BBM68Yle00krRx%2FN1Y4xyFNGofWiNNYQh5BPYjisSeopgzTzKADguB0E%2FLlBMypeucjimfs2Fvhp%2Fmn%2B%2FdO2d63%2B%2BHQXplG7lSsWSEwSNJW668A65c987MFcfMFdAjHYWYgy9LGOw2yRR02hLm%2FISxLe%2Bs%2B5Cv8UXDn5J153snT3EL%2BDFARnGF9pMgw%2B2VrTHC1RnhGpDOvd4HlhFBcJClRds1BpwJZHdHF7V3JKvgGq0CBLJoNRKRysUTVC86jo9isbKKv8KDvQStPf705wfQ3GVhLETzUWskTsyfE24rBiNxbTASg5ItyTib5bfuU14Ak0B5Ksr1wH4UXGyLf6w1BpJ0BCQcCQDU6ONUja1%2FvtWKlOiNmnY2aZoW%2F%2B%2Fq4JoAfxc3%2F15FbwTFbUF5f6B4LSjvD5Ruu1HsK1qP%2FQwpqFal36lSPVPTmo4Tat%2BU%2B7jUe5rVn8c8Lwyc4zbiOWXE4%2B%2BYFrFVwuKwIY%2F6qPWQx4K9SMUzCG4HTfHFZadNpJ2fMU7vhA90nn%2F5iMLrB7KKnh7tZzL6LbKwIU3fUuZdU8a1z%2F1kp7uBMiQbFX5YsW3hsMaYMWO05clJeXLK9JuRJ6YsveRJRoQ%2Fs04Xk9u4NagSJc5GQYSDr3u5o22E8B8QaY7zHhRobm97dFw3a692rLOrtX8ntH%2B7OuPeAXxxo%2F3b8AAid62k5SNpEd%2FVdsrdHKrj6MyzdnRH1aPBg%2BvM03SWP8hTylHP8daX1lPZIqAoy3ZYezVdhiiL8gOKZsXufdbP70kPqWSirtXyzGxdq90DaPXj8%2Bfrv9LeXfh3f3E3T7MvydWtwckfowyPYhbOYRfWz%2FDVTq%2F%2BG46sFqKf0bLRcN%2BDrAdA3vOayHuWDrxvAN4%2FFvD6wRoNa3lQ4v90OuLVNfI9ZzGN4B7geIRxwvrxiGJ7maUswFmWbymv5QBP72uc3a84DPCu7lgYgT9EYGWcsb5Jtpb80JbcthuW3L7Wsy7l0m6mdo%2BFuq1nd6vT1%2Bo1FOkFNY%2BwdMScXLtSTWsMti2t79kFjLw4Gi1M2bh2iz8MuIZD9EZwj7XFmzNoQ6dzYymLf5F78gGL41HjiIGQFDmucunn%2FUSb%2FQvr9qQhuGzty%2FEo6OshhJGC3tFix01PiHQ%2Fs2XBsVhQpgvOts2YkllrIOMkvBFvGUNtTJlw9gYgUi9Y%2BkVVvCYq9f5qOkuyLmPzNMDbVameDWzz8nHYeMVZV7jJqU8xRZy84MbMTBqWwz2wIhe9VLuI1fAlfbc5QnGPslMF097jFDrQxsnhLu%2Fw7QzQ34B%2BjQEhQTFLwqeIJBrwFSscr8kDvCT8D9EK1ltRe1Z9oHy7rFdW5WhwX0Unr%2B8rwbMaUVSqjnmt0fMBpwRUIyKg14OHOhU3J1u3E%2FGsTFzPTL6Vip61NpB1Ui7qby%2FbGhn1pHkeTW40%2FLe7xMSl%2F7vhffX6m%2B87bgabsvTl9zjIGXfq34VgilmvYNW4br8JzEF4sxYMd5v92WSS4T1hhmr1dQ5F8%2Bo7M9wP%2FwA%3D)


## 5. Unit tests



## 6. Development Log

- ### Sprint 14
    - Finished integrating CANbus.

- ### Sprint 13
    - Started adding CANbus integration.

- ### Sprint 12
    - Flame sensor now works with analog pins.
    - Added auto averaging the threshold for area's with different infrared levels.
    - Added calculation for converting IR light per receiver to an angle.

- ### Sprint 11
    - Nothing new

- ### Sprint 10
    - Nothing new

- ### Sprint 9
    - Research on what sensor will be used is done (can be found under Research).
    - A flame sensor from the TI-lab has been bought.

- ### Sprint 8
    - Module is made.

## 7. Sources

Arduino automotive. (z.d.). How to use the Flame sensor with Arduino. Geraadpleegd van http://www.ardumotive.com/how-to-use-the-flame-sensoren.html