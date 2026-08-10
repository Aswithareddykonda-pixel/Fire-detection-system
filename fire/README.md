# 🔥 Fire Detection System Using Python and OpenCV

## 📌 Overview

The Fire Detection System is a computer vision project developed using Python and OpenCV to identify possible fire regions from images or real-time video streams.

The system analyzes frames from a webcam, detects fire-like regions based on their color characteristics, calculates the percentage of the detected region, and generates an alert when the detected area crosses a predefined threshold.

This project demonstrates how computer vision can be applied to fire monitoring and early warning systems.

---

## 🎯 Objectives

The main objectives of this project are:

* Detect possible fire regions automatically.
* Process real-time webcam video.
* Identify fire-like colors using HSV color space.
* Calculate the percentage of fire-like regions.
* Display a visual fire warning.
* Provide a foundation for a real-time fire monitoring system.

---

## 🚀 Features

* Real-time webcam monitoring
* Fire-region detection
* HSV-based image segmentation
* Contour detection
* Fire-area calculation
* Visual alert
* Console alert
* Image-based simulation
* Simple and easy-to-understand implementation

---

## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn
* Computer Vision
* Image Processing

---

## 📂 Project Structure

```text
fire-detection-system/
│
├── data/
│   ├── fire/
│   └── no_fire/
│
├── models/
│
├── results/
│
├── src/
│   ├── fire_detection.py
│   └── train_model.py
│
├── simulation/
│   └── simulate.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/fire-detection-system.git
```

Move into the project directory:

```bash
cd fire-detection-system
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the System

Run the webcam detector:

```bash
python src/fire_detection.py
```

The webcam will open automatically.

Press:

```text
Q
```

to stop the application.

---

## 🧪 Simulation

The project also supports image-based testing.

Run:

```bash
python simulation/simulate.py
```

Enter the path of a test image:

```text
data/fire/fire1.jpg
```

The system will process the image and display the detection result.

---

## 🔬 Methodology

The system follows these steps:

```text
Camera / Image
      ↓
Image Acquisition
      ↓
HSV Conversion
      ↓
Fire Color Segmentation
      ↓
Noise Removal
      ↓
Contour Detection
      ↓
Fire Area Calculation
      ↓
Threshold Evaluation
      ↓
Fire Detection Result
```

---

## 📊 Result

The system produces two primary outputs:

### No Fire

```text
No Fire Detected
Fire Area: 0.25%
```

### Fire Detected

```text
!!! FIRE DETECTED !!!
Fire Area: 7.84%
```

The detected region is surrounded by a bounding box.

---

## 📈 Performance

The system can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* False Positive Rate
* False Negative Rate
* Detection Time

For a simple color-based detector, these values depend strongly on the test images, lighting conditions, camera quality, and selected thresholds. Therefore, performance metrics should be calculated from an actual labeled test dataset rather than being claimed in advance.

---

## 💡 Applications / Uses

The project can be used as a foundation for:

1. CCTV fire monitoring
2. Forest fire monitoring
3. Industrial safety systems
4. Warehouse monitoring
5. Smart building surveillance
6. Laboratory safety
7. Factory monitoring
8. Remote fire-alert systems
9. IoT-based fire monitoring
10. Smart city safety systems

---

## ⚠️ Limitations

The current version primarily uses fire-like color characteristics.

Therefore, it may produce false detections when it encounters:

* Strong sunlight
* Orange-colored objects
* Red lights
* Bright reflections
* Sunset scenes
* Similar-colored objects

It should not be treated as a certified fire-safety system.

---

## 🚀 Future Improvements

The project can be improved significantly by adding machine learning and deep learning.

### 1. CNN-based Fire Classification

Train a CNN using:

```text
Fire
No Fire
```

images.

### 2. YOLO Fire Detection

Use a YOLO-based object detector to detect actual flame regions.

### 3. Smoke Detection

Add a second model for detecting smoke.

```text
Camera
   ↓
Fire Detection
   +
Smoke Detection
   ↓
Decision System
   ↓
Alert
```

### 4. Mobile Application

Create an Android application that receives fire alerts.

### 5. IoT Integration

Connect the system to:

* Temperature sensors
* Smoke sensors
* ESP32
* Arduino
* Raspberry Pi

### 6. Email/SMS Alerts

When fire is detected, automatically send an alert to the responsible person.

### 7. Cloud Monitoring

Upload detection events to a cloud dashboard.

### 8. GPS Location

Add GPS coordinates to identify where the possible fire was detected.

---

## 🔮 Advanced Architecture

A future version can use:

```text
              Camera
                 ↓
          Video Processing
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
   Fire Detection     Smoke Detection
        ↓                 ↓
        └────────┬────────┘
                 ↓
          Decision Engine
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
      Alert          Cloud Dashboard
        ↓
   SMS / Email
```

---

## 🔐 Safety Note

This project is intended for educational and research purposes. A computer-vision prototype should not replace certified fire alarms, smoke detectors, or professional fire-safety systems.

---

## 📚 Learning Outcomes

After completing this project, students can learn:

* Python programming
* OpenCV
* Image processing
* HSV color space
* Computer vision
* Contour detection
* Real-time video processing
* Machine learning project structure
* Git and GitHub
* Model evaluation
* AI-based safety applications

---

## 👨‍💻 Author

**Your Name**

B.Tech – Artificial Intelligence and Data Science

---

## ⭐ Future Scope

The project can be converted into a complete AI-powered early fire warning system by combining computer vision, deep learning, IoT sensors, cloud computing, GPS, and automated emergency notifications.

---

## 📜 License

This project is intended for educational purposes.
