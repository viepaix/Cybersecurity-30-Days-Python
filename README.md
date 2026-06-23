<h1 align="center">🐍🔐 Python + Cybersecurity in 30 Days</h1>

<p align="center">
  Learn Python from scratch and use it to build real cybersecurity tools — one project a day, for 30 days.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python 3.x">
  <img src="https://img.shields.io/badge/Level-Beginner%20→%20Intermediate-green" alt="Level">
  <img src="https://img.shields.io/badge/Days-30-orange" alt="30 Days">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License">
  <a href="https://www.youtube.com/@v1epaix"><img src="https://img.shields.io/badge/YouTube-Watch-red?logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

---

## 📖 About

This repository accompanies my **30-day YouTube series** where we go from zero Python knowledge to building practical, hands-on cybersecurity tools. Every day is a short, focused video with working code you can run, study, and extend.

- 🎬 **Watch the series:** [YouTube playlist](https://www.youtube.com/playlist?list=PL7rEsZb2--ORDLrlAZGtsI7QKRaRp_Iz9)
- 💻 **Code for every episode** lives in this repo, organized by day.
- 🎯 **Who it's for:** beginners curious about Python, and anyone who wants to understand how security tools actually work under the hood.

> ⚠️ **Disclaimer:** All offensive tools here (scanners, crackers, sniffers, keyloggers, etc.) are for **educational use only** on systems you **own or have explicit written permission to test**. Unauthorized access to computers and networks is illegal. You are responsible for how you use this code.

---

## 🗺️ Curriculum

### Phase 1 — Python Foundations (Days 1–3)

| Day | Topic | What you'll build |
|----|-------|-------------------|
| 01 | Python Setup & Basics | Interactive starter script |
| 02 | Control Flow & Functions | Number-guessing game |
| 03 | Data Structures, Files & Modules | Word-frequency counter |

### Phase 2 — Cybersecurity with Python (Days 4–30)

| Day | Topic | What you'll build |
|----|-------|-------------------|
| 04 | Intro to Cybersecurity + Toolkit Setup | Safe practice lab |
| 05 | Networking with Sockets | TCP client/server |
| 06 | Port Scanner | Multithreaded port scanner |
| 07 | Banner Grabbing | Service detection tool |
| 08 | HTTP Requests | Site status checker |
| 09 | Web Recon & Scraping | Link/email extractor |
| 10 | Hashing Fundamentals | File integrity checker |
| 11 | Password Dictionary Attack | Hash cracker (wordlist) |
| 12 | Symmetric Encryption | File encryptor/decryptor |
| 13 | Asymmetric Encryption (RSA) | RSA message exchange |
| 14 | Classical Ciphers | Caesar cipher tool |
| 15 | Steganography | Hide messages in images |
| 16 | Packet Sniffing (Scapy) | Live packet sniffer |
| 17 | ARP Spoofing Detector | MITM detector |
| 18 | Network Scanner (Scapy) | Live-host discovery |
| 19 | DNS & Subdomain Enumeration | Subdomain finder |
| 20 | Web Directory Brute Forcing | Path discovery tool |
| 21 | Keylogger (Educational) | Keystroke logger |
| 22 | Password Manager | CLI encrypted vault |
| 23 | Log File Analysis | Log parser/summarizer |
| 24 | Intrusion Detection from Logs | Brute-force detector |
| 25 | Email / Phishing Analysis | .eml red-flag analyzer |
| 26 | Hash Identifier & Cracker | Hash ID + crack tool |
| 27 | Basic Vulnerability Scanning | Outdated-service flagger |
| 28 | API Security & Tokens | API auth + JWT inspector |
| 29 | Combined Security Toolkit | Menu-driven multi-tool |
| 30 | Capstone & Recap | Full toolkit on GitHub |

> 📋 A detailed planning checklist with research notes for each day lives in [`30_day_checklist.md`](30_day_checklist.md).

---

## 📁 Repository structure

```
pythonCyberSec30days/
├── README.md
├── 30_day_checklist.md
├── day01/
│   ├── script.py
│   ├── notes.md
│   └── README.md      # short note on what this day covers
├── day02/
└── ...
```

---

## 🚀 Getting started

### Prerequisites
- Python 3.13+
- `pip` and (recommended) a virtual environment
- A safe test environment — a VM (VirtualBox/VMware) or a local sandbox

### Setup

```bash
# Clone the repo
git clone https://github.com/viepaix/Cybersecurity-30-Days-Python
cd Cybersecurity-30-Days-Python

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Run a day's project

```bash
cd day06
python script.py
```

---

## 🧰 Tech stack

**Core:** Python 3, `socket`, `requests`, `hashlib`, `re`, `os`/`sys`
**Security:** `scapy`, `cryptography`, `beautifulsoup4`, `pynput`, `dnspython`, `Pillow`
**Lab:** VirtualBox / VMware + Kali Linux (or a local sandbox)

---

## 🤝 Contributing

Found a bug or have an improvement? Open an issue or a pull request. Suggestions for new tools and projects are welcome!

## ⭐ Support

If this series helps you, please **star the repo** and **subscribe** on [YouTube](https://www.youtube.com/@v1epaix) — it really helps.

## 📜 License

Released under the [MIT License](LICENSE). Use responsibly.
