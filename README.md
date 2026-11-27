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

# Read image in grayscale
image = cv2.imread("Italy P1.jpg", 0)

if image is None:
    print("Image not found!")
else:
    plt.imshow(image, cmap='gray')
    plt.title("Original Image")
    plt.axis("off")
    plt.show()


# Create structuring element
kernel = np.ones((5, 5), np.uint8)

# Perform Opening
opening = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display output
plt.imshow(opening, cmap='gray')
plt.title("Opening Image")
plt.axis("off")
plt.show()


# Create structuring element
kernel = np.ones((5, 5), np.uint8)

# Perform Closing
closing = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display output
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
