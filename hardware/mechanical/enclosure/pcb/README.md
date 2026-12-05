# Controller Enclosure (PCB build)

Enclosure for the rev 0.2 and 0.3 controller PCBs and the MSP3526 display. A STEP model of the full assembly is attached to the GitHub release.

| File | Description |
|---|---|
| `Case.stl` | Main enclosure body |
| `Screen Panel.stl` | Front panel with display opening |
| `Rear Panel.stl` | Rear panel with connector openings |
| `PCB Plate Panel.stl` | Internal PCB mounting plate |
| `Dupont Connector Housing (Screen Side).stl` | Housing for the display harness connector |

PETG or ABS recommended for heat tolerance.

## Rear panel cutouts

`Rear Panel.stl` is 142.70 × 83.35 × 5.00 mm and carries:

| Cutout | Size | For |
|---|---|---|
| 3 × round with a flat | 11.62 mm diameter, 10.80 mm across the flat, 25.0 mm pitch | GX12-3 panel sockets |
| 1 × rounded rectangle | 19.80 × 12.80 mm | Power switch; takes a standard 19 × 13 mm rocker |
| 1 × round | 10.99 mm diameter | DC barrel jack with an 11 mm panel thread. Pick the barrel size to match the plug on your supply |
| 1 × slot | 7.50 × 14.00 mm | USB access to the DevKit, so a closed unit can still be reflashed |
| 4 × round | 3.29 mm diameter, at the corners | M3 case screws |

## Hardware

- 20 M3 × 5 × 4 mm heat-set inserts (Voron standard): 4 in the screen panel for the display, 4 in the PCB plate panel for the PCB, and 12 in the case (4 each for the screen panel, rear panel and PCB plate panel)
- 4 M3 × 6 mm standoffs between the PCB plate panel and the PCB
- 8 M3 × 4 mm (or 6 mm) socket head cap screws: 4 for the display, 4 for the PCB
- 12 M3 × 8 mm flat head screws for the case assembly
