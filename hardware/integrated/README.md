# Integrated HP 21xx I/O board

Open [HP21xx_IO.kicad_pro](HP21xx_IO.kicad_pro) in KiCad. The root drawing is
[HP21xx_IO.kicad_sch](HP21xx_IO.kicad_sch). A four-page
[schematic PDF](HP21xx_IO.pdf) is saved alongside it.

## Connector placement trial

The PCB and plots capture the trial before the 615008150021 change.
The modular jack positions are references for the next placement pass.

Open the [PCB in KiCad](HP21xx_IO.kicad_pcb) or use the
[1:1 placement plot](connector-placement.pdf) at actual size. The 1.6 mm PCB
uses the prototype outline at its original coordinates, including both tongues
and all 22 nonplated holes. Five endpoints moved by at most 0.0074 mm to close
the outline. Both gold finger footprints follow the prototype contact centres
and wipe areas. J2001 is the HP backplane connector. J3001 is the 48-contact
external I/O edge reserved for the expansion pin assignment.

The [cage and card photos](../../requirements/Board) show the gray cable hood
and the extractors. The trial assumes the photographed gap next to the gray
extractor is on the right shoulder in the KiCad front view. Both extractors
use the same envelope, **29 mm wide, 25 mm inboard from the respective side
edge, and 9 mm high**. This puts approximately 4 mm outside each side edge.
The front-to-back extent on `User.Drawings` is estimated from the photos.
The prototype has nonplated holes at **MH14 (42.672, 38.862)** and
**MH11 (232.600, 38.735) mm**, marked as candidate pivots. Compare their
0.8 mm bores with the actual mounting pins and check the lever sweep.

![KiCad front view showing both extractors, the USB-C opening, and the latched and ejected SD card positions](connector-placement.svg)

| Ref | Placement in the prototype coordinates |
| --- | --- |
| J1001, USB-C | Mouth at **X 205.0, Y 30.2262 mm**, flush with the right shoulder. The HRO shell is 8.94 mm wide and its footprint courtyard is 10.64 mm wide. That leaves 0.18 mm per side in the 11 mm opening at nominal placement. Try the actual cable overmould. |
| J1002, full-size SD | XUNPU **SD-106M / C266603**, push-push. Mouth at **X 81.0, Y 37.5 mm**, recessed **7.27 mm** from the shoulder. The card projects 6 mm when latched, leaving **1.27 mm inside** the outline. Press it a further 1 mm to release it. The ejected card sticks out about **3.73 mm** for removal. |
| J1006 / J1007, Ethernet / pendant | The trial mouths are at **X 146 / 112, Y 42 mm**. Both new tab-up mid-mount jacks need board-edge recesses. Open access lanes at those trial coordinates would intersect the small I/O finger row. Review another placement while preserving the prototype fingers. |
| J1 / J1003, JTAG / SWD | Right-angle keyed 2.54 mm IDC14 and IDC20, with room shown for the plug and initial ribbon bend. CONNFLY ZL231-14KG and ZL231-20KG are trial candidates for the generic KiCad footprints. |
| Status LEDs | FPGA, STM32, +3V3, +1V2, Ethernet link and speed are placed near the I/O end. The cage and hood viewing angles still need checking. |

The recessed SD and modular jacks have straight access lanes with the card
installed and the optional 48-way hood removed. The hood projection crosses
those lanes when mated. Check simultaneous access with the actual hood profile,
slim plugs and adjacent cards before fixing these placements. The draft places
connector and LED footprints. Routing and the remaining board placement follow
the electrical capture.

