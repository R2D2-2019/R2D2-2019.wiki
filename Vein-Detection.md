
# Vein Detection
|index| subject |
|--|--|
| 1 |[Description](#1-Description)  |
| 2 |[Interface description](#2-Interface-description)  |
| 3 |[Class diagram](#3-Class-diagram)  |
| 4 |[Using the vein-detection module](#4-Using-the-vein-detection-module)  |
| 5 |[UML activity diagram](#5-UML-activity-diagram)  |
| 6 |[Research](#6-Research)  |
| 7 |[Unit tests](#7-Unit-Tests)  |

## 1. Description
The vein detection module will highlight veins detected in an image.
This is done by usingthe NIR spectrum. The NIR infrared spectrum is between 0.78-3 µm.
This wavelengt band is the best to be absobed by the hemoglobin but not by the skin
![light absobe by the skin](https://drive.google.com/open?id=1TJKZSQnMPLvwuMsftMVcLuC1MlPWDm2g)


## 2. Interface description
### Output
This module will output a camera image with highlighted veins.

## 3. Class diagram
![vein_detectionV6](https://user-images.githubusercontent.com/31623036/60017966-4e9bd700-968a-11e9-85a1-00eede0330bc.png)

### Explanation
We decided to make a base vein detection class which processes the image and highlights the veins. We made a separate class for the camera to handle the incoming frames. For every feature that seemed to large to fit into 1 function we decided to make a separate class, in this case the HSV class. The HSV class is used to distinguish between the skin and background of the image. All features small enough to fit into 1 function such as CLAHE are a function inside the vein detection class. 
<br>As you may have noticed, HSV is a separate class. While all the other steps for vein-detection have been implemented as functions. This was due to the vast amount of code and testing that came with HSV. We made this a separate class to be able to do better testing, adding sliders etc. Keeping the vein-detection class compact and clean.<br>

The HSV class has one public function called threshold_frame, it asks for a frame and returns the frame with HSV tresholding applied, the HSV range can be specified using a slider, moving the slider will show the result in real-time. We chose this instead of using hardcoded numbers since everyone has a different skin colour and light can also have a big impact on the results. HSV is necessary to filter out the background which leaves just the bodypart in the image, this counters false edges in the Canny Edge step and results in only the veins being detected.

The CLAHE function in vein-detection enhances the contrast using a limited histogram equalization. This makes the veins look more present since they are quite vague in the original frame obtained from an IR-camera.

The image denoising function in vein-detection removes the salt and pepper noise created by using CLAHE. To remove the noise we have decided to use a median filter which works very well for removing this kind of noise.

The adaptive thresholding function in vein-detection creates a black and white image from a gray image. It applies a given threshold value to determine which parts become black and which parts become white. To make this threshold adaptive we have decided to use Otsu's binarization. With this method the optimal threshold in the given image gets calculated. Using this optimal threshold we can apply the threshold function and get a black and white image. The reason we use Otsu's method is because this is the best method for our case. Otsu's binarization splits the picture into two parts, the foreground and the background. In our image we clearly have a foreground (the veins) and a background (the rest of the image). Using this method we get a good calculation of the threshold to use in the threshold function.

## 4. Using the vein-detection module

In order to make the vein detection work we have to start by downloading it from github. 

You can either clone from the github webpage: [link](https://github.com/R2D2-2019/vein_detection/tree/release)

Or you can use any git cmd 3rd party application and run: 
`git pull https://github.com/R2D2-2019/vein_detection/tree/release`

Now open your Python editor and select the vein-detection repository as your project. 
In your terminal run: `pip install -r requirements.txt`

Make sure your IR-camera is connected to the device you are running this code from. Now feel free to run `main.py` this should run the application and show two frames in one window, left being the original camera output (gray-scaled) and right being the vein detection output.

If the camera is not found open `main.py` in your Python editor. 

Original code:
```python
import vein_detection as vd  
import time  
  
  
def main():  
    vd_class = vd.VeinDetection(0)  
  
    # wait for camera to warm up  
  time.sleep(1)  
    vd_class.run()  
  
  
if __name__ == "__main__":  
    main()
```
Change `vd_class = vd.VeinDetection(0) -> vd.VeinDetection(1)` to switch camera, if you are running this from a laptop it will use your default webcam.

TODO // test 

## 5. UML activity diagram
[Activity diagram](https://drive.google.com/file/d/1_S4WCuqMYOP8Kv27CGp6GXdjzVMU4rig/view?usp=sharing)
The program starts in the camera class with turning on the camera. It then gets a frame of the camera and sends it to the display class. If you give it the command to check for veins then it will make a snapshot of the current frame and put a grey filter over it. We then follow the process of Vision to find if there are clear veins on the snapshot, if not it will return to just sending the frames to display. If the process of Vision is finished then it will overwrite the current result image which is by default black. Then it checks if the camera is on or off. If its on then it will continue the loop, else it will end the loop.

## 6. Research
### What kind of Multi spectral camera is needed 

#### What will the multis pectral camera be used for? 
We have looked at a variety of modules and have concluded that the spectral camera will be used for the detection of blood vessels. 

#### What spectrum is needed 
For the detection of blood vessels the red and NIRS  (Near-infrared spectroscopy, 2019) are most commenly used. The red spectrum is within the wavelengths of 620-750nm (Zichtbaar spectrum, 2018)￼. The NIRS spectrum is within the wavelengths of 780-2500nm (Near-infrared spectroscopy, 2019)￼. 
 
#### This can be made or ordered. 
There are multiple different systems available for vein detection. This research is limited to the three major options which are: 
- professional (blood vessels observation camera system, sd) 
- App (-, sd) 
- Diy (Myrijam, 2017) 
 

#### Prices 

##### Professional 
With the professional system there is one big provider which is Hamamatsu (blood vessels observation camera system, sd). Unfortunately you can only get prices by request. There has not been responded yet to this request so the price for this is not known. 

##### App 
The app we found is called veinseek and claims to be able to actually detec veins. The app has not been updated in a while. The app costs€3,29 on android. 

##### DIY   
The DIY solution we researched is a hackerday project (Myrijam, 2017). The biggest problem with DIY prjects is that the costs can varie. the estemated costs according to the hackerday project are about €100,- 

#### Advice 
We advice the DIY solution. This dissistion is based on the fact that the professional systems are very expensive. Furthermore, the app has varying outcomes and is very unreliable. 

#### What next 
Choosing for the DIY option means that we need to find out what camera an where we can get this specific IR filter. Furthermore, we need to test what range of wavelengths work best for detecting veins. 

#### Bronvermelding 

-. (sd). veinseek app. Opgehaald van veinseek: https://www.veinseek.com/ 

blood vessels observation camera system. (sd). Opgehaald van hamamatsu: https://www.hamamatsu.com/eu/en/product/life-science-and-medical-systems/blood-vessels-observation-camera-system/index.html 

Myrijam. (2017, 07 29). assistance system for vein detection. Opgehaald van Hackaday: https://hackaday.io/project/26158-assistance-system-for-vein-detection 

Near-infrared spectroscopy. (2019, 2 12). Opgehaald van Wiki: https://en.wikipedia.org/wiki/Near-infrared_spectroscopy 

Zichtbaar spectrum. (2018, 11 6). Opgehaald van Wiki: https://nl.wikipedia.org/wiki/Zichtbaar_spectrum 

----
## 7. Unit Tests

## !WARNING! 
Any big changes in the algorithms will result in failed tests, you would have to regenerate the pre-processed images. This makes one part of the test less flexible, but with image processing it is always very important the the visual result is always as it should be.

### How to run the tests
In order to run the tests you need to have `pytest` you should have it already installed if you used `pip install -r requirements.txt`

Inside the project root directory run `pytest`, this should initiate the test, the output should look like this:<br>
<img width="569" alt="Unit test screenshot" src="https://user-images.githubusercontent.com/31623036/60342554-1100bc00-99b2-11e9-908b-8cb427920dbe.png">

### Explanation:
All software tests currently available are testing functionality of the image processing functions. We have implemented unit tests for HSV, CLAHE, Canny Edge, Adaptive Thresholding and Image Denoising. 

#### HSV:
The HSV tests include:
- `def test_height()` and `def test_width()`
	- **Description:** Tests if the width and height aren't changed after operation.
	- **Why:** If those values are changed it would mean that pixels inside the image are discarded which is something we don't want. 
- `def test_channels()` 
	- **Description:** Tests if the color channels are still intact.
	- **Why:** If those values are changed it would mean that the colours inside the image are changed, which in the case of HSV is not what is supposed to happen.
- `def test_histogram_length()` 
	- **Description:** Tests if the length of both histograms are equal eq. are the frequency's still the same.
	- **Why:** If those values are changed it would mean that a histogram channel is missing.
- `def test_histogram_values()`
	- **Description:** Tests if the pre-processed test image is the same as the newly created hsv image.
	- **Why:** If the frequency's inside the channels are changed it would mean that the output image isn't the same as the pre-processed image.

Clicking on the **Code** button underneath will show the implemented functions.
**Note:** There is some setup code missing in this "summary" you can locate the full implementation at `tests/test_hsv.py`.

<details> <summary>Code</summary>

```Python
def test_height():
	"""this test asserts that the height of both images are equal"""
	test_shape = test_image_hsv.shape
	shape = image_hsv.shape
	assert test_shape[0] == shape[0]

def test_width():
	"""this test asserts that the width of both images are equal"""
	test_shape = test_image_hsv.shape
	shape = image_hsv.shape
	assert test_shape[1] == shape[1]

def test_channels():
	"""this test asserts that the color channels of both images are equal"""
	test_shape = test_image_hsv.shape
	shape = image_hsv.shape
	assert test_shape[2] == shape[2]

def test_histogram_length():
	"""this test asserts that the histogram sizes of both images are equal"""
	assert len(histo_test_hsv) == len(histo_hsv)

def test_histogram_values():
	"""this test asserts that the histogram values of both images are equal"""
	for gray_value in range(len(histo_hsv)):
		assert histo_test_hsv[gray_value] == histo_hsv[gray_value]
```
</details>

#### CLAHE:
When this test is called a default image (test_image.png)
and an already processed image (test_image_clahe.png)
get loaded. The default image is processed by using clahe function from vein detection class with default values.
The length and values of the histograms of both images get compared. With this we try and see if the resulting images are in theory visually equal.
Also the height and width of the images are compared. This makes sure that the image format is not changed after the clahe function is used and the image has been processed.

<details> <summary>Code</summary>

```Python
def test_height():
    """this test asserts that the height of both images are equal"""
    assert test_shape[0] == shape[0]


def test_width():
    """this test asserts that the width of both images are equal"""
    assert test_shape[1] == shape[1]


def test_histogram_length():
    """this test asserts that the histogram sizes of both images are equal"""
    assert len(histo_test_clahe) == len(histo_clahe)


def test_histogram_values():
    """this test asserts that the histogram values of both images are equal"""
    for gray_value in range(len(histo_clahe)):
        assert histo_test_clahe[gray_value] == histo_clahe[gray_value]
```
</details>

#### Canny Edge:
Explain test here.

<details> <summary>Code</summary>

```Python
# put test code here.
```
</details>

#### Adaptive Thresholding:
For the adaptive thresholding test we use a default image (test_image.png) and a preprocessed image (test_image_adaptive_thresholding.png). The default image gets processed with the adaptive thresholding function. After processing the width, height, histogram length and histogram values get compared. With this we try to see if both images are equal.

Clicking on the **Code** button underneath will show the implemented functions.
**Note:** There is some setup code missing in this "summary" you can locate the full implementation at `tests/test_adaptive_thresholding.py`.

<details> <summary>Code</summary>

```Python
def test_height():
    """this test asserts that the height of both images are equal"""
    test_shape = test_image_adaptive_thresholding.shape
    shape = image_adaptive_thresholding.shape
    assert test_shape[0] == shape[0]


def test_width():
    """this test asserts that the width of both images are equal"""
    test_shape = test_image_adaptive_thresholding.shape
    shape = image_adaptive_thresholding.shape
    assert test_shape[1] == shape[1]


def test_histogram_length():
    """this test asserts that the histogram sizes of both images are equal"""
    assert len(histo_test_adaptive_thresholding) == len(histo_adaptive_thresholding)


def test_histogram_values():
    """this test asserts that the histogram values of both images are equal"""
    for gray_value in range(len(histo_adaptive_thresholding)):
        assert histo_test_adaptive_thresholding[gray_value] == histo_adaptive_thresholding[gray_value]
```
</details>

#### Image Denoising:
For the image denoising test we use a default image (test_image.png) and a preprocessed image (test_image_denoised.png). The default image gets processed with the image denoising function. After processing the width, height, color channels, histogram length and histogram values get compared. With this we try to see if both images are equal.

Clicking on the **Code** button underneath will show the implemented functions.
**Note:** There is some setup code missing in this "summary" you can locate the full implementation at `tests/test_image_denoising.py`.

<details> <summary>Code</summary>

```Python
def test_height():
    """this test asserts that the height of both images are equal"""
    test_shape = test_image_denoised.shape
    shape = image_denoised.shape
    assert test_shape[0] == shape[0]


def test_width():
    """this test asserts that the width of both images are equal"""
    test_shape = test_image_denoised.shape
    shape = image_denoised.shape
    assert test_shape[1] == shape[1]


def test_channels():
    """this test asserts that the hsv channels of both images are equal"""
    test_shape = test_image_denoised.shape
    shape = image_denoised.shape
    assert test_shape[2] == shape[2]


def test_histogram_length():
    """this test asserts that the histogram sizes of both images are equal"""
    assert len(histo_test_denoised) == len(histo_denoised)


def test_histogram_values():
    """this test asserts that the histogram values of both images are equal"""
    for gray_value in range(len(histo_denoised)):
        assert histo_test_denoised[gray_value] == histo_denoised[gray_value]
```
</details>

----

# Development log:


## [12-06-19]

**Added class diagram to wiki page. See above "chapter 3.".**

**Enhanched camera class**

* Name conversions
* Some functions could be seperated
* get_current_frame didn't return a frame but was void and displayed a frame, now it returns a frame and a new function had been introduced show_current frame to display a given frame.

**Created vein_detection class**

* added all the needed functions (empty, return frame)
* Created and finished CLAHE function
