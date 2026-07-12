# Smart Industrial Environment Monitoring and Security System

An IoT-based industrial environment monitoring and security system built with **ESP32**, **Firebase Realtime Database**, and a **responsive web dashboard**. The system continuously monitors environmental and security conditions while enabling real-time remote control of industrial safety equipment.

---

## Features

###  Real-Time Environmental Monitoring
- Temperature monitoring
- Humidity monitoring
- Air quality monitoring (MQ-135)
- Combustible gas/smoke detection (MQ-2)

###  Industrial Security Monitoring
- PIR motion detection
- Vibration detection
- Intruder detection and alerts
- Security mode (Armed/Disarmed)

###  Remote Device Control
- Exhaust fan control
- Cooling system control
- Sprinkler system control
- Security mode switching

###  Web Dashboard
- Live sensor data via Firebase Realtime Database
- Responsive user interface
- Real-time equipment status
- Device online/offline monitoring
- Animated system indicators
- Instant intrusion alert notifications

---

## System Architecture

```
                +--------------------+
                |       ESP32        |
                +--------------------+
                 |        |        |
      -------------------------------
      |      |      |      |       |
    DHT    MQ-2   MQ-135  PIR  Vibration
      |      |      |      |       |
      +-----------------------------+
                    |
          Firebase Realtime Database
                    |
            Web Dashboard (HTML/CSS/JS)
                    |
        ------------------------------
        |      |        |            |
   Exhaust   Cooling  Sprinkler  Security
     Fan      System     System      Mode
```

---

## Hardware Components

- ESP32 Development Board
- DHT Temperature & Humidity Sensor
- MQ-2 Smoke/Gas Sensor
- MQ-135 Air Quality Sensor
- PIR Motion Sensor
- Vibration Sensor
- Relay Module
- Exhaust Fan
- Cooling System
- Water Sprinkler

---

## Software Stack

- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5
- Firebase Realtime Database
- ESP32 Arduino Framework

---

## Firebase Database Structure

```
Device-1
│
├── Status
│   ├── Temp
│   ├── Hum
│   ├── MQ-2
│   ├── MQ-135
│   ├── PIR
│   ├── Vibration
│   └── DynThreshold
│
├── Controls
│   ├── ExFan
│   ├── Cooling
│   ├── Sprinkler
│   └── SecurityMode
│
└── Alert
    └── Theft
```

---

## Dashboard Overview

The web dashboard provides:

- Live environmental monitoring
- Temperature and humidity visualization
- Air quality and combustible gas monitoring
- Motion and vibration detection
- Remote control of exhaust, cooling, and sprinkler systems
- Security mode management
- Online/offline ESP32 status monitoring
- Real-time intrusion alerts

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository.git
```

### 2. Configure Firebase

Replace the Firebase configuration in the JavaScript file with your own project credentials.

```javascript
const firebaseConfig = {
    apiKey: "...",
    authDomain: "...",
    databaseURL: "...",
    projectId: "...",
    storageBucket: "...",
    messagingSenderId: "...",
    appId: "..."
};
```

### 3. Upload the ESP32 Firmware

Flash the corresponding Arduino firmware to the ESP32.

### 4. Launch the Dashboard

Open the HTML file in your browser or deploy it using GitHub Pages, Firebase Hosting, or any web server.

---

## Applications

- Industrial plants
- Manufacturing facilities
- Warehouses
- Chemical storage areas
- Server rooms
- Smart factories
- Industrial automation projects

---

## Future Improvements

- Multi-device support
- Historical data logging
- Data visualization and analytics
- Email/SMS alert notifications
- Mobile application
- AI-based anomaly detection
- User authentication and role management

---

## License

This project is licensed under the MIT License.

---

## Author

Developed as an **IoT-based Smart Industrial Environment Monitoring and Security System** using **ESP32**, **Firebase Realtime Database**, and a responsive web dashboard.
