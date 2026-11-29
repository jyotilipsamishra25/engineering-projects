# Reproducing the Models in Ansys HFSS

Values below come from the Project B report. Anything marked **fill in** is not stated there, so copy it from your `.aedt` files.

## Common setup

- Target frequency: 5.80 GHz (ISM band)
- Feed: 50 Ω microstrip line, 3 mm wide
- Substrate thickness: 1.6 mm
- Same ground plane and feed conditions for all antennas

## Models

| Design | Substrate | Radiator | Notes |
|--------|-----------|----------|-------|
| Circular patch | FR-4 (εr 4.4), 27 × 24 mm | Ø13.4 mm circular patch | Inset feed, 0.5 mm gap, 8 mm notch depth |
| Alumina CDRA | 60 × 60 mm | Cylinder Ø42.4 mm, height 15 mm, εr 9.8, tanδ 0.001 | Placed on the substrate over the feed end |
| Zirconia CDRA | 60 × 60 mm | Cylinder Ø12.4 mm, height 10 mm, εr ≈ 23, tanδ 0.001 | Same cylindrical geometry type as Alumina |
| Zirconia + ring | as Zirconia CDRA | 12-sided dielectric polygon ring around the CDRA | Ring dimensions and material: **fill in** |

Dimensioned drawings are in each `hfss/` folder.

## Procedure

1. Create the substrate, ground plane and microstrip feed.
2. Add the radiator (patch or cylindrical resonator) with the material properties above.
3. Define the port or excitation on the feed line (type and size: **fill in**).
4. Set the radiation boundary and airbox (size: **fill in**).
5. Add a frequency sweep around 5.80 GHz (range and step: **fill in**) and solve.
6. Extract S11, VSWR, realized gain, radiation efficiency and 3D/2D directivity.
7. Tune the radiator dimensions until the resonance sits at the target.

## Expected outputs

Compare your run with [`results/comparison_table.csv`](../results/comparison_table.csv).
