There are several functions that already being simplified by openCV to draw a simple shapes and text. 

# Drawing Parameters:

1. Drawing rectangle:
```Python
cv2.rectangle('windowName',(340,100),(400,170),(0,0,255),5)
```
* (340,100) = Top left corner of the rectangle (x=340,y=100)
* (400,170) = Bottom right corner of the rectangle (x=400,y=170)
* (0,0,255) = Colour of the rectangle in BGR format.
* 5 = Line thickness or set to -1 to fill the rectangle.

2. Drawing circle:
```Python
cv2.circle('windowName',(320,240),5,(255,0,0),2)
```
* (320,240) = Coordinate the center of the circle
* 5 = The radius
* (255,0,0) = Color of the circle in BGR format
* 2 = The thickness of the circle

3. Drawing a line:
```Python
cv2.line('windowName',(10,10),(630,470),(0,0,0),4)
```
* (10,10) = This is the starting coordinate (x,y)
* (630,470) = This is the ending coordinate (x,y)
* (0,0,0) = Colour of the line in BGR format
* 4 = THe line thickness

4. Drawing a arrow line:
```Python
cv2.arrowedLine(windowName, (10,470), (630,10), (0,255,255),5)
```
* (10,470) = The starting coordinate (x,y)
* (630,10) = The ending coordinate (x,y)
* (0,0,0) = Colour of the arrow line in BGR format
* 5 = The arrow line thickness

5. Adding Text:
```Python
font = cv2.FONT_HERSHEY_DUPLEX
cv2.putText(WindowName, 'Text', (20,300),font,1,(0,255,0),3)
```
* TEXT = The text we want to put
* (300,300) = The coordinate of x & y
* font = The type of font for the text
* 1 = The size of the text
* (0,255,0) = Colour of the text in BGR format
* 3 = The font thickness

There are several types of font below:
|Fonts Names|Details|
|-----------|-------|
|FONT_HERSHEY_SIMPLEX|normal size-sans-rerif font|
|FONT_HERSHEY_PLAIN|small size sans-serif font|
|FONT_HERSHEY_DUPLEX|normal size sans-serif font (more complex than FONT_HERSHEY_SIMPLEX)|
|FONT_HERSHEY_COMPLEX|normal size serif font|
|FONT_HERSHEY_TRIPLEX|normal size serif font (more complex than FONT_HERSHEY_COMLPLEX)|
|FONT_HERSHEY_SCRIPT_SIMPLEX|hand-writing style font|
|FONT_HERSHEY_SCRIPT_COMPLEX|more complex variant of FONT_HERSHEY_SCRIPT_SIMPLEX|
|FONT_ITALIC|flag for italic font|

### Let's see the result:

```Python
import cv2

cam = cv2.VideoCapture(0)

dispW = 640
dispH = 480

cam.set(cv2.CAP_PROP_FRAME_WIDTH,dispW)
cam.set(cv2.CAP_PROP_FRAME_HEIGHT, dispH)


while True:
	ret, frame = cam.read()
	frame=cv2.rectangle(frame, (80,100),(250,170), (0,0,255),5)
	frame=cv2.circle(frame, (320,240), 50, (255,0,255), -1)
	frame=cv2.line(frame, (10,10), (630,470), (0,0,0), 5)
	frame=cv2.arrowedLine(frame, (10,470), (630,10), (0,255,255), 5)
	fnt=cv2.FONT_HERSHEY_SCRIPT_SIMPLEX
	frame=cv2.putText(frame,'Ammar Ariff', (20,300),fnt, 1, (0,255,0), 3)
	cv2.imshow('display', frame)
	cv2.moveWindow('display', 0,0)
	if cv2.waitKey(1)==ord('q'):
		break

cam.release()
cv2.destroyAllWindows()
```

<p align="center"><img width="640" height="380" alt="Draw shapes and text" src="https://github.com/user-attachments/assets/403d2f15-5713-4af3-b587-010279c4c22a" /></p>

<hr>

# Draw a bouncing box on live video

```Python 
import cv2

dispW = 640
dispH = 480

cam = cv2.VideoCapture(0)

cam.set(cv2.CAP_PROP_FRAME_WIDTH,dispW)
cam.set(cv2.CAP_PROP_FRAME_HEIGHT,dispH)
BW =int(.15*dispW)
BH = int(.25*dispH)
posX = 10
posY = 270
dx = 2
dy = 2


while True:
	ret, frame = cam.read()

	frame = cv2.rectangle(frame, (posX,posY), (posX+BW,posY+BH),(255,0,0),-1)
	posX=posX+dx
	posY=posY+dy
	if posX <=0 or posX+BW>=dispW:
		dx=dx*(-1)
	if posY <=0 or posY+BH>= dispH:
		dy=dy*(-1)
	print("position X:", posX)
	print("position Y:", posY)

	cv2.imshow('display', frame)
	cv2.moveWindow('display',0,0)
	if cv2.waitKey(1)==ord('q'):
		break

cam.release()
cv2.destroyAllWindows()
```
