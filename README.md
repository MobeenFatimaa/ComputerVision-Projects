# ComputerVision-Projects

A collection of production-ready computer vision solutions and video analytics pipelines featuring custom **YOLOv8/YOLO11** object detection, **MediaPipe** pose tracking, and **OpenCV** image and video processing.

---
## Visual Demos

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./Workout%20Coach/assets/push_up_demo.gif" alt="Workout Coach Push-Up Demo" width="240" /><br />
      <sub><b>Workout Coach</b> (Push-Ups)</sub>
    </td>
    <td align="center" width="33%">
      <img src="./PoseTrack-Squat-Coach/assets/squat_demo1.gif" alt="PoseTrack Squat Demo" width="240" /><br />
      <sub><b>PoseTrack-Squat-Coach</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./YOLO-Traffic-Analyzer/assets/vehicle-counter-demo.gif" alt="YOLO Traffic Analyzer Demo" width="240" /><br />
      <sub><b>YOLO-Traffic-Analyzer</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./YOLOv8%20Helmet%20detection/assets/demo-video3.gif" alt="YOLOv8 Helmet Detection Demo" width="240" /><br />
      <sub><b>YOLOv8 Helmet Detection</b></sub>
    </td>
    <td colspan="2"></td>
  </tr>
</table>

---

## Projects Showcase

| Project | Domain | Key Technologies | Directory |
|:---|:---|:---|:---|
| **Workout Coach** | Multi-Exercise Coaching & Biomechanics HUD | MediaPipe, OpenCV, NumPy, Python | [`Workout Coach`](./Workout%20Coach) |
| **PoseTrack-Squat-Coach** | Pose Estimation & Rep Counting | MediaPipe, OpenCV, Python | [`PoseTrack-Squat-Coach`](./PoseTrack-Squat-Coach) |
| **YOLO-Traffic-Analyzer** | Vehicle Detection & Traffic Analytics | Ultralytics YOLO, OpenCV, Python | [`YOLO-Traffic-Analyzer`](./YOLO-Traffic-Analyzer) |
| **YOLOv8 Helmet Detection** | Safety Compliance & Object Detection | YOLOv8, OpenCV, Python | [`YOLOv8 Helmet detection`](./YOLOv8%20Helmet%20detection) |

---

## Project Overviews

### 1. Workout Coach

A real-time pose estimation and exercise analytics pipeline with a glassmorphic HUD, neon skeletal tracking, set-locking, and joint-angle waveforms.

**Key Features:**
- Multi-exercise classification and rep counting (squats, lunges, push-ups, dumbbell presses, bicep curls, shoulder presses, and forearm planks).
- Set-lock mechanism to reduce mid-set drift, plus `--exercise` and `--no-lock` CLI overrides.
- Frame-accurate plank hold tracking (`1.0 / fps`) and 4K inference downscaling (`--max-infer-width`).
- Responsive broadcast-style HUD with rep-flash pulses, depth bars, and live joint-angle waveforms.

**Directory:** [`Workout Coach`](./Workout%20Coach)

### 2. PoseTrack-Squat-Coach

A computer vision-based fitness coaching system that tracks human body landmarks to analyze squat movements and automatically count repetitions.

**Key Features:**
- Real-time human pose estimation.
- Automated body landmark tracking.
- Joint angle calculation for movement analysis.
- Squat repetition counting.
- Colored pose skeleton visualization.
- Exercise tracking and performance analytics.

**Directory:** [`PoseTrack-Squat-Coach`](./PoseTrack-Squat-Coach)

### 3. YOLO-Traffic-Analyzer

An intelligent video analytics pipeline designed to monitor road traffic, detect vehicles, and generate visual traffic insights using YOLO-based object detection and tracking.

**Key Features:**
- Multi-class vehicle detection.
- Real-time object tracking.
- Automated vehicle counting.
- Traffic video processing and analysis.
- Annotated video output.
- Visual demonstrations and GIF previews.

**Directory:** [`YOLO-Traffic-Analyzer`](./YOLO-Traffic-Analyzer)

### 4. YOLOv8 Helmet Detection

A deep learning-based safety compliance system developed using a custom-trained **YOLOv8n** model to detect helmet usage in images and video streams.

**Key Features:**
- Custom-trained YOLOv8n object detection model.
- Helmet and no-helmet classification.
- Image and video-based detection.
- Bounding box visualization.
- Safety compliance monitoring.

**Model Performance:**
- Overall mAP50: **84.7%**

**Directory:** [`YOLOv8 Helmet detection`](./YOLOv8%20Helmet%20detection)

---

## Repository Structure

```text
ComputerVision-Projects/
│
├── Workout Coach/
│   └── Multi-exercise pose coaching, set-locking, and HUD overlays
│
├── PoseTrack-Squat-Coach/
│   └── Squat pose estimation and repetition counting
│
├── YOLO-Traffic-Analyzer/
│   └── Vehicle detection and traffic analytics
│
├── YOLOv8 Helmet detection/
│   └── Helmet detection and safety compliance
│
├── LICENSE
└── README.md
```

---

## Getting Started

Follow these steps to access and run the projects.

### 1. Clone the Repository

```bash
git clone https://github.com/MobeenFatimaa/ComputerVision-Projects.git
```

### 2. Navigate to the Repository

```bash
cd ComputerVision-Projects
```

### 3. Choose a Project

Navigate to the project directory you want to run.

**Workout Coach**
```bash
cd "Workout Coach"
```

**PoseTrack-Squat-Coach**
```bash
cd PoseTrack-Squat-Coach
```

**YOLO-Traffic-Analyzer**
```bash
cd YOLO-Traffic-Analyzer
```

**YOLOv8 Helmet Detection**
```bash
cd "YOLOv8 Helmet detection"
```

### 4. Install Dependencies and Run

Check the individual project directory for its specific:

- `requirements.txt`
- Model weights.
- Configuration files.
- Installation instructions.
- Execution commands.

Follow the instructions provided in the respective project README.

---

## Technology Stack

| Category | Technologies |
|:---|:---|
| Programming Language | Python |
| Computer Vision | OpenCV, MediaPipe, NumPy |
| Object Detection | Ultralytics YOLOv8, YOLO11 |
| Deep Learning | PyTorch |
| Pose Estimation | MediaPipe Pose |
| Object Tracking | YOLO-based tracking |
| Video Processing | OpenCV |

---

## Core Areas of Expertise

- Object Detection
- Human Pose Estimation
- Multi-Object Tracking
- Real-Time Computer Vision
- Video Analytics
- Deep Learning
- Automated Object Counting
- Safety Compliance Detection
- Human Movement Analysis

---

## License

This repository is distributed under the **MIT License**. See the [LICENSE](./LICENSE) file for more information.

---

## Author

**Mobeen Fatima**

Machine Learning Specialist | Data Scientist | Computer Vision Developer

- **GitHub:** [@MobeenFatimaa](https://github.com/MobeenFatimaa)
- **Kaggle:** [@mobeenfatimah](https://www.kaggle.com/mobeenfatimah)
- **Portfolio:** [mobeenfatima.netlify.app](https://mobeenfatima.netlify.app/)

Building intelligent computer vision solutions through machine learning, deep learning, and practical AI applications.
