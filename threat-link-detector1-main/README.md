# 🛡️ ThreatLink Detector

A multi-engine URL threat intelligence platform that detects phishing and malicious links in real-time.

## 🔍 Features

- **URL Scanner** — Scans via urlscan.io → VirusTotal → IPQualityScore with auto fallback
- **QR Code Analyzer** — Decode QR images and scan embedded URLs instantly
- **Phone Number Intelligence** — Detects VoIP, scam patterns with risk scoring
- **SSL/TLS Inspector** — Certificate validity, cipher strength, expiry grades (A+ to F)
- **WHOIS & Domain Age** — Flags newly registered and suspicious domains
- **Live Threat Feed** — Real-time phishing URLs from OpenPhish

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript, jsQR.js, jsPDF
- **Backend:** Python, FastAPI, httpx
- **APIs:** urlscan.io, VirusTotal, IPQualityScore, NumVerify, OpenPhish

## ⚙️ How to Run

### 1. Install Dependencies
```bash
pip install fastapi uvicorn httpx certifi
```

### 2. Start Backend
```bash
uvicorn backend:app --reload
```

### 3. Open Frontend
Open `index.html` in your browser

### 4. Scan a URL
- Enter any URL in the input box
- Click **SCAN**
- View full threat report with safety score

## 📁 Project Structure

```
threat-link-detector/
│
├── backend.py       # FastAPI backend with all scan engines
├── index.html       # Frontend UI
├── jsQR.min.js      # QR code decoder library
└── README.md        # Project documentation
```

## 🔑 APIs Used

| API | Purpose |
|-----|---------|
| urlscan.io | Full page scan + screenshot |
| VirusTotal | Multi-engine analysis |
| IPQualityScore | Risk scoring |
| NumVerify | Phone intelligence |
| OpenPhish | Live phishing feed |

## ⚠️ Note

Backend runs on `localhost:8000` — make sure it is running before using the frontend.

---

Made with 💙 | B.Tech Cybersecurity Project 2025
