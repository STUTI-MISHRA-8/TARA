# 🔐 TARA-IoT | Smart Wearable Safety Device

> Real-time, offline-capable IoT module for the TARA ecosystem — enables emergency triggers via button, motion, or voice and transmits live GPS data during distress events.

---

## 📦 Module Overview

This folder contains embedded firmware modules for the smart wearable glasses used in the **TARA** project — designed to provide immediate SOS activation without needing internet access.

- `module.ino` – Core control logic for **motion**, **button**, and **voice**-based triggers.
- `gps.ino` – Handles **real-time GPS fetching** and **location broadcasting** during emergencies.

---

## 🔧 Features

```yaml
🔘 Triple SOS Triggers
• Physical button press (debounced)
• Motion gesture detection (e.g., head tilt/shake)
• Voice-activated emergency word detection (offline)

📡 GPS Tracking & Broadcast
• Live latitude/longitude sent via UART/Bluetooth
• Works without smartphone internet using modules like NEO-6M
• Location logs can be synced via TARA mobile app

⚡ Performance Optimized
• SOS signal latency: <150ms (tested on Arduino Nano)
• Fail-safe mechanism if GPS not locked
• Low power usage and sleep recovery
```

---

## 🧠 Hardware & Tools Used

```yaml
Microcontroller: Arduino Nano
GPS Module: NEO-6M
Sim Module: SIM800L
Motion Detection: MPU6050
Voice Module: Small Microphone Module
```

---

## 🛠 Setup Instructions

1. Open **`module.ino`** in Arduino IDE.
2. Connect your Arduino Nano board and select the right port.
3. Upload and verify emergency trigger detection (motion, button, voice).
4. Open **`gps.ino`** in another tab or project.
5. Connect GPS module to RX/TX pins and test location output.
6. Integrate both `.ino` files if needed for production deployment.

---

## 🧪 Sample Output

```plaintext
[✔] Button Press Detected – SOS Triggered
[✔] Motion Threshold Exceeded – Emergency Initiated
[✔] Voice Trigger Matched – Alert Broadcast
[📍] GPS Location: 20.2961° N, 85.8245° E
[📤] Location Sent to Emergency Contacts
[📞] Live call placed to Emergency Contacts
```

---

## 📊 Performance Metrics

```yaml
• Trigger latency: ~120ms (avg)
• GPS location accuracy: ±4m (in open sky)
• Module stability: 98.7% success over 30+ field trials
• Power draw: ~70mA active, ~15mA sleep mode
```

---

## 🚀 Future Enhancements

```yaml
• Add Bluetooth Mesh for offline peer alerting
• Integrate eye-blink emergency trigger
• Connect directly with local law enforcement APIs
• Add encrypted location packets
```

---

## 🔒 License

Open-source under MIT License for humanitarian and academic use.  
Commercial or deployment use must request permission from the authors.

---

## 🤝 Contributing

If you're passionate about women’s safety or IoT innovation, feel free to raise issues, suggest improvements, or submit a PR!
