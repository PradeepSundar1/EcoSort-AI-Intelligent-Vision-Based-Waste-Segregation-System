# ♻️ EcoSort AI – Intelligent Vision-Based Waste Segregation System

## 📌 Overview

EcoSort AI is an intelligent waste segregation system that combines Artificial Intelligence, Computer Vision, and Embedded Systems to automate waste classification. The system captures waste objects using a live camera feed, detects them in real time using the YOLOv8 object detection model, classifies them as **Biodegradable** or **Non-Biodegradable**, and sends commands to an ESP32 microcontroller through serial communication. The ESP32 controls a servo-driven sorting mechanism that automatically directs the waste into the appropriate bin. Designed as a low-cost and scalable prototype, EcoSort AI demonstrates how AI can improve waste segregation at the source while supporting sustainable waste management and future smart city applications.

---

## 🚀 Key Features

- 🤖 Real-time object detection using YOLOv8
- 📷 Live camera-based waste recognition
- ♻️ Automatic waste classification
- 🔄 ESP32-controlled servo sorting mechanism
- ⚡ Real-time Python and ESP32 communication
- 🧠 AI-assisted decision making
- 🌱 Sustainable and scalable solution

---

## 🛠 Hardware Prototype

<p align="center">
  <img width="1280" height="960" alt="WhatsApp Image 2026-07-19 at 10 54 38 AM" src="https://github.com/user-attachments/assets/c4afe8c2-26a8-4ea9-be23-99f14cab18e8" />

</p>

---

## 📸 Live Detection

### 📚 Book Detection

<p align="center">
  <img width="1919" height="1029" alt="Screenshot 2026-07-19 100105" src="https://github.com/user-attachments/assets/48267a20-a660-4c81-8f52-a73247b0145c" />

</p>

Book detected and classified as **Biodegradable**.

---

### 📱 Mobile Phone Detection

<p align="center">
  <img width="1910" height="1021" alt="Screenshot 2026-07-19 100036" src="https://github.com/user-attachments/assets/51793d95-473a-4dc2-bda4-9d6ea25397a7" />

</p>

Mobile phone detected and classified as **Non-Biodegradable**.

---

## ⚙️ System Workflow

```text
Camera
   │
   ▼
YOLOv8 Object Detection
   │
   ▼
Waste Classification
   │
   ▼
Python Application
   │
USB Serial Communication
   │
   ▼
ESP32
   │
   ▼
Servo Motor
   │
   ▼
Automatic Waste Segregation
```

---

## 💻 Technologies Used

- Python
- YOLOv8
- OpenCV
- ESP32
- Arduino IDE
- PySerial
- Computer Vision
- Artificial Intelligence
- Embedded Systems

---

## 🔮 Future Enhancements

- Custom-trained AI model for 100+ waste categories
- IoT dashboard for waste monitoring
- Cloud-based analytics
- Fill-level monitoring
- Multi-bin waste segregation
- Voice assistance
- Mobile application integration

---

## 📄 License

This project is developed for research, academic learning, and SmartAIthon 2026.
