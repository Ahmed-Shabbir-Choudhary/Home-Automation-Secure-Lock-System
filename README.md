# 🏠 Home Automation & Secure Lock System

> A digital logic-based home automation system integrated with a passcode-secured locking mechanism, built using fundamental ICs and implemented on a breadboard.

![Platform](https://img.shields.io/badge/Platform-Arduino%20%2B%20Digital%20ICs-blue)
![Simulation](https://img.shields.io/badge/Simulation-Proteus-orange)
![Course](https://img.shields.io/badge/Course-Digital%20Logic%20Design-purple)
![University](https://img.shields.io/badge/University-NUST-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Overview

This project implements a **Home Automation System** integrated with a **Secure Lock Mechanism** using digital logic design principles. Developed as a semester project for the Digital Logic Design course at NUST SEECS, the system combines combinational and sequential circuits to deliver a functional, scalable prototype for smart home automation and security.

---

## ✨ Features

- 🔐 **Passcode-Based Secure Lock** — 3-digit password entry via keypad with comparator-based verification
- ⏰ **Sequential Logic** — 555 timer and flip-flops for timed password input handling
- 🚨 **Alarm System** — activates on incorrect password entry
- 💡 **Light & Fan Control** — automated control triggered on correct password
- 🌡️ **Sensor Integration** — motion detector and temperature sensor support
- 📱 **Bluetooth Control** — remote light and fan control via Arduino Nano and mobile app
- 🖥️ **7-Segment Display** — visual feedback for correct/incorrect password entry

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Proteus** | Circuit simulation and schematic design |
| **Arduino Nano** | Bluetooth-based remote automation control |
| **Digital ICs** | Core logic implementation |
| **Breadboard** | Hardware prototyping and testing |

---

## 🔩 Key Components

| Component | Function |
|---|---|
| MM74C922 Encoder | Keypad to BCD conversion |
| 74175 Flip-Flops (×3) | Store entered password digits |
| 7485 Magnitude Comparators | Compare entered digits with stored passkey |
| 555 Timer | Generate 3-second clock pulses |
| 7447 BCD-to-7-Segment Decoder | Display password entry result |
| Arduino Nano + Bluetooth Module | Remote control of lights and fans |
| Motion & Temperature Sensors | Automation triggers |

---

## ⚙️ How It Works

```
User enters 3-digit password via Keypad
            │
            ▼
MM74C922 Encoder → BCD Output
            │
            ▼
74175 Flip-Flops store digits (clocked by 555 Timer)
            │
            ▼
7485 Comparators check against stored passkey
            │
      ┌─────┴─────┐
   Correct      Incorrect
      │              │
      ▼              ▼
  Unlock +       Alarm ON +
  Automation     Error Display
  Activated
      │
      ▼
Lights / Fan / Motion / Temp Control
+ Bluetooth Remote via Arduino Nano
```

---

## 📁 Repository Structure

```
Home-Automation-Secure-Lock-System/
├── code/
│   └── home_automation_code.ino    # Arduino Nano automation code
├── simulation/
│   └── home_automation_simulation.pdsprj  # Proteus simulation file
├── media/
│   └── hardware_photo1.jpg
│   └── hardware_photo2.jpg
├── report/
│   └── project_report.docx
└── README.md
```

---

## 👥 Team

| Name | Roll No |
|---|---|
| Ahmed Shabbir Choudhary | 465206 |
| Muhammad Obaid | 460745 |

---

## 🏫 Course Information

- **Course:** Digital Logic Design
- **Instructor:** Engr. Arshad Nazir
- **Lab Instructor:** Sir Mughees Ahmed
- **University:** NUST SEECS, Islamabad
- **Semester:** Fall 2024

---

## 🔮 Future Enhancements

- Migrate from breadboard to custom PCB for compact deployment
- Add fingerprint sensor for biometric authentication
- Integrate IoT module for remote monitoring via mobile app
- Expand automation to include door locks and CCTV triggers
