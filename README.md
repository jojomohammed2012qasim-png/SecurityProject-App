# 👑 Black King — Desktop Security System & Graphical Dashboard

**Designed & Developed by:** Jana Mohammed © 2026  
*A multi-stage cybersecurity, isolation, and deception engineering project built in Rust for Windows (64-bit).*

---

## 🌟 Introduction & Vision
**Black King** is a native desktop security system built from the ground up using **Rust**. The project aims to deliver a lightweight, high-performance defensive architecture focused on decoupling threat interactions through multi-stage isolation and deception layers, paired with a graphical dashboard built with `egui/eframe` and dynamic support for 5 global languages.

---

## 🏛️ System Architecture & Core Modules
```text
[Black King Core - Orchestrator]
├── Stage 1: Deception Engine (Intrusion trap & system registry mirroring)
├── Stage 2: Dark Zone (Device view & process isolation)
├── Stage 3: Sanitization Engine (Temporary memory wiping using AES-256-GCM)
├── Network Guard (Monitoring & terminating suspicious process connections / C2 resistance)
├── USB Shield (Monitoring & intercepting untrusted peripheral devices)
├── Security Logger (High-precision audit log)
└── Localization Engine (JSON-backed - supports 5 languages)
⚡ Key Features & Engineering Goals
​Low Resource Footprint: Built in Rust to minimize CPU and RAM usage while idle, with fixed resource caps designed to prevent exhaustion under load.
​Dynamic Localization Engine: Built-in support for five languages (Arabic, English, Spanish, Russian, and French).
​Network & Response Isolation: Mechanisms to monitor and sever suspicious process connections, reducing data exfiltration and telemetry tracking.
​Memory Sanitization: Uses AES-256-GCM and isolated temporary memory wiping techniques to minimize forensic artifacts and residual data after sessions end.
​Automated CI/CD Pipeline: Configured with GitHub Actions to automatically build Windows executable binaries.
​🛠️ Tech Stack & Requirements
​Core Language: Rust (memory-safe, high-performance).
​Graphical User Interface: egui and eframe.
​Data Serialization & Localization: serde and serde_json.
​Target Platform: Windows 10 / 11 (native 64-bit).
​📜 Intellectual Property
​All architectural designs, multi-stage deception workflows, custom logic implementations, and data structures are designed and exclusively owned by Jana Mohammed.
All rights reserved © 2026.
