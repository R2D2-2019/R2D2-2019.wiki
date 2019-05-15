Thermal vision camera
================================

What is thermal vision?
-----------------------

Thermal vison also known as heat vision is a camera that reacts to heat oppose
to the normal visible RGB light. The camera detects heat by reacting to the
infrared spectrum of 14000nm.  


![Thermal Radiation On The Electromagnetic Spectrum](http://uavonline.ru/wp-content/uploads/2019/03/01-10.jpg)

Wat will the camera be used for?
--------------------------------

The main purpose of the camera is detecting temperatures that the human body
emits. Normally het human body is between 36.8 °C and 37.7°C . Besides this it
should be accounted for that people are cold or even suffering from hypothermia.
Mild hypothermia can already appear at a temperature between 36°C and 34°C .

What specifications does the camera need?
-----------------------------------------

The specifications are composed of the core functionalities the camera should
have. The camera must be able to messure a tempreature between 0°C up to 100°C
and must have an accuracy of 1°C. The camera must be able to communicate over a
protocol we can use, examples of this are USB or I2C. The last specification is
that the price must not exceed 500 euro.

What cameras are available?
---------------------------

In the market research the specifications are used to find cameras which can be
used and compare them to each other. Here is a chart of the available cameras.

| FLIR Lepton                |              |             |     |           |          |
|----------------------------|--------------|-------------|-----|-----------|----------|
| Resolution                 | Range        | Sensitivity | FOV | Interface | Price    |
| 160x120                    | \-10 tot 140 | 0.05C       | 57  | I2C       | € 290,34 |
| SparkFun IR Array Breakout |              |             |     |           |          |
| Resolution                 | Range        | Sensitivity | FOV | Interface | Price    |
| 32x 24                     | \-40 tot 300 | 1.5         | 55  | I2C       | € 78,59  |
| MLX90640                   |              |             |     |           |          |
| Resolutie                  | Range        | Sensitivity | FOV | Interface | Price    |
| 32x 24                     | \-40 tot 300 | 1           | 55  | I2C       | £49.50   |
| SparkFun IR Array Breakout |              |             |     |           |          |
| Resolution                 | Range        | Sensitivity | FOV | Interface | Price    |
| 32x 24                     | \-40 tot 300 | 1.5         | 110 | I2C       | € 78,59  |
| MLX90640                   |              |             |     |           |          |
| Resolution                 | Range        | Sensitivity | FOV | Interface | Price    |
| 32x 24                     | \-40 tot 300 | 1           | 110 | I2C       | £49.50   |

Advice?
-------

We advice the FLIR Lepon 2.5. The FLIR has the most specifications which
correspond with what we need. Because of both it’s high resolution and high
accuracy, we conclude that this is the best option for rescue operations. The
FLIR can be ordered from sprakfund, franel and other webshops. The FLIR Lepton
comes with a development board which has a direct I2C interface. As budget
alternative we advise the MLX90640 with the 55° field of view. We recommend this
over the SparkFun IR Array breakout because it uses the same chip but is 30 euro
cheaper.

UML Diagrams
-------------
<img src= "https://trello-attachments.s3.amazonaws.com/5cd2a821401984562819fc8a/778x643/4ae911e6c449e0e159ca129be5596f61/Thermal_Vision_Class_Diagram.png" border="0" alt="Class diagram Thermal Vision"></a>
