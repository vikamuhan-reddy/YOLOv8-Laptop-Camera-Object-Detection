# YOLOv8 Object Detection Using Laptop Camera

YOLOv8 Object Detection Using Laptop Camera is a computer vision project that captures images through a laptop webcam and detects objects using the YOLOv8 deep learning model.

This project demonstrates real-time image acquisition, image processing, and object detection using Python, OpenCV, and Ultralytics YOLOv8 in an Anaconda Jupyter Notebook environment.

## Aim

To access the laptop camera, capture an image after a 5-second delay, and detect objects in the captured image using YOLOv8.

## Features

- Accesses the laptop camera using OpenCV.
- Captures an image after a 5-second delay.
- Displays the captured image.
- Performs object detection using YOLOv8.
- Identifies objects with bounding boxes and class labels.
- Displays the final detected image.
- Supports testing with three different scenes.

## Technologies Used

- **Python** – Main programming language.
- **OpenCV (cv2)** – Camera access and image capturing.
- **YOLOv8** – Deep learning model for object detection.
- **Ultralytics** – YOLO model implementation.
- **Matplotlib** – Image visualization.
- **Anaconda** – Python environment management.
- **Jupyter Notebook** – Experiment execution.

## Requirements

- Anaconda
- Jupyter Notebook
- Laptop with a working camera
- Python
- Internet connection for downloading the YOLOv8 model weights (first-time setup)

## Installation

Install the required libraries in your Anaconda environment:

```bash
pip install opencv-python ultralytics matplotlib
```

## Implementation Steps

### 1. Import Libraries

Import the required libraries for camera access, image processing, visualization, and object detection.

```python
import cv2
import matplotlib.pyplot as plt
from ultralytics import YOLO
import time
```

### 2. Access the Laptop Camera

Use OpenCV's `VideoCapture()` function to access the laptop webcam.

### 3. Capture an Image

Wait for 5 seconds and capture an image from the laptop camera.

Save the captured image for further processing.

### 4. Display the Captured Image

Display the original captured image using Matplotlib.

### 5. Load the YOLOv8 Model

Load the pretrained YOLOv8 model using the Ultralytics library.

```python
model = YOLO("yolov8n.pt")
```

### 6. Perform Object Detection

Pass the captured image to the YOLOv8 model to identify objects.

The model detects objects and generates:
- Bounding boxes
- Object class labels
- Confidence scores

### 7. Display the Detected Image

Display the final output with bounding boxes and labels around the detected objects.

## Algorithm

```text
       Start
         |
         v
  Import Libraries
         |
         v
  Access Laptop Camera
         |
         v
   Wait for 5 Seconds
         |
         v
    Capture Image
         |
         v
  Display Original Image
         |
         v
   Load YOLOv8 Model
         |
         v
  Perform Object Detection
         |
         v
  Draw Bounding Boxes
     and Labels
         |
         v
 Display Detected Image
         |
         v
        Stop
```

## Student Task

Perform the object detection experiment using three different scenes.

| Scene | Description |
|---|---|
| Scene 1 | Detect objects present on a study table. |
| Scene 2 | Detect objects in a room environment. |
| Scene 3 | Detect objects using a different camera view. |

For each scene:
1. Capture an image using the laptop camera.
2. Apply YOLOv8 object detection.
3. Display the original image.
4. Display the detected image with bounding boxes and labels.
5. Save the output image.

## Project Structure

```text
YOLOv8-Object-Detection/
│
├── images/
│   ├── scene1.jpg
│   ├── scene2.jpg
│   └── scene3.jpg
│
├── outputs/
│   ├── detected_scene1.jpg
│   ├── detected_scene2.jpg
│   └── detected_scene3.jpg
│
├── YOLOv8_Object_Detection.ipynb
│
└── README.md
```

## Output

<img width="737" height="547" alt="image" src="https://github.com/user-attachments/assets/5edbb309-66a1-4160-a2d7-eea6dea52a33" />
<img width="720" height="560" alt="image" src="https://github.com/user-attachments/assets/f633bc3e-3064-4b71-bef3-c241a4a7843d" />


## Applications

- Real-time object detection.
- Smart surveillance systems.
- Automated object identification.
- Computer vision applications.
- Robotics and intelligent systems.

## Conclusion

This experiment demonstrates object detection using YOLOv8 and a laptop webcam. OpenCV is used to capture images, while the pretrained YOLOv8 model identifies objects and displays them with bounding boxes and labels.

The experiment provides practical experience with image acquisition, deep learning-based object detection, and computer vision using Python.

## GitHub Reference

[Ultralytics YOLO – Official GitHub Repository](https://github.com/ultralytics/ultralytics)

**Platform:** Anaconda + Jupyter Notebook

**Model:** YOLOv8 (YOLOv8n pretrained model)
