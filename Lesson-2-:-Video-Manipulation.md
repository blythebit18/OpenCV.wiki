# Reading a Video from the camera

```Python
import cv2

cam = cv2.VideoCapture(0)

while True:
   ret, frame = cam.read()
   cv2.imshow('display', frame)
   if cv2.waitKey(1)===ord('q')
      break

cam.release()
cv2.destroyAllWindows()
```

### Code Breakdown:

```Python
import cv2
```

👉 Import the cv2 library to use the ***cv2.VideoCapture***, ***cv2.imshow()***, and other functions to display a video.

```Python
cam = cv2.VideoCapture(0)
```

👉 OpenCV will access the primary camera index 0 
>[!NOTE]
> 0 = Default camera (usually the main webcam) if you only have one camera connected.

```Python
while True:
``` 
👉 Video is a stream of images or frames, not a single image.

```Python
ret, frame = cam.read()
```

👉 The function ***cam.read*** return two values: a tuple like (ret,frame)
* It is unpacking the returned tuple into two variable:
1. ret = get the first value
2. frame = get the second value

### What is cam.read() returning ❓ 
* ret = A boolean that tells whether the frame was read successfully
* frame = The image frame (a numpy array), or none if the capture failed.

```Python
cv2.imshow('display,frame)
```
👉 Creating a window name display and displaying a frame (video we get from the ***cam.read()*** function (the frame variable).

```Python
if cv2.waitKey(1)==ord('q'):
   break
```
👉 Monitor in milliseconds for the "q" key being pressed or not
👉 If the "q" key is being pressed, break out of the while loop (video stream).

```Python
cam.relese()
cv2.destroyAllWindow()
```
👉 Release the camera device
👉 Quit all the windows or any GUI involves.

>[!NOTE]
>This isn't just for OpenCV -- This is a general Python feature:
>```Python
>x,y = (5,10)
>print(x) #5
>print(y) #10
>```

### Let's see what's inside the ***ret*** and ***frame*** variable:

```Python
print("ret:",ret)
print("frame shape: ", frame.shape)
#Result:
#ret: True
#frame shape: (480,640,3)
#480 pixel tall
#640 pixel wide
#3 color channels (Blue, Green, Red)
```

<hr>

# Moving Video Windows

```Python
cv2.moveWindow('window-name', x,y)
```
<ins>window-name</ins>
* The name of the window that needs to move

<ins>x,y</ins>
* x is the horizontal coordinate starting from the left-corner of the screen
* y is the vertical coordinate starting from the left-corner of the screen


<p align="center"><img width="640" height="480" alt="cv2 moveWindow()" src="https://github.com/user-attachments/assets/1af75144-5ca9-4f14-9261-f4e72ef64845" /></p>

<ins>cv2.cvtColor(frame,cv2.COLOR_BGR2GRAY)</ins>
* frame: The input image
* COLOR_BGR2GRAY : conversion flags
* Convert the color from BGR (Blue,Green,Red) to gray (1 color channel)

<ins>cv2.moveWindow('display',0,0)</ins>
* Moving the window named ***display*** to ***x = 0 & y = 0*** coordinates

<ins>cv2.moveWindow('display',700,0)</ins>
* Moving the window named ***gray-window*** to ***x = 700 & y = 0*** coordinates

My Funko Pop ✌️ 
<p align="center"><img width="640" height="380" alt="cv2 moveWindow" src="https://github.com/user-attachments/assets/4202186e-810d-45cc-b6a3-fb416f55692d" /></p>



>[!IMPORTANT]
>* The window won't move if the window name doen't match
>* It may cause an error when the ***cv2.moveWindow*** function is invoked before the ***cv2.imshow()*** or the ***cv2.namedWindow*** function

<hr>

# Resize Video Windows

<ins>cv2.resize(window name,(fx,fy))
* The ***window name*** would be the input source
* fx for the width, either shrink or enlarge
* fy for the height, either shrink or enlarge
* Use an existing frame or sources.
* Happen after ***cam.read()***

<p align="center"><img width="540" height="680" alt="ray-so-export(1)" src="https://github.com/user-attachments/assets/7e9b5efe-5200-48fe-9cb8-dc2a1dc31195" /></p>

### Let's see what we have here?

```Python
frameSmall = cv2.resize(frame,(320,240))
graySmall = cv2.resize(gray,(320,240))
```
* The frame and gray video was shrink to ***320x240***
* The shrinked frame is put on variable frameSmall
* The shrinked gray is put on variable graySmall

```Python
cv2.imshow('small',frameSmall)
cv2.imshow('gray-small',graySmall)

cv2.moveWindow('small',0,600)
cv2.moveWindow('gray-small',400,600)
```
* There are 2 new windows with the names ***small*** and ***gray-small***
* Both of the window being move ***(cv2.moveWindow)*** according to the exact coordinate.

There are 4 windows here 👇 

<p align="center"><img width="640" height="380" alt="cv resize()" src="https://github.com/user-attachments/assets/4754bb76-abc5-4900-9569-44634661bb9f" /></p>

<hr>

# Sets the Camera Capture Resolution

>[!NOTE]
>* The camera must support the specify resolution
>* Involving the hardware and driver itself
>* The resize happens before the ***cam.read()***

```Python
cam.set(cv2.CAP_PROP_FRAME_WIDTH,dispW)
cam.set(cv2.CAP_PROP_FRAME_HEIGHT,dispH)
```

| Feature | cam.set() | cv2.resize() | 
|---------|-----------|--------------|
| Affects camera ? | ✔️  | ❌  |
| Performance | Fast | Slow |
| When it set ? | Before display | After display |
| When to use ? | better performace & real-time processing | Need dynamic resolution & multiple display |

Let's see the code
```Python
import cv2

cam = cv2.VideoCapture(0)

dispW = 320
dispH = 240

cam.set(cv2.CAP_PROP_FRAME_WIDTH,dispW)
cam.set(cv2.CAP_PROP_FRAME_HEIGHT,dispH)

while True:
	ret, frame = cam.read()
	print(frame.shape)
	cv2.imshow('display', frame)

	if cv2.waitKey(1)==ord('q'):
		break
cam.release()
cv2.destroyAllWindows()
```
* Normally the display is set at 480 and 640 without using the ***cam.set()*** function
* The display is set at 240 height and 320 width 👇   

<p align="center" ><img width="640" height="380" alt="cam set()" src="https://github.com/user-attachments/assets/d5135716-8a2e-4d3f-9643-4d041dd86bff" /></p>

<hr>

# Saving & Reading a Video file

```Python
cv2.VideoWriter(filename, fourcc, fps, video_resolution)
```
<ins>filename</ins>
* The output file name including with format ***(Example: "output.avi" or "video.mp4")***

<ins>fourcc</ins>
* Need to define the codec flag
* Created using:
```Python
cv2.VideoWriter_fourcc(*'XVID') #Example
```
There are several types of codec:

|Codec|Flag|Extension|Notes|
|-----|----|---------|-----|
|XVID |'XVID'|.avi|Common & good compatibility|
|MJPG |'MJPG'|.avi|Large file size & higher raw quality|
|MP4V |'MP4V'|.mp4| Most compatibility & newest|

<ins>fps</ins>
* Need to be in float value
* Need to match with the camera fps for smooth capture

```Python
fps = cam.get(cv2.CAP_PROP_FPS)
```

<ins>video_resolution</ins>
* width and height of the video

<ins>isColor</ins>
* Optional flag
* True = Defaul colour
* False = Grayscale video

```Python
isColor=True
```
Example using the isColor:

```Python
out = cv2.VideoWriter('gray.avi',fourcc, 20.0, size, isColor=False)
```
### Let's see the whole code:
* The code below is for recording a grayscale video by using the ***isColor=False*** flags.

>[!IMPORTANT]
> * Need to specify ***isColor=False*** when recording in grayscale using the ***cv2.cvtColor()*** function in the while loop.
> * If not, there will be an error opning the recorded video.
> * It will also display an error while recording: 
> 1. Expected 3 channels but got 1 
> 2. FFmpeg: Failed to write frame
```Python
import cv2

dispW = 640
dispH = 480

cam = cv2.VideoCapture(0)

cc = cv2.VideoWriter_fourcc(*'XVID')

file = cv2.VideoWriter('/home/blythebit18/Desktop/OpenCV_Project/myRecord_gray.avi', cc , 20, (dispW,dispH), isColor=False)

cam.set(cv2.CAP_PROP_FRAME_WIDTH, dispW)
cam.set(cv2.CAP_PROP_FRAME_HEIGHT, dispH)

while True:
	ret, frame = cam.read()
	gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
	cv2.imshow('gray-display', gray)
	cv2.moveWindow('gray-display', 0,0)
	file.write(gray)
	if cv2.waitKey(1)==ord('q'):
		break

cam.release()
file.release()
cv2.destroyAllWindows()
```
>[!NOTE]
> * Need to write the ***file.release()*** function (method). <br>
> * To close the writing process ***(file.write(frame))*** properly <br>
> * Same as ***cam.release()*** to avoid any errors.

The video will be automatically appear in the location file:
<p align="center"><img width="640" height="380" alt="Ubuntu24 04-2026-03-12-21-53-41" src="https://github.com/user-attachments/assets/3b22b11c-91c2-40bc-8b3f-4f5d6d0ac1e2" /></p>


### Let's read a video file
```Python
import cv2

cam = cv2.VideoCapture('/home/blythebit18/Desktop/OpenCV_Project/myRecord_gray.avi')


while True:
	ret, frame = cam.read()
	print(frame.shape)
	cv2.imshow('display', frame)
	
	if cv2.waitKey(90)==ord('q'):
		break

cam.release()
cv2.destroyAllWindows()
```
* Video above is playing with 90 milliseconds before showing the next frame (So the video will noticeably slow).
* Using the cv2.waitKey() to control the time delay.
* The higher the value, the slower the video.

<hr>

### To get the actual fps from a webcam or video file:

```Python
import cv2

cam = cv2.VideoCapture(0)

fps = cam.get(cv2.CAP_PROP_FPS)

while True:
	ret, frame = cam.read()
	print("camera fps:",fps)
	cv2.imshow('display', frame)
	
	if cv2.waitKey(1)==ord('q'):
		break

cam.release()
cv2.destroyAllWindows()
```
