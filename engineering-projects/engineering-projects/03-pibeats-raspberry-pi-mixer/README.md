# PiBeats: Raspberry Pi DJ Mixer

A low-cost, **software-based dual-channel audio mixer** on a Raspberry Pi 4B, written in Python. It plays two songs at once, with independent volume control and crossfading between tracks.

> Mini Project II, SY Sem IV, Electronics & Telecommunication Engineering, Pillai College of Engineering (University of Mumbai), 2024-25
> Guide: Prof. Ishmeet Singh Riar

## Features

- Dual-track playback (Song 1 and Song 2)
- Independent volume control (Volume 1 and Volume 2)
- Two crossfade controls for smooth blending
- Audio out via 3.5 mm jack, HDMI or Bluetooth
- Smooth playback on a Pi 4B with two simultaneous streams

## How it works

Each song is loaded on its own **Pygame mixer** channel. A crossfade gradually lowers one channel's volume while raising the other's, using timing in Python.

![Block diagram](images/block-diagram.png)

## Hardware and software

| Hardware | Software |
|----------|----------|
| Raspberry Pi 4 Model B | Raspberry Pi OS |
| 5 V / 3 A USB-C supply | Python 3 |
| microSD card (16 GB+) | Pygame (mixer), PyDub |
| Headphones, speaker or HDMI display | ALSA / PulseAudio |

![Circuit diagram](images/circuit-diagram.png)

## Future scope

Tkinter/PyQt GUI, physical knobs and sliders via GPIO, EQ and effects, BPM detection, touchscreen, playlist management and smartphone control.

## Documentation

Full report: [`docs/PiBeats_Report.docx`](docs/PiBeats_Report.docx)

## Team

Sarthak Holey, Jyotilipsa Mishra, Sarvesh Karulkar, Vansh Katkar

## Code

Add your Python script as `src/pibeats.py`.

## Run (once the script is added)

```bash
pip install pygame
python3 src/pibeats.py
```
