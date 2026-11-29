# Design and Development of Dielectric Resonator Antenna (DRA) for Various Applications

B.Tech Major Project (Project A and Project B), Electronics & Telecommunication Engineering, Pillai College of Engineering (University of Mumbai)
Supervisor: Dr. Ameet M. Mehta

A comparison of a **conventional circular metal microstrip patch** against **Alumina** and **Zirconia cylindrical dielectric resonator antennas (CDRAs)** for the **5.80 GHz ISM band**, all simulated in **Ansys HFSS** under identical ground and feed conditions. The Zirconia CDRA was also fabricated and checked on a Vector Network Analyzer (VNA).

## Why a DRA?

A metal patch loses energy to ohmic (I²R) heating and surface waves. A DRA radiates from a low-loss ceramic through internal displacement currents instead, so efficiency goes up and, with a high-permittivity ceramic, the antenna can be smaller.

## Key results (simulated, 5.80 GHz band)

| Parameter | Metal patch (FR-4) | Alumina CDRA (εr 9.8) | Zirconia CDRA (εr ≈ 23) |
|-----------|--------------------|-----------------------|-------------------------|
| Resonant frequency | 5.826 GHz | 5.77 GHz | 5.77 GHz |
| S11 at resonance | −15.95 dB | −25.07 dB | −50.25 dB |
| VSWR | ≈ 1.4 | ≈ 1.1 | ≈ 1.006 |
| Peak realized gain | 3.80 dBi | 5.40 dBi | 7.75 dBi |
| Radiation efficiency | 60 % | 72 % | 88 % |

![Comparison](results/comparison_summary.png)

Overall, the Zirconia CDRA gives **3.95 dB more gain and 28 percentage points more efficiency** than the metal patch.

**Measured (VNA):** the fabricated Zirconia CDRA shows a resonance of about **−29 dB near 5.70 GHz** with VSWR ≈ 1.1, roughly 70 MHz (about 1 %) below the simulated 5.77 GHz. See [`docs/measurement.md`](docs/measurement.md).

![Measured vs simulated](results/measurement/measured_vs_simulated_s11.png)

## Antenna designs

| Design | Substrate / ground | Radiator | HFSS model |
|--------|--------------------|----------|------------|
| Circular metal patch | FR-4 (εr 4.4), 1.6 mm, 27 × 24 mm | Ø13.4 mm patch, 50 Ω inset feed | ![patch](hfss/circular_patch/model.png) |
| Alumina CDRA | 60 × 60 mm, 1.6 mm substrate | Ø42.4 mm × 15 mm cylinder, εr 9.8 | ![alumina](hfss/alumina_cdra/model.png) |
| Zirconia CDRA | 60 × 60 mm, 1.6 mm substrate | Ø12.4 mm × 10 mm cylinder, εr ≈ 23 | ![zirconia](hfss/zirconia_cdra/model.png) |
| Zirconia + parasitic ring | same as Zirconia CDRA | 12-sided dielectric ring around the CDRA | ![ring](hfss/zirconia_parasitic_ring/model.png) |

Dimensions are read from the dimensioned views in the Project B report. Both ceramics have a loss tangent of 0.001 and a 3 mm microstrip feed line.

## Repository layout

```
07-dielectric-resonator-antenna/
├── README.md
├── docs/
│   ├── paper/                  Project A and Project B reports (PDF)
│   ├── presentation/           slides (add your .pptx here)
│   ├── KNOWN_ISSUES.md         limitations and open items
│   ├── literature_review.md    survey, research gap, references
│   ├── measurement.md          VNA measurement and discussion
│   └── reproducing_in_hfss.md  how to rebuild the models
├── hfss/
│   ├── circular_patch/
│   ├── alumina_cdra/
│   ├── zirconia_cdra/
│   └── zirconia_parasitic_ring/
└── results/
    ├── comparison_summary.png
    ├── comparison_table.csv
    ├── simulation/             S11 and 3D directivity plots
    ├── measurement/            VNA photo, S11, VSWR, measured vs simulated
    └── parasitic_ring/         S11 and radiation pattern
```

## Project timeline

| Stage | Year | What was done |
|-------|------|---------------|
| Project A | 2025-26 | Theory, literature survey of DRA techniques and a CST sample simulation of a microstrip patch array |
| Project B | 2026-27 | HFSS design and comparison of patch, Alumina and Zirconia CDRAs, Zirconia fabrication and VNA check, parasitic-ring study |

## Applications

5.8 GHz ISM and WLAN/Wi-Fi, RFID and IoT, 5G sub-6 GHz, satellite and UAV links, and resonance-based sensing.

## Future scope

Fabrication and anechoic-chamber validation of all ceramic CDRAs, differential feeding to lower cross-polarization, ML surrogate models (ANN, XGBoost) for fast design, and a full study of the parasitic-ring Zirconia DRA.

## Team

Bagavath Kumar P., Adhil Anil Pillai, Jyotilipsa Mishra, Om P. Shinde

## Files to add

The `.aedt` HFSS project files and the presentation were not part of what I had, so add them to the matching folders (see the README in each `hfss/` folder).
