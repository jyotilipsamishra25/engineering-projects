# Structural Stability Assessment Tool for Collapsed Structures

**Smart India Hackathon 2025** submission by **Team Cure Crew**

| | |
|---|---|
| Problem Statement ID | SIH25212 |
| Theme | Disaster Management |
| Category | Hardware |
| Team ID | 105550 |

## Idea

A hybrid system of a **web app and a crawler rover** that fuses live sensor data (tilt and distance) with building parameters to estimate how stable a collapsed structure is and flag hazards, so rescuers know where it is unsafe to enter. It runs in **wired (PoE)** mode for reliable power and data offline, and **wireless** mode for flexible field use.

![Hybrid system](images/hybrid-system.png)

## Technical approach

- **ESP32** controls sensors, motors and data flow (Arduino firmware)
- **MPU-6050** measures tilt (roll, pitch, yaw)
- **KY-040 encoder** tracks wheel rotations and distance
- Live camera for remote viewing
- Laptop interface in Python (TCP/UDP)
- **PoE injector and splitter** deliver power and data over one cable
- Wireless prototype already achieved with live video and sensor data

![Rover dashboard](images/rover-dashboard.png)

## Impact

Safer rescuers, faster decisions, objective data-driven assessments, better coordination with remote experts, and operation even where power or network is down.

## Feasibility and risks

![Feasibility](images/feasibility.png)

## Comparison with existing approaches

![Comparison](images/comparison.png)

## Future enhancements

LiDAR for 2D/3D debris mapping, GPS georeferencing, and combined mapping and building-data analysis.

## Documentation

Presentation: [`docs/SIH2025_Cure_Crew_Presentation.pptx`](docs/SIH2025_Cure_Crew_Presentation.pptx)

## Code

Add the firmware as `firmware/` and the Python interface as `software/`.
