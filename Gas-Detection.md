

# Gas Detection
|Index| Subject |
|--|--|
| 1 |[Description](#1-description)  |
| 2 |[Interface description](#2-interface-description) |
| 3 |[Research](#3-research-abstract)  |
| 3.1|[How can the available gas sensors be implemented?](#31-How-can-the-available-gas-sensors-be-implemented)|
| 3.2| [How can the available dust sensors be implemented?](#32-How-can-the-available-dust-sensors-be-implemented) | 
| 3.3| [Research measurement of gasses](https://github.com/R2D2-2019/R2D2-2019/wiki/Research-measurement-of-gasses)|
| 4 | [UML diagrams](#4-uml-diagrams)  |
| 5 | [Getting started](#5-getting-started) |
| 6 | [Unit tests](#6-unit-tests) |
| 6.1 | [Hardware tests](#61-hardware-tests) |
| 6.2 | [Software tests](#62-software-tests) |
| 7 | [Development log](#7-development-log) |

## 1. Description
The gas detection module collects all the data from the connected gas sensors. This module will then calculate the PPM values of the relevant gasses with the collected data. Those PPM (particles per million) values give a clear indication about how much of a certain gas is present. 

## 2. Interface description
#### Input
The input of this module consists of values that are received from various gas sensors. These values will be converted to PPM(particles per million) values.  
#### Output
This module will return the PPM values of the requested gasses. 

## 3. Research abstract
### 3.1 How can the available gas sensors be implemented?

In this research, we will look at a select few gas sensors. The primary focus will be to look at how they need to be connected and how their result will need to be calculated to a usable unit of measurement. This will be done mostly by looking at the datasheets and connecting the sensors in the lab.

[Read full research](https://docs.google.com/document/d/1CCpYeM8EbTZYDxKbHTJYy6wwpQsACMy-VokmfE_NjCA/edit#heading=h.gjdgxs)

### 3.2 How can the available dust sensors be implemented?

In this research, we will look at a select few dust sensors. The primary focus will be to look at how they need to be connected and how their result will need to be calculated to a usable unit of measurement. This will be done mostly by looking at the datasheets and connecting the sensors in the lab.

[Read full research](https://docs.google.com/document/d/1qIrEIllegYpW44RGjY92QVykXsCcJU_mVQPOWN92TC0/edit#heading=h.gjdgxs)

## 4. UML Diagrams
### 4.1 Class Diagram
![Class diagram gas detection](https://user-images.githubusercontent.com/22635990/60258480-e3e2d980-98dd-11e9-8cfd-088b8a031377.png)

The gas_container_c will contain all the gas values. In the process function from gas_sensors_c, the gas_container_c will constantly be updated. Then when the gas_sensors_c class(which has an array of sensors to use the corresponding get function) gets a request for a certain gas from the CAN bus, it will consult the gas_container_c the value of that gas and send that back on the CAN bus. 

gas_sensor_interface_c is a template'd interface class for all the gas sensors. The mq_sensor_c can be used for all types of mq sensors, for example mq4, mq5, mq6 etc. Currently in the code, only mq2 and mq3 are implemented. The dust_sensor_c class does not exist in the code, but it will be created to make an interface class for the dust sensor dsm510A.

mq_sensor_gas_curve_c is a class that acts like a database. When the mq sensors measure a value, this is not the ppm value. To calculate the ppm value, mq_sensor_gas_curve_c is needed. Explanation on how it exactly works and what the values of the curves are can be found in the datasheet. 
[MQ2 Datasheet](https://www.pololu.com/file/0J309/MQ2.pdf)
[MQ3 Datasheet](https://www.pololu.com/file/0J310/MQ3.pdf)

The struct that is send over the CAN bus consists of a gas ID and the value in parts per million.
The gas ID will always correspond to a specific type of a gas.
Here is an overview of which gas ID corresponds to which type of gas as implemented in the enumeration.

| Gas Type | Gas ID |
| --- | --- |
| LPG | 0 |
| CO | 1 |
| SMOKE | 2 |
| ALCOHOL | 3 | 

### 4.2 Flowchart
The class diagram displays how the classes are designed and connected. The flow of how to use the classes is displayed in the flowchart below. <br>
![Flow chart overview](https://drive.google.com/uc?export=view&id=1HkC_82gSjo3F5V2Tv0VVUnmpuMD9OCZY) <br>

The module is set up in a modulair way. You can specify the amount of sensors you want to connect and the amount of gasses you want to connect. This way you can detect multiple gasses easily. After specifying the amount of gasses and sensors you have to create the objects for these sensors and gasses displayed in the class diagram above.

The flow chart explained in code is displayed below. The code example is for 1 sensor and 1 gas. The gas is alcohol and the sensor used for detecting this gas is the MQ-2.
Al the objects you need to create before creating the module are specified below:
- Create adc pins for the sensors
- Create mq_sensors_gas_curve_c
- Create gas_s
- Create gas_container_c<gasses_amount>
- Create mq_sensor_c<gasses_amount>
- Create array with all sensors using gas_sensor_interface_c
- Create the gas module: module_c<sensors_amount, gasses_amount>

```
int main() {
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    auto mq_pin = hwlib::target::pin_adc(hwlib::target::ad_pins::a0);

    r2d2::comm_c comm1;

    // Define the amount of gasses and sensors here.
    constexpr int sensors_amount = 1;
    constexpr int gasses_amount = 1;

    // Creating objects that contain the gas curve used by mq sensors.
    r2d2::gas_detection::mq_sensors_gas_curve_c alcohol(
        r2d2::gas_detection::gas_type::ALCOHOL);

    // Creating structs that store the ID and value.
    r2d2::gas_detection::gas_s gas_s_alcohol = {
        r2d2::gas_detection::gas_type::ALCOHOL, 0};

    // Create MQ-2 sensor object with corresponding gas curves.
    std::array<r2d2::gas_detection::mq_sensors_gas_curve_c, gasses_amount>
        mq_2_gas_curves = {alcohol};

    // Create array with gas structs with variable amount.
    std::array<r2d2::gas_detection::gas_s, gasses_amount> gasses_s = {
        gas_s_alcohol};

    // Create container with gas structs.
    r2d2::gas_detection::gas_container_c<gasses_amount> container_gasses(
        gasses_s);

    // Create mq_sensor object with mq gas curves.
    r2d2::gas_detection::mq_sensor_c<gasses_amount> mq_2(mq_pin,
                                                         mq_2_gas_curves);

    // Create an array with all gas sensor pointers.
    std::array<r2d2::gas_detection::gas_sensor_interface_c<gasses_amount> *,
               sensors_amount>
        gas_sensors_ptrs = {&mq_2};

    // Create an object which has the pointers of gas sensors, container of gas
    // structs, and able to send all information over the CAN bus.
    r2d2::gas_detection::module_c<sensors_amount, gasses_amount> gas_sensors(
        comm1, gas_sensors_ptrs, container_gasses);

    hwlib::wait_ms(20'000); // the module needs to heat up!

    // Setting interval and sample time for calibration.
    mq_2.set_sample_interval_time(10, 500);
    mq_2.calibrate();

    // Setting interval and sample time for getting results.
    mq_2.set_sample_interval_time(1, 20);

    for (;;) {
        gas_sensors.process();
}
```


### Process
![Flow chart process](https://drive.google.com/uc?export=view&id=1ClnwAb76qzy6lGzdinDtv8cNQd0ukJ6w) <br>
**comm =** communication layer 

In the flowchart above is displayed how to process method works. The process method is used to communicate with other modules over the CAN-bus. The process method is so-called the core of the module. In our case, the method waits until there is data available on the CAN-bus. If there is data available then the data is read and processed.

The module might contain multiple sensors we have to check every loop. This loop starts at the decision node: "Any sensor in sensors?" This grabs every sensor object one by one. and reads the data from it. A sensor might contain multiple types of gas. Every gas is set into its own container using a loop which gets every gas out of the sensor data.

After every sensor is read we check if a frame is requested and no frame has been sent yet. If this is true the sensor data is fetched again and send using the communication layer. This is done for every gas and sensor.

The implementation of this method can be found [here](https://github.com/R2D2-2019/gas_detection/blob/release/code/headers/gas_sensors_c.hpp)

### 4.3 Sequence Diagram

A sequence diagram is a diagram that shows example object and the messages between these objects. Since this sequence diagram is based on code, the objects are classes and the messages between them are methods and functions. A sequence diagram is one of the best diagrams to explain how things work, it is not complicated and self explanatory. 

![UML Sequence Diagram GAS](https://user-images.githubusercontent.com/31691920/60545582-b356d180-9d1b-11e9-9191-f2cb10df8cf5.png)


In this sequence diagram the *process* method is explained. This process method is the core of the module, therefore the diagram was only made for this method. It is used to communicate with other modules using the CAN-bus that is connected the same Arduino Due as Gas Detection module runs. This process method runs in the gas_sensor_c class.

As you can see in the diagram above, this module starts when a frame_gas_s is requested from the CAN-bus. This could be any module and does not matter which.  Currently there is no specific module that is requesting data from the gas detection module yet. 

When the request is received in the gas_sensor_c class, depending on the available sensors, gas_sensor_c class will call the get method of gas_sensor_interface to get the sensor data. After receiving the sensor data, gas_sensor_c will save the data in the gas_container_c using its set function. 

If there is a frame request and no data is sent yet, gas_sensor_c class will call the get method again of gas_sensor_interface to get the sensor data. For each received sensor data (which is gas), the data will be saved/set in one frame_gas_s for each gas type. This contains the gas id and its value. 

This whole sequence keeps running since it is inside a loop.

The HD original png image can be found  [here]([https://drive.google.com/file/d/12JOT03BQDTzhQQy__qzYjF9FO2l8Z6jD/view](https://drive.google.com/file/d/12JOT03BQDTzhQQy__qzYjF9FO2l8Z6jD/view)).
This diagram was made using draw.io and can be found [here]([https://drive.google.com/file/d/1mYZp3L96bwUEB1iJ2Au7m2KRuO56XGLw/view](https://drive.google.com/file/d/1mYZp3L96bwUEB1iJ2Au7m2KRuO56XGLw/view)).

## 5. Getting started
This module consists of multiple chips/breakout boards which are used to detect gasses. The supported chips/breakout boards are:

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
| [MQ-2](#51-MQ-2) | **✔** |**✔** | **✔** | **✔**| | | | | 
| [MQ-3](#52-MQ-3) | **✔** |**✔** | **✔** | **✔** | **✔**| **✔** | **✔** | **✔** | 
| [DSM501A](#53-DSM501A) | **✔** | **✔** | **✔** | **✔** |  | | | 

### 5.1 MQ-2

### 5.2 MQ-3
This breakout board is used to detect alcohol. The module could be connected to a digital input pin or analog input pin. The digital input is high when above a certain treshold set by the potentiometer. However as it is we only use the analog input. The analog input is read and calculations are performed to get a correct ppm output.

The breakout board should be connected as displayed in the picture underneath. I will explain the pins from left to right: <br>
- 1 VCC The 3.3-5V input voltage (red wire)
- 2 GND The 0V reference voltage (black wire)
- 3 D0 The digital output used for a trigger above potentiometer value (not connected)
- 4 A0 The analog output used for analog values (blue wire)

<img src="https://drive.google.com/uc?export=view&id=1107m8zDHx8XWlyXJ8X0svLSIP168xvZW" width="50%" height="50%"> <br>

After connecting the breakout board you should clone the [gas detection](https://github.com/R2D2-2019/gas_detection) code and flash it on the microcontroller. The main should be configured so it can be used for the MQ-3. 
Change the sensor_amount and gasses_amount to the desired amount and create the following objects as you want, the gas_s, mq_sensors_gas_curve_c, r2d2::gas_detection::gas_container_c<gasses_amount>, r2d2::gas_detection::mq_sensor_c<gasses_amount> and r2d2::gas_detection::module_c<sensors_amount, gasses_amount>.

if you want to use mulitple sensors the objects discussed above should be configured so that all the sensors are constructed. Further explaination of how to use multiple sensors is discussed in the [multiple sensors](#54-multiple-sensors) section

after that the sample_interval should be set and the process is called.
```
    // Setting interval and sample time for calibration.
    mq_2.set_sample_interval_time(10, 500);
    mq_2.calibrate();

    // Setting interval and sample time for getting results.
    mq_2.set_sample_interval_time(1, 20);

    for (;;) {
        gas_sensors.process();
}
```
### 5.3 DSM501A

### 5.4 Multiple sensors

## 6. Unit tests
### 6.1 Hardware tests
#### 6.1.1 MQ-2
#### 6.1.2 MQ-3
<details><summary><b>What are we going to test</b></summary>
<p>
In this test we want to measure the raw values outputted by the MQ-3 module. The raw values will not be used in the code of gas detected, but a few calculations will be applied to the raw data. Using the raw data we can eventually calculate the result of the calculation if we want to. That is why we are going to measure the raw data.

The distance at which the alcoholic substances are still detectable is important as well. When trying to measure alcoholic substances the substance should be in range of the module. We are going to test what the maximum range is.

We are going to test and answer the following questions:
- What is the maximum measuring distance of the MQ-3 module?
- Does the MQ-3 module respond when various alcoholic and non-alcoholic substances are presented?

</p>
</details>

<details><summary><b>How are we going to test</b></summary>
<p>
Before measuring using the mq-3 module we have to preheat the components. In the datasheet is stated that the preheat time is over 24 hours. For our test we preheat the module for 24 hours. After the preheat time is expired the test will start.

Every alcoholic substance should be presented in the same distance and amount. That is why we use a amount of 2 centiliter per substance. We measure at the same distance every time. We will use multiple distances for testing purposes. The distances we will use is 1, 5, 10 centimeter. If the 10 centimeter distance is still easily detectable higher distances will be used.

The largest distance is the noted when the value increases by at least 30 for a period of time of 30 seconds.

Each substance is presented for 30 seconds. Between measurements we wait till the value is low again and the value is almost stable.

The module is tested in a home environment. We chose to test the module in a home environment because the module should function everywhere. Not specifically  in a lab environment. In later test we might test what the impact of location/different air is on the output.

During this test we used the analog output to check the values instead of the digital trigger output.

The code we used to get the raw data of the breakout board is the following:

```
int main(void) {
    // kill the watchdog
    WDT->WDT_MR = WDT_MR_WDDIS;
    hwlib::wait_ms(1000);
    
    // The pin to read the analogue value of mq_sensor.
    auto mq_pin = hwlib::target::pin_adc(hwlib::target::ad_pins::a0);

    for (;;) {
        char input = '\0';
        input = hwlib::cin.getc();
        
        if(input == 'a') {
            hwlib::cout << mq_pin.read() << "\n";
        }

        if (input == 'b') {
            hwlib::cout << "start\n";
            for(int i = 30; i > 0; --i) {
                hwlib::cout << mq_pin.read() << "\n";
                hwlib::wait_ms(1'000);
            }
            hwlib::cout << "end\n\n";
        }
    }
}
```

</p>
</details>

<details><summary><b>What substances are used for testing</b></summary>
<p>
The substances for testing the module are alcoholic drinks, pure alcohol and non-alcoholic drinks.

The substances are poured into a small cup and presented to the module. and as explained before each substance is tested using 1 centiliter of the substance.

**Alcoholic drinks:**
- Hertog Jan 5.1%
- Sherry medium 15%
- Jagdschloss 35%
- Jonge dubbele graan jenever 35%

**Pure alcohol:**
- 96% denatured alcohol (alcohol, denat and aqua)

**non-alcoholic drinks:**
- Tap water
- Coca cola
- Heineken 0.0%

</p>
</details>

<details><summary><b>Expected results</b></summary>
<p>
All the alcoholic drinks should increase the raw output value of the module. We expect that the module reacts better on higher percentage alcoholic drinks and pure alcohol. We expect that the highest increase of value is when we present the pure alcohol. 

We expect that the distance of the measurement matters. The amount of vapor that reaches the module decreases when the distance increases is what we think happens. The maximimum distance is expected to be around 10 centimeters.

</p>
</details>

<details><summary><b>Results</b></summary>
<p>
The results of the tests are shown below. Click the result you want to see. A x in a cell means the alcoholic drink is not detectable at that range. The drink is not measured at this distances because of that.
The values are raw data values directly from the chip. This is read using an analog input pin. The values does not represent any measure that is known. The values can be converted to ppm. We chose not to convert it to ppm for this test, because we wanted to focus purely on detection and not the values ppm values. An increase in the value in the table does mean a higher concentration of alcohol in the air. But the ppm value might does not scale lineair to the value outputted by the MQ-3.

The base is the starting point of the measurement. The module does in most cases already measure some alcohol in the air. The starting point from where the measurement has been started is the base. When we start measuring 30 times the base is the value when we pressed the start button of the measuring. The 30 measurements are taken 1 second apart from each other. Somethimes the value might go up and sometimes the value might go down because the concentration of alcohol in the air is getting higher of lower.

**10 centimeter distance measurements**

**10cm**|**Hertog Jan 5.1%**|**Sherry medium 15%**|**Jagdschloss 35%**|**Jonge dubbele graan jenever 35%**|**96% denatured alcohol**|**Tap water**|**Heineken 0.0%**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Base|284|x|x|x|324|x|x
1|387|x|x|x|1047|x|x
2|427|x|x|x|1235|x|x
3|445|x|x|x|1345|x|x
4|432|x|x|x|1484|x|x
5|413|x|x|x|1528|x|x
6|403|x|x|x|1575|x|x
7|387|x|x|x|1628|x|x
8|373|x|x|x|1580|x|x
9|364|x|x|x|1655|x|x
10|355|x|x|x|2253|x|x
11|347|x|x|x|2634|x|x
12|337|x|x|x|2819|x|x
13|331|x|x|x|2922|x|x
14|330|x|x|x|2925|x|x
15|326|x|x|x|2853|x|x
16|323|x|x|x|2742|x|x
17|344|x|x|x|2626|x|x
18|361|x|x|x|2514|x|x
19|359|x|x|x|2424|x|x
20|355|x|x|x|2351|x|x
21|343|x|x|x|2264|x|x
22|337|x|x|x|2166|x|x
23|328|x|x|x|2080|x|x
24|324|x|x|x|2006|x|x
25|321|x|x|x|2405|x|x
26|318|x|x|x|2880|x|x
27|316|x|x|x|3008|x|x
28|309|x|x|x|2925|x|x
29|307|x|x|x|2701|x|x
30|301|x|x|x|2470|x|x

**5 centimeter distance measurements**

**5cm**|**Hertog Jan 5.1%**|**Sherry medium 15%**|**Jagdschloss 35%**|**Jonge dubbele graan jenever 35%**|**96% denatured alcohol**|**Tap water**|**Heineken 0.0%**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Base|278|270|x|x|332|x|x
1|285|344|x|x|332|x|x
2|285|349|x|x|330|x|x
3|364|345|x|x|404|x|x
4|471|340|x|x|456|x|x
5|478|335|x|x|453|x|x
6|460|330|x|x|445|x|x
7|453|323|x|x|433|x|x
8|453|320|x|x|738|x|x
9|438|317|x|x|1365|x|x
10|418|315|x|x|1546|x|x
11|403|312|x|x|1457|x|x
12|391|312|x|x|1371|x|x
13|377|309|x|x|1465|x|x
14|371|307|x|x|2486|x|x
15|361|304|x|x|3047|x|x
16|352|302|x|x|3268|x|x
17|346|298|x|x|3231|x|x
18|339|296|x|x|3019|x|x
19|333|296|x|x|2795|x|x
20|327|300|x|x|2568|x|x
21|325|303|x|x|2413|x|x
22|326|304|x|x|2646|x|x
23|325|314|x|x|2963|x|x
24|323|320|x|x|3165|x|x
25|319|323|x|x|3273|x|x
26|315|327|x|x|3107|x|x
27|313|332|x|x|2837|x|x
28|309|332|x|x|2636|x|x
29|306|329|x|x|2423|x|x
30|304|329|x|x|2219|x|x

**1 centimeter distance measurements**

**1cm**|**Hertog Jan 5.1%**|**Sherry medium 15%**|**Jagdschloss 35%**|**Jonge dubbele graan jenever 35%**|**96% denatured alcohol**|**Tap water**|**Heineken 0.0%**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
Base|307|280|315|277|330|x|x
1|378|296|310|1816|336|x|x
2|405|326|378|1680|335|x|x
3|400|350|586|1559|331|x|x
4|391|356|619|1449|631|x|x
5|379|354|618|1354|832|x|x
6|369|345|595|1270|792|x|x
7|541|339|1089|1191|718|x|x
8|703|334|1206|1123|662|x|x
9|757|334|1297|1073|762|x|x
10|759|335|1296|1027|1341|x|x
11|716|569|1374|979|1455|x|x
12|692|1008|1653|939|1947|x|x
13|663|1049|2679|895|2875|x|x
14|619|977|3170|855|2877|x|x
15|581|898|3348|818|2639|x|x
16|551|821|3437|779|2374|x|x
17|523|759|3501|739|2136|x|x
18|503|708|3535|707|1947|x|x
19|482|668|3546|682|1796|x|x
20|466|630|3537|656|1669|x|x
21|452|600|3482|636|1636|x|x
22|439|573|3402|614|1712|x|x
23|424|551|3406|602|1781|x|x
24|415|529|3455|611|1867|x|x
25|405|510|3499|613|1892|x|x
26|395|498|3483|610|1915|x|x
27|388|490|3328|614|1934|x|x
28|382|477|3118|603|2032|x|x
29|375|464|2895|589|2053|x|x
30|368|458|2708|573|2247|x|x

**The maximum distances**

The highest value is the highest value measured when the alcoholic substance is hold on the distance in the table. The increment is the difference of the highest value and base value thus increment = highest value - base.

-|**Hertog Jan 5.1%**|**Sherry medium 15%**|**Jagdschloss 35%**|**Jonge dubbele graan jenever 35%**|**96% denatured alcohol**|**Tap water**|**Heineken 0.0%**
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
**Base**|284|270|296|277|314|320|321
**Highest value**|323|320|316|294|512|316|325
**Increment**|39|50|20|17|198|-4|4
**Distance (cm)**|11|6|3|3|11|0|0.5

</p>
</details>


<details><summary><b>Summary</b></summary>
<p>
All the alcoholic drinks are detected. However The amount of distance it takes to detect is different for all the drinks. Some of the drinks are detected when hold on a distance of 3 centimeters and others on a distance of 11 centimeter. 

Tap water is not detected as an alcoholic drink and heineken 0.0% had a little increase in value. I do not count this as a detection. This could be an error in the breakout board and reading of the board.

The alcohol sensor works when presenting an alcoholic drink in a range of a minimum of 3 centimeters.

</p>
</details>

<details><summary><b>Evaluation</b></summary>
<p>
The test we did is very focussed on the detection of alcoholic drinks. Other things like markers, make-up remover, beauty products and cleaning liquid does contain alcohol as well. These kind of substances should be tested too. The breakout board detects alcohol better when is it blown into it. Just keeping the alcohol in range is enough sometimes. But blowing alcohol to it makes it easier for the MQ-3 to detect.

What we should test further:
- Other alcoholic substances like markers, make-up remover, beauty products and cleaning liquid.
- Blowing alcohol to the module from a larger distances.
- The effect of other gasses in the air.

</p>
</details>

#### 6.1.3 DSM501A

### 6.2 Software tests

## 7. Development log
### Sprint 16
- Added UML Sequence Diagram
- Finished module
- Added overview UML flowchart
- Added overview UML flowchart description

### Sprint 14
- Added Process UML flowchart.
- Added process UML flowchart description.

### Sprint 13
- Created test for MQ-3 sensor.
- Performed test for MQ-3 sensor.
- Processed results of MQ-3 sensor test.
- Created connection diagram for MQ-3 sensor.
- Updated wiki layout to current wiki template.
- Made changes requested in pull request 6. 

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | **✔** | **✔** |  **✔** |  **✔** | 
| DSM501A | **✔**| **✔** | **✔**|**✔** |  | | |

### Sprint 10
Implemented MQ class with interface class. Implemented enumeration for gas types. Process function is working with MQ-sensors.


### Sprint 7
Base gas-class is made. 

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | | | | | 
| DSM501A | **✔**| **✔** | **✔**|**✔** |  | | | 

### Sprint 6
New Github page for Gas detection has been made. dsm501a has been implemented with hwlib. 

### Sprint 5 
New Trello for Gas detection module has been made. 
Progress on the sensors:
New Trello for Gas detection module has been made. 
Progress on the sensors:

| | Research about sensor | Sensor in our possession| Test sensor if hardware is working|Implement sensor with hwlib| Testplan for sensors|Write testcode for sensor|Testing sensor in test environment|Process test results| 
|--|--|--|--|--|--|--|--|--| 
|  MQ-2| **✔** |**✔** | **✔** | **✔**| | | | | 
|  MQ-3| **✔** |**✔** | **✔** |**✔** | | | | | 
| DSM501A | **✔**| **✔** | **✔**| |  | | | 
