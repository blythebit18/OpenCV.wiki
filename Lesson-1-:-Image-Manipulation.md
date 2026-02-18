# What is an Image ❓ 

Image in computer is a collection of two-dimensional array of pixel. Each pixel stored the value of height, width, and color intensities either it grayscale or color value (0-255) in RGB (OpenCV using BGR).

# Reading an Image:

Before diving into image processing, start by loading your image with the following syntax:

```Python
img = cv2.imread(path,flags)
```
There are several flags that can be uses with:
* cv2.IMREAD_COLOR(1): render a color image
* cv2.IMREAD_GRAYSCALE(0): render the image in grayscale
* cv2.IMREAD_UNCHANGED(-1): render an image including with the alpha channel

The above syntax reads an image and assigns it to the ***img*** variable. The next important syntax is to display an image:

```Python
cv2.imshow('window-name',variable-name)
```
###                                             Let's review the complete code below 👇 

<p align="center" ><img width="640" height="380" alt="Reading-an-image" src="https://github.com/user-attachments/assets/10e8691d-e336-454f-85c8-6ff38419459c" /></p>

### Let's breakthrough what really happens behind the scenes.

```Python
import cv2
```
👉 cv2 is one of the Python modules that allow the **cv2.imshow()** and **cv2.imread()** to be used (and any other function inside the module).
```Python
img = cv2.imread("/home/blythebit18/Desktop/OpenCV_Project/cute_robot.jpg",0)
```
👉 Read the image matrix using the cv2.imread() function by declaring the image path and flags (0 means grayscale flags). And put the image matrix into **img** variable.
```Python
if img is None:
   print("Image not loaded. Check the path.")
```
👉 By using the if statement to check wheter the **imread()** function getting the right path.
```Python
else:
   cv2.imshow('image',img)
   cv2.moveWindow('image',0,0)
   cv2.waitKey(0)
   cv2.destroyAllWindows()
```
👉 In the else section, the image is display using cv2.imshow() function and tidy up the display window with the function of **cv2.moveWindow()**.<br>
👉 cv2.waitKey(0) gives the program time to display the image by waiting for any keystroke and closing all the windows. (without it, the display window will dissapear or flashes (or never appears at all cause it run to fast). <br>

So:

Code:

| Code | Meaning |
|------|---------|
| cv2.waitKey(0)| Wait indefinitely for any keystroke|
| cv2.waitKey(1000)| Wait for 1 second|
| cv2.waitKey(30) | Wait 30 ms (used in videos)|

### When to use cv2.waitKey(0) & cv2.waitKey(30) ?

| code | Explanation |
|------|-------------|
|cv2.waitKey(0)| * Waits indefinitely |
|               | * The window will stay paused until any key is pressed |
|               | * Good for displaying an images |
|               | * Debugging purpose |
|cv2.waitKey(30)| * The window will refresh every 30 seconds.|
|               | * Good for video playback, webcam feed, and animation / real-time processing|
|               | * The window refreshes ~33 times per second (1000/33 ~ 33fps)|


<hr>

# Write an Image

Writing an image stands for saving an image to a specific file. The syntax below:

```Python
cv2.imwrite(filename,window-name)
```
<ins>filename</ins>
* Location + file name + extension
* The extension will decide the format

<ins>window_name</ins>
* The result from ***cv2.imread()*** function.

### Saving an image to a specific location 👇 
<p align="center"><img width="640" height="380" alt="cv2 imwrite()" src="https://github.com/user-attachments/assets/50e0780d-c97f-439d-a8ff-63e7a0845c8e" /></p>

```Python
key = cv2.waitKey(0)
   if key==ord('s'):
      cv2.imwrite("/home/blythebit18/Desktop/OpenCV_Project/testing.png", img)
```

* By using the if statement when the 's' key is pressed, the grayscale image will be saved at the specific location "/home/blythebit18/Desktop/OpenCV_Project/testing.png".
* The testing.png will be the name of the save image and formats.

### Common formats used to save an image:

| Extension | Format |
|-----------|--------|
| .jpg      | JPEG (lossy, small size|
| .png      | PNG (lossless) |
| .bmp      | Bitmap |
| .tiff     | TIFF |

### The image is saved in grayscale mode using the ***cv2.imwrite()*** function (Look at the cute robot btw)👇 
<p align="center"><img width="440" height="380" alt="testing" src="https://github.com/user-attachments/assets/d4bae7a6-a25c-4f38-a329-580730b53177" /></p>

<hr>

# Resize an Image

By the use of cv2.resize() function, the image can be scale up and down (zoom in & out).

### Type of Interpolation in OpenCV



| INTER_NEAREST | INTER_LINEAR (Default) | INTER_AREA |INTER_CUBIC | INTER_LANCZOS4 |
|---------------|------------------------|------------|------------|----------------|
|The fastest method|Balance between speed and quality|Best for image shrinking|Suite for enlarging image|Involve insignificant image enlargement|
|Choose speed rather than quality| Commonly for zooming and shrinking | Helps to reduce aliasing|more smoother and high quality image| Very high quality result|


Nearest    →  ████░░░░   (blocky)<br>
Area       →  ███▒▒░░░   (smooth when shrinking)<br>
Linear     →  ███▒▒░░    (smooth)<br>
Cubic      →  ██▓▓▒▒░    (very smooth)<br>
Lanczos    →  ██▓▓▓▒░    (sharp + smooth)<br>

<hr>

# Rotate an Image
Rotate an image to a certain point at a specific angle.

There are 2 method to rotate an image: 
* By using the ***cv2.getRotationMatrix2D*** with the ***cv2.warpAffine***.
* Using the ***cv2.rotate()*** only

### cv2.getRotationMatrix2D()
This function use the standard 2D rotation equations:

![2d equation](https://github.com/user-attachments/assets/cb0f2ccb-9323-4277-9760-1a97b7e8f029)

with an additional features in scaling  and specific centered point can be specify.

This function need 3 parameter:
* center: is an origin to rotate the image (if fail to specify, the origin will be at top-left corner (0,0)
* angle: The image will rotate in how much degrees.
* scale: 1 is equal to original image size rather than 0.5 is shrink and 2 is in zoom in condition.

### cv2.warpAffine()
Function is use for any image transformation either it translation or rotation. 

This function need 3 parameter:
* img : Takes the original image matrix
* matrix : Moves every pixel according to the specify matrix (from cv2.getRotationMatrix2D())
* size : Create a new transformation image according to the size.

### Summary:
```Python
cv2.getRotationMatrix2D
```
will asign the image matrix according to the arguments
```Python
cv2.warpAffine()
```
warp things up! 👍 

### Let's check it out below

### Rotation 👇 

<p align="center"><img width="640" height="480" alt="Rotate an image" src="https://github.com/user-attachments/assets/48cda5d6-9a04-4ef8-8bb7-d52bb5a764dd" /></p>

### Let's see how the code works ❓ 

```Python
import cv2
```
👉 cv2.imread is include in cv2 library so need to import it.

```Python
img = cv2.imread("/home/blythebit18/Desktop/OpenCV_Project/cute_robot.jpg",0)
```
👉 ***cv2.imread*** read the image matrix. The location and flags as the arguments.

```Python
height,width = img.shape[:2]
center = (width//2, hight//2)
angle = 10
scale = 0.5
```
👉 Need the center, angle and scale as arguments for the ***cv2.getRotationMatrix2D()*** function
```Python
height,width = img.shape[:2]
```
👉 img.shape[:2] will gather the height and width information and store it into ***height*** and ***width*** variable.<br>
👉 [:2] meaning get the first 2 information only (height and width). The 3rd value is number of color channels.
```Python
center = (width//2, height//2)
```
👉 Calculating the center of an image.

>[!NOTE]
>Use ***(height,width)*** when dealing with image data<br>
>***img.shape*** will give a result of (height,width) which means ***(y,x)***<br>
>Use ***(x,y)*** when dealing with coordinates

```Python
rotation_matrix = cv2.getRotationMatrix2D(center,angle,scale)
```
👉 calling the ***cv2.getRotationMatrix2D*** function and keep it inside the ***rotation_matrix*** variable.

```Python
rotated_image = cv2.warpAffine(img,rotation_matrix,(width,height))
```
👉 Rotate the image using ***cv2.warpAffine*** function.

```Python
cv2.imshow('rotated_image',rotated_image)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
👉 Display an image using cv2.imshow()

Result:

<p align="center"><img width="540" height="480" alt="rotated_image" src="https://github.com/user-attachments/assets/dbfd94df-4b4c-4f0e-a15a-e2e18ed5a375"/></p>


### cv2.rotate()

cv2.rotate is the most simplest method and only for 90degrees rotation only (90,180).

<p align="center"><img width="640" height="380" alt="cv2 rotate()" src="https://github.com/user-attachments/assets/89093a25-e9f8-4e8a-afc5-402db8c69742" /></p>

```Python
cv2.rotate(filename,rotation_flags)
```
<ins>filename</ins>
* The image matrix variable

<ins>rotation_flags</ins>
* Able to rotate only at 90 and 180 degrees
* No cropping
* Cannot rotate at any angle other than 90 and 180


<p align="center"><img height="380" width="350" src="https://github.com/user-attachments/assets/07b3a415-401d-4cca-baec-a4fe229e4b73"></p>

<hr>
