# Press Glow: LED Bar Graph Counter (AT89C51)

A microcontroller project where three push buttons **increment, decrement and reset** a counter, and the count is shown in **binary on an LED bar graph**.

> Mini Project III (ET 391), B.Tech Sem V, Electronics & Telecommunication Engineering, Pillai College of Engineering (University of Mumbai), 2025-26
> Guide: Dr. Ameet M. Mehta

## Features

- Increment, decrement and reset buttons (active-low, with pull-down resistors)
- 8-bit counter that wraps around: 255 to 0 and 0 to 255
- Software debouncing (about 10 to 20 ms delay)
- Simulated in Proteus, built on a breadboard, then designed as a single-layer PCB

## How it works

Port 1 is the input (buttons) and Port 2 is the output (LEDs through 1 kΩ resistors). The main loop scans the buttons, updates the counter, writes it to Port 2 and repeats.

| Decimal | Binary | LEDs |
|---------|--------|------|
| 0 | 00000000 | All off |
| 5 | 00000101 | LED 1 and 3 on |
| 15 | 00001111 | LED 1 to 4 on |
| 255 | 11111111 | All on |

![Block diagram](images/block-diagram.png)

![Flowchart](images/flowchart.png)

## Hardware

AT89C51 (4 KB flash, 128 B RAM, 32 I/O pins), LED bar graph, 3 push buttons, 1 kΩ and 10 kΩ resistors, 220 nF and 10 µF capacitors, 12 MHz crystal, 7805 regulator for the 5 V supply.

![Components](images/components.png)

## Circuit and PCB

![Schematic](images/circuit-schematic.png)

![PCB layout](images/pcb-layout.png)

## Tools

Keil µVision (Embedded C), Proteus (simulation), PCB Wizard (layout), Flash Magic (programming).

## Testing

Verified in Proteus and on hardware: all buttons responded correctly, LED brightness was uniform, and the circuit ran for a 4-hour continuous test without problems. Switch bounce was fixed in software.

## Documentation

Full report: [`docs/Press_Glow_Report.docx`](docs/Press_Glow_Report.docx)

## Team

Adhil Pillai, Manasvi More, Jyotilipsa Mishra, Digambar Patil

## Code

Add your Embedded C source as `src/main.c` (and the `.hex` file if you like).
