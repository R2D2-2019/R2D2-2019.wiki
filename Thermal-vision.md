# Module Thermal Vision

|index| subject |
|--|--|
| 1 |Description  |
| 2 |Interface description  |
| 3 |Research  |
| 4 |UML Diagrams  |
| 5 |Unit tests |
| 6 |Development log |

## 1. Description

Thermal vison, also known as heat vision is the practice of detecting and processing IR camera data which reacts to heat as opposed
to the normal visible RGB light. The camera detects heat by reacting to the
infrared spectrum of 14000nm.  


![Thermal Radiation On The Electromagnetic Spectrum](http://uavonline.ru/wp-content/uploads/2019/03/01-10.jpg)

## 2. Interface Description
Interfaces must be described via the black box principle. Only the operations on a module and the results of these may be described. The implementation may not be described in this section. The interface is divided in two parts:

### Input
- 

### Output
- Thermal image in Thermal image shell
- Packets/Frames containing temperature data

### Connection Diagram
[Installation of the MLX90640 and examples](https://github.com/R2D2-2019/R2D2-2019/wiki/MLX90640-Thermal-Camera)

## 3. Research
- A quick synopsis on thermal camera research can be found[here](https://drive.google.com/file/d/1MAlISbYYtwITgBEm5j_toPmlRQ0LDm3T/view?usp=sharing).


## 4. UML Diagrams

<img src= "https://trello-attachments.s3.amazonaws.com/5cd2a821401984562819fc8a/778x643/4ae911e6c449e0e159ca129be5596f61/Thermal_Vision_Class_Diagram.png" border="0" alt="Class diagram Thermal Vision"></a>

<br>

This is the `dynamic_var_c`. A dynamic variable, is a variable that changes the whole time and is stored into the device RAM. Also, this variable is common for all pixels. These variables are calculated in the `re_calculate` function, and is then stored into the `mlx_90640_parameters_s` struct. This diagram shows there are 6 dynamic variables. Namely:
  - `gain_cp` (Cornerpixel gain)
  - `kgain`
  - `off_ta_vdd_cp` (Offset Temperature Ambient Vdd Corner Pixel)
  - `resolution`
  - `ta` (Ambient temperature)
  - `vdd_var`

<img src= "https://i.imgur.com/LMqeEqa.png" border="0" alt="Class diagram"></a>

<br>

This is the `lookupable_c` class. It contains a lookup table `array<array<float, 32>, 24` which then contains the calibration data given a `row, col`. Thus, that being said, we can conclude that this calibration data is not common for all pixels. There are 4 lookup tables, namely:
  - `alpha`
  - `kta`
  - `kv`
  - `pix_os_ref`

The datasheet is not very clear about the abbreviations.

<img src= "https://i.imgur.com/xTnPoZf.png" border="0" alt="Class diagram"></a>

<br>

This is the `pixel_manipulator_c` class. It takes an `array<array<float, 32>, 24>&` as parameter. A reference is required because we want to change the values. The actual stored array is in `mlx_processor_c` class. The `calculate_pixel` function, extracts variables from the `mlx_parameters_s` struct and individual pixel calibration data from `lookupables_c`, in order to calculate the raw IR data to Celsius degrees. We can see that there are 5 pixel manipulators, namely:
  - `gain_comp` (gain compensation)
  - `ir_gradient_comp` (infrared gradient compensation)
  - `pix_os` (pixel offset)
  - `to` (temperature total)
  - `vir_compensator` (infrared emissivity compensation)


<img src= "https://i.imgur.com/Vr3wJZm.png" border="0" alt="Class diagram"></a>

<br>

The `static_var_c` class is responsible for reading EEPROM (Electric Erasable Programmable Read-Only Memory) data and storing it into the `mlx90640_parameters_s` struct. Only done after POR (Power On Reset) once and is common for all pixels. We can see that there are 13 classes, namely:
  - `alpha_corr` (alpha correction)
  - `alpha_cp` (alpha correction corner pixel)
  - `ee_corner_temp` (EEPROM corner temperature)
  - `ee_gain`
  - `ee_ksta`
  - `ee_ksto`
  - `ee_kta_cp`
  - `ee_kv_cp`
  - `ee_off_cp`
  - `ee_resolution`
  - `ee_ta`
  - `ee_tgc_extractor`
  - `ee_vdd`

<img src= "https://i.imgur.com/W6gOyKl.png" border="0" alt="Class diagram"></a>

This is an overview of all the classes. The `mlx90640_processor_c` contains 6 `std::array`, namely:
  - `std::array<dynamic_var_c *, 4>` The dynamic variables, responsible for storing RAM data into the `mlx` struct.
  - `std::array<static_var_c *, 13>` The static variables read from EEPROM, read once after POR, stored in the `mlx` struct.
  - `std::array<lookupable_c *, 4>` The static lookupables read from EEPROM aswell, varies for each given row, col, stored in its own container and variables are then accessible trough the `get_value(row, col)` function.
  - `std::array<pixel_manipulator_c *, 3>` The pixel manipulator/calculators. Responsible for calculating IR data to Celsius degrees.
  - ` std::array<std::array<float, 32>, 24>` The actual pixels.

It may be clear that every subsection in the datasheet has its own object.

<img src= "https://i.imgur.com/YStPQ3j.png" border="0" alt="Class diagram"></a>
## 5. Unit Tests
In order to test our Infrared Camera we need a:
- [Lighter/Zippo](https://cdn.shopify.com/s/files/1/1295/7985/products/200_04_1024x1024.jpg?v=1553005252)
- MLX90640 Infrared Camera
- [This](https://github.com/R2D2-2019/thermal_camera) code

This test was tested with a zippo with a distance of 10cm. In order to reproduce this test, install the MLX90640 according to the [installation page](https://github.com/R2D2-2019/R2D2-2019/wiki/MLX90640-Thermal-Camera). In our test, a zippo was used at a distance of approxemately 10 cm. The results in Celsius degrees were as follows:

![](https://i.imgur.com/Nlrqoa6.png)
![](https://i.imgur.com/oY1fe9l.png)
![](https://i.imgur.com/LDDKgeu.png)

In order to create a heatmap, I have used the programming language R. You can download R [here](https://cran.r-project.org/bin/windows/base/), and the IDE [here](https://www.rstudio.com/products/rstudio/download/). Copy all the values from the terminal, and replace the spaces with ';'. This can be done easily in Notepad++, just search for spaces and replace with ';'. To create the heatmap, use the following code:

```R
> temperatures <- read.csv(file="C:/path/to/file/heatmap.csv", header=FALSE, sep=";")
> install.packages("plsgenomics")
> library(plsgenomics)
> matrix.heatmap(temperatures)
```

This will give us the following three results, respectively:

![](https://i.imgur.com/alg4Rg5.png)
![](https://i.imgur.com/zgJ20W7.png)
![](https://i.imgur.com/vAapeUS.png)

If you look closely, you can see that the image shows some weird diagonal artifacts. At the moment, this is a known issue/bug.

## 6. Development  Log
### Sprint 19
Created description for UML diagrams.
MLX90640 fully functional except for a small bug.

### Sprint 18
Refactoring of code + created UML diagrams.

### Sprint 17
Large refactoring

### Sprint 16
Implemented more functionality to the mlx chip. It can now get and set a refresh rate, 'ask' the chip if a new frame is available, set the reading pattern, get the Vdd, Ta and Gain parameters.

### Sprint 15
Started with writing own implentation. Register is readable. 

### Sprint 13 & 14
Transform the standard c library that comes with MLX90640. https://github.com/melexis/mlx90640-library/


### Sprint 9
Updated the wiki to match template and allow more information and a more clear overview.



### Sprint 8
Created and uploaded class diagram.
Started tracking of development log.
