# 🌱 Smart Automatic Irrigation System

   An Arduino-based system that automatically controls a water pump based on soil moisture level.

## 📌 Project Overview

The Smart Irrigation System monitors soil moisture using an analog sensor and automatically turns the water pump ON or OFF using a relay module.

The system also displays real-time status on a 16x2 I2C LCD screen.

   This project is ideal for:

   - Agriculture automation

   - Home gardening

   - Academic mini/major projects

## 🧠 How It Works

-- Soil moisture sensor reads analog value from A0.

-- If soil is dry → Pump turns ON.

-- If soil is wet → Pump turns OFF.

-- LCD displays:

-- Pump Status

-- Moisture Level (HIGH / MID / LOW)

-- Hysteresis logic prevents relay damage by avoiding rapid switching.

## 🛠 Components Required
- Component	Quantity
- Arduino Uno/Nano	1
- Soil Moisture Sensor	1
- 1-Channel Relay Module	1
- 16x2 I2C LCD	1
- Water Pump	1
- Jumper Wires As required

## 🔌 Pin Configuration
- Module	Arduino Pin
- Soil Moisture Sensor	A0
- Relay IN	D2
- LCD (I2C)	SDA, SCL
- Relay VCC	5V
- Relay GND	GND
  
🔄 Relay Details

The 1-Channel Relay Module has:

🔹 Control Side (3 Pins)
     VCC , GND , IN (Connected to D2)
  
🔹 Output Side (3 Terminals)
     COM , NO (Used for Pump) , NC

Total Pins: 6

## ✨ Features

✔ Automatic Water Pump Control

✔ LCD Real-Time Monitoring

✔ Relay Protection using Hysteresis

✔ Low Cost & Easy Implementation

✔ Beginner Friendly
