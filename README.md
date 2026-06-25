# 🚗 Smart Cooling Road System

An Arduino-based Smart City project designed to reduce road surface temperatures using an automatic mist cooling system.

---

# 📷 Project Preview

### Overall System
![Overall System](gk1.jpeg)

### Road Cooling Demonstration
![Road Cooling Demonstration](gk2.jpeg)

### Hardware Configuration
![Hardware Configuration](gk3.jpeg)

---

# 📖 Project Overview

This project was developed as part of a Smart City Creative Software Design project.

The system continuously monitors environmental conditions using multiple sensors and automatically activates a mist humidifier to cool the road surface when necessary. The goal is to reduce road surface temperatures during hot weather while minimizing unnecessary water consumption through intelligent sensor-based control.

---

# ✨ Features

- 🌡️ Temperature monitoring
- 💧 Humidity monitoring
- 🌫️ Fine dust (PM2.5) monitoring
- ☀️ Day/Night detection using a light sensor
- 💨 Automatic mist humidifier control
- 💡 RGB LED status indication
- 📟 Real-time LCD display
- 🔘 Push-button system control
- 📊 Sensor data averaging
- 🤖 Automatic environmental analysis

---

# 🛠 Hardware

- Arduino Uno
- DHT11 Temperature & Humidity Sensor
- PM2008 Fine Dust Sensor
- Light Sensor
- I2C LCD 16×2
- Humidifier Module (Mist Generator)
- Water Pump
- RGB LED
- Push Button
- Breadboard
- Jumper Wires

---

# 📚 Libraries

The following Arduino libraries are required.

- Wire
- LiquidCrystal_I2C
- DHT Sensor Library
- PM2008_I2C

---

# 🔌 Pin Configuration

| Device | Pin |
|--------|-----|
| DHT11 | D2 |
| Humidifier Module | D9 |
| RGB LED (Red) | D5 |
| RGB LED (Green) | D6 |
| RGB LED (Blue) | D10 |
| Push Button | D7 |
| Light Sensor | A2 |
| LCD (I2C) | SDA / SCL |
| PM2008 (I2C) | SDA / SCL |

---

# ⚙️ System Flow

1. Read environmental sensor values.
2. Calculate average sensor data.
3. Analyze environmental conditions.
4. Detect day or night using the light sensor.
5. Determine whether road cooling is required.
6. Automatically activate or stop the mist humidifier.
7. Display sensor information on the LCD.
8. Update RGB LED system status.

---

# 📂 Project Structure

```
SmartCity-Arduino
│
├── Arduino_SmartCity.ino
├── README.md
├── gk1.jpeg
├── gk2.jpeg
└── gk3.jpeg
```

---

# 🎯 Project Goal

Develop an Arduino-based smart road cooling system capable of automatically controlling mist cooling according to environmental conditions.

This project demonstrates the integration of environmental sensors, automatic control logic, and embedded systems for Smart City applications.

---

# 👨‍💻 Team Project

**Creative Software Design Project**

Department of Robotics Engineering

---

# 📄 License

This project is intended for educational and academic purposes.