The [SD-106M footprint](HP21xx.pretty/SD_XUNPU_SD-106M.kicad_mod) uses the
manufacturer's hole datum for the 11 contact pads and keeps front copper
clear of the write-protect mechanism. Check shell tab continuity and press
and eject access with the actual socket and neighboring cards fitted.
[XUNPU drawing](https://static.chipdip.ru/lib/978/DOC012978091.pdf) ·
[JLCPCB C266603](https://jlcpcb.com/partdetail/Xunpu-SD106M/C266603)

The local [Würth footprint](HP21xx.pretty/RJ45_Wuerth_615008150021.kicad_mod)
is assigned to both jacks in the schematic. It follows the staggered hole
pattern and marks the approximate notch on User.Drawings. Verify the
undimensioned notch profile and pin 1 against a sample before cutting the
PCB. Review the underside, hood and plug/latch clearance. Assign the four
pendant cable contacts and mark its powered jack distinctly.
[Würth drawing](https://www.we-online.com/components/products/datasheet/615008150021.pdf).

## Electrical capture status

[Design revision 0.11](../../requirements/INTEGRATED_BOARD_DESIGN.md) is
captured for the two TLV62585 rails, 10 nF common PGOOD delay, isolated
reset outputs, PB0 VBUS detector and quad flash. FPGA P61 drives the LED
through a buffer. P62 shares flash IO2 and conditional GPIO. P143 is spare.
The PCB remains a placement draft. Complete the power and signal routing and
relocate the new jacks after mechanical review.

## Four A3 sheets

| Drawing | Captured contents |
| --- | --- |
| FPGA root | All 144 package pins across four units; two buck regulators; SPI configuration flash and bias; shared 50 MHz oscillator/fan-out and series positions; accepted FPGA JTAG header; 21 FSMC/AUX disconnect links; FPGA status and HP/core power indicators; initial local bypassing. |
| STM32 | All 100 package pins; independent 8 MHz crystal; shared +3V3; HRO USB-C and ESD/sense/Rd circuitry; SD-106M logical contact map, card switches and pulls; accepted SWD header; BOOT0/DEV jumpers; PG-qualified reset and button; SN75185 and pendant/spare receiver translation; MCU status indicator and two 8P8C symbols. |
| HP interface | All **43 receivers**, **24 drivers**, **four hex ACT04 ICs**, per-channel resistor/diode networks; logical 86-contact HP edge numbering; power entry and PON bus receiver. Driver-input pull-ups go to **+3V3_HP**. |
| Expansion | Hierarchical access to the 25 FPGA/shared nets, 25 MCU spare nets and 12 spare RS-232 nodes. Test-point symbols are logical access placeholders; physical top connector/post allocation remains open. |

Accepted purchasing
identities are carried in `Manufacturer`, `MPN`, `LCSC`, `TME`, `Source` and
`BOM_Item` symbol fields. Schematic reference numbers do not replace the
functional BOM's stable item IDs.

Cross-sheet signals use explicit hierarchical labels/pins; supply names use
global power labels. The 19 FSMC wires and two AUX nets reach the expansion
sheet on the FPGA side of their disconnect links. MCU JTAG series resistors
are in the MCU branches; the external FPGA header stays on the FPGA nets.

## Validation performed

KiCad **10.0.5** exports the updated schematic and placement. The placement
DRC found no geometry violations and reports the expected unrouted connections.
The updated ERC retains the two earlier UART errors and flags isolated labels
for the unfinished jack and LED circuits.

[capture_validation.json](capture_validation.json) records the initial check.
That exported KiCad netlist contains **1,665 checked connected pins**, with
**zero unintended merges of differently named design nets**. The checker
also verifies all 144 FPGA and 100 MCU package numbers, exact HP channel
counts, three regulators, 21 transport/AUX links, local bypass counts, all
four A3 sheets, and both USB-C data orientations against the HRO footprint.

The [initial ERC report](initial_erc.json) has **two errors and 17 warnings**;
none are suppressed. The errors are the unconnected pendant RS-232 receiver
input and unresolved shared UART buffer `/OE` control. Two warnings concern
the stock Spartan-6 symbol modeling the deliberately grounded HSWAPEN and
SUSPEND pins as bidirectional. The remaining warnings identify incompletely
captured signal endpoints, primarily Ethernet and service/expansion nets.
There are no connection-grid, connected-NC or nonexistent-footprint-link
violations. ERC is not clean and the design is not electrically accepted.

The per-pin comparison checks capture integrity, not transistor behavior,
reset thresholds, power-up sequencing, USB compliance, signal integrity or
physical pin numbering of connectors whose drawings remain unreviewed.

## Remaining capture work

Use [bom_capture_coverage.csv](bom_capture_coverage.csv) for every functional
BOM item's planned and currently captured reference counts. The complete
[functional BOM](../../requirements/INTEGRATED_BOARD_BOM.csv) remains the
procurement/design baseline; do not order from the partial schematic BOM.

- Rework power/reset before layout: remove the third buck and SS14 OR;
  replace both retained regulators with PG-capable variants and correct
  symbols/footprints; merge all 3.3 V distribution into one regulator output;
  remove the PON conditioner/reset gate/diode; add PG qualification, bounded
  flash-ready delay and separate reset outputs. PON remains on its HP receiver.
- Rewire the former HP detector to PB0 as active-low VBUS sensing, remove
  the direct divider, expose PA0 expansion and remove the extra MCU power LED.
- Check the connector placement with the intended right-angle IDC parts, the
  actual cage and cables. Measure startup vs auto-boot.
- Capture Ethernet PHY, H1102NLT magnetics, PHY LED support, PHY reset,
  strap/termination/filtering and ESD/isolation circuitry. Those selected
  parts are still in the functional BOM, not silently omitted from the design.
- Close the pendant numbered contact pinout, +5 V current-limit resistor,
  protection and hardware UART `/OE` gating. No unapproved cable pin numbers
  or current limit were invented.
- Reconcile remaining bulk/bypass, series-link and protection positions from
  the coverage CSV. The first pass intentionally does not auto-place every
  speculative BOM row as a disconnected symbol.
- Verify SD-106M shell/switch common pads; GOODWORK ESD pinout; exact flash,
  crystal, oscillator, inductors and connector mechanical drawings. Blank
  footprint fields explicitly preserve work that has not been checked.
  Generic assigned footprints still need mechanical review against the exact
  manufacturer's drawings before PCB transfer.
- Assign the 48 external I/O contacts and finish the expansion post geometry.
  Check HP backplane finger orientation, plating and bevel before fabrication.
- Review reset/partial-power behavior, FPGA configuration bias, PON levels,
  resistor dissipation, crystal startup, power LED sensing and HP timing.

## Files and repeatable checks

[HP21xx.kicad_sym](HP21xx.kicad_sym) is a project-local symbol library.
SN75185/CDCLVC1104 pin numbering follows the linked TI data sheets in the
design. Standard NPN, ACT04 and flash graphics are aliases with explicitly
reviewed package-number connections; manufacturer-specific electrical and
footprint checks still apply. Every sheet also embeds its used definitions,
so opening the initial drawing does not depend on the generator being run.

[scripts/kicad_capture.py](../../scripts/kicad_capture.py) generated this first
pass from the installed KiCad symbols and reviewed pin CSVs. It refuses to
overwrite existing sheets without `--force`. It still encodes the obsolete
circuit and refers to removed BOM functions; **do not regenerate until the
generator, reset circuit and manifest are reconciled with revision 0.11**. **Preserve manual KiCad edits
before regeneration**; this is a seed generator, not a round-trip editor.
The capture manifest and checker must be updated if subsequent manual work
changes references or nets.

The original capture checker uses the initial schematic manifest and writes
the original-style coverage report. Use the following direct KiCad exports
for the connector trial.
From the repository root, with KiCad CLI on `PATH`:

```sh
mkdir -p build/connector-fit
kicad-cli sch export netlist hardware/integrated/HP21xx_IO.kicad_sch -o build/connector-fit/current.net
kicad-cli sch erc hardware/integrated/HP21xx_IO.kicad_sch --format json -o build/connector-fit/connector-erc.json
kicad-cli pcb drc hardware/integrated/HP21xx_IO.kicad_pcb --format json -o build/connector-fit/placement-drc.json
```

On this Mac the CLI is
`/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli`. KiCad's local GUI
state and transient lock files are ignored in this project directory.
