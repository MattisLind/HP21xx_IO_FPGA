# Integrated HP 21xx I/O board

Open [HP21xx_IO.kicad_pro](HP21xx_IO.kicad_pro) in KiCad. The root drawing is
[HP21xx_IO.kicad_sch](HP21xx_IO.kicad_sch). A four-page
[schematic PDF](HP21xx_IO.pdf) is saved alongside it.

## Connector placement trial

The trial places **RJ45 → 4P4C → EDAC 341 card edge → SD → USB-C** from the
left extractor to the right extractor in the KiCad front view. J2001 retains
the HP 21xx backplane fingers and the prototype mounting holes remain in place.

[PCB](HP21xx_IO.kicad_pcb) · [Placement PDF](connector-placement.pdf)

![KiCad connector placement](connector-placement.svg)

| Ref | Placement in prototype coordinates |
| --- | --- |
| J1006 | Adam Tech MTJ-885X1 from TME. Mouth at X 74.14, Y 25.63 mm. Top-mounted with a nominal height of 11.70 mm. |
| J1007 | Molex 95501-2441, TME MX-95501-2441. Mouth centered at X 88.52, Y 43.70 mm, facing inward in this trial. Footprint follows the MPSI host pattern. |
| J1002 | SHOU HAN SD-CARD 11P / C7529393 from the paper-tape emulator V2.x. Mouth at X 180, Y 31.12 mm. Confirm seated-card depth and finger access for withdrawal. |
| J3001 | EDAC 341-compatible 30 gold fingers, 2.54 mm pitch, 8 mm long. Tongue tip centered at X 130, Y 21.73 mm. Dashed rectangle is the nominal socket envelope. Allow additional room for the printed hood and cable. |
| J1001 | HRO USB-C mouth at X 205, Y 30.23 mm, next to the right extractor. Verify cable overmould clearance. |
| LEDs | Six LEDs along Y 36.68 mm behind the card edge. Verify sight lines in the cage with the mated cable. |

The neighboring card's 16 mm hood is a separate 3D obstruction. Measure its
installed offset and check both extractors, cable insertion and latch sweep,
SD withdrawal and the LED sight lines. The EDAC socket and printed hood need a fit check, and contact
assignment is still open. The former 48-way I/O tongue is replaced with a 44.60 mm wide tongue. The straight service edge spans the measured 145.2 mm between extractors. The nominal body gaps are about 1.1 mm from the left extractor to RJ45 and 1.2 mm from RJ45 to the pendant jack in plan view.

J2002 is a vertical two-pin JST PH bench input near the HP 21xx backplane
fingers. Q2121 is the grounded-gate AO3401A for reverse-polarity protection.
Use the bench input with the card removed from the HP 21xx.

## Electrical capture status

[Design revision 0.13](../../requirements/INTEGRATED_BOARD_DESIGN.md) is
captured for the two TLV62585 rails, 10 nF common PGOOD delay, isolated
reset outputs, PB0 VBUS detector and quad flash. FPGA P61 drives the LED
through a buffer. Six configuration pins have output-only expansion branches.
M0 and M1 are conditional inputs, with 10 kΩ straps at R6/R7. P143 is spare.
The PCB remains a placement draft. Fit-check the jack and plug clearances, then
complete the board placement and routing.

## Four schematic sheets

The HP interface uses A2 to preserve the spacing of the original circuits.
The other sheets use A3. Each receiver has a series diode from the NPN
emitter (anode) to ground (cathode), as in HP21xxReceiverDriver revision
`fc92e9d4`. This corrects the base-to-emitter clamp in the initial capture.
Each ACT04 input retains its 2 kΩ pull-up to +3V3.

| Drawing | Captured contents |
| --- | --- |
| FPGA root | All 144 package pins on one symbol; two buck regulators; SPI configuration flash and bias; shared 50 MHz oscillator/fan-out and series positions; accepted FPGA JTAG header; 21 FSMC/AUX disconnect links; FPGA status and HP 21xx/core power indicators; initial local bypassing. |
| STM32 | All 100 package pins on one symbol; independent 8 MHz crystal; shared +3V3; HRO USB-C and ESD/sense/Rd circuitry; SD-CARD 11P logical contact map, card switches and pulls; accepted SWD header; BOOT0/DEV jumpers; PG-qualified reset and button; SN75185 and pendant/spare receiver translation; MCU status indicator and separate RJ45 and 4P4C symbols. |
| HP 21xx interface | All **43 receivers**, **24 drivers**, **four hex ACT04 ICs**, per-channel resistor/diode networks; logical 86-contact HP 21xx edge numbering; power entry and PON bus receiver. Driver-input pull-ups go to **+3V3_HP**. |
| Expansion | Access to 31 FPGA/shared nets, 24 MCU spare nets and 12 spare RS-232 nodes. Test-point symbols are logical access placeholders; 30-contact edge and post allocation remain open. |

Accepted purchasing
identities are carried in `Manufacturer`, `MPN`, `LCSC`, `TME`, `Source` and
`BOM_Item` symbol fields. Schematic reference numbers do not replace the
functional BOM's stable item IDs.

Cross-sheet signals use explicit hierarchical labels/pins; supply names use
global power labels. The 19 FSMC wires and two AUX nets reach the expansion
sheet on the FPGA side of their disconnect links. MCU JTAG series resistors
are in the MCU branches; the external FPGA header stays on the FPGA nets.

## Validation performed

KiCad exports the placement and schematic. The trial is unrouted and the
existing incomplete circuits still generate ERC findings. The netlist
confirms the four J1007 contacts match the MPSI host assignment.

[capture_validation.json](capture_validation.json) records the initial check.
That exported KiCad netlist contains **1,665 checked connected pins**, with
**zero unintended merges of differently named design nets**. The checker
also verifies all 144 FPGA and 100 MCU package numbers, exact HP 21xx channel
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

- Measure the PGOOD reset release, flash-ready margin, x4 timing and host
  auto-boot readiness. Verify vertical IDC plug height and adjacent-card clearance.
- The wire-wrap prototype validated the HP 21xx driver/receiver pull-ups. Verify
  electrical timing and resistor dissipation on the integrated PCB.
- Capture Ethernet PHY, H1102NLT magnetics, PHY LED support,
  strap/termination/filtering and ESD/isolation circuitry. Those selected
  parts are still in the functional BOM, not silently omitted from the design.
- Verify jack tails and cord continuity. Verify the TPS2553 current limit and short-circuit behavior.
  Finish hardware UART isolation.
- Reconcile remaining bulk/bypass, series-link and protection positions from
  the coverage CSV. The first pass intentionally does not auto-place every
  speculative BOM row as a disconnected symbol.
- Verify SD-CARD 11P shell/switch common pads; GOODWORK ESD pinout; exact flash,
  crystal, oscillator, inductors and connector mechanical drawings. Blank
  footprint fields explicitly preserve work that has not been checked.
  Generic assigned footprints still need mechanical review against the exact
  manufacturer's drawings before PCB transfer.
- Assign the 30 edge contacts and finish the expansion post geometry.
  Check HP 21xx backplane finger orientation, plating and bevel before fabrication.
- Review reset/partial-power behavior, FPGA configuration bias, PON levels,
  resistor dissipation, crystal startup, power LED sensing and HP 21xx timing.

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
generator, reset circuit and manifest are reconciled with revision 0.12**. **Preserve manual KiCad edits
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
