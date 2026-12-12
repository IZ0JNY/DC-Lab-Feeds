# 10 GHz VE4MA feed for a 3 m f/D 0.35 prime-focus dish

Super-VE4MA (single choke ring) feed for 10.368 GHz EME on a deep prime-focus dish
(Ø 3000 mm, f/D 0.35), with a λ/4 matching plate for WR-75 input.

Designed by Ivan IZ0JNY · DC-Lab (dc-lab.it), designed with FeedLab PRO.

## Performance (openEMS full-wave, 100 cells/λ, full-sphere pattern)

| | |
|---|---|
| G/T (30° elevation, NF 0.7 dB, 0.1 dB line, 0.5 mm rms surface) | 28.81 dB/K |
| Dish gain | 48.8 dBi |
| Feed efficiency on the dish (spillover, illumination, phase, polarisation, blockage) | 77 % |
| Edge taper | −11.3 dB |
| S11, WR-75 + plate + feed | −27.6 dB at 10.368 GHz, worse than −24.7 dB over 10.30–10.45 GHz |
| Cross-polarisation (45° plane) | −19.8 dB |

## Main dimensions (mm)

- Circular guide Ø 21.98 (±0.03, the critical dimension), wall 2.0
- Choke: width 17.35, depth 14.46, outer wall 2.0, bottom 2.0, outer Ø 64.7
- Guide mouth 1.45 in front of the choke rim; total length 68.1; base Ø 49.1 × 14.8
- Plate: 38.5 × 38.5 × 8.38 (±0.22), window 21.01 × 14.03 with R2 corners
- Plate to feed: 4 × M3 on the axes, so the plate can be rotated 90° for horizontal polarisation
- Waveguide (UBR 120 pattern) screwed into the plate, M3

## Mounting

Put the guide mouth at the focus (phase centre within 1 mm of the mouth).
Waveguide broad wall horizontal = vertical polarisation.

## Files

- `*_feed.step`: feed, one piece, CNC lathe
- `*_piastrina_WR-75.step`: λ/4 WR-75 matching plate, CNC mill
- `*_disegni.pdf`: dimensioned drawings (feed, input flange, plate)
- `*_simulations_openEMS.pdf`: one sheet per full-wave simulation (22 runs)
- `*_progetto_FeedLab.json`: project file for FeedLab PRO

Recommended material: EN AW-6082-T6 or 6061-T6 aluminium, with a conductive chromate
conversion finish (or brass CuZn39Pb3).

© Ivan De Cesaris IZ0JNY · DC-Lab
