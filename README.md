# PAO — Pi Auto Ordinateur

A dashboard computer for a 1989 Nissan PAO — intentionally inconvenient, like a prop for a clown.

---

The Nissan PAO's marketing promised it was the perfect car for driving to the lake, as long as the lake wasn't too far from home. This project starts by swapping the engine and suspension to make it a more serviceable vehicle, then adds a custom dashboard computer that leans into the car's absurd charm.

The interface is entirely in Japanese. The hardware runs locally on a Raspberry Pi. Development happens on an interactive website to ease collaboration with stakeholders.

---

![PAO on the lift during suspension swap](imgs/4.jpg)
*Suspension swap in progress — new coilovers on the floor*

![Original PAO interior](imgs/1.jpg)
*Original interior with bare dashboard — right-hand drive*

![Hardware prototype on workbench](imgs/IMG_8648.JPG)
*Early prototype: Raspberry Pi, display running the Japanese warning screen, camera module, and NeoTrellis button grid*

![Assembled unit showing loading screen](imgs/IMG_8810.JPG)
*Prototype enclosure with loading screen and NeoTrellis lit up*

![Assembled unit from above](imgs/IMG_8813.JPG)
*Top-down view of the prototype enclosure*

---

## Hardware

| Component | Details |
|---|---|
| **Computer** | Raspberry Pi 4 |
| **Input** | Adafruit NeoTrellis 4×4 RGB button grid |
| **Camera** | Raspberry Pi Wide Angle Camera |
| **Power** | GeekWorm power supply board |
| **Storage** | microSD (see note below) |
| **Case** | Custom 3D printed — in progress |

> **Storage note:** A GeekWorm SATA SSD over USB was tested for improved reliability but conflicted with the NeoTrellis, which was originally connected via USB. The NeoTrellis was subsequently rewired to use I2C directly over GPIO pins, but the project is currently running from microSD.

> **Wiring note:** All connectors, cables, and wiring were specified with AI assistance, which made the hardware selection process significantly faster.

---

## Wiring — NeoTrellis I2C (Raspberry Pi 4)

The NeoTrellis connects to the Raspberry Pi via I2C over four wires:

| NeoTrellis Pin | Raspberry Pi Pin | GPIO |
|---|---|---|
| VIN | Pin 1 (3.3V) | — |
| GND | Pin 6 (GND) | — |
| SDA | Pin 3 | GPIO 2 |
| SCL | Pin 5 | GPIO 3 |

```
Raspberry Pi 4 GPIO Header (relevant pins)

 [3.3V] [ 5V ]   ← Pin 1, Pin 2
 [SDA ] [ 5V ]   ← Pin 3, Pin 4   (SDA → NeoTrellis SDA)
 [SCL ] [GND ]   ← Pin 5, Pin 6   (SCL → NeoTrellis SCL, GND → NeoTrellis GND)
```

Enable I2C on the Pi if not already active:
```bash
sudo raspi-config  # Interface Options → I2C → Enable
```

---

## Button Grid & Interaction Design

The NeoTrellis is a 4×4 grid of 16 backlit buttons. The interface is intentionally obscure — videos and features are hidden behind multi-button key codes rather than labeled buttons.

```
[01][02][03][04]
[05][06][07][08]
[09][10][11][12]
[13][14][15][16]
```

### Key Code System (in development)

- Each video requires a **2–3 button sequence** to unlock
- As you press buttons, other buttons **light up**, guiding you toward the next step in the sequence
- The selfie button is embedded within one of the 3-button codes and **illuminates a different color** to distinguish it
- One sequence triggers a **self-destruct mode**: all buttons flash red, an eject screen appears, and the driver can theatrically pretend to panic before disabling it

### Current Button Assignments (prototype)

| Button | Action |
|---|---|
| 1–12, 14 | Play surreal video (`001.mp4` … `014.mp4`) with matching audio if present |
| 13 | Show project/eject image (`paoeject.png`) |
| 16 | Take selfie and display fullscreen |

---

## Features

### Implemented
- **Surreal video player** — videos triggered by NeoTrellis button sequences, sourced from the original Nissan PAO promotional film (available on [Vimeo](https://vimeo.com/358030440)) and split into clips mapped to individual buttons
- **Per-video audio** — optional `.mp3` paired with each `.mp4` by filename
- **Selfie camera** — captures a photo with the wide angle camera and displays it fullscreen
- **Startup warning screen** — shows `paowarning.png` on boot
- **All-Japanese UI** — interface images and graphics are in Japanese

### In Development
- **Hidden key code system** — multi-button sequences to unlock videos, with lit navigation cues
- **Self-destruct sequence** — flashing red lights, eject screen, driver theatrics
- **Online environment** — additional features activate when connected to WiFi
- **Custom 3D printed case** — a collaborator is designing the enclosure

### Planned
- **OBD2 integration** — live engine data rendered as Japanese graphics on screen
- **Sunroof & effects actuation** — hitting the eject sequence could open the sunroof or trigger other physical effects in the car
- **Navigation**
- **AI voice chat**

---

## File Structure

```
pao.py              Main application
images/
  paowarning.png    Startup splash screen
  paoeject.png      Eject/self-destruct screen
  paophoto.png      Selfie placeholder image
videos/
  001.mp4           Video for button 1
  001.mp3           Optional audio for button 1
  002.mp4           ...
photos/             Selfies saved here automatically (gitignored)
imgs/               Project documentation photos
```

---

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

Enable I2C (first time only):

```bash
sudo raspi-config  # Interface Options → I2C → Enable
```

Run:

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

The PAO was a retro-styled kei car sold by Nissan in Japan from 1989–1990, never released in the US market. This build keeps the quirky spirit of the original while making it actually drivable — and adds a dashboard computer that matches its personality.
