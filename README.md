# OPENING--AND-CLOSING

# NAME: ABINAYA A

# REG NO: 212224230004

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
Import the necessary packages


### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing operation

 
## Program:

### NAME : ABINAYA A
### REF NO : 212224230004
```python

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Abinaya A', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display closing image
plt.imshow(closing, cmap='gray')
plt.title("Closing Image")
plt.axis("off")
plt.show()


```
## Output:

### Display the input Image
<img width="512" height="482" alt="image" src="https://github.com/user-attachments/assets/b3fa5c49-e68b-47b6-a7fb-12988887d6ae" />




### Display the result of Opening
<img width="447" height="472" alt="image" src="https://github.com/user-attachments/assets/402207a8-2641-49ae-89c9-98beedc0fb33" />



### Display the result of Closing
<img width="465" height="462" alt="image" src="https://github.com/user-attachments/assets/3ebafa3a-a203-4301-97fc-1d2913d945ed" />



## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
