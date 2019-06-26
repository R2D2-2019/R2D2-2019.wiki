|index| subject |
|--|--|
| 1 |[Responsible persons](#1-responsible-persons)  |
| 2.1 | [Demo plans](#2.1-demo-plans)
| 2.2 |[Inspiration](#2.2-inspiration) | 
| 3 |[Progress modules](#3-progress-modules)  |
| 4 |[Diagrams](#4-Diagrams)  |
| 5 |[Getting started](#5-Getting-started) |
| 6 |[Notes](#6-Notes) |

# 1 Responsible Persons
> Vera Schoonderwoerd (Initiator / Manual Control)

> Florian Humblot (Server)

> Brandon Kroes (Webcam)

> Patrick Dekker (External Communication)

> Bryan Campagne (Moving Platform)

# 2.1 Demo plans
### The Hunting game
This demo is a game. In this game you need to collect as many QR codes. These codes give a exercize, if you do this, you get some points. You have a manual control remote. On your laptop you can see what is happening at moving platform via the webcam module. Via Vision the QR-code will be decrypted. The QR could say for example "turn 360 degrees with your platform". If you do that correctly, you will receive points from a human referee. The image below gives an overview about how the communication will be between the modules.
[![](https://cdn.discordapp.com/attachments/555469528843288626/593500211830194179/Untitled_Diagram_1.jpg)](https://cdn.discordapp.com/attachments/555469528843288626/593500211830194179/Untitled_Diagram_1.jpg)

#### Activity Diagrams:
Since no module depends on eachother, 5 activity diagrams are made.
This has been done, since every person from the demo group has its own part. This way it is easy to focus on your own part.

 [![](https://cdn.discordapp.com/attachments/555469528843288626/593493408144687135/Untitled_Diagram.jpg)](https://cdn.discordapp.com/attachments/555469528843288626/593493408144687135/Untitled_Diagram.jpg)


# 2.2 Inspiration

|Index| Subject |  Explanation | List of necessary modules | Responsible persons | 
|--|--|--|--| -- |
| 1. | "Soccer"    | Soccer with 2 moving platforms | Moving platform, Manual control, RobOS, External communication |
| 2. | "The student" | Drives around, stops for obstacle, smells if it is beer | Moving platform, RobOS, Distance sensor, Gas sensor |
| 2.2 | "The student2.0" | Drives around, stops for obstacle, smells if it is beer. Let light and make sound | Moving platform, RobOS, Distance sensor, Gas sensor, Display, Led-strip, Sound-playback |
| 3. | "The pyromaniac" | Robot follows the fire | Moving platform, RobOS, Flame sensor | 
| 4. | "The magic wand" | Robot arm is being controlled by gyroscope | RobotArm, Gyroscope, RobOS | 
| 5. | "The shy stalker" | Moving platform wants to be on a certain distance to an object. If the object is too far, it will come closer. If the object is too close, the moving platform will move backwards. | Manual control, Sonar | 
| 5.2 | "The shy stalker2.0" | Moving platform wants to be on a certain distance to an object. If the object is too far, it will come closer. If the object is too close, the moving platform will move backwards. The ledstrip will show if the object is too close or too far away| Manual control, Sonar, Led-Strip | 
| 6. | "The hunting game" | This demo is a game. In this game you need to collect as many QR codes. These codes give a exercize, if you do this, you get some points. You have manual control remote. On your laptop you can see what is happening at moving platform via the webcam module. Via Vision the QR-code will be decrypted. The QR could say for example "turn 360 degrees with your platform". If you do that correctly, you will receive points from a human referee. | Moving platform, Webcam, Vision, External Communication, Server, Manual Control, Power | Florian (Server), Patrick (External), Brandon (Webam/Livestream), Nico/Bas (Vision), Vera/Jordy (Manual Control), Bryan (Moving Platform) |


# 3 Progress modules
To know which modules we can use for the demo, an overview has been made about the progress. This has been filled in by every scrummaster. With the modules that are done, we will design a cool demo.

Overview can be found here: [https://docs.google.com/spreadsheets/d/1hoaVBJJXlRTl8D2_wOKFSVNrgcnstoDHFTtDmq1ClDo/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1hoaVBJJXlRTl8D2_wOKFSVNrgcnstoDHFTtDmq1ClDo/edit?usp=sharing)

### Modules that are ready for the demo:
- Display
- Flame sensor
- Gas detection
- Location detection
- Module sceduler
- Moving platform
- Navigation
- Temperature sensor
### Modules that are not ready yet, but very essential/fun
- External communication
- Gyroscope (canbus)
- Manual control (testing)
- RobOS (demo code will be made for this module)
- Robot arm (canbus)
- Vision (fun with QR-codes)
- Led strip (canbus)


# 4 Diagrams
# 5 Getting started
# 6 Notes
