# 🎯 ObjectFollower — Real-Time P-Controller for Pan-Tilt Vision Tracking

> **Day 23 · Robotics Vision Pipeline · OpenCV + NumPy**  
> *Build the control loop today. Wire the servo tomorrow.*

---

## What This Is

A production-ready **color-object tracking system** that computes the exact proportional-controller signal a pan-tilt servo needs to follow a moving target. Every pixel of error on screen maps directly to a motor command.

```
Camera → HSV Threshold → Contour Detection → Kalman Smoother
  → Centroid → Error (dx, dy) → P-Controller → [Servo PWM in v2.0]
```

This isn't a tutorial demo. It's **the actual control loop** — the math, the architecture, and the signal format are servo-ready on day one.

---

## Features

| Feature | Detail |
|---|---|
| **Click-to-track** | Click any pixel in the live feed to instantly set the target color — no sliders needed |
| **Kalman filter** | Smooth centroid tracking with prediction during occlusion (ghost reticle) |
| **P-controller output** | Normalized `[-1, 1]` pan/tilt signals, servo-consumable immediately |
| **Hue wrap-around** | Correctly handles red (H≈0/180) without masking artifacts |
| **Morphological cleanup** | Open + Close + Gaussian blur — eliminates noise speckle |
| **Solidity metric** | Contour quality score rejects partial occlusions |
| **Live oscilloscope** | 200-frame error waveform in the corner of the feed |
| **Error vector** | Arrow from frame center → centroid shows pan/tilt demand visually |
| **Motion trail** | Centroid history shows object trajectory |
| **JSONL signal logger** | Every frame's full telemetry logged for post-session analysis |
| **Session analyzer** | `analyze.py` plots 6 charts: error, P-output, phase portrait, trajectory, area, RMS |
| **HSV Tuner** | `hsv_tuner.py` — side-by-side slider tool to dial in color range before tracking |

---

## Quickstart

```bash
# Install
pip install opencv-python numpy matplotlib

# (Optional) Tune your color first
python hsv_tuner.py

# Run the tracker
python tracker.py

# With logging + custom gain
python tracker.py --kp 0.6 --log

# Analyze a session
python analyze.py logs/signals_20241201_143022.jsonl
```

---

## Controls

| Key | Action |
|---|---|
| **Left-click** | Sample color at cursor → update HSV range |
| `+` / `-` | Increase / decrease proportional gain Kp |
| `R` | Reset Kalman tracker |
| `S` | Save snapshot JPEG |
| `Q` | Quit |

---

## The Math

### Error Signal (P-term input)

```python
err_x = centroid_x - frame_width  / 2   # pixels right of center (+)
err_y = centroid_y - frame_height / 2   # pixels below center  (+)
```

### Normalization

```python
norm_x = err_x / (frame_width  / 2)    # ∈ [-1, 1]
norm_y = err_y / (frame_height / 2)    # ∈ [-1, 1]
```

### Proportional Controller

```python
p_out_x = clip(Kp × norm_x, -1, 1)   # pan  servo command
p_out_y = clip(Kp × norm_y, -1, 1)   # tilt servo command
```

`p_out_x` and `p_out_y` are **ready to map to PWM pulse width** (e.g. 1000–2000 µs for a standard RC servo). In v2.0 these values drive a physical SG-90 on a pan-tilt mount.

---

## Architecture

```
tracker.py
├── ObjectFollower          Main class — run loop
│   ├── detect_object()     HSV mask → contours → largest → centroid
│   ├── compute_control()   Error → normalize → P-controller
│   ├── draw_hud()          Telemetry overlay panel
│   ├── draw_scope()        Live oscilloscope
│   ├── draw_reticle()      Animated targeting brackets
│   └── draw_trail()        Motion history trail
├── KalmanTracker           OpenCV KalmanFilter wrapper (4-state, 2-measure)
└── HSVColorPicker          Mouse-based HSV sampler with median + std

hsv_tuner.py                Standalone HSV range finder (slider UI)
analyze.py                  Post-session signal analysis + 6-panel matplotlib plot
```

---

## Signal Log Format (JSONL)

Each locked frame writes one JSON line:

```json
{
  "timestamp": 1701442822.31,
  "frame_idx": 247,
  "error_x": -34.5,
  "error_y": 12.0,
  "norm_x": -0.054,
  "norm_y": 0.033,
  "p_out_x": -0.027,
  "p_out_y": 0.017,
  "area": 4821.0,
  "centroid_x": 605,
  "centroid_y": 372,
  "confidence": 0.91,
  "object_found": true
}
```

---

## Common Fixes

| Symptom | Fix |
|---|---|
| Mask picks up background | Increase S min in HSV tuner (≥100) |
| Centroid jumps wildly | Increase `--minarea` (default 800) |
| No detection in dim room | Lower V min in tuner, or improve lighting |
| Multiple blobs detected | Largest-contour filter handles this automatically |
| Object lost during fast motion | Kalman predictor holds last estimate — increase `--kp` |
| Red object not detected | Red wraps around H=0/180 — picker auto-detects this |

---

## v2.0 Bridge

`p_out_x` and `p_out_y` are the **complete servo control signal**.

```python
# v2.0 addition (Raspberry Pi / Arduino)
import RPi.GPIO as GPIO

PAN_PIN, TILT_PIN = 12, 13
CENTER_PW = 1500   # µs

def signal_to_pw(p_out):
    return int(CENTER_PW + p_out * 500)   # 1000–2000 µs

pan_pw  = signal_to_pw(signal.p_out_x)
tilt_pw = signal_to_pw(signal.p_out_y)
# → write to PWM channel
```

The control loop in `tracker.py` requires **zero changes** for v2.0. Only the output sink changes.

---

## Project Structure

```
ObjectFollower/
├── tracker.py          Main application
├── hsv_tuner.py        Color range finder
├── analyze.py          Post-session signal plotter
├── requirements.txt
├── logs/               JSONL signal logs (auto-created)
│   └── signals_*.jsonl
└── README.md
```

---

*Built as part of a 30-day robotics vision pipeline. Each day ships something real.*
