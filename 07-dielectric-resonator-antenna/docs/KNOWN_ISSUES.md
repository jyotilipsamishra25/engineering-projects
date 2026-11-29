# Known Issues and Limitations

Points taken from the Project B report, plus things to be aware of when reading the results.

## Validation

- **Only the Zirconia CDRA was fabricated.** The metal patch and Alumina CDRA are simulation-only.
- **Measurement covers S11 and VSWR only.** Gain, efficiency and radiation patterns are simulated; the report lists anechoic-chamber testing as future work.
- **Measured and simulated depth differ.** HFSS gives −50.25 dB at 5.77 GHz while the VNA shows about −29 dB near 5.70 GHz. The report reads the measured values off the plotted curves, so they are approximate.

## Results that need care

- **Bandwidth is not quantified.** The −10 dB fractional bandwidth was not extracted from the sweeps. The Zirconia resonance is very narrow, so the size-bandwidth trade-off is expected but not measured here.
- **Zirconia VSWR is plotted in dB.** The marker reads 0.05 dB, which converts to a linear VSWR of about 1.006. Do not compare it directly with the linear Alumina plot.
- **Size reduction is theoretical.** The "about 0.65× linear size / 0.28× volume" figure comes from permittivity scaling alone (1/√εr). The modelled resonators have different aspect ratios (Alumina Ø42.4 × 15 mm, Zirconia Ø12.4 × 10 mm), so their actual size ratio is not 0.65.
- **Alumina has a secondary dip** near 5.9 GHz and a multi-lobed pattern from higher-order modes, while Zirconia shows one sharp resonance and a more compact main lobe.

## Parasitic-ring design

- Simulated only (HFSS model, S11 and radiation pattern). The report presents it as future work and does not give gain or bandwidth numbers for it.
- The S11 plot shows several resonances, which still need to be analysed.

## Project history

- Project A's stated tool was CST Microwave Studio (with HFSS also listed); the final comparison in Project B was done entirely in HFSS.

## Missing from this repository

- `.aedt` HFSS project files, the presentation, and the original `.docx` paper, until you add them.
