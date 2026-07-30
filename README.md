# 🌍🛡️ Human Safety Tourist System

An IoT-based safety and emergency alert system built for travelers. It combines real-time GPS tracking, GSM-based SMS alerts, and a panic (SOS) button so that a traveler's location and emergency status can reach predefined contacts instantly.

![Circuit Diagram](./circuit-diagram.jpg)

## Overview

The system continuously tracks the user's live location using GPS. When the user presses the SOS/panic button, the ESP32 immediately triggers the GSM module to send the current GPS coordinates as an emergency SMS to predefined contacts, while the buzzer and OLED display provide instant audio/visual confirmation that help is on the way.

## Features

- 📡 Real-time GPS location tracking
- 🆘 One-touch SOS/panic button for emergency triggering
- 📲 Automatic SMS alerts with live location via GSM
- 🔊 Buzzer for immediate audible emergency notification
- 🖥️ OLED display for live system/status information
- 🔋 Portable, battery-powered design for on-the-go use

## Components Used

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main microcontroller |
| GPS Module | Real-time location tracking |
| GSM Module | Sends emergency SMS alerts |
| Panic Button | Triggers SOS/emergency event |
| Buzzer | Emergency audio notification |
| OLED Display | Shows live status information |
| Lithium-Ion Battery Pack | Portable power supply |
| Jumper Wires & Supporting Components | Circuit connections |

## How It Works

1. The ESP32 continuously monitors system status and GPS location.
2. The GPS module tracks the traveler's real-time position.
3. When the SOS button is pressed, an emergency alert is triggered.
4. The GSM module instantly sends the user's live location to predefined emergency contacts via SMS.
5. The buzzer and OLED display provide immediate audio and visual confirmation of the alert.
6. The system resumes continuous monitoring, keeping the traveler protected throughout the journey.

## Hardware Setup

![Hardware Setup](./hardware-setup.jpg)

## Wiring / Circuit Diagram

The full wiring diagram (ESP32, GPS module, GSM module, OLED, panic button, and buzzer) is included above. Update this section with your exact pin mapping, for example:

| ESP32 Pin | Connected To |
|---|---|
| TX2 / RX2 | GSM Module |
| TX / RX | GPS Module |
| GPIO xx | Panic Button |
| GPIO xx | Buzzer |
| SDA / SCL | OLED Display |

## Getting Started

### Prerequisites
- Arduino IDE (with ESP32 board support installed)
- Required libraries: `TinyGPS++`, GSM/SIM AT-command library (e.g. `TinyGSM`), `Adafruit_SSD1306` / `Adafruit_GFX` for OLED
- A SIM card with SMS-enabled plan for the GSM module

### Setup
1. Clone this repository.
2. Open the `.ino` sketch in Arduino IDE.
3. Update the emergency contact number(s) and APN settings in the code.
4. Wire the components according to the circuit diagram.
5. Flash the code to the ESP32.
6. Power the system and test the SOS button to confirm SMS delivery.

## Key Learnings

- IoT system development end-to-end
- ESP32 programming and peripheral integration
- GPS & GSM module integration
- Real-time location tracking
- Emergency alert system design
- Embedded systems & hardware integration

## Future Improvements

- Add cloud dashboard for live tracking (e.g. via MQTT/Blynk)
- Add fall-detection using an accelerometer
- Add geofencing alerts for restricted/unsafe zones
- Mobile app companion for contacts management

## License

This project is open source. Feel free to fork, modify, and use it for your own safety-tech projects.
