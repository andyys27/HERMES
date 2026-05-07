# HERMES — EMG Signal Processing Engine

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B17-blue?style=flat-square&logo=cplusplus" />
  <img src="https://img.shields.io/badge/Platform-ESP32%20%7C%20Desktop-green?style=flat-square&logo=espressif" />
  <img src="https://img.shields.io/badge/Status-Offline%20Validated-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" />
</p>

**HERMES** is a real-time electromyographic (EMG) signal processing engine developed by **IN-NOVA BIO**. It converts raw muscle activity into clean digital commands, serving as the core of a low-latency augmentative and alternative communication (AAC) interface built on accessible commercial hardware.

---

## Table of Contents

- [Overview](#overview)
- [Pipeline Architecture](#pipeline-architecture)
- [Development & Validation Workflow](#development--validation-workflow)
- [Results](#results)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Parameters](#parameters)
- [Performance](#performance)

---

## Overview

HERMES processes EMG signals sample-by-sample, making it suitable for direct deployment on microcontrollers such as the **ESP32**. The engine handles noise removal, envelope extraction, automatic calibration, and binary contraction detection — all with O(1) complexity per sample.

Target use case: non-invasive muscle-to-keystroke interface for users who cannot operate conventional input devices.

---

## Pipeline Architecture

Each raw sample passes through the following stages in sequence:

```
Raw Sample
    │
    ▼
[1] DC Offset Removal
    │
    ▼
[2] Notch Filter — 60 Hz (Biquad IIR)
    │
    ▼
[3] Bandpass Filter — 20–450 Hz (Butterworth 4th order, 2× Biquad cascade)
    │
    ▼
[4] RMS Envelope — 200 ms sliding window (circular buffer, O(1))
    │
    ▼
[5] Auto-Calibration — first 2 s establish rest baseline and detection threshold
    │
    ▼
[6] Binary Detection with Debouncing — Hold Time logic for clean command output
    │
    ▼
Output: { filtered_signal, envelope, detection (0/1) }
```

All IIR filters are implemented in **Transposed Direct Form II** to maximize numerical stability on 32-bit floats.

---

## Development & Validation Workflow

### Stage 1 — Python Prototype (Research Sandbox)

Initial proof-of-concept using the [PhysioNet *Examples of Electromyograms*](https://physionet.org/content/emgdb/1.0.0/) dataset.

- Validated Notch and Bandpass filter quality via FFT spectral analysis.
- Prototyped RMS envelope detection with batch processing.
- Confirmed detection threshold logic before porting to C++.

### Stage 2 — C++ Engine (Ready for Real-Time)

Algorithms ported to C++ for sample-by-sample processing, targeting the ESP32.

- No full signal buffer required — operates with circular buffers and running accumulators.
- Dynamic calibration adapts the threshold to the user's ambient noise floor automatically.
- Offline validation completed successfully against the same PhysioNet dataset.

---

## Results

The following plots are generated from `emg_neuropathy.txt` using `plot_results.py`.

### Spectral Analysis — Raw Signal

FFT identifying 60 Hz power line harmonics and validating the EMG bandwidth before and after filtering.

![Spectral Analysis](docs/Raw_signal.png)

### Filtering, Rectification & Envelope

DC offset removal → Notch at 60 Hz → Bandpass (20–450 Hz) → RMS envelope for activity windowing.

![Pipeline](docs/Pipeline.png)

### Binary Detection with Hold Time

Hold Time logic produces a stable control signal (green), eliminating spurious activations — ideal for keystroke or AAC command emulation.

![Detection](docs/Detection.png)

### C++ Engine Output

Sample-by-sample processing output from the HERMES motor, ready for real-time hardware integration.

![C++ Output](docs/emg_analysis.png)

---

## Project Structure

```
HERMES/
├── HERMES.cpp                  # C++ real-time processing engine (main motor)
├── plot_results.py             # Visualization script for CSV output
├── Validation_database/
│   ├── emg_neuropathy.txt      # PhysioNet sample dataset
│   └── Signal_processing.py   # Python validation and FFT analysis
└── docs/
    ├── Raw_signal.png
    ├── Pipeline.png
    ├── Detection.png
    └── emg_analysis.png
```

---

## Getting Started

### Requirements

- C++17 compatible compiler (GCC, Clang, MSVC)
- No external dependencies — standard library only

### Compile

```bash
g++ -std=c++17 -O2 -o hermes HERMES.cpp
```

### Run

The engine reads a two-column text file (`time_s  amplitude_mV`) and outputs a CSV to stdout:

```bash
./hermes emg_neuropathy.txt > results.csv
```

### Visualize

```bash
python plot_results.py results.csv
```

### Output CSV Format

| Column | Description |
|---|---|
| `time_s` | Timestamp in seconds |
| `raw_signal` | Original unprocessed sample |
| `filtered_signal` | After Notch + Bandpass filtering |
| `envelope` | RMS envelope value |
| `detection` | Binary contraction flag (0 = rest, 1 = active) |

---

## Parameters

Key constants defined at the top of `HERMES.cpp`. Adjust for different hardware or signal characteristics:

| Parameter | Default | Description |
|---|---|---|
| `NOTCH_FREQ` | 60 Hz | Power line frequency to reject |
| `NOTCH_Q` | 4.0 | Notch filter quality factor |
| `BAND_LOW` | 20 Hz | Bandpass lower cutoff |
| `BAND_HIGH` | 450 Hz | Bandpass upper cutoff |
| `RMS_WINDOW_SIZE` | 200 ms | RMS envelope window duration |
| `HOLD_TIME_SEC` | 150 ms | Debounce hold time after detection |
| `REST_CALIB_SEC` | 2.0 s | Duration of initial rest calibration |
| `THRESHOLD_SCALE` | 0.20 | Detection threshold = rest × (1 + scale) |

---

## Performance

| Metric | Value |
|---|---|
| Per-sample processing time | < 15 µs (ESP32 @ 240 MHz, estimated) |
| Calibration | Automatic — first 2 s of signal |
| Filter stability | Transposed Direct Form II |
| Memory per channel | O(1) — fixed circular buffers |
| C++ standard | C++17 — Arduino/Espressif compatible |

---

## About IN-NOVA BIO

HERMES is part of IN-NOVA BIO's mission to democratize access to assistive technologies. By combining commercial hardware with an optimized processing engine, the goal is a robust, non-invasive, and user-adaptive system accessible to those who need it most.
