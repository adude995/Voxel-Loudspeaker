# Printing

The complete OrcaSlicer project as printed is
[`Voxel4_v1.0_print_project.3mf`](Voxel4_v1.0_print_project.3mf): it embeds the
model, its placement and **all** print settings — open it and slice, nothing to
enter by hand. This page covers only the settings worth knowing, so you can
adapt them to your own printer and filament.

## Setup used

| | |
|---|---|
| Printer | Bambu Lab P1S (enclosed) |
| Nozzle | 0.6 mm |
| Build plate | Textured PEI |
| Filament | PETG (3DJake) |
| Layer height | 0.25 mm, ≈ 612 layers |
| Print time | ≈ 17.5 h |
| Filament | ≈ 613 g, ≈ 97 g of that support |

The footprint incl. brim is ≈ 192 × 192 mm, so a 220 mm bed is the practical
minimum; the project was sliced on a 256 mm bed.

## Filament

- Nozzle 250 °C, bed 75 °C on the textured PEI plate. Dry the filament first —
  PETG absorbs moisture and wet filament ruins a 17 h print.
- **Calibrate before you print.** The flow ratio (0.98) and pressure advance
  (0.01) in the project file are calibrated for this printer, this nozzle and
  this spool. Even with the same filament brand and type, your machine will
  almost certainly need its own calibration — humidity, batch, printer and
  nozzle all change the result. Run OrcaSlicer's calibration tools (pressure
  advance, flow rate) before committing to the print.
- ~613 g are used: start with a full 1 kg spool so you don't have to change
  spools mid-print.

## Key settings

| Setting | Value |
|---|---|
| Walls | 6, Arachne |
| Infill | 100 %, aligned rectilinear |
| Top / bottom shells | 7 layers |
| Supports | Tree (auto), from 20° overhangs |
| Support gap | 0.2 mm top / bottom |
| Brim | 3 mm, outer only |
| Speeds | outer wall 95, inner wall 60, infill 85, top 80, travel 300, first layer 35 mm/s |
| Acceleration | 5000 mm/s², outer wall 1000 |
| Flow cap | 16 mm³/s |
| Fan | 50–100 %, 100 % on overhangs |
| Arc fitting | on |
| Seam | aligned |
| Elephant foot | 0.2 mm |

## How to print

1. Open the project file in OrcaSlicer.
2. On a different printer, select your printer profile — the process and
   filament settings carry over.
3. Calibrate your filament (see above), slice and print.
4. Remove the brim and the tree supports after printing.

The model is placed on a flat face, rotated in-plane and centered — keep the
placement from the project file.
