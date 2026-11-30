# EX-9-EROSION-AND-DILATION
# Implementation of Erosion and Dilation Using OpenCV
## NAME : KAVINAYA V
## REGISTER NUMBER :212225230133

## Aim
To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

## The program performs the following operations:

Image Erosion
Image Dilation
Software Used
Anaconda – Python 3.7
Jupyter Notebook / VS Code
OpenCV (cv2)
NumPy
Matplotlib

## Algorithm

Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Create a blank image using NumPy.

Step 3:
Insert text onto the image using OpenCV's text drawing function.

Step 4:
Display the original image.

Step 5:
Create a structuring element (kernel) of suitable size.

Step 6: Image Erosion
Apply the erosion operation using the created kernel.
Remove pixels from the boundaries of foreground objects.
Display the eroded image.
Step 7: Image Dilation
Apply the dilation operation using the same kernel.
Add pixels to the boundaries of foreground objects.
Display the dilated image.
Step 8:
Compare the original, eroded, and dilated images.

## Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'KAVINAYA V', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))
plt.title("Eroded Image")
plt.axis('off')

# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)

# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))
plt.title("Dilated Image")
plt.axis('off')

```
## Output
Original Image

<img width="578" height="610" alt="Screenshot 2026-11-30 143720" src="https://github.com/user-attachments/assets/b7d6e6d5-6f5c-438a-b9ba-99d8ba3eb140" />


A text image containing characters is displayed.
The image serves as the input for morphological processing.

Erosion

<img width="578" height="608" alt="Screenshot 2026-11-30 143728" src="https://github.com/user-attachments/assets/f6bf9b16-c0c3-419a-9c61-4b0141ea01e3" />


Original image is displayed.
Eroded image is displayed.
The thickness of the characters is reduced.
Object boundaries shrink inward.

Dilation

<img width="577" height="608" alt="Screenshot 2026-11-30 143735" src="https://github.com/user-attachments/assets/c3adf82b-d38a-4d9b-adfe-fae27d48a935" />


Original image is displayed.
Dilated image is displayed.
The thickness of the characters increases.
Object boundaries expand outward.

## Result
Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
