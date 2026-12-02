
# 🧤 SmartGlove – Intelligent Sign Language Translation Glove

An embedded wearable system designed to facilitate communication between deaf and hard-of-hearing people and non-signers by recognizing hand gestures and translating them into text.

**Final Year Engineering Project (PFE)**  
National Engineering School of Monastir (ENIM) – 2026

<p align="center">
  <img src="SmartGlove_final_prototype.png" alt="SmartGlove Final Prototype" width="65%">
</p>

---

## 🎯 Project Objective

The objective of this project is to develop a smart wearable glove capable of recognizing predefined sign language gestures and translating them into written words.

The system combines flexible sensors, inertial measurement, embedded electronics, wireless communication, and machine learning to provide a practical communication solution.

## ⚙️ How It Works

The glove collects finger movements and hand orientation through five flex sensors and an IMU connected to an ESP32.

The acquired data is transmitted via Bluetooth Low Energy (BLE) to the LiveSign mobile application, where an AI model recognizes the performed gesture. The recognized word can then be displayed on the glove's OLED screen.

**System workflow:**

Flex Sensors + IMU → ESP32 → BLE → LiveSign App → AI Gesture Recognition → Recognized Word → OLED Display

## 🧰 Hardware Components

| Component | Function |
|---|---|
| ESP32 DevKit V1 | Main microcontroller and sensor acquisition |
| 5 × Flex Sensors | Measure finger bending |
| GY-85 IMU | Measure hand orientation and motion |
| OLED Display (128×64) | Display recognized words |
| MT3608 Boost Converter | Boost battery voltage to 5 V |
| Li-ion Battery | Portable power supply |
| Custom PCB | Electronic integration |
| 3D-Printed Enclosure | Protects wrist-mounted electronics |

---


## 🛠️ Hardware Development

### 1. PCB Design – KiCad

A custom two-layer PCB was designed using KiCad to integrate the ESP32, sensor connections, power supply, and display interface.

**PCB Layout:**

<p align="center">
  <img src="pcb_layout.png" alt="PCB Layout in KiCad" width="85%">
</p>

**3D PCB Visualization:**

<p align="center">
  <img src="pcb_3d_Front.png" alt="PCB Front 3D View" width="45%">
  <img src="pcb_3d_Back.png" alt="PCB Back 3D View" width="45%">
</p>

### 2. PCB Manufacturing Preparation – LPKF CircuitPro

After completing the PCB design, the manufacturing files were prepared using LPKF CircuitPro.

**PCB Milling Setup:**

<p align="center">
  <img src="circuitpro_milling_setup.png" alt="PCB milling setup in LPKF CircuitPro" width="80%">
</p>

**PCB Milling Toolpaths:**

<p align="center">
  <img src="pcb_milling_toolpaths.jpg" alt="PCB copper traces and milling toolpaths" width="80%">
</p>

### 3. PCB Fabrication – LPKF ProtoMat S104

The PCB was fabricated using an LPKF ProtoMat S104 milling machine.

<p align="center">
  <img src="milling.jpg" alt="LPKF ProtoMat S104 PCB milling machine" width="75%">
</p>

**Fabricated PCB:**

<p align="center">
  <img src="pcb_milled.png" alt="Fabricated two-layer PCB" width="80%">
</p>

### 4. PCB Assembly and Integration

The electronic components were assembled and integrated with the glove sensors, microcontroller, and power supply.

<p align="center">
  <img src="circuitpro.jpg" alt="PCB assembly and integration" width="75%">
</p>

### 5. Final Prototype

The completed prototype integrates the wearable glove, custom electronics, sensors, and display.

<p align="center">
  <img src="SmartGlove_final_prototype.png" alt="SmartGlove Final Prototype" width="80%">
</p>

## 🤖 Machine Learning Development

A machine learning approach based on the Random Forest classifier was developed for gesture recognition.

### Dataset

- **Vocabulary:** 20 predefined gesture classes.
- **Acquisition:** Approximately 50 trials per word.
- **Features:** Measurements collected from five flex sensors and the GY-85 IMU.
- **Data processing:** Pandas and StandardScaler.

### Model Training

- **Algorithm:** Random Forest Classifier.
- **Optimization:** GridSearchCV.
- **Hyperparameter search:** 144 parameter combinations.
- **Cross-validation:** 5-fold cross-validation.

### Model Evaluation

| Metric | Result |
|---|---:|
| Number of gesture classes | 20 |
| Test samples | 666 |
| Cross-validation accuracy | 97.97% |
| Test accuracy | **98.35%** |
| Perfectly classified classes | 17 / 20 |

### Confusion Matrix

<p align="center">
  <img src="wqa.jpg" alt="Gesture Recognition Confusion Matrix" width="85%">
</p>

The model achieved strong classification performance across the 20 gesture classes. Three test samples were misclassified, involving confusion between the "father" and "need" gestures.

---

## 💻 Software and Development Tools

| Category | Technologies |
|---|---|
| Embedded Development | ESP32, Arduino IDE, C++ |
| PCB Design | KiCad |
| PCB Manufacturing | LPKF ProtoMat S104, CircuitPro |
| Communication | Bluetooth Low Energy (BLE), I²C |
| Machine Learning | Python, Pandas, Scikit-learn |
| Model Optimization | GridSearchCV, Random Forest |
| Data Processing | StandardScaler |

## 🚀 Possible Improvements

- Expand the vocabulary with additional gestures.
- Improve recognition of visually similar gestures.
- Introduce continuous gesture and sentence recognition.
- Enhance real-time performance.
- Extend mobile application functionality.
- Explore text-to-speech integration.

## 🔒 Project Confidentiality

The source code, electronic schematics, and original datasets are not publicly available due to project confidentiality requirements.

This repository presents the project concept, hardware development process, prototype photographs, and machine learning evaluation results.

---

## 👤 Author

**Mohamed Aziz Hamdi**  
Electrical Engineering Graduate – National Engineering School of Monastir (ENIM), Tunisia – 2026

- LinkedIn: [Mohamed Aziz Hamdi](https://www.linkedin.com/in/mohamed-aziz-hamdi-387398369/)
- GitHub: [HamdiMohamedAziz](https://github.com/HamdiMohamedAziz)
