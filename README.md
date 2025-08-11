# HaloTrack  
> Sub-centimetre optical localisation that runs on the lights you already have.

HaloTrack fuses imperceptible 10 kHz VLC (Visible-Light Communication) from ceiling µ-LED arrays with standard Bluetooth-Low-Energy (BLE) Received Signal Strength Indication (RSSI) to deliver 50 cm-resolution indoor positioning for AR/VR headsets, robots, and smartphones.  
The system is plug-and-play: the LEDs keep illuminating the room while broadcasting unique IDs, and any device with a photodiode + BLE radio can determine its grid cell in real time.

---

## ✨ Key Features
- **Invisible signalling** – 10 kbit/s OOK modulation riding on the illumination waveform; humans never see it.  
- **Dual-mode fusion** – VLC gives coarse room-level ID, BLE RSSI fine-tunes to sub-half-metre grid.  
- **µ-LED ready** – Works with off-the-shelf ceiling µ-LED arrays; no extra hardware beyond a photodiode.  
- **WebSocket API** – FastAPI backend streams location updates at 30 fps to Unity, WebXR, or ROS clients.  
- **Privacy first** – No cameras, no cloud, all processing on-device or on-prem.

---

## 🧩 System Overview

```
┌──────────┐        ┌──────────────┐          ┌─────────────┐
│ Ceiling  │  VLC   │   Photodiode │  BLE     │  Mobile /   │
│ µ-LED    │  ────► │   + BLE      │  ←────►  │  AR Client  │
│ Array    │ 10 kHz │   Receiver   │ 2.4 GHz  │             │
└──────────┘        └──────┬───────┘          └──────┬──────┘
                           │                         │
                           │ WebSocket (JSON)        │
                 ┌─────────┴──────────┐             │
                 │  HaloTrack Core    │ Python      │
                 │  FastAPI + Grid    │ 50 cm res.  │
                 └────────────────────┘             │
                                                     ▼
                                           ROS / Unity / WebXR
```

---

## 🛠️ Build & Install

### Prerequisites
- Linux (tested on Ubuntu 22.04)  
- µ-LED driver capable of 10 kHz OOK  
- Photodiode with SDI-12 or USB capture  
- Python ≥ 3.10, Poetry or pipenv

### 1. Clone
```bash
git clone https://github.com/makalin/halotrack.git
cd halotrack
```

### 2. Python environment
```bash
poetry install   # or pip install -r requirements.txt
```

### 3. VLC receiver
Compile VLC with the SDI input patch:
```bash
./configure --enable-linsys-sdi
make && sudo make install
```

### 4. Calibrate room grid
```bash
python -m halotrack.tools.calibrate --room example_office.json
```
This walks you through LED-ID mapping and RSSI fingerprinting.

### 5. Launch backend
```bash
uvicorn halotrack.server:app --host 0.0.0.0 --port 8000
```
WebSocket endpoint: `ws://localhost:8000/location`

---

## 📡 Client API

Connect to `ws://<server>/location`  
Incoming JSON frames:
```json
{
  "x": 3.0,
  "y": 7.5,
  "heading": 45.0,
  "timestamp": 1694382341.123
}
```

Unity C# snippet:
```csharp
var ws = new ClientWebSocket();
await ws.ConnectAsync(new Uri("ws://localhost:8000/location"), CancellationToken.None);
```

---

## 🧪 Quick Demo
```bash
python -m halotrack.demo.standalone
```
Opens a PyGame window that shows live grid updates as you walk around.

---

## 🧭 Roadmap
- [ ] Ultra-wideband fusion for 3-D height  
- [ ] Docker images for ARM64 & Jetson  
- [ ] Prometheus metrics exporter  
- [ ] Web dashboard for heat-maps

---

## 🤝 Contributing
Pull requests welcome! Please run `black halotrack` and `pytest` before submitting.

---

## 📄 License
MIT © 2025 HaloTrack Contributors
