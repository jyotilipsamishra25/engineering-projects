# Measurement

## Setup

The fabricated Zirconia CDRA was checked on a **Vector Network Analyzer (VNA)** to obtain its S11 and VSWR.

![VNA setup](../results/measurement/vna_setup.png)

## Results

| Quantity | Simulated (HFSS) | Measured (VNA) |
|----------|------------------|----------------|
| Resonant frequency | 5.77 GHz | about 5.70 GHz |
| S11 at resonance | −50.25 dB | about −29 dB |
| VSWR (minimum) | ≈ 1.006 | about 1.1 |

The measured values were read from the plotted curves, so treat them as approximate. The measured resonance sits about **70 MHz (roughly 1 %) below** the simulated one.

![Measured S11](../results/measurement/measured_s11.png)

![Measured VSWR](../results/measurement/measured_vswr.png)

![Measured vs simulated](../results/measurement/measured_vs_simulated_s11.png)

## Likely causes of the offset (from the report)

- Tolerance on the ceramic's permittivity
- Dimensional tolerance of the resonator
- Small air gaps between resonator and substrate
- Alignment of the feed

## Not yet measured

Gain, efficiency and radiation patterns (planned: anechoic-chamber testing).

## Suggested checklist for repeating the measurement

These steps are general practice and are not stated in the report, so edit them to match what you actually did.

1. Calibrate the VNA over the sweep range (for example 5.3 to 6.0 GHz) at the cable end.
2. Connect the antenna, record S11 and VSWR, and note the resonant frequency and depth.
3. Keep the surroundings clear of metal and people, since nearby objects shift a DRA's resonance.
4. Repeat after reseating the resonator to see how much the air gap changes the result.
