# Detecting & Processing Mouse Click Events

Detecting and processing mouse click events allows the user to interact with the 

## Set up a Mouse Call Back

* Is a function that need to be register to listen for any mouse event such as a listener.
* There are several parameter need to define:
i. The window name
ii. Need to define what function that need to be run if the event happen.
* The function need to be created (let's say the name of the function is click) before calling the mouse call back function.

There are 5 arguments need to be state while calling the click function:
<ol type="I">
   <li>Event: What happened ? (left click, right click, etc)</li>
   <li>x,y : Mouse position in the window (pixel coordinates)</li>
   <li>flags: Extra info (whether ctrl/shift is pressed)</li>
   <li>params: Optional data need to pass yourself</li>
</ol>

### Common Event Codes:

0 👉 EVENT_MOUSEMOVE <br>
1 👉 EVENT_LBUTTONDOWN <br>
2 👉 EVENT_RBUTTONDOWN <br>
3 👉 EVENT_MBUTTONDOWN (middle mouse button press) <br>
4 👉 EVENT_LBUTTONUP <br>
5 👉 EVENT_RBUTTONUP <br>
6 👉 EVENT_MBUTTONUP (middle mouse button release) <br>
7 👉 EVENT_LBUTTONCLICK <br>

## Let's see the example below:

```Python
import cv2

def click(event,x,y,flags,params):
   if event==cv2.EVENT_LBUTTONDOWN:
      print('Mouse Event Was: ', event)
      print(x,',',y)

cv2.namedWindow('display') #The window name need to defines before calling the mouse call back function.
cv2.setMouseCallback('display', click) 

cam = cv2.VideoCapture(0)

while True:
   ret, frame = cam.read()
   cv2.imshow('display',frame)
   if cv2.waitKey(1)==ord('q):
      break
cam.release()
cv2.destroyAllWindows()

```