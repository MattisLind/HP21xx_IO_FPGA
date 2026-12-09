# Integrated-board BOM notes

Revision 0.14, 2026-12-09. Companion to the
[design review](INTEGRATED_BOARD_DESIGN.md).

The [functional BOM](INTEGRATED_BOARD_BOM.csv) is the editable master.
The [purchasing CSV](INTEGRATED_BOARD_PURCHASING_BOM.csv) sums identical
parts and uses `Functional_items` to identify their source rows.
The [capture coverage](../hardware/integrated/bom_capture_coverage.csv)
records schematic references and open layout or circuit items.

## Reading the CSVs

- `Quantity` means fitted pieces per board, excluding buying multiples,
  assembly attrition and spares. A blank quantity means unresolved, never zero.
- `Quantity_basis` distinguishes channel-derived counts, explicit design
  requirements and provisional placement allowances. Initial bypass counts,
  bulk capacitors and signal-conditioning positions must be reconciled with
  the schematic and layout.
- `Fit=DNP` means zero initially fitted parts; the notes identify reserved
  footprints. `Fit=PCB feature` means copper pads, not purchased hardware.
- `Selected` retains the agreed device or topology. `Proposed` identifies a
  new support-part selection awaiting circuit/footprint review. Neither status
  claims electrical validation. `TBD` identifies an unresolved design or
  sourcing decision explicitly instead of supplying an invented part number.
- `Library_status` distinguishes a checked JLCPCB listing, an LCSC identity
  whose JLCPCB assembly eligibility still needs checking, and a mapping
  inherited from the earlier design review. An LCSC number alone does not
  establish JLCPCB assembly availability. Exact manufacturer and package
  must match; similarly named parts from another manufacturer are not assumed
  interchangeable.
- `Catalog_URL` and `Datasheet_URL` provide source references. Research was
  performed on 2026-11-08; accessible pages include cached regional listings.
  Stock, prices, Basic/Extended classification and assembly eligibility need
  a refresh at ordering. Stock counts are deliberately not frozen into the BOM.

No reference designators or placement coordinates have been invented. Add
these from the actual schematic and PCB before generating a JLCPCB upload
and placement file. The purchasing CSV is for procurement planning; it does
not supply missing references or certify the proposed circuitry.

## Scope and count derivation

The scope is one integrated HP 21xx I/O board: FPGA, STM32, all 43 HP 21xx receiver
channels and 24 output-driver channels, two PG-capable buck supplies, clock/reset
support, USB-C, full-size SD, pendant RS-232 and spare channels, Ethernet,
debug headers, configuration jumpers and expansion provisions. It does not
include a separate pendant PCB, external programmers, cables or an SD card.
Those accessories need their own selected designs or procurement requirements.

The HP 21xx interface is derived from the locally saved
`build/reference/receiver-driver/netlist.xml` topology and design section 3.2.5:

| Circuit | Per channel | Board total |
| --- | --- | --- |
| Receiver | One NPN, one reverse-BE clamp diode, 1 kΩ base series, 2 kΩ input termination, 220 Ω collector pull-up | 43 of each |
| Driver | One NPN, one Schottky base clamp, 22 Ω collector feed, 220 Ω base bias, 2 kΩ logic-input pull-up | 24 of each |
| Driver logic | Six ACT inverters per IC | Four 74ACT04 ICs |

This is a topology reference, not a claim that the saved netlist is the
newest upstream revision. Its driver-input pull-ups still connect to +5 V;
the BOM explicitly uses the corrected **+3V3** connection. The module's
LDOs and DIP carrier connectors are omitted because the integrated board
supplies those rails centrally. Use Basic **C17557** for the receiver and driver 220 Ω positions. The 0805
part is rated 125 mW at 70 °C. Driver dissipation is about 90 mW per channel
at nominal supply. The wire-wrap prototype validates the topology and values.
The assembled PCB still needs a thermal check.

The HP 21xx circuits use 67 MMBT2369A-family transistors; a separate proposed
USB VBUS detector and the 1.2 V power LED sensing transistor reuse that part,
making 69 in the purchasing view. Receiver
diodes are proposed as 1N4148WS/SOD-323 and Schottkys as DIOTEC
BAT54WS/SOD-323. The source's `BAT54J` value, SOD-523 footprint and LCSC
field are not a consistent ordering identity; they are not copied blindly.
Verify the proposed substitutions' forward drops, dynamics and footprints.

Initial FPGA bypass allowance is **21 × 100 nF**, based on five VCCINT,
five VCCAUX and eleven VCCO pins in the package-pin CSV. Initial MCU bypass
allowance is **six VDD capacitors**, plus separate VBAT, analog supply and
VCAP support. These are explicit planning counts, subject to manufacturer
PDN guidance and actual placement. Bulk capacitors are additional local
positions, not accidental copies of the regulator output capacitors.

## Sourcing and cost choices

