# EXP-12-DIPT
# DIGITAL_IMAGE_PROCESSING_TECHNIQUES___EX12
# Experiment: Face and Eye Detection Using OpenCV Haar Cascade

## Student Details

## Name: Manikandan G

## Registration Number: 212225040224
## 1. Aim

To detect human faces in individual and group photographs using the Haar Cascade Classifier and detect eyes in the individual photograph using OpenCV. The input images and detection results are displayed in black and white (grayscale).

## 2. Software Requirements

- Python
- Jupyter Notebook
- OpenCV
- Matplotlib

## 3. Libraries Used

| Library | Purpose |
|---|---|
| OpenCV (`cv2`) | Image processing and face and eye detection |
| Matplotlib | Displaying input images and detection results |

## 4. Installation

First, uninstall existing OpenCV packages to avoid package conflicts.

```python
%pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless
```

## Install OpenCV:

```python
%pip install --no-cache-dir opencv-contrib-python
```

## Install the required OpenCV version:

```python
%pip install opencv-python==4.10.0.84
```

## Note: Install only one OpenCV distribution at a time. The final installation used for this experiment should be `opencv-python==4.10.0.84`. Restart the Jupyter kernel after installation.

## 5. Theory

### A. Haar Cascade Classifier

Haar Cascade is a machine learning-based object detection method used to identify objects such as human faces and eyes in images.

It uses Haar-like features to identify patterns of light and dark regions in an image. A trained classifier combines these features to detect objects.

In this experiment, Haar Cascade is used to detect faces in both individual and group photographs.

## Function:

```python
cv2.CascadeClassifier()
```

### B. Face Detection

Face detection identifies the location of human faces in an image.

The `detectMultiScale()` function detects faces at different scales and returns rectangular coordinates around the detected faces.

## Parameters used:

- `scaleFactor = 1.1`
- `minNeighbors = 5`
- `minSize = (30, 30)`

### C. Eye Detection

Eye detection identifies the eye regions inside a detected face.

In this experiment, eye detection is performed only on the individual photograph. The upper 60% of the detected face is selected to reduce false detections around the mouth and chin.

The Haar Cascade eye classifier used is:

```python
haarcascade_eye_tree_eyeglasses.xml
```

**Parameters used:**

- `scaleFactor = 1.05`
- `minNeighbors = 3`
- `minSize = (10, 10)`

### D. Grayscale Image Processing

Both input images are loaded directly in grayscale using:

```python
cv2.IMREAD_GRAYSCALE
```

Grayscale images contain intensity values instead of three separate color channels. This is suitable for Haar Cascade face and eye detection.

## 6. Procedure

1. Import OpenCV and Matplotlib libraries.
2. Read the individual photograph and group photograph in grayscale.
3. Check whether both images are loaded successfully.
4. Load the Haar Cascade face classifier.
5. Load the Haar Cascade eye classifier.
6. Create a function to detect faces in an image.
7. Apply face detection to the individual photograph.
8. Apply face detection to the group photograph.
9. Create a separate function for eye detection.
10. Detect the face in the individual photograph.
11. Extract the upper 60% of the detected face.
12. Apply eye detection to the extracted facial region.
13. Draw white rectangular bounding boxes around detected faces and eyes.
14. Display the original images, face detection results, and eye detection result using Matplotlib.

## 7. Algorithm

**Step 1:** Start.

**Step 2:** Import the required libraries.

**Step 3:** Read two input photographs in grayscale.

**Step 4:** Load the Haar Cascade face and eye classifiers.

**Step 5:** Detect faces in the individual photograph.

**Step 6:** Detect faces in the group photograph.

**Step 7:** Extract the upper 60% of the individual face.

**Step 8:** Detect eyes in the extracted facial region.

**Step 9:** Draw rectangular bounding boxes around the detected regions.

**Step 10:** Display all results using Matplotlib.

**Step 11:** Stop.

## 8. OpenCV Functions Used

| Function | Purpose |
|---|---|
| `cv2.imread()` | Reads the input images |
| `cv2.CascadeClassifier()` | Loads Haar Cascade classifiers |
| `cv2.data.haarcascades` | Provides the Haar Cascade XML directory |
| `cv2.detectMultiScale()` | Detects faces and eyes |
| `cv2.rectangle()` | Draws rectangular bounding boxes |
| `cv2.IMREAD_GRAYSCALE` | Reads images in grayscale |
| `plt.imshow()` | Displays images |
| `plt.subplot()` | Arranges multiple images |
| `plt.tight_layout()` | Adjusts the spacing between images |

