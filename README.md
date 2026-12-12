# AGRINOVA 🌱

### AI-Powered Crop Monitoring System Using Drone Imaging

**An intelligent agriculture monitoring solution integrating Drone Technology, Computer Vision, Edge AI, and Android Application Development.**

\<p align="center">   \<img src="docs/images/agrinova-banner.png" alt="Agrinova Project Banner" width="100%"> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge&logo=ultralytics&logoColor=black](https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge\&logo=ultralytics\&logoColor=black)" alt="YOLOv8">   \<img src="[https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge\&logo=opencv\&logoColor=white)" alt="OpenCV">   \<img src="[https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge\&logo=raspberrypi\&logoColor=white)" alt="Raspberry Pi">   \<img src="[https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge\&logo=android\&logoColor=white)" alt="Android"> \</p>

---

## 📌 Overview

**Agrinova** is an AI-powered crop monitoring project designed to help identify visible pest and disease symptoms through image-based analysis.

The system combines drone-based image acquisition, a YOLOv8 object detection model, Raspberry Pi-based image processing, and an Android application interface.

The objective is to make crop monitoring more accessible by connecting computer vision technology with an embedded computing platform and a mobile application.

The project focuses on crops such as:

- Grapes
- Sugarcane
- Tomato

### 🎯 Key Objectives

- Explore AI-based crop pest and disease detection.
- Develop a computer vision pipeline using YOLOv8.
- Integrate camera-based image acquisition with Raspberry Pi.
- Process and annotate images using OpenCV.
- Provide a live camera-streaming interface using Flask.
- Develop an Android application for crop monitoring.

---

## 🏗️ System Architecture

The proposed system connects image acquisition, AI processing, edge computing, and mobile monitoring.

```text
       AGRICULTURAL FIELD
               |
               v
        DRONE / CAMERA
               |
               v
         IMAGE CAPTURE
               |
               v
        RASPBERRY PI 5
               |
               v
       OPENCV PROCESSING
               |
               v
        YOLOv8 INFERENCE
               |
               v
      ANNOTATED IMAGE FRAME
               |
               v
        FLASK WEB SERVER
               |
               v
       ANDROID APPLICATION
               |
               v
        CROP MONITORING
```

*Note: This diagram represents the intended system workflow. Individual modules have different implementation and integration statuses.*

---

## ⚙️ Technology Stack

| Component          | Technology       | Purpose                          |
| ------------------ | ---------------- | -------------------------------- |
| AI Model           | YOLOv8           | Object detection                 |
| Programming        | Python           | AI and backend development       |
| Image Processing   | OpenCV           | Frame processing and annotation  |
| Edge Computing     | Raspberry Pi 5   | Camera and inference integration |
| Camera Interface   | Picamera2        | Camera frame acquisition         |
| Backend            | Flask            | HTTP video streaming             |
| Mobile Application | Android Java/XML | User interface                   |
| Development        | Jupyter Notebook | Model and data experimentation   |

---

## 🧠 AI-Based Detection

Agrinova uses the YOLOv8 object detection framework to identify target visual patterns in crop images.

### AI Development Workflow

1. Dataset collection and preparation.
2. Image annotation and label preparation.
3. YOLOv8 model training.
4. Model validation.
5. Detection output analysis.

### Model Evaluation

The following are the recorded validation metrics from an experimental model run:

| Metric    | Recorded Value |
| --------- | -------------: |
| Precision |          0.713 |
| Recall    |          0.718 |
| mAP\@50   |          0.745 |

**Inference confidence threshold:** 0.40

These metrics represent model validation results, not guaranteed real-world field accuracy. Performance depends on dataset quality, environmental conditions, and image quality.

---

## 🍓 Supported Crop Categories

The project explores crop monitoring for:

- Grapes
- Sugarcane
- Tomato

Disease-related dataset experiments include:

- Powdery Mildew
- Early Blight
- Downy Mildew

*The exact supported detection classes depend on the trained model and its dataset configuration.*

---

## 🍓 Raspberry Pi & Edge AI Integration

A Python-based camera processing and streaming module has been developed for Raspberry Pi.

### Processing Pipeline

```text
Picamera2
    |
    v
Frame Acquisition (640 x 480)
    |
    v
OpenCV Color Conversion
    |
    v
YOLOv8 Model Inference
    |
    v
Detection Annotation
    |
    v
Thread-Safe Frame Handling
    |
    v
Flask MJPEG Streaming
```

### Implemented Backend Endpoints

| Endpoint      | Function                        |
| ------------- | ------------------------------- |
| `/video_feed` | Streams annotated camera frames |
| `/status`     | Returns server running status   |

The streaming server uses Flask and serves the video feed over HTTP.

---

## 📱 Android Application

The Android application is developed using Java and XML layouts.

### Application Modules

- Language selection: English, Marathi, and Hindi.
- User login interface.
- User registration interface.
- Home navigation interface.
- Drone monitoring interface.
- Live-stream interface.
- Image gallery interface.

