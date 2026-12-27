# FotoKitaBlur — Real-Time Hand Gesture Recognition & Visual/Audio Effects

A real-time computer vision desktop application built with **OpenCV**, **MediaPipe Hands**, and **Pygame** that detects hand gestures from a live webcam feed and triggers interactive visual overlays, animated typography, and synchronized audio playback.

---

## Table of Contents

- [Features & Supported Gestures](#features--supported-gestures)
- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Features & Supported Gestures

The application tracks single-hand landmarks in real time (`max_num_hands=1`), applies a 3-frame temporal debounce filter (`DEBOUNCE_FRAMES = 3`) to prevent flickering, and switches cleanly between gesture states:

| Gesture | Visual Effect | Text Overlay | Audio Playback |
| :--- | :--- | :--- | :--- |
| **Normal (Default)** | Raw mirrored webcam feed with MediaPipe hand skeleton landmarks | `NORMAL MODE` status badge | None (stops active tracks) |
| **V Sign (Peace)** | Gaussian blur (`BLUR_KERNEL_SIZE = 25`) | Typewriter animation with per-character fade-in: `"Foto kita blur"` | Loops `FOTO KITA BLUR - SAL PRIADI (mp3cut.net).mp3` |
| **Thumbs Up** | Canny edge detection (`50`–`150`) blended with original frame | Zoom-in animated text: `"Mantap!"` | None |
| **Closed Fist** | Crimson-red tinted overlay blended over frame | Bounce-animated text: `"Hidup Jokowi!!!"` | Loops `Hidup jokowi  sound meme.mp3` |

---

## Architecture Overview

The codebase in [`hand_gesture_app.py`](hand_gesture_app.py) is organized into four modular classes:

1. **`GestureMode` (`Enum`)** — Defines application states (`NORMAL`, `V_SIGN`, `THUMBS_UP`, `FIST`).
2. **`AudioManager`** — Wraps `pygame.mixer` (`44.1 kHz`, 16-bit stereo) with per-track channel tracking so tracks loop cleanly on mode entry and stop immediately on mode exit. Gracefully degrades if `pygame` is unavailable.
3. **`GestureDetector`** — Evaluates 21 MediaPipe hand landmarks by comparing fingertip (`[8, 12, 16, 20]`) vs. PIP joint (`[6, 10, 14, 18]`) coordinates, plus thumb elevation relative to the index MCP knuckle (`hand_height * 0.3`), stabilized via a 3-frame debounce buffer.
4. **`EffectRenderer`** — Handles Gaussian blur, Canny edge colorization, color tinting, centered outlined typography, typewriter fade-in timing, and HUD status/hint overlays.
5. **`HandGestureApp`** — Orchestrates camera probing across indices `0..5` (DirectShow fallback to default backend), frame mirroring (`cv2.flip`), MediaPipe inference, mode transitions, and keyboard exit handling.

---

## Tech Stack

- **Python** 3.10+
- **OpenCV** (`opencv-python>=4.8.0`) — Webcam capture, image filtering, and UI rendering
- **MediaPipe** (`mediapipe>=0.10.0`) — Real-time 21-point hand landmark detection
- **NumPy** (`numpy>=1.24.0`) — Frame array blending and edge-map composition
- **Pygame** (`pygame>=2.5.0`) — Low-latency audio mixing and playback

---

## Project Structure

```text
FotoKitaBlur/
├── hand_gesture_app.py                          # Main application entry point & gesture pipeline
├── requirements.txt                             # Python package dependencies
├── TODO.md                                      # Development notes
├── FOTO KITA BLUR - SAL PRIADI (mp3cut.net).mp3 # Audio clip for V Sign gesture
├── Hidup jokowi  sound meme.mp3                 # Audio clip for Fist gesture
└── README.md                                    # Project documentation
```

---

## Prerequisites

- Python 3.10 or higher
- A working webcam (built-in or USB)
- Audio output device (speakers/headphones) for sound effects

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dimsmadani/FotoKitaBlur.git
   cd FotoKitaBlur
   ```

2. **Create and activate a virtual environment (recommended):**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

Run the application from the project root directory (so relative audio paths resolve correctly):

```bash
python hand_gesture_app.py
```

- Show a **V Sign**, **Thumbs Up**, or **Fist** to your webcam to trigger each mode.
- Press **`Q`** or **`ESC`** in the display window to quit cleanly.

---

## Configuration

Key constants at the top of `hand_gesture_app.py` can be customized directly:

| Constant | Default | Description |
| :--- | :--- | :--- |
| `MUSIC_PATH` | `"FOTO KITA BLUR - SAL PRIADI (mp3cut.net).mp3"` | Audio track played on V Sign |
| `MUSIC_PATH_2` | `"Hidup jokowi  sound meme.mp3"` | Audio track played on Fist |
| `BLUR_KERNEL_SIZE` | `25` | Odd kernel size for Gaussian blur |
| `EDGE_CANNY_LOW` / `HIGH` | `50` / `150` | Thresholds for Canny edge filter |
| `MIN_DETECTION_CONFIDENCE` | `0.7` | MediaPipe hand detection threshold |
| `MIN_TRACKING_CONFIDENCE` | `0.7` | MediaPipe hand tracking threshold |

---

## Troubleshooting

- **Webcam fails to open (`[ERROR] Cannot open webcam`):** Ensure no other application (Zoom, OBS, browser tab) is locking the camera. The app automatically probes camera indices `0` through `5` using `cv2.CAP_DSHOW` and standard OpenCV backends.
- **No audio playback:** Verify `pygame` installed properly and that both `.mp3` files exist in the current working directory when launching `hand_gesture_app.py`.
