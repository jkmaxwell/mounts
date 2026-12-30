# TRMNL-style prism case for Pimoroni Inky Frame 7.3

A two-part desk case for the Pimoroni Inky Frame 7.3 (Spectra). It copies the lean (21.8°) and rear slope of the triangular prism enclosure for the TRMNL 7.5" (OG) DIY Kit, so the two displays can sit side by side.

![Bezel and prism body, unassembled, from four angles](preview/preview.png)

**Status:** printed once in PLA on a Bambu Lab H2D. The fit with the board has not been confirmed yet. The USB opening, button height and battery plug clearance are estimates, so test-fit your board first.

### size

About 182 mm wide, 137 mm tall and 68 mm deep. That is about 7 mm wider and 20 mm taller than the TRMNL prism, because the Inky Frame board is larger (176.2 x 139.2 mm).

### files

| File | What it is |
|---|---|
| `inky-frame-prism-case.3mf` | Both parts, for any slicer. No brim set. |
| `bezel.stl` | Front bezel, in print orientation. No brim set. |
| `prism-body.stl` | Prism body, in print orientation. No brim set. |
| `inky-frame-prism-h2d-brim.3mf` | Unsliced Bambu Studio plate for the H2D, 0.4 mm nozzle, with a 5 mm outer brim on both parts. |

### print instructions

- PLA, 0.4 mm nozzle, 0.2 mm layers, 3 walls, no supports
- about 3.5 hours and 153 g
- add a 5 mm outer brim to both parts: a first print without a brim came loose. Only the H2D plate already includes it, and it's worth checking that the brim still shows in the slicer preview before you print
- keep the parts well away from the plate's edge
- the ledge inside the top edge of the body is steep and may droop a little

### hardware

- 4x M2.5 x 12 mm pan, button or socket head screws, heads under 6 mm wide. They cut their own thread in the bezel. Don't use longer screws: only about 1 mm of plastic is left before the front face.
- 4x 10 mm stick-on rubber feet. In simulation the case slid without them when a button was pressed.

### assembly

1. Lay the bezel face down and set the Inky Frame on its four corner posts.
2. Lower the body on top and line up the holes.
3. Put two screws in from the back near the top, and two up through the openings in the base. Stop as soon as they are snug.
4. Stick the rubber feet into the recesses in the base.

### credits

- Board measurements from ["Inky Frame 7.3 Case"](https://www.printables.com/model/1626211-inky-frame-73-case) by rmd, CC BY 4.0
- Shape and angles from ["Upgrated Triangular Prism 3D Enclosure for TRMNL 7.5'' (OG) DIY Kit"](https://www.printables.com/model/1361112-upgrated-triangular-prism-3d-enclosure-for-trmnl-7) by Seeed Studio, CC BY-SA 4.0

The parts were modeled from scratch using measurements from those files; no geometry was copied. Designed with Claude.

### license

No license has been chosen for this folder yet, so this repository's MIT license does not apply to it.
