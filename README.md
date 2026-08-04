# 📡 Arduino Ultrasonic Radar Scanner

<p align="center">

🚀 **A Real-Time Radar Simulation using Arduino UNO, HC-SR04 Ultrasonic Sensor, Servo Motor & Processing IDE**

**Detect Objects | Measure Distance | Visualize in Real-Time**

</p>

---

## 📖 Project Overview

The **Arduino Ultrasonic Radar Scanner** is an embedded systems project that simulates the functionality of a radar system using an **HC-SR04 Ultrasonic Sensor** and a **Servo Motor**.

The ultrasonic sensor is mounted on the servo motor and scans the surrounding area by rotating between **15° and 165°**. During the scanning process, the sensor detects nearby objects and measures their distance.

The collected **angle and distance data** is transmitted from the Arduino to the **Processing IDE** through serial communication. Processing then converts this data into an interactive radar visualization, where detected objects are represented as **red points** on the radar display.

---

## 🎓 Project Details

- **Associated With:** Vellore Institute of Technology
- **Duration:** February 2024 – May 2024
- **Domain:** Embedded Systems | IoT | Arduino

---

## ✨ Features

- Real-time object detection
- Interactive radar visualization
- Servo-controlled scanning from **15° to 165°**
- Object detection within a **20 cm range**
- Arduino and Processing IDE integration
- Real-time serial communication
- Live visualization of detected objects
- Simple and easy-to-understand implementation

---

## 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| Arduino UNO | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| SG90 Servo Motor | 1 |
| Breadboard | 1 |
| Jumper Wires | As Required |
| USB Cable | 1 |

---

## 💻 Software & Technologies

- **Arduino IDE**
- **Processing IDE**
- **Embedded C / Arduino C++**
- **Serial Communication**
- **Sensor Interfacing**

---

## ⚙️ Working Principle

### Step 1: Servo Scanning

The **SG90 Servo Motor** rotates the HC-SR04 ultrasonic sensor between **15° and 165°** to scan the surrounding area.



### Step 2: Distance Measurement

The **HC-SR04 Ultrasonic Sensor** emits ultrasonic waves and receives the reflected waves from nearby objects to calculate their distance.



### Step 3: Data Processing

The Arduino processes the sensor readings and obtains the corresponding **angle and distance** of detected objects.



### Step 4: Serial Communication

The Arduino transmits the **angle and distance data** to the computer through serial communication.



### Step 5: Radar Visualization

The **Processing IDE** receives the serial data and converts it into a real-time radar visualization.



### Step 6: Object Detection

Detected objects are represented as **red points** on the radar interface, allowing the user to identify their approximate position and distance.



### Step 7: Continuous Scanning

The servo continuously scans the defined angular range, providing a real-time visualization of objects detected within the sensor's range.

---

## 📸 Hardware Setup

<p align="center">
<img width="568" height="611" alt="Arduino Ultrasonic Radar Hardware Setup" src="https://github.com/user-attachments/assets/9271bcf9-daca-4191-9c6d-154bf1301eb0" />
</p>

---

## 🔌 Circuit Diagram

<p align="center">
<img width="880" height="488" alt="Arduino Ultrasonic Radar Circuit Diagram" src="https://github.com/user-attachments/assets/828ee7eb-9b7d-48ff-b01f-42132080dcb1" />
</p>

---

## 📊 Radar Output

<p align="center">
<img width="577" height="335" alt="Arduino Ultrasonic Radar Output" src="https://github.com/user-attachments/assets/7d84b277-908c-46fb-b4b3-1446fbe2821f" />
</p>

---

## 📂 Project Structure

```text
Arduino-Ultrasonic-Radar-Scanner
│
├── Arduino_Code
│   └── RadarScanner.ino
│
├── Processing_Code
│   └── RadarDisplay.pde
│
├── Images
│   ├── radar_setup.jpg
│   ├── circuit_diagram.png
│   ├── output.png
│   └── working.gif
│
└── README.md
