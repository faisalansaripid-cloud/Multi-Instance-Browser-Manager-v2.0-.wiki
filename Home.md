Welcome to the Multi-Instance-Browser-Manager-v2.0- wiki!
# Multi-Instance Browser Manager

A fully standalone, stealth multi-browser session manager built with **FastAPI + Playwright + React**.

## 🚀 Quick Start (Windows)

### First time only
Double-click **`INSTALL.bat`** — this installs all Python packages, the Playwright Chromium browser, and builds the React frontend.

**Requirements before running INSTALL.bat:**
- [Python 3.9+](https://www.python.org/downloads/) — tick *"Add python.exe to PATH"*
- [Node.js 18+ LTS](https://nodejs.org/) — includes npm automatically

### Every time after that
Double-click **`START.bat`** — that's it. The app opens at **http://localhost:8000**

---

## 📁 Project Structure

```
multi/
├── START.bat              ← Double-click to run the app
├── START.py               ← Python launcher (used by START.bat)
├── INSTALL.bat            ← First-time setup (run once)
├── REBUILD_FRONTEND.bat   ← Rebuild UI after code changes
│
├── backend/
│   ├── requirements.txt   ← Python dependencies
│   └── app/
│       ├── main.py              ← FastAPI app + serves frontend
│       ├── browser_manager.py   ← Playwright BrowserContext pool
│       ├── proxy_harvester.py   ← Auto-fetches & validates proxies
│       ├── config_generator.py  ← Unique fingerprint generation
│       ├── stealth_profiles.py  ← Anti-detect fingerprint injection
│       ├── multi_hop_proxy.py   ← Two-hop local proxy chaining
│       └── models.py            ← Pydantic data models
│
└── frontend/
    ├── package.json       ← npm config
    ├── src/               ← React + TypeScript source
    └── dist/              ← Built frontend (served by FastAPI)
```
---

## ⚙️ What It Does

| Feature | Details |
|---|---|
| **Multi-instance sessions** | Launch 5–20 isolated Playwright BrowserContexts |
| **Desktop & Mobile** | Slider to control ratio — true mobile viewport + touch events |
| **Target-aware proxy checking** | Tests proxies against YouTube/Dailymotion/Bilibili before use |
| **Deep stealth** | Passes all Sannysoft bot-detection checks (WebGL, plugins, UA, etc.) |
| **Interactive Live Inspector** | Click links/videos, type, scroll, back/forward/reload in real-time |
| **Live preview thumbnails** | Each card shows a live screenshot; hover to enlarge |
| **Close button** | Kills browser process AND removes card from UI instantly |
| **Auto proxy harvest** | Fetches 3,600+ proxies every 2 hours, validates concurrently |

---

## 🔧 Manual Commands

```powershell
# Install Python deps
pip install -r backend\requirements.txt

# Install Playwright Chromium
python -m playwright install chromium

# Install npm packages
cd frontend && npm install

# Build frontend
cd frontend && npm run build

# Start the app
python START.py
```

---

## 🌐 URLs

- **App UI**: http://localhost:8000
- **API docs**: http://localhost:8000/docs
- **Health check**: http://localhost:8000/api/health
![alt](url)