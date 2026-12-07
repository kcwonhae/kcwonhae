<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=111111&height=210&text=CHAEWON%20KIM&fontSize=48&fontColor=FFFFFF&fontAlignY=39&desc=Artificial%20Intelligence%20%26%20Electronic%20Systems&descSize=15&descAlignY=64" width="100%" alt="Chaewon Kim"/>

<br>

**Computer Vision · Machine Learning · Embedded AI**

Sookmyung Women's University, Seoul, Korea

[![GitHub](https://img.shields.io/badge/GitHub-kcwonhae-111111?style=flat-square&logo=github&logoColor=white)](https://github.com/kcwonhae)
![Researcher](https://img.shields.io/badge/Undergraduate-Researcher-444444?style=flat-square)

</div>

<br>

## About Me

I am an undergraduate student majoring in Artificial Intelligence Engineering and double majoring in Intelligent Electronic Systems at Sookmyung Women's University.

My interests lie in computer vision, machine learning, and embedded systems. I particularly enjoy working with real-world data and integrating AI models into practical applications.

I am currently conducting undergraduate research at ABEL, working on ultrasonic signal analysis and machine learning-based material characterization.

<br>

## Education & Research

| Institution | Program / Position | Period |
| :--- | :--- | :--- |
| Sookmyung Women's University | B.S. in Artificial Intelligence Engineering | Present |
| Sookmyung Women's University | Double Major in Intelligent Electronic Systems | Present |
| ABEL, Sookmyung Women's University | Undergraduate Researcher | Mar 2026 – Present |

**Research Advisor:** Prof. Seunghyun Song (송승현)

<br>

## Research Interests

- Computer Vision & Object Tracking
- Machine Learning & Signal Processing
- Embedded AI & Intelligent Systems
- AI Model Evaluation & Optimization
- AI Agent Security

<br>

## Technical Skills

### Languages

<img src="https://skillicons.dev/icons?i=python,c,cpp,js,html,css&theme=dark" alt="Programming Languages"/>

### Machine Learning & Computer Vision

<img src="https://skillicons.dev/icons?i=opencv,sklearn&theme=dark" alt="Machine Learning Tools"/>

![YOLO](https://img.shields.io/badge/YOLO-111111?style=flat-square)
![ByteTrack](https://img.shields.io/badge/ByteTrack-111111?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-111111?style=flat-square)
![CNN](https://img.shields.io/badge/CNN-111111?style=flat-square)
![Random Forest](https://img.shields.io/badge/Random%20Forest-111111?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-111111?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-111111?style=flat-square&logo=pandas&logoColor=white)

### Embedded Systems

<img src="https://skillicons.dev/icons?i=raspberrypi,arduino&theme=dark" alt="Embedded Systems"/>

![Jetson Nano](https://img.shields.io/badge/NVIDIA%20Jetson%20Nano-111111?style=flat-square&logo=nvidia&logoColor=76B900)

### Development & Tools

<img src="https://skillicons.dev/icons?i=flask,git,github,vscode&theme=dark" alt="Development Tools"/>

<br>

## Research Experience

### Ultrasound-based Hydrogel Analysis

**Undergraduate Researcher · ABEL**

`Mar 2026 – Present`

Sookmyung Women's University  
Advisor: Prof. Seunghyun Song (송승현)

My research focuses on analyzing ultrasonic reflection signals to investigate the physical and chemical properties of hydrogels using machine learning.

- Collected and preprocessed ultrasonic reflection signals under different experimental conditions.
- Extracted signal features for machine learning-based classification.
- Compared CNN and Random Forest models and investigated their performance differences.
- Improved classification performance through feature engineering and model selection.
- Investigated the relationship between hydrogel composition, cross-link density, and ultrasonic responses.
- Conducted additional experiments involving swelling behavior, laser cutting, and frequency-dependent signal analysis.

#### Experimental Results

| Model | Test Accuracy | Macro F1-score |
| :--- | :---: | :---: |
| Random Forest | 94.83% | 0.9483 |

`Python` `Signal Processing` `Machine Learning` `Experimental Research`

<br>

## Selected Projects

| Project | Role | Period |
| :--- | :--- | :--- |
| **AI Door** | Vision Developer | Nov 2026 – Present |
| **SCENE:SEOUL** | Team Lead | Sep 2026 – Dec 2026 |
| **JIKIMI** | Team Lead | 2026 |
| **ZETA: DIRECTOR'S CUT** | Developer | Dec 2026 |
| **Autonomous Robot** | Developer | Mar 2024 – Nov 2024 |
| **Business Model Development** | Team Lead | Summer 2024 |
| **Pedestrian Detection** | Developer | May 2023 – Nov 2023 |
| **Arduino Buzzer Wire Game** | Developer | 2023 |

<br>

### 01. AI Door

![Status](https://img.shields.io/badge/Status-Ongoing-356859?style=flat-square)
![Role](https://img.shields.io/badge/Role-Vision%20Developer-111111?style=flat-square)

**Nov 2026 – Present**

An intelligent automatic door system that uses pedestrian tracking and movement patterns to determine whether a person intends to enter.

- Implemented pedestrian detection and ID tracking using YOLO11n and ByteTrack.
- Collected pedestrian trajectory data for different movement scenarios.
- Developed rule-based intent classification using recent trajectory information.
- Worked on custom object detection for strollers and boxes.
- Integrated vision-based decisions with automatic door control logic.
- Evaluated false activations during lateral movement and approach-and-leave scenarios.

#### Initial Evaluation

| Scenario | Result |
| :--- | :--- |
| Frontal Approach | 10 / 10 successful detections |
| Lateral Movement | 1 false activation in 27 cases |

`YOLO11n` `ByteTrack` `OpenCV` `Python` `Raspberry Pi`

<br>

### 02. SCENE:SEOUL

![Status](https://img.shields.io/badge/Status-Completed-444444?style=flat-square)
![Role](https://img.shields.io/badge/Role-Team%20Lead-111111?style=flat-square)

**Sep 2026 – Dec 2026**

A web platform for discovering exhibitions, performances, pop-up stores, and cultural events in Seoul.

I led a four-member team throughout the semester, coordinating the overall service structure, development process, and final integration.

- Led project planning, task allocation, and development coordination.
- Developed the home, recommendation, map, and personal calendar features.
- Implemented scroll-driven video transitions and interactive interfaces.
- Designed shared data structures and coding conventions.
- Integrated external APIs, event data, and user interaction features.
- Managed GitHub collaboration and integrated individual contributions into the final service.

[View Repository](https://github.com/kcwonhae/SCENE_SEOUL_PROJECT_final)

`JavaScript` `HTML` `CSS` `JSON` `REST API` `GitHub`

<br>

### 03. JIKIMI

![Role](https://img.shields.io/badge/Role-Team%20Lead-111111?style=flat-square)

**2026**

A behavior-based security system designed to detect potentially malicious actions performed by AI agents.

- Designed behavioral scenarios and extracted risk-related features.
- Constructed a dataset of 1,000 simulated normal and malicious scenarios.
- Developed a Random Forest-based risk classification model.
- Implemented a Flask-based risk engine and monitoring dashboard.
- Evaluated the model using 200 additional unseen scenarios.
- Analyzed false positives and identified limitations of the detection approach.

#### Model Performance

| Accuracy | Precision | Recall | F1-score |
| :---: | :---: | :---: | :---: |
| 87.0% | 79.37% | 100% | 88.5% |

`Python` `Random Forest` `Flask` `AI Security` `Chrome Extension`

<br>

### 04. ZETA: DIRECTOR'S CUT

![Role](https://img.shields.io/badge/Role-Developer-111111?style=flat-square)

**Dec 2026**

A Chrome extension designed to support the story creation and revision process within ZETA.

The project was developed as a technical assignment, with an emphasis on improving the existing user experience.

- Analyzed the existing service and identified opportunities to improve the authoring workflow.
- Designed a side-panel interface for story planning, testing, and revision.
- Implemented episode management, selective application of AI-generated content, and version history.
- Developed validation and testing features for narrative consistency.
- Documented the design decisions, implementation process, and test cases.

[View Repository](https://github.com/kcwonhae/zeta-directors-cut)

`JavaScript` `Chrome Extension` `Manifest V3` `HTML` `CSS`

<br>

### 05. Autonomous Robot

![Role](https://img.shields.io/badge/Role-Developer-111111?style=flat-square)

**Mar 2024 – Nov 2024**

An autonomous robot project integrating computer vision and embedded computing.

- Worked with NVIDIA Jetson Nano for on-device object detection.
- Participated in the development of autonomous navigation features.
- Integrated vision-based information with robot control.
- Tested the system and investigated issues during hardware and software integration.

`Jetson Nano` `Computer Vision` `Embedded Systems` `Robotics`

<br>

### 06. Business Model Development

![Role](https://img.shields.io/badge/Role-Team%20Lead-111111?style=flat-square)

**Summer 2024**

**KingoSpring — Business Model Development**

Participated in a business model development program based on the autonomous robot project.

While my role in the original engineering project was developer, I took on the team lead role during the business model development program.

- Led the team during the business model development process.
- Reviewed potential users and practical applications of the technology.
- Refined the product concept and business model.
- Explored how the engineering project could be developed into a viable product.

`Business Model` `Product Planning` `Team Leadership`

<br>

### 07. Pedestrian Detection

![Role](https://img.shields.io/badge/Role-Developer-111111?style=flat-square)

**May 2023 – Nov 2023**

A Raspberry Pi-based pedestrian detection system designed to control lighting according to pedestrian movement.

- Implemented pedestrian detection and tracking.
- Connected detection results to lighting control.
- Integrated software with embedded hardware.
- Presented the project at the university's Electronics Engineering Symposium in late 2023.

`Raspberry Pi` `Computer Vision` `Embedded Systems`

<br>

### 08. Arduino Buzzer Wire Game

![Role](https://img.shields.io/badge/Role-Developer-111111?style=flat-square)

**2023**

A simple interactive wire-loop game built using Arduino and a buzzer.

- Implemented contact detection using a wire-loop circuit.
- Connected the detection circuit to an audible buzzer.
- Presented the project alongside the pedestrian detection system at the university's Electronics Engineering Symposium in late 2023.

`Arduino` `Circuit Design` `Embedded Systems`

<br>

## Awards

| Date | Award |
| :--- | :--- |
| Nov 2024 | Outstanding Project Award — Electronics Engineering Symposium |
| Nov 2024 | Encouragement Award — Startup Club Competition |
| Apr 2024 | Encouragement Award — ICT Convergence Project Competition |

<br>

## Project Timeline

| Year | Experience |
| :---: | :--- |
| **2026** | ABEL Undergraduate Research, AI Door, JIKIMI, SCENE:SEOUL, ZETA: DIRECTOR'S CUT |
| **2024** | Autonomous Robot, KingoSpring Business Model Development, Engineering Competitions |
| **2023** | Pedestrian Detection, Arduino Buzzer Wire Game, Electronics Engineering Symposium |

<br>

## GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=kcwonhae&show_icons=true&theme=github_dark&hide_border=true&hide_rank=true&cache_seconds=86400" alt="GitHub Statistics"/>

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kcwonhae&layout=compact&theme=github_dark&hide_border=true&langs_count=6&cache_seconds=86400" alt="Most Used Languages"/>

</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=111111&height=65&section=footer" width="100%" alt="Footer"/>

</div>
