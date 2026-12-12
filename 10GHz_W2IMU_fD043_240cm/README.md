# 10 GHz W2IMU feed for a 2.4 m f/D 0.43 prime-focus dish

W2IMU dual-mode feed for 10.368 GHz EME on a prime-focus dish (Ø 2400 mm, f/D 0.43), optimised for G/T
with FeedLab mode matching, with a λ/4 matching plate for WR-75 input and a long input guide:
170 mm from the WR-75 face to the feed mouth.

Designed by Ivan IZ0JNY · DC-Lab (dc-lab.it), designed with FeedLab PRO.

## Performance (openEMS full-wave, 120 cells/λ, full-sphere pattern, WR-75 + plate + feed)

| | |
|---|---|
| G/T (30° elevation, NF 0.7 dB, 0.1 dB line, 0.5 mm rms surface) | 26.45 dB/K |
| Dish gain | 46.4 dBi |
| Feed efficiency on the dish (spillover, illumination, phase, polarisation, blockage) | 70 % |
| Edge taper | −17.1 dB |
| S11, WR-75 + plate + feed | −22.8 dB at 10.368 GHz, worst −21.4 dB over 10.30–10.45 GHz |
| Cross-polarisation (45° plane) | −27.6 dB |

## Main dimensions (mm)

- Input guide Ø 21.48 (±0.03, the critical dimension; TM01 stays cut off up to Ø 22.13), length 95.47, wall 2.0
- Step to Ø 39.54, flare 13.97 long, phasing section 50.51 long
- Feed length 159.95 from the base to the mouth
- Square base 38.5 × 38.5 × 5.5, same outline as the plate, 4 × M3 through-threaded holes
- Plate: 38.5 × 38.5 × 10.05 (±0.23), window 20.50 × 13.87 with R2 corners
- Plate to feed: 4 × M3 × 12 socket head screws (ISO 4762) from the counterbores
- Waveguide (UBR 120 pattern) screwed into the plate, M3

## Mounting

The phase centre is at the mouth (within 1 mm): put the mouth at the focus, 1032 mm from the vertex.
Waveguide broad wall horizontal = vertical polarisation. Narrow-band feed (mode phasing).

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