Electrically through-hole parts are assigned to **TME**, including unresolved
expansion hardware. The user-selected **HRO TYPE-C-31-M-12/C165948 USB-C**
connector is supplied and soldered by **JLCPCB** in SMT assembly, including
its specified retention footprint. SMT components use **JLCPCB** where matched. The custom PCB and
its HP 21xx edge fingers are fabrication items, not a purchased card-edge socket.

- Ethernet uses Adam Tech MTJ-885X1 from TME. Verify plug access and 100BASE-TX performance.
- Fit one Molex 95501-2441 4P4C pendant jack from TME. Adam Tech MTJ-445X1
  is an alternate with its own land pattern. [Molex at TME](https://www.tme.eu/en/details/mx-95501-2441/rj-connectors/molex/95501-2441/) · [Adam Tech at TME](https://www.tme.com/us/en-us/details/mtj-445x1/rj-connectors/adam-tech/).
- The external I/O uses 30 hard-gold PCB fingers. The cable assembly uses
  one EDAC 341-030-500-202 socket with screw lugs for the printed hood.
- External Ethernet magnetics: **Pulse H1102NLT, C18584**, JLCPCB Extended.
  Pulse lists LAN8720A among compatible PHYs. The 12.7 × 7.1 mm catalog body
  does not describe the full lead span; use the manufacturer footprint.
- **Six SMT LEDs**, each with a separate **470 Ω/C23179**: FPGA, STM32,
  Ethernet link/activity, Ethernet speed/status, shared +3V3 and +1V2_FPGA
  presence. Retain **KT-0603R/C2286**, subject to viewing-angle review; the
  removed MCU supply no longer has a power LED. Place all six near the
  smaller-connector I/O edge and preserve visibility with plugs/SD inserted.
  PHY polarity/straps and core sensing still need electrical validation.

- Common 100 nF capacitors use **YAGEO CC0603KRX7R9BB104/C14663**, verified
  as JLCPCB Basic, instead of the earlier Samsung C1591 Extended listing.
  Both are nominal 100 nF / 50 V / X7R / 10% / 0603. Common resistors, LEDs
  and links use checked Basic listings where available to reduce feeder fees.
- **Right-angle keyed IDC14/IDC20**, 2.54 mm THT, replace the vertical
  debug-header selections. B128/B129 are explicitly TBD until exact TME parts,
  pin-1/keying, maximum height and the full mated cable/strain-relief geometry
  pass the cage fit check. No obsolete vertical part remains in purchasing.
  The smaller-connector I/O edge also carries extractors: measure their mount,
  sweep and finger access, plus the large HP 21xx edge connector's female socket,
  before fixing jack/USB/SD/header placement.

- USB-C is restored to **HRO TYPE-C-31-M-12/C165948**, accepted for supply
  and SMT soldering by JLCPCB. The GCT/TME proposal is removed from both CSVs.
- The **100 nF C14663** capacitors, **C2286 LEDs** and
  **Pulse H1102NLT/C18584** external magnetics are recorded as accepted.

### Regulator power LEDs

The shared +3V3 output has one rail -> 470 Ω -> red LED -> GND
indicator; there are exactly two power LEDs including core presence. A red LED cannot run directly from the 1.2 V output. Its indicator
therefore uses **+3V3 -> 470 Ω -> LED -> NPN collector**, emitter to GND,
with **1 kΩ from +1V2_FPGA to base** and **100 kΩ from base to GND**.
The proposed NPN is the existing MMBT2369ALT1G/C94404. This indicator needs
+3V3 as well as the 1.2 V rail; it is a presence indicator, not a calibrated
undervoltage detector. Check startup, low-current gain and visibility on hardware.
Allocate approximately 3 mA for each LED branch and up to 0.6 mA for core-rail
base drive. The core LED branch itself loads +3V3.

## Decisions still needed before release

Review the open UART, pendant current-limit validation, Ethernet termination,
expansion hardware and programming header choices. Blank quantities denote
unresolved counts. B001–B010 cover the two TLV62585 rails. B145–B150
cover wired PGOOD and the independent reset branches. B151 buffers the
P61/IO3 activity LED. Validate startup and the shared rail under load.

The expansion requirement includes 31 FPGA/shared nets, 24 MCU spare nets,
six spare RS-232 logic nodes, six RS-232 line nodes, grounds and supply access.
Do not count AUX1/AUX2 twice. The top connector allocation and proper
wire-wrap post fit/height are layout decisions; the prototype's 5,379 pad
count is not a requirement to buy 5,379 posts.

Ethernet nRST is held low until PE5 releases it after the PHY supply and clock
delay. The two main resets use the regulator PGOOD node with 10 nF and
independent open-drain sinks. Programming headers are vertical TME
**ZL231-14PG** and **ZL231-20PG**.

Reconcile every line with schematic references; validate resistor dissipation,
capacitor bias/ESR, crystal startup, isolation/ESD topology and partial-power
behavior; then refresh exact JLCPCB/TME orderability and buying quantities.
Regenerate the purchasing view after any functional-BOM change.
