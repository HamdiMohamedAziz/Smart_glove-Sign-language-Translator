# 🧤 SmartGlove – Intelligent Sign Language Translation Glove

An embedded wearable system that helps deaf and hard-of-hearing people communicate with non-signers by recognizing hand gestures and translating them into text.

**Final Year Engineering Project (PFE – Projet de Fin d'Études)**
National Engineering School of Monastir (ENIM) – 2026

<p align="center">
  <img src="SmartGlove_final_prototype.png" alt="SmartGlove Final Prototype" width="65%">
</p>

---

## 🎯 Project Objective

The objective of this project is to develop a smart wearable glove capable of recognizing predefined sign language gestures and translating them into written words.

The system combines flex sensors, inertial measurement, embedded electronics, Bluetooth Low Energy communication, and machine learning to provide a practical communication solution.

## ⚙️ How It Works

The glove captures finger bending and hand orientation/motion using five flex sensors and a GY-85 IMU connected to an ESP32.

The sensor data is transmitted via Bluetooth Low Energy (BLE) to the **LiveSign** mobile application, where a machine learning model recognizes the performed gesture. Recognized words are displayed in the app and can be chained into a phrase. In the other direction, a message typed or dictated in the app can be sent back to the glove's OLED screen, so the non-signer can reply.

**System workflow:**

Flex Sensors + IMU → ESP32 → BLE → LiveSign App → AI Gesture Recognition → Recognized Word / Phrase

App message → BLE → ESP32 → OLED Display

### LiveSign Mobile Application

<p align="center">
  <img src="livesign_recognized_gesture.jpg" alt="LiveSign app showing the recognized gesture 'need' and the built phrase" width="30%">
</p>

The app displays the recognized word in real time, builds a phrase word by word, and lets the user send a written message to the glove's OLED display.

## 🧰 Hardware Components

| Component | Function |
|---|---|
| ESP32 DevKit V1 | Main microcontroller, sensor acquisition, and BLE communication |
| 5 × Flex Sensors | Measure finger bending |
| GY-85 IMU | Measure hand orientation and motion (I²C) |
| OLED Display (128×64) | Display messages sent from the app |
| MT3608 Boost Converter | Boost battery voltage to 5 V |
| Li-ion Battery | Portable power supply |
| Custom PCB | Electronic integration |
| 3D-Printed Enclosure | Protects the electronics mounted on the back of the hand |

---

## 🛠️ Hardware Development

### 1. PCB Design – KiCad

A custom two-layer PCB was designed in KiCad to integrate the ESP32, flex-sensor connections (with their resistors), IMU connector, boost converter, power input, and display interface.

**PCB Layout:**

<p align="center">
  <img src="pcb_layout.png" alt="PCB Layout in KiCad" width="70%">
</p>

**3D PCB Visualization (front and back):**

<p align="center">
  <img src="pcb_3d_Front.png" alt="PCB Front 3D View" width="40%">
  <img src="pcb_3d_Back.png" alt="PCB Back 3D View" width="40%">
</p>

### 2. Manufacturing Files – Gerber Export

The following files were exported from KiCad: front copper (`F_Cu.gbr`), back copper (`B_Cu.gbr`), drill file (`.drl`), and board outline (`Edge_Cuts.gbr`).

<p align="center">
  <img src="Gerber%20Files.png" alt="Gerber and drill files exported from KiCad" width="80%">
</p>

### 3. PCB Manufacturing Preparation – LPKF CircuitPro

The Gerber and drill files were imported into LPKF CircuitPro to define the board outline, drilling, and isolation milling toolpaths.

**PCB milling setup:**

<p align="center">
  <img src="PCB%20milling%20setup%20in%20LPKF%20CircuitPro.png" alt="PCB milling setup in LPKF CircuitPro" width="80%">
</p>

**Isolation milling monitoring:**

<p align="center">
  <img src="circuitpro_isolation_milling_monitoring.jpg" alt="Isolation milling toolpaths monitored in CircuitPro" width="45%">
</p>

### 4. PCB Fabrication – LPKF ProtoMat S104

The PCB was fabricated using an LPKF ProtoMat S104 milling machine controlled from CircuitPro.

<p align="center">
  <img src="circuitpro.jpg" alt="LPKF ProtoMat S104 with its control computer" width="75%">
</p>

<p align="center">
  <img src="milling.jpg" alt="Board being milled on the ProtoMat S104" width="75%">
</p>

**Fabricated PCB (top and bottom layers):**

<p align="center">
  <img src="pcb_milled.png" alt="Fabricated two-layer PCB" width="80%">
</p>

### 5. Assembly and Final Prototype

The components were soldered on the PCB and integrated with the glove sensors, microcontroller, and power supply inside a 3D-printed enclosure.

<p align="center">
  <img src="SmartGlove_final_prototype.png" alt="SmartGlove prototype: closed enclosure (left) and open enclosure showing the electronics (right)" width="80%">
</p>

## 🤖 Machine Learning Development

A Random Forest classifier was developed for gesture recognition.

### Dataset

- **Vocabulary:** 20 gesture classes: *I, always, bad, deaf, don't like, drink, eat, father, fine, hi, like, mother, need, no, please, see, thank you, tomorrow, yes, you*.
- **Size:** about 160–177 samples per class (roughly 3,330 samples in total), a well-balanced dataset.
- **Features:** measurements from the five flex sensors and the GY-85 IMU.
- **Data processing:** Pandas and StandardScaler.
- **Split:** 666 samples held out for testing.

<p align="center">
  <img src="number%20of%20samples%20per%20class%201.png" alt="Number of samples per gesture class" width="60%">
</p>

### Model Training

- **Algorithm:** Random Forest Classifier.
- **Optimization:** GridSearchCV.
- **Hyperparameter search:** 144 parameter combinations.
- **Cross-validation:** 5-fold.

### Model Evaluation

| Metric | Result |
|---|---:|
| Number of gesture classes | 20 |
| Test samples | 666 |
| Cross-validation accuracy | 97.97% |
| Test accuracy | **98.35%** |
| Correctly classified test samples | 655 / 666 |
| Classes with no misclassified sample | 14 / 20 |

### Confusion Matrix

<p align="center">
  <img src="Confusion%20Matrix.png" alt="Gesture Recognition Confusion Matrix" width="85%">
</p>

The model performs strongly across all 20 classes. The most frequent error is the "father" gesture being predicted as "mother" (3 samples). The remaining errors are isolated single-sample confusions (for example "deaf" → "always", "don't like" → "bad"/"eat", "drink" → "eat", "fine" → "father", "need" → "yes").

---

## 💻 Software and Development Tools

| Category | Technologies |
|---|---|
| Embedded Development | ESP32, Arduino IDE, C++ |
| Mobile Application | LiveSign (BLE) |
| PCB Design | KiCad |
| PCB Manufacturing | LPKF CircuitPro, LPKF ProtoMat S104 |
| Communication | Bluetooth Low Energy (BLE), I²C |
| Machine Learning | Python, Pandas, Scikit-learn |
| Model Optimization | GridSearchCV, Random Forest |
| Data Processing | StandardScaler |

## 🚀 Possible Improvements

- Expand the vocabulary with additional gestures.
- Improve recognition of visually similar gestures (e.g., "father" / "mother").
- Move from word-by-word to continuous gesture and sentence recognition.
- Improve real-time performance.
- Extend mobile application functionality.
- Extend text-to-speech integration.

## 🔒 Project Confidentiality

The source code, electronic schematics, and original datasets are not publicly available due to project confidentiality requirements.

This repository presents the project concept, hardware development process, prototype photographs, and machine learning evaluation results.

---

## 👤 Author

**Mohamed Aziz Hamdi**
Electrical Engineering Graduate – National Engineering School of Monastir (ENIM), Tunisia – 2026

- LinkedIn: [Mohamed Aziz Hamdi](https://www.linkedin.com/in/mohamed-aziz-hamdi-387398369/)
- GitHub: [HamdiMohamedAziz](https://github.com/HamdiMohamedAziz)
