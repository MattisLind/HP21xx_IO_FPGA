# Integrated-board power calculation and component selection

Revision **0.12 — 2026-11-28 — TLV62585 and timed PGOOD**. Companion to
[INTEGRATED_BOARD_DESIGN.md](INTEGRATED_BOARD_DESIGN.md).

The HP 21xx supply ratings supplied by the user are **4.85 V / 50 A** (4.5 V on the HP 2116) and
**−2 V / 15 A** for the machine. These establish available source capacity,
not the current rating of an individual card-edge contact or this PCB.
The board also has +12 V and −12 V available for RS-232. +28 V is unused.

## 1. Supply arrangement

HP 21xx supplies the complete board through **two buck stages**: shared **+3V3**
and FPGA core **+1V2_FPGA**. Remove the third MCU buck and both SS14 power-OR
diodes. USB VBUS provides presence sensing and connector protection reference
only. The former standalone USB-powered MCU/SD bench-recovery use case is
removed; USB communications and recovery remain available with HP 21xx power on.

Use two **TI TLV62585PDRLR / C485118**, 3 A, SOT-563. PG is pin 6.
[TI data sheet][buck-ds].

| Rail | Source | Loads | Planning load | Regulator rating |
| --- | --- | --- | --- | --- |
| +3V3 | HP 21xx 4.85 V | FPGA VCCO/VCCAUX, HP 21xx logic bias, flash, clock, Ethernet, STM32, SD and support | **1.2134 + 0.500 = 1.7134 A** | **3 A rated**; verify combined transients and thermal headroom |
| +1V2_FPGA | HP 21xx 4.85 V | FPGA VCCINT | **1.0 A provisional** | 3 A |

```text
HP 21xx 4.85 V ---> buck with PG ---> +3V3 (all 3.3 V loads)
          +--> buck with PG ---> +1V2_FPGA
               PG outputs tied -> RAILS_GOOD -> separate FPGA/MCU reset outputs
USB VBUS ----> presence detector and USB protection reference only
HP 21xx 4.85 V ---> HP 21xx driver circuits and protected pendant +5 V
HP 21xx ±12 V ----> RS-232 transceiver
HP 21xx −2 V -----> receiver input termination
```

