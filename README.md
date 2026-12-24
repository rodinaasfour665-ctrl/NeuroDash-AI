<div align="center">

# NeuroDash AI

### Real-Time Gesture-Controlled 3D Runner

Play beyond the keyboard — combining computer vision, machine learning and interactive 3D graphics.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Gesture%20Tracking-0097A7)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikitlearn)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?logo=flask)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?logo=threedotjs)
![Accuracy](https://img.shields.io/badge/Accuracy-88%25-success)

</div>

## Overview

NeuroDash AI is a three-lane railway runner that translates webcam-based gestures into real-time game actions. It combines facial landmark tracking, head-pose estimation, hand gesture recognition and a Random Forest research pipeline with a browser-based 3D game.

## Key Features

- Real-time head and hand gesture tracking using MediaPipe and OpenCV.
- Three-dimensional runner with obstacles, coins, increasing speed and local high scores.
- Rule-based direct head control and keyboard fallback.
- Random Forest training, evaluation and live prediction workflow.
- Neutral calibration, gesture smoothing and repeated-action prevention.
- Local webcam processing and Flask Server-Sent Events (SSE).

## Gesture Controls

| Action | Head gesture | Hand gesture | Keyboard |
|---|---|---|---|
| Move left | Tilt left | Index + middle fingers | Left arrow |
| Move right | Tilt right | Index finger | Right arrow |
| Jump | Chin up | Open palm | Up arrow |
| Slide | Chin down | Closed fist | Down arrow |
| Continue | Neutral | Neutral | No input |

## System Architecture

```mermaid
flowchart TD
    A[Webcam] --> B[OpenCV Frame Capture]
    B --> C[MediaPipe Face Mesh]
    B --> D[MediaPipe Hands]
    C --> E[Feature Extraction and Head Pose]
    E --> F[Neutral Calibration]
    F --> G[Direct Angle-Based Recognition]
    F --> H[Random Forest Prediction]
    D --> I[Hand Pose Recognition]
    G --> J[Gesture Commands]
    H --> J
    I --> J
    J --> K[Flask SSE Backend]
    K --> L[Three.js Game Engine]
    M[Keyboard Input] --> L
```

The diagram describes the available code paths, including the independent Random Forest workflow. The supplied web menu currently exposes hand control and a direct head-control path labeled Random Forest; the label does not match the backend mode.

## Machine Learning Pipeline

1. Collect labeled head gestures across participants and sessions.
2. Extract normalized facial geometry and head-pose features.
3. Calibrate against a neutral pose.
4. Train a Random Forest classifier with mirrored feature augmentation.
5. Evaluate recognition using accuracy, precision, recall, F1-score and a confusion matrix.
6. Apply temporal consistency and neutral re-arming for live commands.

## Model Performance

The archived evaluation uses participants 01–04 for training and participant 05 for testing (500 samples).

| Metric | Result |
|---|---:|
| Accuracy | 88.00% |
| Macro Precision | 88.01% |
| Macro Recall | 88.00% |
| Macro F1-score | 87.67% |
| Gesture classes | 5 |

<div align="center">
  <img src="results/confusion_matrix.png" alt="Head gesture classification confusion matrix" width="520" />
</div>

These are frame-level results from a single held-out participant, not a guarantee of accuracy for all users or live gameplay.

## Getting Started

Requirements: 64-bit Python 3.12, a webcam for gesture control, and a WebGL-enabled browser.

### Windows (CMD)

```cmd
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe GUI\app.py
```

Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) and select Start Game. Allow camera access or use the arrow keys. Press P or Escape to pause.

### Computer Vision Research CLI

```cmd
.venv\Scripts\python.exe computer_vision.py
```

The CLI supports dataset collection, model training, evaluation and live camera testing.

## Project Structure

```text
NeuroDash-AI/
├── GUI/
│   ├── app.py          # Flask server and camera streaming
│   ├── finger.py       # Hand gesture recognition
│   ├── game.js         # Three.js game logic
│   ├── index.html      # Game interface
│   ├── style.css       # Styling
│   └── assets/         # Graphics libraries, fonts and audio
├── computer_vision.py  # Head tracking and ML pipeline
├── results/            # Archived evaluation metrics and plots
├── requirements.txt
└── README.md
```

## Reproducibility & Limitations

- The supplied archive does not include the collected dataset or trained model. Direct and hand gesture recognition do not require the trained Random Forest model.
- The current training option uses all participants; reproducing the archived held-out evaluation requires restoring a participant-based split.
- Webcam tracking depends on lighting, visibility and camera positioning.
- The game is intended to run locally, not as a publicly hosted camera service.

## Credits

Built as a collaborative Computer Science project. Third-party assets include Three.js and Lilita One; their license notices are included in `GUI/assets/`.

---

<div align="center">
  <b>Computer Vision · Machine Learning · Human–Computer Interaction</b>
</div>