The Android application is a prototype. Some monitoring and analysis interfaces are still under development and should not be interpreted as fully integrated AI inference functionality.

---

## 📂 Repository Structure

```text
agrinova-ai-drone-pest-detection/
│
├── AI model Trained _collab/
│   ├── the pi code for detection and showing op on app  (1).py
│   ├── Untitled0.ipynb
│   └── Untitled3 changing label files(1).ipynb
│
├── App code for agrinova/
│   ├── MainActivity.java
│   ├── LoginActivity.java
│   ├── RegistrationActivity.java
│   ├── HomeActivity.java
│   ├── DroneFragment.java
│   ├── DroneCaptureFragment.java
│   ├── DroneStreamFragment.java
│   ├── DroneGalleryFragment.java
│   └── XML layout files
│
├── duplicate_backup/
│
├── docs/
│   └── images/
│
├── .gitignore
├── LICENSE
└── README.md
```

*This structure describes the current repository snapshot. The Android source snapshot does not yet include all files required for a complete standalone Android Studio build.*

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Vaishnavisawant27/Agrinova.git
cd Agrinova
```

### 2. Raspberry Pi Environment

Use a Raspberry Pi with a compatible camera module and Raspberry Pi OS.

Install the required system packages:

```bash
sudo apt update
sudo apt install -y python3-picamera2 python3-opencv python3-flask
```

Install Ultralytics in a compatible Python environment:

```bash
python3 -m pip install ultralytics
```

> Note: Raspberry Pi camera libraries and Python package environments may require compatible system configurations. Avoid mixing system-managed Python packages with an incompatible virtual environment.

### 3. Add the Trained Model

The Raspberry Pi detection script expects a model file named:

```text
best.pt
```

Place the trained YOLO model in the same directory from which the Python script is executed.

The model weights are not included in the current repository snapshot.

### 4. Run the Detection and Streaming Script

```bash
python3 "AI model Trained _collab/the pi code for detection and showing op on app  (1).py"
```

After the Flask server starts, access:

```text
http://<RASPBERRY_PI_IP>:8000/status
```

For the camera stream:

```text
http://<RASPBERRY_PI_IP>:8000/video_feed
```

Replace `<RASPBERRY_PI_IP>` with the actual Raspberry Pi IP address.

---

## 📊 Project Development Status

| Module                           | Current Status                                  |
| -------------------------------- | ----------------------------------------------- |
| YOLOv8 model experimentation     | Experimental model validation recorded          |
| Raspberry Pi camera integration  | Python implementation available                 |
| OpenCV image processing          | Implemented in detection script                 |
| Flask live-stream endpoint       | Implemented in detection script                 |
| Android UI                       | Partial prototype                               |
| Android live-stream integration  | Code available; end-to-end verification pending |
| Android gallery AI inference     | Not yet integrated                              |
| Complete drone-to-app validation | Pending verification                            |

---

## ⚠️ Current Limitations

Agrinova is an ongoing engineering project. The following limitations are acknowledged:

- Trained model weights are not currently included in the repository.
- The Android gallery and capture analysis modules do not yet use verified live model inference.
- Some application values are currently prototype or placeholder values.
- The Android image-capture endpoint requires backend integration and verification.
- Complete end-to-end drone, AI, and mobile application testing remains a development goal.

These areas provide opportunities for further development and improvement.

---

## 🔮 Future Scope

Potential future improvements include:

- Improved crop-specific detection models.
- Real-time GPS-tagged crop monitoring.
- Integration of genuine AI inference into Android image capture and gallery workflows.
- Secure user authentication.
- Crop health history and analytics dashboard.
- Cloud-based monitoring and data storage.
- Automated drone navigation and field coverage.
- More extensive field testing under different lighting and environmental conditions.

---

## 👨‍💻 Team & Contributions

**Project:** Agrinova – AI-Powered Crop Monitoring System

**Role:** Team Lead

The project involves work across:

- System architecture and project coordination.
- AI-based object detection.
- Image processing and computer vision.
- Raspberry Pi camera integration.
- Backend streaming implementation.
- Android application development.

Individual responsibilities should be attributed according to the work performed by each team member.

---

## 🏆 Recognition

Agrinova was developed as a team innovation project and received recognition at technical competitions, including:

- HackNova – Open Innovation Track Winner.
- Vision Expo-Tech – Winner.
- Vision Ideathon – Runner-up.

---

## 🤝 Contributing

Contributions, suggestions, and technical improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a pull request.

---

## 📄 License

This project is distributed under the license included in this repository. Refer to the `LICENSE` file for details.

---

## 📬 Contact

**Project:** Agrinova

**GitHub:** [Agrinova Repository](https://github.com/Vaishnavisawant27/Agrinova)

**Project Focus:** Robotics | Embedded Systems | Artificial Intelligence | Computer Vision | Smart Agriculture

---

\<p align="center">
&#x20; \<b>Building intelligent solutions for smarter agriculture. 🌱\</b>
\</p>