The shared 3.3 V stage has **1.2866 A** nominal headroom against the 3 A rating.
Verify simultaneous SD/Ethernet/FPGA startup and load steps; increase capacity
if necessary while preserving PG. Local analog filtering does not create a
separately powered MCU domain. Never join outputs of two live bucks to obtain
the shared rail. The 3 A rating is capacity, not predicted consumption.
Use the FPGA power estimator and actual supported images/loads to refine the
allowances. [Spartan-6 supply requirements](https://docs.amd.com/api/khub/documents/5xGMdRIxMi0ioQ1azGBsvQ/content).

Use the two open-drain PG outputs with one pull-up and a hardware qualifier,
then separate reset branches. Release startup without PON or firmware;
preserve local MCU reset isolation and flash-ready timing. Detailed reset,
brownout and auto-boot acceptance requirements are in
[design section 3.2.7](INTEGRATED_BOARD_DESIGN.md#327-rail-qualified-reset-and-early-configuration).
Fit a 10 kΩ pull-up and 10 nF to ground on RAILS_GOOD. The SN74LVC1G14
drives two separate 2N7002 reset pull-downs.

## 2. Pull-ups and shared 3.3 V load

The inspected
[receiver/driver source](https://github.com/MattisLind/HP21xxReceiverDriver/tree/fc92e9d4aa22cc9dab332444d343fde6f802ec13)
uses **220 Ω receiver collector pull-ups to 3.3 V**, **2 kΩ driver logic-input
pull-ups to 3.3 V**, and **220 Ω driver base-bias resistors from +5 V**.
The integrated board needs 43 receiver and 24 driver channels.

For a conservative pull-up calculation, take the sinking transistor/output
voltage as zero: `I = N × V / R`. This overestimates current slightly.

| Load on `+3V3` | Calculation or allocation | Current |
| --- | --- | --- |
| 43 receiver pull-ups, all sinking | `43 × 3.3 / 220` | **645.0 mA** |
| 24 driver-input pull-ups, all pulled low | `24 × 3.3 / 2000` | **39.6 mA** |
| Transport/startup bias allowance | Upper allowance equivalent to `19 × 3.3 / 4700`; actual fitted pull-ups to be enumerated | 13.4 mA |
| Rail qualification/reset reserve | Conservative allowance retained for the shared PG and both reset branches | 10.4 mA |
| FPGA VCCAUX plus VCCO internal/switching load, excluding the external resistor currents above | Planning allocation pending power estimate | 200 mA |
| Configuration flash, including programming | GD25Q64E program/erase allowance | 25 mA |
| Shared oscillator plus fan-out | Source and three buffered 50 MHz branches; see section 9 | 50 mA |
| FPGA LED | Allocation; final resistor depends on LED voltage/brightness | 5 mA |
| Other bias, support and expansion reserve | Includes about 6 mA for shared 3.3V and core-presence power LED branches | 25 mA |
| Existing FPGA/interface subtotal | Before Ethernet | **1,013.4 mA** |
| Ethernet PHY, magnetics drive and LEDs | New engineering allowance; see section 7 | **200 mA** |
| FPGA/interface/clock/Ethernet subtotal | Includes retained startup reserve | **1,213.4 mA** |
| STM32/SD/support | Section 3 allowance | **500.0 mA** |
| **Total shared +3V3** | All 3.3 V loads | **1,713.4 mA ≈ 1.71 A** |

Do not increase the 220 Ω values simply to reduce consumption without
checking receiver rise time, loading and HP 21xx bus timing. At all 43 receivers
low, the pull-up network alone dissipates **2.13 W**, distributed across the
resistors: `3.3² / 220 = 49.5 mW` each. Select resistor packages with suitable
temperature derating; 0603 or 0805 provides more margin than a 62.5 mW 0402.
Also verify receiver transistor collector/base drive at this load.

An LDO supplying the shared 1.7134 A rail from 4.85 V would dissipate
`(4.85 − 3.3) × 1.7134 = 2.66 W`. At assumed 90% buck efficiency, regulator
loss is about `3.3 × 1.7134 × (1/0.9 − 1) = 0.63 W`. This motivates a buck
even though the HP 21xx has ample input current available. Efficiency here is an
estimate, not a guaranteed value for the final layout.

## 3. MCU, SD and 1.2 V allowances

Budget **150 mA for STM32**, **300 mA for SD**, and **50 mA for LED/bias/
other support**, totaling **500 mA at 3.3 V** within the shared rail. Verify
the chosen card and MAC/DMA operating load. This share draws approximately
`3.3 × 0.50 / (4.85 × 0.90) = 0.378 A` from HP 21xx +5 V; there is no power-OR
diode loss. USB supplies none of this load. Check SD hot insertion/inrush
and simultaneous load steps at the shared regulator and local decoupling.

For 1.2 V at the provisional 1.0 A core allowance, an LDO from 4.85 V would
dissipate **3.65 W**. A buck at an assumed 85% efficiency loses about **0.21 W**.
The 3 A stage leaves capacity for startup and other FPGA designs,
but is not a substitute for a device/design-specific startup/dynamic check.

### 3.1 Selected buck support components

Use the same LC topology for both **TLV62585PDRLR** stages. These are
circuit selections; nominal values alone do not replace layout, bias and
transient validation. [TI design procedure, sections 8.2.2.2–8.2.2.5][buck-ds].

| Component | Selection | Per stage / total |
| --- | --- | --- |
| Inductor | **Bourns SRP5030T-1R0M/C2045644**, 1 µH ±20%, shielded, 5.7 × 5.2 mm, 3.0 mm maximum height | 1 / **2** |
| Input ceramic | **Samsung CL21A106KAYNNNE/C15850**, 10 µF, 25 V, X5R, ±10%, 0805 | 1 / **2** |
| Input HF bypass | **YAGEO CC0603KRX7R9BB104/C14663**, 100 nF, 50 V, X7R, ±10%, 0603 | 1 / **2** |
| Output ceramic | **Samsung CL31A226KAHNNNE/C12891**, 22 µF, 25 V, X5R, ±10%, 1206 | 1 / **2** |
| EN link | **UNI-ROYAL 0603WAF0000T5E/C21189**, 0 Ω, 0603, EN to that stage's VIN | 1 / **2** |
| Optional feed-forward position | Small capacitor footprint across upper feedback resistor, **DNP initially** | 1 footprint per stage |

The 1 µH / 22 µF nominal combination is in TI's validated LC matrix for
both 1.2 V and 3.3 V. Preserve at least the allowed effective capacitance
through tolerance, temperature and DC bias; account for all downstream rail
capacitance, including distributed bypassing and the SD card, in the final LC
and load-step check; TI's table anticipates up to 50%
capacitance reduction. Check the chosen MLCC curves at actual bias and fit
additional output capacitance only after checking the LC/transient response.
X5R is suitable for the intended board temperature range; thermal acceptance
includes the capacitors' 85°C limit.

At 4.85 V nominal and 1.5 MHz, inductor ripple is
`ΔI = VOUT × (1 − VOUT/VIN) / (L × fSW)`. This gives **0.70 A p-p**
at 3.305 V and **0.60 A p-p** at 1.200 V. Peak at the planning currents is
**2.06 A** and **1.30 A**, respectively. At 3 A output the nominal peaks
are **3.35 A** and **3.30 A**. A sensitivity case at 5.5 V, 0.70 µH and
1.2 MHz gives **3.79 A** and **3.56 A** peak at 3 A. Check the actual
inductor at temperature (14 mΩ max DCR, 7 A RMS, 11 A saturation), load steps and effective inductance.
Nominal capacitor-only ripple at 22 µF is `ΔI/(8 × fSW × C)`,
about **2.7 mV** and **2.3 mV**, before ESR, bias and layout effects.
The 3.3 V and 1.2 V input capacitor RMS currents at planning load are
approximately **0.80 A** and **0.43 A** from `IOUT × √(D × (1 − D))`.
[Bourns data sheet][inductor-ds].

### 3.2 Feedback and startup connections

`VOUT = 0.6 × (1 + Rupper/Rlower)`; use **1%, 0603 Yageo RC** resistors:

| Stage | Upper resistor: output to FB | Lower resistor: FB to GND | Nominal output |
| --- | --- | --- | --- |
| `+3V3` | **RC0603FR-07330KL**, 330 kΩ | **RC0603FR-0773K2L**, 73.2 kΩ | **3.3049 V** |
| `+1V2_FPGA` | **RC0603FR-07100KL**, 100 kΩ | **RC0603FR-07100KL**, 100 kΩ | **1.200 V** |

Thus the shared 3.3 V stage needs one 330 kΩ and one 73.2 kΩ resistor; the
1.2 V stage needs two 100 kΩ. Keep each feedback divider close to FB and
route its output sense after the inductor, away from SW. The IC integrates
its switching MOSFETs and soft start. EN is tied to VIN through the fitted
0 Ω link; provide access for controlled startup/supervision if required.
For SOT-563 **PDRL**, pins 1–6 are GND, SW, VIN, EN, FB and PG.
The 0 Ω enables, four feedback resistors and eight local LC/bypass passives
are itemized in the [BOM](INTEGRATED_BOARD_BOM.csv).

Place the input ceramic/HF bypass directly at VIN–GND, keep the SW/inductor
loop compact, and connect output returns with short wide copper. Use ground
planes and thermal copper. Verify HP 21xx input transients, SD insertion/inrush,
output overshoot, combined load steps and two-rail reset sequencing on the PCB.

### 3.3 Local MCU and reset supply support

At the MCU use **CL10A225KO8NNNC/C23630**, 2.2 µF/16 V X5R, at each VCAP
pin, plus **CC0603KRX7R9BB104/C14663** at each VDD and a local **4.7 µF
GRM21BR71A475KA73L** bulk capacitor. Apply the ST VDDA/VREF decoupling rules.
At MCU_NRST fit **10 kΩ/C25804 to +3V3**, **100 nF/C14663 to GND**,
the reset button and SWD reset. Drive it from the dedicated open-drain MCU
output of the rail-qualified reset circuit. The reset output isolation must keep MCU
button/debugger resets from clearing FPGA configuration. Both devices start
from the same PG qualification; the local MCU RC is not its timing guarantee.

## 4. Direct HP 21xx loads and total input estimate

The +5 V driver base-bias load is separate from the 3.3 V pull-ups. With a
provisional 0.4 V Schottky/output clamp, 24 inactive channels draw
`24 × (4.85 − 0.4) / 220 = 0.485 A` directly from HP 21xx +5 V. A 220 Ω resistor
then dissipates about **90 mW**. Use Basic **C17557, 0805, 125 mW at
70 °C**. The zero-drop 5.0 V case with −1% tolerance is 115 mW. Verify
actual clamp drop, supply maximum and local temperature against derating.
[JLCPCB part](https://jlcpcb.com/partdetail/18245-0805W8F2200T5E/C17557).
Include the ACT gate sink currents and transistor loading in the circuit
review. The TI ACT04 data sheet permits 200 mA continuous package VCC/GND
current and specifies TTL inputs, but the actual chosen manufacturer's part
must be checked. [TI ACT04](https://www.ti.com/lit/ds/symlink/sn74act04.pdf).

HP 21xx output emitter current adds collector current through each 22 Ω feed
resistor. Its total depends on the asserted channels and the real HP 21xx loads;
it is **not included** in the 0.485 A bias figure. Size those resistors and
the input copper for the resulting load, not just FPGA consumption.

The receiver's 2 kΩ bus-to-−2 V resistors sink, at a 2.5 V high bus level,
`43 × (2.5 + 2) / 2000 = 96.8 mA` into −2 V; at a 3.3 V bus high it is
114 mA. Other connected terminations add to that; the separate PON reset
conditioner is removed.
Use the existing HP 21xx −2 V supply directly.

Using the allowances above, 90% conversion for shared 3.3 V, 85% for
1.2 V, and 30 mA RS-232 +5 V current:

```text
Shared 3.3 V, all loads      1.295 A
FPGA 1.2 V buck input        0.291 A
24 driver base-bias paths    0.485 A
RS-232 logic supply          0.030 A
                            -------
Estimated subtotal          2.102 A, approximately 2.10 A at 4.85 V

Add HP 21xx output collector currents, pendant current, other loads and margin.
Individual displayed currents are rounded; subtotal uses unrounded values.
```

This is a planning operating envelope, not a measured typical draw or complete
worst case. The machine's 50 A capacity is sufficient for this scale of load;
complete the per-card power path/contact/trace/thermal budget when HP 21xx output
and pendant currents are fixed.

## 5. RS-232 using the available ±12 V

**TI SN75185DWR, C2671047, SOIC-20 wide** uses external supplies: +4.85 V on VCC, +12 V on VDD, −12 V on VSS, and ground. It has
three drivers/five receivers: one pair serves the pendant and the remaining
two transmitters/four receivers serve expansion and the external/top connector.
It accepts 3.3 V TX logic (driver VIH minimum 1.9 V). Its receiver produces
5 V-domain logic, so use an **SN74LVC2G125DCUR/C21404** powered by `+3V3` for
RX level conversion and controlled isolation of the TX branch. Its inputs
accept 5.5 V and it supports partial-power-down isolation. Define output
enable from valid board power/reset and application ownership, disabled by default.
[TI SN75185](https://www.ti.com/lit/ds/symlink/sn75185.pdf),
[TI buffer](https://www.ti.com/lit/ds/symlink/sn74lvc2g125.pdf).

At ±12 V, the transceiver's specified no-load envelope is up to 19 mA from
each ±12 V rail (depending on logic state), plus up to 30 mA from +5 V.
Allow **50 mA per ±12 V rail for three loaded transmitters plus static current**;
short circuits need their own dissipation check. No ±12 V regulator/charge pump is
needed. The part's data-rate conditions support considering 115200 baud on a
short pendant cable; validate the actual cable/load and fit any required slew
control components. The RS-232 port/pendant and USB DFU all require HP 21xx power.
ROM DFU is independent of FPGA configuration, not of board power.

Use **SN74LVC125APWR/C7813** on `+3V3` to translate the four spare
receiver outputs to 3.3 V logic posts. Expose the two spare TX logic inputs,
four translated RX outputs, and their RS-232 line sides in the wire-wrap area;
route line sides to the external/top connector. Add 10 kΩ idle bias on spare
TX inputs. Keep HP 21xx-off power-domain behavior defined for user-patched signals.
[TI receiver buffer](https://www.ti.com/lit/ds/symlink/sn74lvc125a.pdf).

## 6. Component identities and references

Exact selected identities and LCSC ordering codes are in the
[component list](INTEGRATED_BOARD_BOM.csv). Stock counts and inventory
snapshots are not part of the design record. Resolve unavailable components
when preparing an order, checking substitutions against electrical and footprint
requirements.

The SD holder is **SHOU HAN SD-CARD 11P/C7529393**: pad 10 CD to PC7 and pad 11 WP to
PB1, both switches to GND with MCU-rail pull-ups. The flash is
**GD25Q64ESIGR/C2831359**, 208 mil SOP-8, JEDEC **C8 40 17**. Provision
nonvolatile QE for x4 boot and provide pull-ups on IO2 and IO3.
Implement its part-specific programming support. USB ESD **C21713975** is
**GOODWORK USBLC6-2SC6**; use that manufacturer's diagram.

- [SD holder drawing](https://datasheet.lcsc.com/datasheet/pdf/62635050394eda24b10fdd0591981087.pdf)
- [Flash data sheet](https://download.gigadevice.com/Datasheet/DS-00484-GD25Q64E-Rev1.6.pdf)
- [USB protection drawing](https://datasheet.lcsc.com/datasheet/pdf/82dbd0924d2527ec12064b134baa37c9.pdf)
- [Input capacitor reference in TI's design][buck-ds]
- [Samsung output-capacitor specification](https://media.digikey.com/pdf/Data%20Sheets/Samsung%20PDFs/CL31A226KAHNNNE_Spec.pdf)
- [Yageo 73.2 kΩ specification](https://www.yageogroup.com/component-documentation/download/specsheet/RC0603FR-0773K2L)

## 7. Ethernet allowance and implementation checks

Allocate **200 mA at 3.3 V** for the LAN8720A, magnetics drive,
external board LEDs and margin. The shared clock has a separate 50 mA allocation.
The PHY's REF_CLK-input-mode table
lists 49 mA maximum chip current for 100BASE-TX; magnetics add about 41 mA
typically. At 10BASE-T, the corresponding figures are 24 mA maximum chip
current and about 100 mA typical magnetics current. The latter is the larger
load. These figures exclude LEDs; the allocation includes LED current and margin.
Ethernet uses Adam Tech MTJ-885X1 and external isolation magnetics.

The 200 mA total is an engineering allocation mixing maxima and typical
magnetics figures, not a guaranteed worst-case specification. Verify it with
both link speeds, traffic and the chosen LED/termination network.
[Microchip data sheet, section 5.4](https://ww1.microchip.com/downloads/aemDocuments/documents/UNG/ProductDocuments/DataSheets/LAN8720A-LAN8720Ai-Data-Sheet-DS00002165.pdf).

Supply this branch from `+3V3`. Keep its internal 1.2 V regulator output
local to the PHY; it is not another source for `+1V2_FPGA`. The
common 50 MHz clock drives PHY CLKIN and MCU PA1. The PHY remains held in reset by an NMOS while PE5 is high impedance.
Firmware drives PE5 low after the 25 ms supply and clock delay, and can
reassert reset via PE5 high. PHY initialization does not delay FPGA or MCU release.

## 8. Presence sensing and configuration bias

USB VBUS is **sense-only**. Reuse the former HP 21xx-detector NPN circuit for
**PB0 / USB_VBUS_PRESENT_N**: VBUS-to-base **47 kΩ**, base-to-GND **100 kΩ**,
emitter GND and collector pull-up **10 kΩ to +3V3**. Low means present while
powered. The proposed NPN is **MMBT2369ALT1G/C94404**. Remove the former
1.8 kΩ/3.3 kΩ direct PB0 divider and free PA0 for expansion. Check detector
leakage/saturation and behavior with USB connected and the HP 21xx powered off, including ESD/data paths.
VBUS must not raise +3V3 or the HP 21xx supply; connector protection reference and
its bypass stay local to VBUS. Application attach detection is active low.

**HSWAPEN/P144 is grounded** to enable FPGA weak pull-ups before configuration;
**SUSPEND/P73 is grounded**. Include weak-pull loads in startup checks. Retain
external receiver, driver-input and control bias; HSWAPEN does not define
post-configuration I/O pulls.

## 9. Shared 50 MHz clock supply allowance

One **YXC OT2EL4C4JI-111OLP-50M/C5203552** drives a
**CDCLVC1104PWR/C485518** fan-out buffer. Three independent outputs feed
FPGA P56, PHY CLKIN and STM32 PA1. Power both from `+3V3`; fit a 0 Ω
supply link, 100 nF at each IC, and 4.7 µF local buffer bulk. Tie buffer 1G
high and pull oscillator OE high with 10 kΩ. Use 10 Ω source-series positions
on the three clock branches. Keep the unused output unconnected.

Allocate **50 mA total** for oscillator, fan-out internal switching, capacitive
loads and margin. The oscillator's sheet gives 12 mA maximum; the buffer's
static maximum is 10 mA, with dynamic load depending on clock frequency and
receiver/trace capacitance. This is a planning allowance, not a guaranteed
maximum independent of load. Qualify clock loading, supply noise, frequency
and jitter on the final routing. [TI clock buffer][clock-ds],
[YXC drawing](https://datasheet.lcsc.com/datasheet/pdf/b336a5b52993e15e0134a8f3d7decec7.pdf).

[buck-ds]: https://www.ti.com/lit/ds/symlink/tlv62585.pdf
[inductor-ds]: https://www.bourns.com/docs/Product-Datasheets/SRP5030T.pdf
[clock-ds]: https://www.ti.com/lit/ds/symlink/cdclvc1104.pdf

## 10. Two regulator power indicators

Fit **two KT-0603R/C2286 LEDs**, each with **470 Ω/C23179**: shared +3V3
and +1V2_FPGA presence. The 3.3 V indicator connects directly to its rail.
The core indicator uses +3V3 → resistor → LED → NPN collector, emitter GND,
**1 kΩ** from core rail to base and **100 kΩ** base-to-GND, using
**MMBT2369ALT1G/C94404**. It requires both rails and is a presence indicator,
not a calibrated PG detector. Remove the separate MCU-rail indicator.

Allocate about 3 mA per branch and up to 0.6 mA core-rail base drive, within
retained reserves. Together with FPGA, STM32 and two Ethernet indicators this
gives **six edge-visible SMT LEDs**. Check brightness/viewing angle with the
board in the cage and cables/SD installed. See design section 3.4.
