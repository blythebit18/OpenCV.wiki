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

