# PAO Dashboard Computer

A dashboard computer for a 1989 Nissan PAO — intentionally inconvenient, like a prop for a clown.

---

The Nissan PAO's marketing promised it was the perfect car for driving to the lake, as long as the lake wasn't too far from home. This project starts by swapping the engine and suspension to make it a more serviceable vehicle, then adds a custom dashboard computer that leans into the car's absurd charm.

The interface is entirely in Japanese. The hardware runs locally on a Raspberry Pi. Development happens on an interactive website to ease collaboration with stakeholders.

---

## Hardware

| Component | Purpose |
|---|---|
| Raspberry Pi | Main computer |
| Adafruit NeoTrellis (4×4) | 16-button RGB input grid |
| Picamera2 | Selfie camera |
| Display | Fullscreen output via HDMI |

### Button Grid Layout

```
[01][02][03][04]
[05][06][07][08]
[09][10][11][12]
[13][14][15][16]
```

- **Buttons 1–12, 14**: Play a surreal video (`001.mp4` … `014.mp4`) with matching audio if present
- **Button 13**: Show project image (`paoeject.png`)
- **Button 16**: Take a selfie and display it fullscreen

---

## Features

- **Surreal video player** — 14 video slots triggered by NeoTrellis buttons, with optional per-video `.mp3` audio
- **Selfie camera** — captures a photo with Picamera2 and immediately displays it fullscreen
- **Startup warning screen** — shows `paowarning.png` on boot
- **Online environment** — coming soon: activates additional features when connected to WiFi
- **All-Japanese UI** — interface text and images are in Japanese

### Planned Features

- OBD2 interface (engine diagnostics)
- Navigation
- AI voice chat

---

## File Structure

```
pao.py              Main application
images/
  paowarning.png    Startup splash screen
  paoeject.png      Project info image (button 13)
videos/
  001.mp4           Video for button 1
  001.mp3           Optional audio for button 1
  002.mp4           ...
photos/             Selfies saved here automatically
```

---

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

Run on boot (Raspberry Pi):

```bash
python pao.py
```

---

## Dependencies

- `pygame` — display, video rendering, audio
- `opencv-python` — video frame decoding
- `picamera2` — Raspberry Pi camera
- `adafruit-circuitpython-neotrellis` — NeoTrellis button grid
- `adafruit-blinka` — CircuitPython compatibility layer for Raspberry Pi

---

## Background

The PAO was a retro-styled kei car sold by Nissan in Japan from 1989–1990. It was never released in the US market. This build keeps the quirky spirit of the original while making it actually drivable — and adds a dashboard computer that matches its personality.
