# 💧 Smart Water Meter (IoT-Based)

## 📌 Overview
This project is an **IoT-based Smart Water Meter** designed to monitor water usage, environmental conditions, and safety parameters in real-time.  
It uses multiple sensors connected to an **ESP8266 microcontroller** and sends data to the **Blynk IoT platform**, enabling both **local LCD display** and **remote monitoring/control** via a mobile app.

---

## 🔍 Features
- Real-time water flow measurement using **YF-S201** flow sensor.
- Calculation and tracking of **total water consumption**.
- **DHT11** sensor for temperature and humidity readings.
- **MQ2** smoke and gas sensor for safety alerts.
- **Soil moisture sensor** for agricultural monitoring.
- **16x2 LCD** with I2C for instant on-site data display.
- Remote pump control through **Blynk mobile app**.
- Cloud connectivity for live data, logs, and alerts.

---

## 🧠 Learning Objectives
- Integrate multiple sensors into an IoT-based monitoring system.
- Use **Blynk** for creating a real-time dashboard and control interface.
- Apply microcontroller programming for **flow rate** and **total consumption** calculations.
- Combine environmental and safety monitoring into one system.
- Build a system suitable for **smart home** and **agriculture** applications.

---

## ⚙️ Hardware Components
- **ESP8266 (NodeMCU)** microcontroller
- **YF-S201** water flow sensor
- **DHT11** temperature & humidity sensor
- **MQ2** smoke/gas sensor
- **Soil moisture sensor**
- **16x2 LCD** with I2C module
- **Relay module** for pump control
- Jumper wires, breadboard, and power supply

---

## 💻 Software Components
- **Arduino IDE** for code development
- **Blynk App** for mobile dashboard
- **Blynk Cloud** for IoT communication
- Required Arduino libraries:
  - `Blynk`
  - `DHT sensor library`
  - `LiquidCrystal_I2C`

---

## ▶️ Run Instructions

### Hardware Setup
1. Connect components to the ESP8266:
   - YF-S201 → D7
   - DHT11 → D4
   - MQ2 → A0
   - Soil moisture → D5
   - Relay → D6
   - LCD (I2C) → SDA: D2, SCL: D1
2. Power the ESP8266 via USB or external adapter.

### Software Setup
1. Open the provided source code in Arduino IDE.
2. Install required libraries via Library Manager.
3. Update your **Wi-Fi credentials** and **Blynk Auth Token** in the code:
   ```cpp
   char ssid[] = "YourWiFiName";
   char pass[] = "YourWiFiPassword";