# PYTHON PROGRAMMING:
## Code:
```
import cv2
import matplotlib.pyplot as plt
```
## Step 1: Read images in grayscale
```
image1 = cv2.imread(
    r"C:\Users\acer\OneDrive\Pictures\Screenshots\Screenshot 2026-12-06 102953.png",
    cv2.IMREAD_GRAYSCALE
)

image2 = cv2.imread(
    r"C:\Users\acer\Downloads\group.png",
    cv2.IMREAD_GRAYSCALE
)

if image1 is None or image2 is None:
    raise FileNotFoundError("Check image paths")

```
## Step 2: Load Haar Cascade classifiers
```
face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades +
    "haarcascade_frontalface_default.xml"
)

eye_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades +
    "haarcascade_eye_tree_eyeglasses.xml"
)

if face_cascade.empty() or eye_cascade.empty():
    raise RuntimeError("Cascade files not loaded")

```
## Step 3: Face detection
```
def detect_faces(gray_image):

    result = gray_image.copy()

    faces = face_cascade.detectMultiScale(
        gray_image,
        scaleFactor=1.1,
        minNeighbors=5,
        minSize=(30, 30)
    )

    print("Faces detected:", len(faces))

    for (x, y, w, h) in faces:

        cv2.rectangle(
            result,
            (x, y),
            (x+w, y+h),
            255,
            2
        )

    return result
```

##Step 4: Improved eye detection
```
def detect_eyes(gray_image):

    result = gray_image.copy()

    faces = face_cascade.detectMultiScale(
        gray_image,
        scaleFactor=1.1,
        minNeighbors=5,
        minSize=(30, 30)
    )

    for (x, y, w, h) in faces:

        # Extract upper 60% of face
        upper_face = gray_image[
            y:y + int(h * 0.60),
            x:x+w
        ]

        eye_roi = result[
            y:y + int(h * 0.60),
            x:x+w
        ]

        # Detect both eyes
        eyes = eye_cascade.detectMultiScale(
            upper_face,
            scaleFactor=1.05,
            minNeighbors=3,
            minSize=(10, 10)
        )

        print("Eyes detected:", len(eyes))

        # Draw rectangles
        for (ex, ey, ew, eh) in eyes:

            cv2.rectangle(
                eye_roi,
                (ex, ey),
                (ex+ew, ey+eh),
                255,
                2
            )

    return result

```
## Step 5: Detect faces in both images
```
face1 = detect_faces(image1)
face2 = detect_faces(image2)
```

## Step 6: Detect eyes only in individual image
```
eye1 = detect_eyes(image1)
```

## Step 7: Display output
```
plt.figure(figsize=(12, 16))
```
## INPUT IMAGES

```
plt.subplot(3, 2, 1)
plt.imshow(image1, cmap="gray")
plt.title("Input Image 1")
plt.axis("on")

plt.subplot(3, 2, 2)
plt.imshow(image2, cmap="gray")
plt.title("Input Group Image")
plt.axis("on")
```

## FACE DETECTION
```
plt.subplot(3, 2, 3)
plt.imshow(face1, cmap="gray")
plt.title("Face Detection - Individual")
plt.axis("on")

plt.subplot(3, 2, 4)
plt.imshow(face2, cmap="gray")
plt.title("Face Detection - Group")
plt.axis("on")
```

## EYE DETECTION
```
plt.subplot(3, 2, 5)
plt.imshow(eye1, cmap="gray")
plt.title("Eye Detection - Individual Only")
plt.axis("on")

plt.subplot(3, 2, 6)
plt.axis("off")

plt.tight_layout()
plt.show()
```
## Output:
<img width="1358" height="550" alt="image" src="https://github.com/user-attachments/assets/313c8d6c-7aa7-440c-8958-5e0fef0c67be" />
<img width="1367" height="592" alt="image" src="https://github.com/user-attachments/assets/61ac19ac-3d70-4c1e-839f-74f56f4f4110" />

## 9. Output

The experiment produces three main sections.

### 1. Input Images

Displays the individual photograph and group photograph in black and white.

### 2. Face Detection

Detects and highlights human faces using rectangular bounding boxes in both photographs.

### 3. Eye Detection

Detects and highlights eyes only in the individual photograph. The group photograph is not processed for eye detection.

## 10. Result

Thus, face detection was successfully performed on individual and group photographs using the Haar Cascade Classifier. Eye detection was also performed on the individual photograph by extracting the upper facial region. All input and processed images were displayed in grayscale using Matplotlib.

## 11. Conclusion

This experiment demonstrates the application of Haar Cascade Classifiers for face and eye detection using OpenCV. It helps understand grayscale image processing, object detection, facial region extraction, and bounding box visualization.




## License

This project is developed for educational purposes as part of Digital Image Processing (DIP).
