# ESP32 AI Voice Assistant 🎙️

An AI-powered voice assistant project based on the open-source **XiaoZhi ESP32 framework**.

This repository is dedicated to understanding, organising, documenting, and developing an ESP32-based AI Voice Assistant using embedded systems, audio processing, and wireless communication.

---

## 🚀 Project Overview

The goal of this project is to explore how an ESP32 microcontroller can be used to build an AI-powered voice assistant.

The project is based on the XiaoZhi ESP32 framework and its existing firmware architecture.

## ✨ Key Features

- Voice input through a microphone
- AI-powered voice interaction
- Audio processing and playback
- Wi-Fi connectivity
- Display and device status interface
- ESP32 firmware and board configurations

*Features depend on the selected hardware and firmware configuration.*

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Microphone] --> B[ESP32 Microcontroller]
    B --> C[Audio Processing]
    C --> D[Wi-Fi Communication]
    D --> E[XiaoZhi AI Service]
    E --> F[AI Voice Response]
    F --> G[Speaker]
    B --> H[Display Interface]
```

*Conceptual architecture. Actual connections and implementation will be documented after verification.*

## 🔧 Hardware & Software

### Hardware
- ESP32 development board
- Microphone
- Speaker and audio amplifier
- Display (depending on board)
- Power supply

### Software
- ESP-IDF
- C and C++
- CMake
- XiaoZhi ESP32 firmware
- Python development utilities

## 📂 Repository Structure

```text
ESP32-AI-Voice-Assistant/
│
├── .github/
├── docs/
├── main/
│   ├── application.cc
│   ├── audio/
│   ├── boards/
│   ├── display/
│   └── protocols/
│
├── partitions/
├── scripts/
├── CMakeLists.txt
├── idf_component.yml
├── LICENSE
└── README.md
```

*The final structure will follow the verified upstream source files.*

## 📌 Project Status

- [x] Original XiaoZhi source code downloaded
- [x] GitHub repository created
- [ ] Source code organised and uploaded
- [ ] Documentation completed
- [ ] Hardware configuration verified
- [ ] Firmware build and testing
- [ ] Hardware prototype demonstration

## 🎯 Future Goals

- Understand the complete firmware architecture
- Verify ESP32 board compatibility
- Build and test the firmware
- Document hardware connections
- Develop and demonstrate a working prototype
- Explore additional AI voice assistant capabilities

## 📚 References & Credits

This project is based on the open-source XiaoZhi ESP32 framework.

- Original source: https://github.com/78/xiaozhi-esp32
- Tutorial inspiration: [Harish Projects - ESP32 AI Voice Assistant](https://youtu.be/_g3n877705c)

Original authors and contributors retain credit for their work. Please refer to the upstream license and notices.

---

## 👨‍💻 Project Repository

**ESP32 AI Voice Assistant**

Created for learning and exploring embedded systems, IoT, audio processing, and AI integration.

⭐ If you find this project interesting, feel free to explore the repository!
