# 🌿 Touch Board MIDI: listening to plants

> **▶ Try it in your browser: [plant-sonification.pages.dev](https://plant-sonification.pages.dev)**
> Fifteen days of electrical signals from 8 plants, turned into music. Choose which plants play, the variation that triggers a note, the scale (major, minor, Dorian, Lydian, blues…), the tempo and each plant's sound. No installation needed.

This repository contains two things:

| | What it is | Where |
|---|---|---|
| **Interactive simulator** | Web page that sonifies real recordings (8 plants, one measurement every 5 minutes, made with a different device than the Touch Board) | [`demo/`](demo/) · [live](https://plant-sonification.pages.dev) |
| **Touch Board MIDI app** | Python app that turns live signals from electrodes on plants, read by a Bare Conductive Touch Board, into MIDI notes | [`app.py`](app.py), below |

The simulator follows the same idea as the app: a note plays when a signal changes by more than a threshold between two readings. It can also send MIDI (plant n → channel n) to Max, Ableton Live or any DAW. It runs entirely in the browser, with no external requests, and is served with a strict Content-Security-Policy ([`demo/_headers`](demo/_headers)).

---

## Touch Board MIDI app

A lightweight Python app that transforms the signals of electrodes placed on plants, read by a Bare Conductive Touch Board, into MIDI notes in real time.

### 🎛 Features

- Sensor-to-MIDI note mapping with real-time UI
- Adjustable threshold and MIDI routing
- Velocity and duration control based on gesture dynamics
- Works **100% offline** (no internet required)
- Perfect for live performances, interactive installations, and sound design

### ✅ Requirements

- macOS with IAC Driver enabled (for MIDI routing)
- Python 3.8+ and pip
- Bare Conductive Touch Board (connected via USB)

### 🛠 Setup

1. Clone this repository or download the files
2. Connect the Touch Board via USB
3. Enable the IAC Driver on macOS 
   → _Audio MIDI Setup > Window > Show MIDI Studio > Double-click IAC Driver > Check "Device is online"_
4. Open a terminal in the project folder and run:

```bash
python3 -m venv venv              # create an isolated Python environment (once)
source venv/bin/activate          # activate it
pip install -r requirements.txt   # install pyserial, mido, python-rtmidi
python3 app.py
```

5. Open Ableton Live (or any instrument or DAW) and select the IAC Driver as MIDI input.

## License
[MIT](LICENSE)
