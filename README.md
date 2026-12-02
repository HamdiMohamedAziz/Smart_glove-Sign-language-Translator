
## 🤖 Machine Learning Development

A machine learning approach based on the Random Forest classifier was developed to recognize the 20 predefined hand gestures.

### 1. Gesture Dataset Distribution

The dataset was collected by recording sensor measurements corresponding to different hand gestures using five flex sensors and the GY-85 IMU.

- **Vocabulary:** 20 gesture classes.
- **Data acquisition:** Multiple recording sessions for each gesture.
- **Features:** Five flex sensor measurements and IMU data.
- **Data processing:** Pandas and StandardScaler.

**Number of Samples per Gesture Class:**

<p align="center">
  <img src="gesture_dataset_distribution.png"
       alt="Number of Samples per Gesture Class"
       width="90%">
</p>

### 2. Model Training

- **Algorithm:** Random Forest Classifier.
- **Optimization:** GridSearchCV.
- **Hyperparameter search:** 144 parameter combinations.
- **Cross-validation:** 5-fold cross-validation.

### 3. Model Evaluation

The trained model was evaluated using a separate test dataset.

| Metric | Result |
|---|---:|
| Gesture classes | 20 |
| Test samples | 666 |
| Cross-validation accuracy | 97.97% |
| Test accuracy | **98.35%** |
| Perfectly classified classes | 17 / 20 |

**Confusion Matrix:**

<p align="center">
  <img src="wqa.jpg"
       alt="Random Forest Confusion Matrix"
       width="85%">
</p>

The model achieved strong classification performance. The main observed confusion involved the "father" and "need" gestures.

---

## 📱 Mobile Application – Real-Time Gesture Recognition

The LiveSign mobile application communicates with the smart glove through Bluetooth Low Energy (BLE) and displays the recognized gestures.

**Real-Time Gesture Recognition:**

<p align="center">
  <img src="livesign_recognized_gesture.png"
       alt="LiveSign application displaying the recognized gesture need"
       width="45%">
</p>

The application displays the recognized word "need", demonstrating the interaction between the wearable hardware and the mobile recognition interface.
