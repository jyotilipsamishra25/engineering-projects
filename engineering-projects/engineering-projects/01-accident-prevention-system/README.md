# Accident Prevention System ("Safe Drive")

An Arduino-based in-vehicle safety system that watches for **driver drowsiness** and **smoke/gas from the engine**, and warns the driver in real time with a buzzer, LEDs and an LCD message.

> Mini Project I, SY Sem III, Electronics & Telecommunication Engineering, Pillai College of Engineering (University of Mumbai), 2023-24
> Guide: Prof. Sweta Waghmare

## Problem

Driver fatigue and vehicle fires cause serious road accidents, yet most existing safety systems are either costly or monitor only one risk. This project combines both checks in one low-cost unit.

## How it works

1. An **IR sensor** near the driver's eyes tracks eyelid movement. Prolonged eye closure is treated as drowsiness.
2. An **MQ-2 sensor** in the engine compartment detects smoke and combustible gas.
3. The **Arduino Uno** reads both inputs. On a hazard it sounds the **buzzer**, turns the **red LED** on (green off) and shows a warning on the **16x2 LCD**.

![Flowchart](images/flowchart.png)

![Block diagram](images/block-diagram.png)

## Hardware

| Component | Purpose |
|-----------|---------|
| Arduino Uno (ATmega328P) | Main controller |
| IR eye-blink sensor | Drowsiness detection |
| MQ-2 gas/smoke sensor | Smoke and gas detection |
| Buzzer | Audible alert |
| Red and green LEDs + resistors | Status indication |
| 16x2 LCD + potentiometer | Warning messages, contrast control |
| DC motor | Demonstrates vehicle/engine load |
| 12 V supply, breadboard, jumper wires | Power and prototyping |

### Pin connections (from the report)

| Signal | Arduino pin |
|--------|-------------|
| IR sensor output | D3 |
| MQ-2 analog output | A0 |
| Buzzer | D10 |
| Red LED | D11 |
| Green LED | D12 |
| DC motor | D13 |
| LCD control/data | D4 to D9 |

![Circuit diagram](images/circuit-diagram.png)

## Testing

- **Drowsiness:** closing the eyes in front of the IR sensor triggers the buzzer, red LED on / green off, and an LCD alert.
- **Smoke:** introducing smoke near the MQ-2 sensor above a preset threshold triggers the buzzer and an LCD warning. The sensor may need calibration for the environment.

## Future scope

ADAS integration, AI/ML-based fatigue prediction, IoT fleet monitoring, extra sensors (alcohol, heart rate, air quality) and automatic emergency response.

## Documentation

Full report: [`docs/Accident_Prevention_System_Report.pdf`](docs/Accident_Prevention_System_Report.pdf)

## Team

Jyotilipsa Mishra, Manasvi More, Harsh Maurya, Chandranshu Bisht, Mahek

## Code

The Arduino sketch (`.ino`) is not included yet. Add it as `src/accident_prevention.ino`.
