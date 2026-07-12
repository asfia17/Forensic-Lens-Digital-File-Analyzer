# 🔍 Forensic Lens – Digital Forensic File Analyzer

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![PyQt5](https://img.shields.io/badge/GUI-PyQt5-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Project](https://img.shields.io/badge/Project-B.Tech%20Major%20Project-blueviolet)

A **Python-based Digital Forensic File Analyzer** that assists investigators in examining digital evidence through metadata extraction, hash verification, AI image detection, tamper detection, and automated forensic report generation.

---

# 📌 Project Overview

Forensic Lens is a desktop-based forensic investigation tool developed using **Python** and **PyQt5**.

The application provides an easy-to-use graphical interface for investigators to analyze digital evidence, verify file integrity, detect manipulated or AI-generated images, recover deleted files, and generate forensic reports.

---

# ✨ Features

- 📄 Metadata Extraction (EXIF)
- 🔐 MD5, SHA1 & SHA256 Hash Verification
- 🖼 Image Tampering Detection
- 🤖 AI Generated Image Detection
- 🌐 Social Media Fingerprint Analysis
- 💾 FAT32 Custom File Recovery
- 📊 HTML Report Generation
- 🖥 Interactive PyQt5 GUI

---

# 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend |
| PyQt5 | GUI |
| Pillow | Image Processing |
| python-magic | File Identification |
| HTML/CSS | Report Generation |
| Git | Version Control |
| GitHub | Repository Hosting |

---

# 🏗 Architecture

```
                 User
                  │
                  ▼
          Forensic Lens GUI
                  │
        ┌─────────┼──────────┐
        ▼         ▼          ▼
 Metadata     Hash Check   AI Detection
        │         │          │
        └─────────┼──────────┘
                  ▼
        Tamper Detection
                  │
                  ▼
       HTML Report Generator
                  │
                  ▼
          Investigation Report
```

---

# 🔄 Workflow

1. Create or Unlock Case
2. Import Digital Evidence
3. Select Investigation Modules
4. Run Analysis
5. Generate HTML Report
6. Review Results

---

# 📸 Screenshots

## Login Screen

![Login](screenshots/login.png)

---

## Dashboard

![Dashboard](screenshots/dashboard.png)

---

## Analysis

![Analysis](screenshots/analysis.png)

---

## Generated Report

![Report](screenshots/report.png)

---

# 📂 Project Structure

```
Forensic-Lens/
│
├── main.py
├── modules/
├── logo.png
├── requirements.txt
├── README.md
├── LICENSE
└── screenshots/
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/asfia17/Forensic-Lens-Digital-File-Analyzer.git
```

Move into project

```bash
cd Forensic-Lens-Digital-File-Analyzer
```

Create virtual environment

```bash
python -m venv venv
```

Windows

```bash
venv\Scripts\activate
```

Linux

```bash
source venv/bin/activate
```

Install requirements

```bash
pip install -r requirements.txt
```

Run the application

```bash
python main.py
```

---

# 📈 Future Enhancements

- PDF Report Generation
- Memory Forensics
- Network Packet Analysis
- Malware Detection
- Cloud Evidence Storage
- Multi-user Investigation Support

---

# 👨‍💻 Developer

**Asfia**

B.Tech Computer Science Engineering

Major Project (2026)

---

# 📜 License

This project is licensed under the **MIT License**.
