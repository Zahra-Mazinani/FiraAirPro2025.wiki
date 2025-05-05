# 🧭 Gate Detection Using OpenCV
This module focuses on the detection and localization of gates using classical image processing techniques in OpenCV. The goal is to identify the gate in the frame, estimate its position, and compute the offset from the image center to enable autonomous alignment.

## 1 . 🎯 Objective
To detect a rectangular gate based on its color in the image and extract its position relative to the center of the frame. This information is essential for path planning and navigation tasks in autonomous drones or robots.
2. 📦 Dependencies
[OpenCV](https://opencv.org/) - for image processing.

NumPy - for numerical operations.

config.py - includes threshold values for color segmentation (e.g., gate_lower_val, gate_upper_val).

## 3. 🖼️ Image Preprocessing
```sh
def preprocess(frame):
    frame = cv2.resize(frame, (0, 0), fx=0.5, fy=0.5)
    return frame
```
The image is resized to reduce computational load, which helps improve real-time performance.

## 4. 🎯 Gate Center Detection
```sh
def gate_center(frame):
    frame = cv2.cvtColor(frame, cv2.COLOR_BGR2LAB)
    mask = cv2.inRange(frame, gate_lower_val, gate_upper_val)

    kernel = np.ones((5, 5), np.uint8)
    mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)

    label, lbl_img, stats, centroids = cv2.connectedComponentsWithStats(mask)
```

### **Steps:**

**1. Color Space Conversion**

Converts the image from BGR to LAB color space for better color segmentation under varying lighting conditions.

**2. Color Segmentation**

Applies thresholding to isolate regions that fall within the predefined color range of the gate.

**3. Noise Reduction**

Applies morphological opening (cv2.morphologyEx) to eliminate small noise blobs.

**4. Component Analysis**

Uses cv2.connectedComponentsWithStats() to identify and analyze separate objects in the binary mask.

**5. Gate Localization**

The largest detected component (ignoring the background) is assumed to be the gate. Its center is computed and compared to the image center to determine the alignment error.

**6. Visualization**

Draws a bounding rectangle and a center point on the detected gate region.



5. 🧪 Mask and Output
The function returns:

The position error between the gate and the image center.

The binary mask (for debugging or visualization).

The annotated frame.


### **📘 Reference:**

[Color Thresholding in OpenCV](https://docs.opencv.org/3.4/da/d97/tutorial_threshold_inRange.html)

[Connected Components with Stats](https://docs.opencv.org/3.4/d3/dc0/group__imgproc__shape.html)

