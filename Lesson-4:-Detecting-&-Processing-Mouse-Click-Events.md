# Detecting & Processing Mouse Click Events

Detecting and processing mouse click events allows the user to interact with the 

## Set up a Mouse Call Back

* Is a function that need to be register so the 

```Python
import cv2

cam = cv2.VideoCapture(0)

while True:
   ret, frame = cam.read()
   cv2.imshow('display',frame)
   if cv2.waitKey(1)==ord('q):
      break
cam.release()
cv2.destroyAllWindows()

```