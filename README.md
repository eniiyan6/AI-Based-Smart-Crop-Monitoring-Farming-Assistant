# AI-Based Smart Crop Monitoring & Farming Assistant

![Status](https://img.shields.io/badge/Hardware-In%20Progress-orange)
![Research Paper](https://img.shields.io/badge/Paper-Submitted%20(Under%20Review)-blue)
![Event](https://img.shields.io/badge/Hackathon-HACKZEN%20'26-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

A low-cost smart agriculture prototype designed during **HACKZEN ’26** that combines **AI-based crop disease detection**, **soil NPK & environmental monitoring**, and **automated irrigation / fertilizer dosing**.

> **Project Status:**
> - **Architecture, Diagrams & Presentation:** Completed
> - **Physical Hardware Prototype:** In progress (not yet fully assembled/calibrated)
> - **Research Paper:** Submitted to an international conference (not yet published)

---

## Table of Contents
1. [Problem Statement](#problem-statement)
2. [Proposed Solution](#proposed-solution)
3. [System Diagrams & Presentation](#system-diagrams--presentation)
4. [Working Principle](#working-principle)
5. [Hardware & Software Stack](#hardware--software-stack)
6. [Proposed Farmer Dashboard](#proposed-farmer-dashboard)
7. [Expected Outcomes](#expected-outcomes)
8. [Safety & Calibration Notes](#safety--calibration-notes)
9. [Current Progress](#current-progress)
10. [Repository Files](#repository-files)
11. [License](#license)

---

## Problem Statement

Farmers often face delayed detection of crop issues and inefficient resource use:
- **Crop diseases:** Leaf diseases may be missed until symptoms become severe and visible.
- **Nutrient imbalance:** Low or unbalanced Nitrogen (N), Phosphorus (P), and Potassium (K) levels hurt crop growth and yield.
- **Manual monitoring:** Repeated field inspections and fertilizer dosing decisions take significant time and effort.
- **Connectivity limits:** Many rural areas have limited or unreliable internet, requiring simple, actionable local/edge recommendations.

**Goal:** Build a low-cost smart farming system using sensors, cameras, and AI to monitor crop health and field conditions in real time and provide practical recommendations for irrigation, crop protection, and dosing.

---

## Proposed Solution

1. **Crop Disease Website (AI Vision):** A webcam or camera captures a crop leaf image. An AI image classification model predicts a possible disease class and displays simple care guidance.
2. **NPK & Environmental Soil Monitoring:** An RS485 NPK sensor measures Nitrogen (N), Phosphorus (P), and Potassium (K) levels, alongside optional soil moisture, temperature, humidity, and light sensors.
3. **Automatic Fertilizer & Irrigation Control:** An ESP32 / ESP32-S3 compares calibrated readings with crop-specific targets and controls a relay-driven dosing pump or solenoid valve.

---

## System Diagrams & Presentation

### Block Diagram
![Smart Agriculture System Block Diagram](<Smart Agriculture System Block Diagram.png>)

### Circuit Diagram (Cirkit Designer)
![Circuit Diagram](<circuit_image.png>)

> A full project presentation deck is also included in this repository: [`AI_Smart_Crop_Monitoring_Farming_Assistant_Updated.pptx`](<AI_Smart_Crop_Monitoring_Farming_Assistant_Updated.pptx>).

---

## Working Principle

1. **Capture Leaf:** The webcam (or ESP32-CAM) takes or uploads a clear crop-leaf image.
2. **Detect Disease:** The AI model outputs a likely disease class and confidence score, showing care guidance (intended as first-pass guidance, not a guaranteed diagnosis).
3. **Read Nutrients & Soil Data:** The NPK sensor sends N, P, and K values to the ESP32 controller (along with moisture/DHT22/LDR readings where connected).
4. **Check Crop Targets:** The controller compares calibrated readings against crop-stage targets and dosing safety limits.
5. **Dose Carefully:** If a verified deficiency or dry-soil condition is met, a relay/driver activates the dosing pump or valve for a measured duration and logs the action.

---

## Hardware & Software Stack

### Hardware Components
| Category | Components |
| :--- | :--- |
| **Main Controller** | ESP32 development board / ESP32-S3 |
| **Imaging** | Webcam (connected to computer/laptop) or ESP32-CAM module |
| **Soil & Environment Sensors** | RS485 NPK soil sensor (+ RS485-to-TTL converter if required), Capacitive Soil Moisture Sensor v2.0, DHT22 / AM2302 (temperature & humidity), LDR (light intensity module) |
| **Display** | OLED display or 16×2 / 20×4 I2C LCD |
| **Actuation** | Relay / driver module controlling a water pump, fertilizer dosing pump, or solenoid valve |
| **Power Supply** | Battery / Power Bank (5V / 12V as required by sensors and pump) |

### Software & Planned Stack
| Layer | Tools / Technologies |
| :--- | :--- |
| **Embedded Firmware** | ESP32 code (C/C++) reading NPK via Modbus RTU and driving relays/displays |
| **AI Model** | Image classification model trained for target crops and leaf diseases |
| **Web Frontend** | HTML / CSS / JavaScript dashboard for image capture, readings, and alerts |
| **Backend** | Python (e.g., Flask) or similar web framework connecting the AI model and ESP32 |

---

## Proposed Farmer Dashboard

Planned sections in the web interface (*currently a design mockup pending live AI & ESP32 integration*):
- **Leaf Disease Detection:** Upload or webcam capture with prediction result and general care advice.
- **Live Soil NPK Levels:** Real-time readout fields for N, P, and K.
- **Fertilizer Control:** Current controller status and controlled/logged dosing actions.
- **History & Alerts:** Logs of past readings, disease predictions, and fertilizer applications.

---

## Expected Outcomes

- Quick first-pass analysis of crop leaf images via a simple web interface.
- Continuous tracking of soil nutrient (NPK) and environmental levels.
- Reduced guesswork in fertilizer dosing and irrigation when properly calibrated.
- Centralized logging of sensor readings, predictions, and dosing actions.
- Modular design that can easily expand with additional soil and weather sensors.

---

## Safety & Calibration Notes

- **Use measured limits:** Automatic fertilizer dosing must rely on calibrated sensors, crop-specific nutrient targets, and strictly timed/measured doses. NPK readings alone do not determine every fertilizer requirement.
- **Pre-build verification:** Always verify the exact NPK sensor operating voltage, Modbus RTU register map, and pump flow rate before powering the full hardware setup.

---

## Current Progress

- [x] Problem statement, architecture, and system block diagrams designed
- [x] Circuit layout created in Cirkit Designer
- [x] HACKZEN ’26 project presentation completed
- [x] Research paper drafted and submitted to an international conference (awaiting review/publication)
- [ ] Full physical hardware assembly & sensor calibration
- [ ] Live integration between the AI disease-detection website and ESP32 backend

---

## Repository Files

- `README.md` — Project documentation
- `Smart Agriculture System Block Diagram.png` — System overview block diagram
- `circuit_image.jpg` — Cirkit Designer wiring/circuit diagram
- `AI_Smart_Crop_Monitoring_Farming_Assistant_Updated.pptx` — HACKZEN ’26 presentation deck
- `LICENSE` — MIT License

---

## License

This project is licensed under the [MIT License](LICENSE).
