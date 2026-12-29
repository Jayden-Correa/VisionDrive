<div align="center">

# 🚘 VisionDrive
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jayden-Correa/VisionDrive/blob/main/Road_Lane_Detection_CV_Theory_CCP.ipynb)
### Intelligent Lane Detection & Vehicle Lane Change Warning System

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/YOLOv8-Object_Detection-8A2BE2?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ByteTrack-Object_Tracking-00A67E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white"/>

<br><br>

**Bridging classical computer vision and deep learning to understand road environments.**

<br>

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jayden-Correa/VisionDrive/blob/main/Road_Lane_Detection_CV_Theory_CCP.ipynb)

[Overview](#-overview) •
[Features](#-key-features) •
[Workflow](#-system-workflow) •
[Technologies](#-technology-stack) •
[Getting Started](#-getting-started) •
[Author](#-author)

</div>

---

## 🧠 Overview

**VisionDrive** is a Computer Vision-based project designed to analyze road footage and understand the surrounding driving environment.

The system combines traditional image-processing techniques with pretrained deep learning models to identify road lane boundaries, detect and track vehicles, classify their relative lane positions, and generate warnings for possible lane changes.

Unlike approaches relying entirely on deep learning, VisionDrive combines classical computer vision with modern object detection and tracking.

> **Project Type:** Computer Vision  
> **Development Environment:** Google Colab  
> **Programming Language:** Python  
> **Application:** Educational driving-scene analysis

---

## 🎯 Project Objectives

- Detect road lane boundaries from driving footage.
- Understand the fundamentals of classical computer vision.
- Apply image preprocessing and feature extraction.
- Detect vehicles using pretrained YOLOv8.
- Track vehicles across consecutive frames.
- Estimate vehicle positions relative to lane boundaries.
- Identify possible lane changes.
- Generate annotated output videos and statistical summaries.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🛣️ Lane Detection

- Grayscale conversion
- Gaussian smoothing
- Canny edge detection
- Region of interest masking
- Hough line transformation
- Lane boundary estimation

</td>
<td width="50%">

### 🚗 Vehicle Detection

- YOLOv8 Nano detection
- Vehicle classification
- Confidence scores
- Bounding boxes
- Multi-object tracking
- Unique vehicle IDs

</td>
</tr>
<tr>
<td width="50%">

### ⚠️ Lane Change Analysis

- Relative lane classification
- Vehicle position monitoring
- Lane history tracking
- Possible lane-change detection
- Visual warning messages

</td>
<td width="50%">

### 📊 Performance Analysis

- Vehicle count
- Detection confidence
- Processing speed
- Frame statistics
- Event summaries
- Annotated video export

</td>
</tr>
</table>

---

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[Road Video Input] --> B[Frame Extraction]

    B --> C[Grayscale Conversion]
    C --> D[Gaussian Blur]
    D --> E[Canny Edge Detection]
    E --> F[Region of Interest]
    F --> G[Hough Line Detection]
    G --> H[Lane Boundary Estimation]

    B --> I[YOLOv8 Vehicle Detection]
    I --> J[ByteTrack Object Tracking]

    H --> K[Relative Lane Classification]
    J --> K

    K --> L[Lane History Analysis]
    L --> M[Possible Lane Change Detection]
    M --> N[Visual Warning System]
    N --> O[Annotated Output Video]
    O --> P[Statistics and Visualization]

    style A fill:#6d28d9,color:#fff
    style H fill:#2563eb,color:#fff
    style I fill:#9333ea,color:#fff
    style J fill:#9333ea,color:#fff
    style M fill:#ea580c,color:#fff
    style O fill:#15803d,color:#fff
```

---

## 🔍 How It Works

<details>
<summary><b>01 — Grayscale Conversion</b></summary>
<br>

The original colored road frame is converted into grayscale to simplify image processing and reduce unnecessary color information.

</details>

<details>
<summary><b>02 — Gaussian Blur</b></summary>
<br>

Gaussian smoothing reduces image noise and helps suppress unwanted details before edge detection.

</details>

<details>
<summary><b>03 — Canny Edge Detection</b></summary>
<br>

The Canny algorithm extracts significant intensity changes from the image, helping identify potential road lane markings.

</details>

<details>
<summary><b>04 — Region of Interest</b></summary>
<br>

A polygonal mask focuses the analysis on the road area while reducing irrelevant edges from the surrounding environment.

</details>

<details>
<summary><b>05 — Hough Line Detection</b></summary>
<br>

The probabilistic Hough transform identifies candidate line segments. These segments are processed to estimate the left and right lane boundaries.

</details>

<details>
<summary><b>06 — YOLOv8 Vehicle Detection</b></summary>
<br>

A pretrained YOLOv8 Nano model identifies vehicles and generates bounding boxes, class labels, and confidence scores.

</details>

<details>
<summary><b>07 — ByteTrack Vehicle Tracking</b></summary>
<br>

ByteTrack associates detected vehicles across consecutive frames and assigns tracking IDs to monitor their movement over time.

</details>

<details>
<summary><b>08 — Lane Classification and Warnings</b></summary>
<br>

Vehicle positions are compared against the estimated lane boundaries. Changes in relative lane classification are monitored to identify possible lane-change events and display visual warnings.

</details>

---

## 🛠️ Technology Stack

<div align="center">

| Technology | Purpose |
|:---:|:---|
| **Python** | Core programming language |
| **OpenCV** | Image and video processing |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **YOLOv8 Nano** | Pretrained vehicle detection |
| **ByteTrack** | Multi-object tracking |
| **Google Colab** | Development and execution |
| **Jupyter Notebook** | Interactive experimentation |
| **FFmpeg** | Video playback conversion |

</div>

---

## 📂 Repository Structure

```text
VisionDrive/
│
├── Road_Lane_Detection_CV_Theory_CCP.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Getting Started

### Option 1 — Google Colab (Recommended)

Click the button below to open the project directly in Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jayden-Correa/VisionDrive/blob/main/Road_Lane_Detection_CV_Theory_CCP.ipynb)

1. Open the notebook.
2. Upload a driving video when prompted.
3. Run the cells sequentially.
4. Install the required dependencies.
5. Allow the detection and tracking process to complete.
6. View the generated output video and statistics.

### Option 2 — Clone the Repository

```bash
git clone https://github.com/Jayden-Correa/VisionDrive.git
```

```bash
cd VisionDrive
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

> The notebook uses Google Colab-specific upload functions and file paths. Google Colab is recommended unless these are adapted for local execution.

---

## 📦 Dependencies

The main external packages used by the project include:

```text
numpy
opencv-python
matplotlib
ultralytics
lapx
PyYAML
ipython
```

The notebook also uses pretrained YOLOv8 weights and ByteTrack tracking configuration.

---

## 📊 Project Output

The system is designed to generate:

- Detected lane boundaries
- Vehicle bounding boxes
- Vehicle class labels
- Tracking IDs
- Relative lane positions
- Possible lane-change warnings
- Vehicle statistics
- Processing performance information
- Annotated output video

The notebook targets up to three minutes of input footage, depending on the available video duration.

---

## 🧪 Computer Vision Concepts Applied

| Concept | Application |
|---|---|
| Grayscale Conversion | Image simplification |
| Gaussian Filtering | Noise reduction |
| Canny Edge Detection | Edge extraction |
| Image Masking | Region of interest |
| Hough Transform | Line detection |
| Deep Learning | Vehicle detection |
| Object Tracking | Vehicle movement monitoring |
| Spatial Analysis | Relative lane classification |
| Temporal Analysis | Lane-change identification |

---

## ⚠️ Limitations

- Performance depends on visible road markings.
- Shadows and lighting can affect edge detection.
- Curved roads may reduce line-estimation reliability.
- Vehicle occlusion may affect tracking.
- Tracking IDs may occasionally change.
- Detection confidence is not equivalent to lane-change accuracy.
- The system has not been independently validated against labelled lane-change ground truth.

**This project is an educational prototype and must not be used as a real-world driving safety system.**

---

## 🔮 Future Improvements

- [ ] Improve curved-road lane detection
- [ ] Add lane segmentation models
- [ ] Improve temporal lane smoothing
- [ ] Add weather-resistant processing
- [ ] Evaluate on labelled driving datasets
- [ ] Export lane-change events to CSV
- [ ] Develop a Streamlit dashboard
- [ ] Optimize real-time performance
- [ ] Add a local video-upload interface

---

## 📚 Acknowledgements

- [OpenCV](https://opencv.org/)
- [Ultralytics YOLO](https://docs.ultralytics.com/)
- [ByteTrack](https://github.com/FoundationVision/ByteTrack)
- [Google Colab](https://colab.research.google.com/)
- [NumPy](https://numpy.org/)
- [Matplotlib](https://matplotlib.org/)

---

<div align="center">

## 👨‍💻 Author

### Jayden Correa

**AI & Data Science Student**

Exploring Artificial Intelligence, Machine Learning,
Deep Learning and Computer Vision.

<a href="https://github.com/Jayden-Correa">
<img src="https://img.shields.io/badge/GitHub-Jayden--Correa-181717?style=for-the-badge&logo=github"/>
</a>

<br><br>

**Developed for educational and academic purposes.**

<sub>VisionDrive — Understanding Roads Through Computer Vision.</sub>

</div>
