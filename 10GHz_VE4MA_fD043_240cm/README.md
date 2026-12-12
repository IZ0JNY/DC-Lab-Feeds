# 10 GHz VE4MA feed for a 2.4 m f/D 0.43 prime-focus dish

VE4MA (single choke ring, ring flush with the mouth) feed for 10.368 GHz EME on a prime-focus dish
(Ø 2400 mm, f/D 0.43), with a λ/4 matching plate for WR-75 input and a long feed tube:
170 mm from the WR-75 face to the feed mouth.

Designed by Ivan IZ0JNY · DC-Lab (dc-lab.it), designed with FeedLab PRO.

## Performance (openEMS full-wave, 120 cells/λ, full-sphere pattern, WR-75 + plate + feed)

| | |
|---|---|
| G/T (30° elevation, NF 0.7 dB, 0.1 dB line, 0.5 mm rms surface) | 26.63 dB/K |
| Dish gain | 47.0 dBi |
| Feed efficiency on the dish (spillover, illumination, phase, polarisation, blockage) | 78 % |
| Edge taper | −7.7 dB |
| S11, WR-75 + plate + feed | −23.4 dB at 10.368 GHz, worst −17.0 dB over 10.30–10.45 GHz |
| Cross-polarisation (45° plane) | −15.6 dB |

## Main dimensions (mm)

- Circular guide Ø 21.40 (±0.03, the critical dimension; TM01 stays cut off up to Ø 22.13), wall 2.0
- Choke: width 17.35, depth 13.01, wall 2.0, ring flush with the mouth
- Feed length 161.6 from the base to the mouth
- Square base 38.5 × 38.5 × 7.0, same outline as the plate, 4 × M3 through-threaded holes
- Plate: 38.5 × 38.5 × 8.38 (±0.23), window 21.01 × 13.85 with R2 corners
- Plate to feed: 4 × M3 × 12 socket head screws (ISO 4762) from the counterbores
- Waveguide (UBR 120 pattern) screwed into the plate, M3

## Mounting

The phase centre is 2.5 mm behind the mouth: put that point at the focus, i.e. the mouth 2.5 mm past the focus,
towards the dish (focus 1032 mm from the vertex). Waveguide broad wall horizontal = vertical polarisation.

## Files

- `*_feed.step`: feed, one piece, CNC lathe
- `*_piastrina_WR-75.step`: λ/4 WR-75 matching plate, CNC mill
- `*_disegni.pdf`: dimensioned drawings (feed, input flange, plate)
- `*_assemblaggio.pdf`: assembly drawing, screws and parts list
- `*_simulations_openEMS.pdf`: final full-wave simulation at 120 cells/λ (WR-75 + plate + feed)
- `*_progetto_FeedLab.json`: project file for FeedLab PRO

Recommended material: EN AW-6082-T6 or 6061-T6 aluminium, with a conductive chromate
conversion finish (or brass CuZn39Pb3).

© Ivan De Cesaris IZ0JNY · DC-Lab
