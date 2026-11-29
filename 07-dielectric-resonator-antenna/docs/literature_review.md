# Literature Review

Summary of the survey in the Project B report. Reference numbers match the list at the bottom.

| # | Topic | Main contribution | Key takeaway / limitation | Ref. |
|---|-------|-------------------|---------------------------|------|
| 1 | Foundations and feeding techniques | Modal theory, feed coupling, miniaturization approaches | Slot coupling gives better back-isolation and excitation purity | [6] |
| 2 | Rectangular DRA for 5G | Predictable modes and easy fabrication in sub-6 GHz | Limited bandwidth unless feed or geometry is modified | [2] |
| 3 | Dielectric constant, cylindrical DRA | Higher εr gives better directivity | Higher εr reduces size but narrows bandwidth | [8] |
| 4 | Perforated geometry | Perforations create effective permittivity gradients and lower the loaded Q | Alignment and fabrication are demanding | [5] |
| 5 | Hollow-core resonators | Less stored energy, wider bandwidth, higher efficiency | Needs precise removal of resonator material | [3] |
| 6 | 5G/6G arrays and LTCC | Beam steering, mutual-coupling suppression, integrated feeds | Co-fabrication and steering are hard at mmWave | [1] |
| 7 | Dielectric ring loading | Higher boresight gain, symmetric pattern, low cross-polarization | Multi-component assembly enlarges the structure | [7] |
| 8 | ML-assisted design | ANN, Random Forest and XGBoost surrogates (>97 % accuracy) | Accuracy depends on training-data size and diversity | [4] |

## Research gap

1. **Isolated parameter sweeps:** most work changes one variable (shape or material), and a combined comparison of radiating mechanism, permittivity and modes under identical conditions is rare.
2. **Size-bandwidth bottleneck:** high-permittivity ceramics shrink the antenna but narrow bandwidth, and existing fixes (hollows, perforations) raise manufacturing cost.
3. **Sub-6 GHz ceramic scarcity:** publications concentrate on mmWave bands above 28 GHz, leaving few compact ceramic designs for sub-10 GHz and ISM bands.

This project targets those gaps with a like-for-like comparison at 5.80 GHz.

## References

1. Y. Zhang, S. Ogurtsov, V. Vasilev, A. A. Kishk, D. Caratelli, "Advanced Dielectric Resonator Antenna Technology for 5G and 6G Applications," *Sensors*, vol. 24, no. 5, p. 1413, 2024.
2. D. Dhara, T. Janak, M. P. Patel, "Rectangular Dielectric Resonator Antenna (RDRA) contributed to 5G technology," I2CT, 2018.
3. I. Ali, M. H. Jamaluddin, A. Gaya, H. A. Rahim, "A Dielectric Resonator Antenna with Enhanced Gain and Bandwidth for 5G Applications," *Sensors*, 2020.
4. U. Srivastava, S. Gupta, P. Kumari, U. Patri, "Dual-band circularly polarized dielectric resonator antenna with wide impedance bandwidth and machine learning-assisted performance prediction," *Results in Physics*, vol. 79, 2025.
5. I. Ali, M. H. Jamaluddin, M. R. Kamarudin, A. Gaya, R. Selvaraju, "Wideband and high gain dielectric resonator antenna for 5G applications," *Bulletin of Electrical Engineering and Informatics*, vol. 8, no. 3, 2019.
6. B. Mukherjee, P. Patel, J. Mukherjee, "A review of the recent advances in dielectric resonator antennas," *J. Electromagnetic Waves and Applications*, vol. 34, no. 9, 2020.
7. Y. Al-Alem, A. A. Kishk, Y. Antar, "Enhanced DRA Gain by a Dielectric Ring for Millimeter-Wave Applications," APMC, 2020.
8. M. V. Moni, M. G. Turcan, L. Tuță, I. V. Grecu, "The Influence of the Dielectric Constant in Dielectric Resonator Antennas," COMM, 2016.
9. M. Sreenu, "Design and Analysis of Dielectric Resonator Antenna," M.Tech. thesis, NIT Rourkela, 2013.
