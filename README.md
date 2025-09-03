# Fall Detection Wearable using IMU Sensor  

A **wearable device** designed to detect falls in elderly individuals using an **IMU sensor (MPU6050)**.  
The device uses **machine learning algorithms** (Random Forest, KNN) to classify movements into normal gait, abnormal gait, and fall events, and sends **real-time alerts to caregivers** via Bluetooth.  

---

## Motivation  
- The global elderly population is projected to reach **2 billion by 2050**.  
- Falls are one of the leading causes of **injury, hospitalization, and mortality** in the elderly.  
- Many elderly individuals have health conditions (diabetes, heart disease, hypertension) that make recovery from falls harder.  
- There is a strong need for **non-intrusive, accurate, and real-time fall detection systems** for elder safety.  

---

## Problem Statement  
**“Elderly individuals face high fall risks, but existing detection methods lack accuracy, requiring a better solution for real-time monitoring.”**  

---

## Objectives  
- Detect falls in elderly individuals using **accelerometer and gyroscope data** from IMU.  
- Send alerts immediately to caregivers upon fall detection.  
- Apply **Random Forest and KNN algorithms** for classification of:  
  - Normal Gait  
  - Abnormal Gait  
  - Fall Events  
- Achieve at least **90% accuracy** in real-time fall detection.  

---

## Methodology  
1. **Motion Data Collection**  
   - IMU Sensor (MPU6050) captures acceleration and orientation data from the elderly person.  
2. **Data Transmission & Processing**  
   - Integrated **Lilypad Arduino (ESP32)** processes raw sensor data.  
   - Data is sent via **Bluetooth module** for further analysis.  
3. **Feature Extraction**  
   - Key motion features (sudden acceleration, tilt angle, orientation changes) are extracted.  
4. **Machine Learning Classification**  
   - Extracted features are classified using ML models (Random Forest, KNN).  
   - Categories:  
     - Normal gait  
     - Abnormal gait  
     - Fall detected  
5. **Alert System**  
   - If a fall is detected, the system triggers the **alert module**.  
   - An alert is sent via Bluetooth to the **caretaker’s device** for immediate action.  

---

## Components & Tools  

### Hardware  
- IMU Sensor (MPU6050)  
- Lilypad Arduino (ESP32)  
- Li-Ion Battery  
- Bluetooth Module  
- Jumper Wires  

### Software  
- Arduino IDE (sensor programming & microcontroller integration)  
- Python (Machine Learning models: Random Forest, KNN)  

---

## Expected Outcome  
- A **real-time fall detection wearable device**.  
- **90%+ accuracy** in differentiating normal gait, abnormal gait, and falls.  
- Immediate alerts sent to caregivers for quick medical intervention.  
- Comfortable, non-intrusive wearable device for elderly use.  

---

## Future Scope  
- Integration with **mobile health monitoring apps**.  
- Cloud storage for long-term gait and fall data analysis.  
- Incorporation of **deep learning models** for predictive fall detection.  

---

## References  
- Nutsathaporn Chanasorn et al. *Human Fall Prediction and Detection Using Low Price IMU Sensor.* IEEE ECICE, 2022.  
- Nari, M. Irwan et al. *A simple design of wearable device for fall detection with accelerometer and gyroscope.* IEEE ISESD, 2016.  
- Mohammed, Safa Hussein et al. *A mathematical model for fall detection prediction in elderly people.* IEEE Sensors Journal, 2023.  
- Mini Project Presentation (Dept. of Medical Electronics, DSCE, 2024–2025).  
