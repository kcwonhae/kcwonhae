
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=111111&height=180&text=CHAEWON%20KIM&fontSize=48&fontColor=FFFFFF&fontAlignY=39&desc=Artificial%20Intelligence%20%26%20Electronic%20Systems&descSize=15&descAlignY=68" width="100%" alt="Chaewon Kim"/>

**Computer Vision · Machine Learning · Embedded AI**

Sookmyung Women's University, Seoul, Republic of Korea

[![GitHub](https://img.shields.io/badge/GitHub-kcwonhae-111111?style=flat-square&logo=github&logoColor=white)](https://github.com/kcwonhae)
![Researcher](https://img.shields.io/badge/Undergraduate_Researcher-444444?style=flat-square)

</div>

## About Me

I am an undergraduate student majoring in Artificial Intelligence Engineering and double majoring in Intelligent Electronic Systems at Sookmyung Women's University.

As an undergraduate researcher at ABEL, I work on ultrasonic signal processing and machine learning-based material characterization. I enjoy investigating why models fail, improving their performance through experimentation, and integrating AI into practical systems.

## Education & Experience

| Institution | Program / Position | Period |
| :--- | :--- | :--- |
| Sookmyung Women's University | Artificial Intelligence Engineering | Expected Feb 2028 |
| Sookmyung Women's University | Double Major in Intelligent Electronic Systems | Present |
| ABEL Lab | Undergraduate Researcher | Mar 2026 – Present |

**Research Interests:** Computer Vision, Object Tracking, Signal Processing, Embedded AI, AI Agent Security

## Technical Skills

**Languages**

![Python](https://img.shields.io/badge/Python-333333?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-333333?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-333333?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-333333?style=flat-square&logo=javascript&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-333333?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-333333?style=flat-square&logo=css3&logoColor=white)

**Machine Learning & Computer Vision**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-333333?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-333333?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-333333?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-333333?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-333333?style=flat-square&logo=scipy&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-333333?style=flat-square)
![ByteTrack](https://img.shields.io/badge/ByteTrack-333333?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-333333?style=flat-square)

**Embedded Systems & Development**

![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-333333?style=flat-square&logo=raspberrypi&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson_Nano-333333?style=flat-square&logo=nvidia&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-333333?style=flat-square)
![NCNN](https://img.shields.io/badge/NCNN-333333?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-333333?style=flat-square&logo=flask&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-333333?style=flat-square&logo=git&logoColor=white)

---

## Research Experience

### 01. Machine Learning-Based Ultrasonic Hydrogel Classification

**Undergraduate Researcher · ABEL Lab**  
Apr 2026 – Aug 2026

Machine learning-based classification of hydrogel HA concentrations using ultrasonic reflection signals.

- Collected and processed 3,000 ultrasonic CSV files across four HA concentration classes (0%, 1%, 2%, and 3%).
- Investigated the limitations of full-waveform CNN classification and redesigned model inputs around the first reflected signal.
- Improved CNN accuracy from 27.5% to 87.5% in a 200-sample experiment through signal-focused preprocessing.
- Extracted 33 time-domain, frequency-domain, and envelope-based features using FFT, RMS, and Hilbert Transform.
- Selected Random Forest based on classification performance and feature interpretability.
- Developed a web-based inference tool that automates CSV preprocessing, feature extraction, and concentration prediction.

| Dataset | Features | Test Accuracy | Macro F1 |
| :---: | :---: | :---: | :---: |
| 3,000 | 33 | **94.83%** | **0.9483** |

`Python` `Scikit-learn` `SciPy` `Signal Processing` `CNN` `Random Forest`

[View Repository](https://github.com/kcwonhae/ha-concentration-classifier)

### 02. ML-Assisted Analysis of Responsive Hydrogels

**Undergraduate Researcher · ABEL Lab**  
ICFPE 2026 · International Conference Poster Co-author

Extended ultrasonic signal classification to pH-responsive hydrogels for wearable biochemical sensing.

- Applied signal preprocessing and 33-feature extraction to ultrasonic reflection data.
- Developed and evaluated a Random Forest-based pH classification model.
- Achieved 100% accuracy on a separate test set of 61 samples, with further independent validation needed.
- Contributed to experimental analysis, model development, and an international conference poster.

**Ongoing Research:** Hydrogel cross-link density, swelling behavior, laser-based sample preparation, and frequency-dependent ultrasonic response.

`Machine Learning` `Ultrasonic Signal Processing` `Experimental Research`

---

## Selected Projects

### 01. AI Door — On-Device Intelligent Door System

**Vision Developer · Team Project**  
Nov 2026 – Present

An intelligent automatic door that distinguishes pedestrians intending to enter from those simply passing by.

- Initiated the project by recruiting team members and took responsibility for computer vision development.
- Implemented pedestrian detection and ID tracking using YOLO11n and ByteTrack.
- Designed entry-intention logic based on pedestrian coordinates and movement trajectories.
- Trained custom object detection models and investigated false detections involving strollers, wheelchairs, and carried objects.
- Contributed to team-level inference optimization using NCNN and reduced input resolution on Raspberry Pi 4.
- Coordinated data interfaces between vision, system integration, and hardware components.

| Evaluation | Result |
| :--- | :--- |
| Initial Inference Speed | Below 3 FPS |
| Optimized Inference Speed | **6.5–7 FPS** |
| Frontal Approach | **10/10** successful activations |
| Lateral Movement | 1 false activation in 27 cases |

Results are based on initial scenario testing.

`YOLO11n` `ByteTrack` `OpenCV` `NCNN` `Raspberry Pi 4` `ESP32`

[View Repository](https://github.com/handsfree-door/ai-door)

### 02. JIKIME — AI Agent Behavior-Based Security

**Team Lead · Machine Learning Developer**  
2026

A machine learning-based security system for identifying potentially malicious AI agent behavior.

- Designed normal and malicious behavior scenarios and constructed a dataset of 1,000 simulated samples.
- Developed a Random Forest-based behavior classifier and evaluated it on 200 additional samples.
- Contributed to Flask-based risk assessment and monitoring functionality.
- Analyzed 26 false positives among 100 normal scenarios, identifying the need to improve detection precision.

| Accuracy | Precision | Recall | F1-score |
| :---: | :---: | :---: | :---: |
| **87.0%** | 79.37% | 100% | 88.5% |

`Python` `Random Forest` `Flask` `AI Agent Security`

[View Repository](https://github.com/kcwonhae/JIKIME)

### 03. SCENE:SEOUL — Cultural Event Discovery Platform

**Team Lead · Four-Member Team**  
Sep 2026 – Dec 2026

A web platform for discovering exhibitions, performances, pop-up stores, and cultural events in Seoul.

- Led service planning, frontend development, and final code integration.
- Developed main-page interfaces, pop-up event features, and recommendation functionality.
- Integrated external APIs and contributed to map and calendar features.
- Defined shared data structures and coordinated development across four team members.

`JavaScript` `HTML` `CSS` `JSON` `REST API`

[View Repository](https://github.com/kcwonhae/SCENE_SEOUL_PROJECT_final)

### 04. CLEAR BOT — Autonomous Cigarette Butt Detection Robot

**Developer · Team Project**  
Mar 2024 – Nov 2024

An autonomous robot combining embedded computer vision and navigation for urban waste detection.

- Participated in YOLO-based cigarette butt detection using NVIDIA Jetson Nano.
- Contributed to hardware selection, system design, and hardware-software integration.
- Participated in system testing and prototype demonstrations.
- Led the subsequent business model development process through the KingoSpring program.

**Awards:** Outstanding Project Award, Startup Club Competition Encouragement Award

`Jetson Nano` `YOLO` `LiDAR` `SLAM` `Robotics`

### 05. SMART POLE — Pedestrian Detection & Intelligent Lighting

**Developer · Team Project**  
2023 – 2024

An embedded vision system that adjusts lighting based on pedestrian position.

- Implemented pedestrian recognition using OpenCV and MediaPipe.
- Extracted pedestrian coordinates and connected vision outputs to servo motor control.
- Integrated camera-based recognition with Raspberry Pi hardware.

**Award:** ICT Convergence Project Competition Encouragement Award

`Python` `OpenCV` `MediaPipe` `Raspberry Pi`

### 06. Arduino Wire Game

**Developer**  
2023

An interactive wire-loop game using Arduino and electrical contact detection.

- Implemented contact detection and feedback through hardware and control logic.
- Exhibited the project at the university's Electronics Engineering Symposium.

`Arduino` `Circuit Design` `Embedded Systems`

---

## Conference Presentations

**ICFPE 2026 — International Conference Poster, Co-author**

*Machine Learning-Assisted Ultrasonic Analysis of Sonosensitizer-Loaded Responsive Hydrogels for Wearable Biochemical Sensing*

Contribution: ultrasonic signal analysis, feature engineering, machine learning model development, and experimental evaluation.

## Honors & Awards

| Date | Award | Project |
| :--- | :--- | :--- |
| Nov 2024 | Outstanding Project Award — Electronics Engineering Symposium | CLEAR BOT |
| Nov 2024 | Encouragement Award — Startup Club Competition | CLEAR BOT |
| Apr 2024 | Encouragement Award — ICT Convergence Project Competition | SMART POLE |

---

<div align="center">
<sub>Computer Vision · Machine Learning · Intelligent Systems</sub>
</div>
