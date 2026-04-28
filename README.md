# ESPHome mmWave Presence Sensor (ESP32-C3 + HLK-LD2410C)

ESPHome configuration for a compact, wall-mounted mmWave presence sensor based on the ESP32-C3 Super Mini and HLK-LD2410C radar module.

Designed for stable, real-time presence and motion detection with seamless Home Assistant integration.

---

## Features

- mmWave-based **presence + motion detection**
- Adjustable **detection distance (0.75m – 6m)**
- ~**±60° detection angle**
- Real-time tracking with zone tuning
- No soldering required (Dupont wires)
- Optimized for **USB-C powered setups**
- Fully compatible with **Home Assistant via ESPHome**

---

## Hardware

### Required Components
- ESP32-C3 Super Mini (ESP32-C6 / ESP32-S3 also supported)
- HLK-LD2410C mmWave sensor
- 4× female-to-female Dupont jumper wires:
  - 5V
  - GND
  - TX
  - RX
- USB-C power supply

---

## Wiring

| HLK-LD2410C | ESP32 |
|------------|------|
| 5V         | 5V   |
| GND        | GND  |
| TX         | RX   |
| RX         | TX   |

---

## Installation

1. Install ESPHome (via Home Assistant or CLI)
2. Copy the provided YAML configuration
3. Adjust:
   - WiFi credentials
   - Device name
4. Flash firmware to ESP32-C3
5. Add device to Home Assistant

---

## Configuration

- Detection range and sensitivity can be tuned in ESPHome
- HLK-LD2410C supports fine-grained presence detection zones
- Default config aims for stable indoor use

---

## Notes

- Sensor may reach ~70°C during operation (normal)
- Avoid blocking the front of the sensor
- Best performance when mounted facing open space

---

## 3D Printed Enclosure

This config is designed to work with a custom enclosure:
- Wall-mounted
- USB-C powered (no battery)
- Adjustable viewing angle (ball joint mount)

---

## 3D Models

Get the official enclosure here:  
https://cults3d.com/en/3d-model/gadget/presence-sensor-with-esphome-esp32-c3-hlk-ld2410c
