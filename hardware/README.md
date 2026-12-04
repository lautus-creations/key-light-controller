# Hardware

Design files for the controller PCB (rev 0.3) and a reference panel design. Assembly steps are in the [Build Guide](../docs/BUILD.md).

> [!WARNING]
> **Safety and liability**
>
> Building and using this project involves soldering, a mains-powered 24 V supply, and currents of several amps. Mistakes can cause electric shock, fire, burns, or damage to equipment. Build it only if you are competent to do this kind of work, follow the safety instructions for your power supply and tools, and comply with local electrical codes. Never work on the controller or panels while they are powered.
>
> By building or using this project, you acknowledge these risks and voluntarily assume all risk arising from it, including the risk of personal injury or death and of damage to or loss of property. The design, firmware, and documentation are provided "as is" and "with all faults," without warranty of any kind, express or implied. The authors accept no liability for personal injury, death, or property damage or loss arising from their use. This notice is in addition to the warranty disclaimers and limitations of liability in this repository's licenses.

```
hardware/
  EasyEda Project/            EasyEDA Pro project (schematic and PCB source)
  schematics/                 Schematic and PCB layout PDFs
  gerber/                     JLCPCB order package: gerbers, BOM, pick-and-place
  bom/                        Hand-assembly BOM (through-hole and off-board parts)
  mechanical/
    enclosure/pcb/            Controller enclosure (STL)
    panels/reference-design/  Reference panel design
```

STEP models of the controller housing and the board are attached to the GitHub release.

## What has been built

Rev 0.1 is the only revision that has been fabricated and assembled. The units in service, including the boards pictured under [Revisions](#revisions), are rev 0.1.

Rev 0.2 and rev 0.3 exist as design files only. Neither has been ordered, built or powered. Parts, nets and pinout are unchanged across all three revisions.

The files in this directory are therefore the corrected design, while the board that has actually run is the uncorrected one. If you build this, you are building a revision nobody has built yet. Check your work against the schematic rather than against the photos.

## Ordering

| File | Contents |
|---|---|
| `gerber/CCTRL_rev0.3_gerber_*.zip` | Gerbers |
| `gerber/CCTRL_rev0.3_PickAndPlace_*.xlsx` | Component placement for assembly |
| `gerber/CCTRL_rev0.3_BOM_*.xlsx` | Board BOM as exported from EasyEDA, with LCSC part numbers |
| `bom/CCTRL_rev0.3_BOM_hand-assembly.csv` | Through-hole parts, DevKit socket headers and off-board parts, for hand assembly |

Upload the gerbers, BOM and pick-and-place to JLCPCB. Parts you choose to fit yourself, the DevKit socket headers and the off-board parts are listed with order numbers in the hand-assembly BOM. Steps are in the [Build Guide](../docs/BUILD.md#2-order-the-pcb).

## Ratings

Up to 2.4 A per panel and 6 A total. Fuse caps: 3 A per panel, 7.5 A at the input. See "Ratings and Fuse Selection" in the top-level README.

## Revisions

| Rev | Changes |
|---|---|
| 0.3 | Silkscreen labels on the I2C headers. Input terminal block IN-CN1 rotated 180° so its wire entries face the top edge of the board, clear of the fuse holder. Same parts, nets and pinout as rev 0.2. |
| 0.2 | Two footprint fixes found in rev 0.1 testing: the 24 V input terminal footprint was rotated 90°, tying the wrong pins together for the specified part, and the DevKit socket rows were about 2 mm too narrow. Same parts, nets and pinout as rev 0.1. |
| 0.1 | First board. |

### Rev 0.1 boards

![A rev 0.1 board with the DevKit seated and the DORABO input terminal block fitted at IN-CN1.](../docs/images/photos/board-rev0.1-assembled.jpg)

![A rev 0.1 board with the DevKit removed, showing the empty socket headers and the area the module covers.](../docs/images/photos/board-rev0.1-bare.jpg)

Rev 0.1 cannot be built from this repository, so these are a record rather than a reference. In the first photo IN-CN1 carries the DORABO part the BOM calls for, in the orientation rev 0.3 uses. In the second it carries a pluggable block fitted in its place, because the rev 0.1 footprint tied the wrong pins together for the DORABO and that connector's pinout suited the rev 0.1 pads as they were manufactured by the fab house. The rev 0.1 DevKit socket rows are also about 2 mm too narrow, so those header pins are bent and offset to span them. Both faults were fixed in rev 0.2.

## Display

MSP3526 3.5" ST7796U IPS module with FT6336U capacitive touch. Datasheets, dimension drawings and a 3D model are on [LCDwiki](https://www.lcdwiki.com/3.5inch_IPS_SPI_Module_ST7796).

## License

The hardware design is released under the [CERN Open Hardware Licence v2, Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0).

Source Location: https://github.com/lautus-creations/key-light-controller

If you distribute boards or products based on this design, the license requires you to make the complete design source, including your changes, available under the same license, and to keep this notice and the Source Location with the product.

