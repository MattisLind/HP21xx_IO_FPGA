# Integrated HP 21xx I/O platform: design review

Revision **0.14 — 2026-12-09 — EDAC 341 external card edge**.

This document defines the current design of the integrated HP 21xx I/O board.
The first application is HP 13210/7900 disk emulation; the platform supports
other peripheral functions through a compatible STM32 application/FPGA image
selected on SD. Use this revision for schematic and layout review.

An [initial four-sheet KiCad capture](../hardware/integrated/HP21xx_IO.kicad_pro)
and [PDF preview](../hardware/integrated/HP21xx_IO.pdf) are available.
The schematic captures the shared rails, two independent reset outputs, x4 flash
and the connector placement trial. The pendant now uses a four-contact jack;
the external I/O connection is a 30-contact card edge.
[Capture notes](../hardware/integrated/README.md).

Component choices, pin assignments and configuration structure below are the
current design. Remaining decisions and verification work are collected in
**section 5**. Electrical planning allowances still need validation for the
completed circuit and each supported application.

The [power calculation](INTEGRATED_BOARD_POWER.md),
[functional BOM](INTEGRATED_BOARD_BOM.csv) and its
[quantity/sourcing notes](INTEGRATED_BOARD_BOM.md),
[STM32 pin inventory](INTEGRATED_BOARD_STM32_PINS.csv) and
[FPGA pin inventory](INTEGRATED_BOARD_FPGA_PINS.csv) accompany this document.
The BOM includes selected devices, proposed support parts and explicit unresolved
items. It is a design/procurement baseline, not a schematic-derived assembly
release. Through-hole components are sourced from **TME**; surface-mount parts
use **JLCPCB/LCSC** where matched. All installed components must
remain within the **12.8 mm** envelope.

The [HP 21xx bus workbook](HP%2021xx%20IO%20bus.xlsx) and
[STM32 workbook](STM32F407VET.xlsx) provide signal-allocation references.
The [prototype KiCad board](../IOB%20Proto%20Board/IOB%20Proto%20Board.kicad_pcb)
provides the board outline and card-edge geometry for layout.

## 1. Overview / goals / problem statement

The goal is a **generic HP 21xx I/O bus module that can implement different
types of peripheral interface** on a common hardware platform.
Selectable FPGA gateware supplies the bus behavior; an optional STM32
application supplies storage, control and user interfaces. The wire-wrap area
allows application-specific external circuitry without redesigning the board.
Support for any particular interface still depends on the available pins,
electrical/timing limits and the corresponding gateware/software.

The user shall be able to **dynamically select an application and its matching
FPGA gateware from the pendant**, using images stored on SD, and run the
selected peripheral function on the board.

The present wire-wrapped carrier-board prototype proves the initial approach
but is not a reproducible integrated platform. The new board should consolidate
the electronics, provide dependable startup/recovery and external development
access, and select compatible images from SD without rewriting unchanged code.
HP 13210/7900 disk emulation is the first application, not the hardware's scope.

### 1.1 Current decisions

| Item | Current design direction |
| --- | --- |
| Construction | One purpose-designed PCB replacing the wire-wrapped carrier-board assembly. |
| FPGA | **XC6SLX9-2TQG144C, LCSC C27408**, ISE target `xc6slx9-2-tqg144`. |
| FPGA clock and indication | Shared 50 MHz source, buffered to P56. **P61 flash IO3 drives the activity LED through a buffer; P143 is uncommitted GPIO**. |
| Processor | **STM32F407VGT6, LCSC C12345**, LQFP100/**1 MiB** flash. |
| Storage | Full-size SD, four-bit SDIO; **PC7 card present**, **PB1 write protect**. |
| USB | **HRO TYPE-C-31-M-12/C165948**, supplied and soldered by JLCPCB, with **USBLC6-2SC6, C21713975** protection, for USB communications and factory-ROM DFU. VBUS detection required. |
| Pendant | **4P4C**, TME-sourced **Molex 95501-2441** or **Adam Tech MTJ-445X1**. Reuse the `stm32pendant` interface and MPSI host contact assignment. MCU **PA9/PA10 USART1** also supports debugging. |
| HP 21xx electrical interface | Reuse the receiver/driver circuits from [HP21xxReceiverDriver][receiver-repo], incorporating its corrected 3.3 V driver-input bias. |
| Startup/reset | Both regulator POWER GOOD outputs qualify FPGA PROGRAM_B and MCU NRST through separate reset branches. A button should reset the MCU branch. |
| FPGA management | STM32 PC0/PE2/PC2/PC3 connect to FPGA TCK/TMS/TDI/TDO; PE3 reads DONE. A local 14-pin FPGA JTAG connector supports an external dongle. |
| DEV mode | A jumper indicates external FPGA development: the STM32 loader must perform **no FPGA JTAG activity at all**. Applications must honor the same ownership state. |
| Boot platform | Pendant supports dynamic application/gateware selection from SD. Resident STM32 SD loader validates the selected pair, avoids rewriting matching images, and supports checking/updating the FPGA image against the selected profile. |
| Recovery/debug | BOOT0 selection, STM32 reset button and **SWD-only MCU debug** on PA13/PA14. Disable MCU JTAG and SWO/parallel trace; PA15/PB3/PB4 are expansion GPIO. Factory ROM DFU installs/recovers the resident SD loader. |
| Expansion | Expose unused FPGA and STM32 GPIO and reusable FSMC at wire-wrap posts. Route a selected subset to a **30-contact EDAC 341 card edge**, replacing the 48-contact I/O edge connection. Use buffered outputs on shared configuration nets and conditional inputs on M0/M1. FPGA TAP pins remain dedicated. |
| Ethernet | STM32 RMII → LAN8720A → Pulse H1102NLT external magnetics → Adam Tech MTJ-885X1 8P8C from TME. |
| Mechanical height | **5/8 inch (15.875 mm ≈ 15.9 mm) card pitch**, **1.6 mm PCB**; allow **at most 12.8 mm above the component-side PCB surface**, accounting for the adjacent card's solder-side leads. |
| Power | The HP 21xx supplies installed operation. A protected JST PH input supports standalone programming. The board uses one shared **+3V3** buck and one **+1V2_FPGA** buck, both with open-drain PG. USB VBUS is sensed only. ±12 V supplies RS-232; −2 V supplies HP 21xx terminations; +28 V unused. |
| Access and indication | From one extractor to the other: **RJ45 → 4P4C → 30-contact card edge → SD → USB-C**. USB-C remains beside the right extractor, nearest the opposite extractor. Set six SMT status LEDs back behind the 30-contact card edge with visible sight lines. Retain vertical keyed IDC14/IDC20 programming headers from TME. A seated SD card must fit inside the PCB perimeter. |
| Schematic organization | Four **A3** sheets: FPGA; STM32 and its peripherals; HP 21xx connector/receivers/drivers; top connector/expansion/wire-wrap. |

## 2. High-level architecture

```mermaid
flowchart LR
    HP[HP 21xx backplane] <--> IO[HP 21xx receivers and drivers]
    IO <--> FPGA[XC6SLX9\n50 MHz and status LED]
    FPGA <--> FSMC[16-bit multiplexed FSMC]
    FSMC <--> MCU[STM32F407]
    SPI[SPI configuration flash] <--> FPGA
    SD[Full-size SD socket] <--> MCU
    USB[USB-C\nUSB FS device and ROM DFU] <--> MCU
    MCU <-- RMII --> PHY[10/100 PHY\nLAN8720A]
    PHY <--> MAG[H1102NLT external magnetics]
    MAG <--> NET[MTJ-885X1 8P8C\nseparate link/activity and speed LEDs]
    CLK[Shared 50 MHz oscillator\nand CDCLVC1104 fan-out] --> FPGA
    CLK --> PHY
    CLK -- RMII reference --> MCU
    MCU <--> RS[UART level isolation\nand ±12 V RS-232 transceiver]
    RS <--> RJ[4P4C pendant\nRS-232 and protected +5 V]
    MCU -. JTAG control .-> FPGA
    FPGA -. TDO and DONE .-> MCU
    EXT[External JTAG dongle] -. shared JTAG control .-> FPGA
    FPGA -. TDO .-> EXT
    DEV[DEV jumper\nMCU JTAG inhibit] --> MCU
    FPGA <--> EXP[30-contact card edge and wire-wrap area\nSelected external I/O and available internal nets]
    MCU <--> EXP
```

The FPGA implements bus timing and peripheral-specific logic; STM32 firmware
implements higher-level behavior and SD storage. Retain the existing FSMC
transport for compatibility. A selected application and FPGA design must agree
on their register protocol before the application starts servicing the HP 21xx bus.
An application that does not use STM32 transport may instead leave the complete
MCU FSMC connection in high impedance and use those FPGA pins for expansion.

The prototype host is an HP 2100S with 32K words and disk select codes **14/15
octal**. Those are the disk application's present configuration, not a
restriction on future platform applications. HP 21xx-model-dependent signals such
as RUN, BIOS/BIOI/BIOO and SFSB require explicit profile support.

**Four-sheet A3 KiCad organization**

| Sheet | Contents and circuit ownership |
| --- | --- |
| **1. FPGA** | XC6SLX9-2TQG144C, shared 50 MHz oscillator/fan-out, SPI configuration flash, buffered P61 activity LED, mode/HSWAPEN/SUSPEND straps, INIT_B/DONE access, FPGA JTAG connector and both shared supply regulators/PG qualification and FPGA decoupling. FPGA ends of HP 21xx/FSMC/expansion nets are here. |
| **2. STM32** | STM32F407VGT6, independent 8 MHz crystal, USB-C/protection, full-size SD with PC7 CD and PB1 WP, RS-232/4P4C, Ethernet PHY/RJ45-magnetics and reference-clock receiver, MCU LED, SWD/BOOT0/DEV/reset and VBUS sensing. Shared +3V3 enters from sheet 1; MCU JTAG/FSMC ends and the isolated MCU reset output are here. |
| **3. HP 21xx interface** | HP 21xx edge connector, all 43 receivers and 24 drivers, their bias/termination networks, HP 21xx rail entry and the PON protocol receiver. |
| **4. Expansion** | Top connector, uncommitted FPGA pins, spare RS-232 channels, reusable FSMC nets, optional link/driver provisions, and small wire-wrap area with labelled supply/ground access. |

Keep SD, USB, RS-232 and their support on the STM32 sheet, as requested;
do not split them into separate functional sheets. Power/reset circuitry is
owned by its relevant sheet rather than creating another power page. A simple
way to keep **four drawing sheets total** is to make the FPGA drawing the root
and the other three child sheets. **All four schematic sheets shall use A3
size**; arrange the circuits within those sheets during schematic capture.
Use explicit hierarchical interfaces for shared buses and reset signals, and
consistent supply names. A signal exposed on the expansion drawing is the
same net as at the FPGA, not a second pin allocation. Physical wire-wrap area
and connector placement must be reserved in the PCB outline too.

## 3. Hardware

The following sections group the reviewed hardware by interface and device.
Open implementation details and verification work are listed in section 5.

### 3.1 Interfaces

Each row describes an **external entity and its connection to the module**.
The MCU-to-FPGA JTAG, FSMC and DONE links belong in the device sections.

| External entity | Module connection | Purpose / detailed section |
| --- | --- | --- |
| HP 21xx computer | 86-contact HP 21xx card edge; bus receivers/drivers and supply entry | Peripheral interface to the computer; 3.2.5 and Appendix A |
| Ethernet LAN | RJ45 10/100BASE-TX, transformer isolated; no PoE | Network access for supported applications; 3.3.8 |
| USB host computer | USB-C, USB 2.0 full-speed device and VBUS sense | Communications and MCU DFU while powered by the HP 21xx; 3.3.1/3.3.3 |
| Removable full-size SD card | SD socket with mechanical present/write-protect switches | Platform profiles, images and application data; 3.3.4 |
| External control/debug pendant | 4P4C: protected +5 V, GND, RS-232 TX/RX, compatible with `stm32pendant` | UI/buttons and serial debugging; 3.3.5 |
| Experimental circuitry / external peripheral | 30-contact card edge for selected external signals; wire-wrap posts for available FPGA/MCU signals and labelled supply/ground | Application-specific extension; 3.2.4/3.2.6/3.3.9 |
| External service/programming tools | Vertical keyed 14-pin 2.54 mm FPGA and 20-pin 2.54 mm ST-LINK/SWD headers, subject to mated clearance | External maintenance access; 3.2.3.2 and 3.4 |

HP 21xx machine capacity is reported as **4.85 V / 50 A** and **−2 V / 15 A**.
The board may also use ±12 V for RS-232 and future analog conditioning;
+28 V is unused. Per-slot contact/copper current and pendant allowance remain
to be checked. USB host operation/USB PD and Ethernet PoE are not requested.

### 3.2 FPGA

Selected **Xilinx XC6SLX9-2TQG144C, LCSC C27408**, commercial grade,
TQG144, speed −2. Use ISE target `xc6slx9-2-tqg144`.
P61/MISO3 feeds a **SN74LVC1G17** input. Its output drives the
**KT-0603R/C2286** LED through **470 Ω/C23179**. Quad boot activity
can illuminate the LED without placing LED current on the data pin.
P143 is available for expansion.

The [configuration guide][ug380], [electrical data sheet][ds162] and installed
`xc6slx9_tqg144.bsd` package file are the pin/supply references.

#### 3.2.1 Power / regulators

Use **two buck stages from HP 21xx 4.85 V nominal, or 4.5 V on the HP 2116**. All 3.3 V devices share **+3V3**:
FPGA VCCAUX/VCCO, HP 21xx receiver/driver logic bias, flash, clock, STM32, SD and
Ethernet. The second rail, **+1V2_FPGA**, supplies FPGA VCCINT only. Local
filtering and decoupling remain necessary, including the MCU analog branch.

| Supply / load | Planning current | Regulation |
| --- | --- | --- |
| FPGA VCCINT, +1V2_FPGA | **1.0 A provisional allocation** | Independent 3 A buck |
| FPGA/interface/clock/Ethernet share of +3V3 | **1.2134 A** retained conservative allowance | Shared 3 A buck |
| STM32/SD/support share of +3V3 | **0.500 A** allowance | Same shared buck |
| **Total +3V3** | **1.7134 A ≈ 1.71 A** | **3 A rating**, 1.287 A nominal headroom |

Use **two TI TLV62585PDRLR / C485118**, SOT-563. Pin 6 is open-drain PG.
For each stage fit **1 µH**, **10 µF input** plus **100 nF**, **22 µF
output**, an EN-to-VIN link and a feedback divider. Use 330 kΩ / 73.2 kΩ
for 3.305 V and 100 kΩ / 100 kΩ for 1.200 V. Validate thermal performance,
input excursions and effective output capacitance with both stages loaded.
The estimated 4.85 V input subtotal is **2.10 A** before direct HP 21xx output
and pendant loads. [Power calculation](INTEGRATED_BOARD_POWER.md) · [TI data sheet][buck].

#### 3.2.2 Clock generator

Use **one free-running 50 MHz source**, **YXC OT2EL4C4JI-111OLP-50M,
C5203552**, 3.3 V CMOS, SMD3225, feeding a **TI CDCLVC1104PWR, C485518**
1:4 clock fan-out buffer on `+3V3`. Fit 100 nF locally at each IC and a
4.7 µF buffer supply bypass. Pull oscillator OE high with 10 kΩ; tie the
buffer's 1G enable high. No MCU firmware or FPGA configuration is needed to
start this clock.

| CDCLVC1104 connection | Destination |
| --- | --- |
| CLKIN pin 1 | Oscillator output pin 3 |
| Y0 pin 3 | FPGA P56 application clock |
| Y1 pin 8 | LAN8720A XTAL1/CLKIN |
| Y2 pin 5 | STM32 PA1 RMII REF_CLK |
| Y3 pin 7 | Leave unconnected |
| 1G pin 2 / VDD pin 6 / GND pin 4 | High / `+3V3` / GND |

Use separate point-to-point clock branches, with source-series footprints
(start with 10 Ω at buffer outputs; finalize with routing/load analysis).
Match PHY/MAC clock routing and check RMII timing, oscillator total ±50 ppm
budget, duty cycle and the PHY's 150 ps peak-to-peak jitter requirement.
The oscillator drives only the buffer input; check that load against its
15 pF rating. The fan-out's low output skew avoids directly combining all
three receiver loads on the oscillator. [Clock buffer][clock-buffer],
[oscillator drawing][ethernet-clock-ds].

The FPGA and Ethernet require 50 MHz clock signals but do not require two
oscillators. The shared clock remains independent of FPGA gateware. FPGA
**CCLK/P70** is a separate configuration clock. STM32 retains its **8 MHz
crystal** for CPU/USB clocks and ROM recovery; it does not depend on
the 50 MHz source powered by the HP 21xx to boot.

#### 3.2.3 FPGA configuration

**Configuration status, straps and probe access**

Provide accessible INIT_B and DONE probe pads with nearby GND. A suitable
header pad can provide the same access. These signals help diagnose reset,
configuration errors and completion, including passive checks in DEV mode.

| Signal | Purpose and connection |
| --- | --- |
| **INIT_B, P39** | Active-low, open-drain initialization/configuration status. Pull up to `+3V3` and provide probe access. Reserve its status function; no MCU GPIO connection. |
| **DONE, P71** | Configuration-completion indication to **STM32 PE3**, with FPGA-side pull-up and probe access. It does not establish design identity or application readiness. |
| **HSWAPEN, P144** | **Tie to GND** to enable weak user-I/O pull-ups during pre-configuration initialization and programming. Reserve the pin; never drive it from user logic. |
| **SUSPEND, P73** | **Tie directly to GND**; suspend mode is unused. Reserve the pin. |

**Behavior before configuration and during reset**

| FPGA state | User-I/O behavior |
| --- | --- |
| Supplies absent or ramping below operating thresholds | Do not rely on internal bias; external circuits must tolerate the power sequence. |
| Configuration reset / PROGRAM_B low, with valid rails | User output drivers are disabled; HSWAPEN low enables weak pull-ups during initialization. |
| Bitstream loading | Unused user I/O remains weakly pulled high; active configuration pins perform their configuration functions. |
| Startup complete | The bitstream controls output enables and pull settings; HSWAPEN does not impose a permanent pull-up policy. |
| STM32-only reset button | FPGA configuration and its configured I/O behavior continue. |

HSWAPEN low supplies useful default highs, but its weak pulls do not replace
the **220 Ω receiver pull-ups**, **2 kΩ HP 21xx driver-input pull-ups**, or defined
post-configuration FSMC/flash bias. Keep external bias where electrical loading
or inactive-state requirements need it. [UG380, table 5-2 and initialization][ug380].

Use **R7, 10 kΩ to GND on M1/P60**, and **R6, 10 kΩ to +3V3 on M0/P69** for Master SPI (`01`). Keep an external
flash-CS pull-up and define unused-pin behavior in every bitstream, including
the programming bridge. Startup pull-ups must be included when checking
expansion loads and powered-off pin ratings.

##### 3.2.3.1 SPI NOR flash

Use **GigaDevice GD25Q64ESIGR / LCSC C2831359**, 2.7–3.6 V,
64 Mbit / 8 MiB,
in 208 mil SOP-8. Set and verify the nonvolatile QE bit during provisioning
(JEDEC **C8 40 17**). Use ISE BitGen `-g spi_buswidth:4` in the integrated-board
build and program the image starting at address zero. Verify exact-part flash
programming and cold boot with the 6Bh quad-output read.
[GigaDevice data sheet][gd-flash] · [AMD configuration guide][ug380] ·
[LCSC listing](https://www.lcsc.com/product-detail/C2831359.html).

| Function | FPGA pad | Flash pin / connection |
| --- | --- | --- |
| CSO_B | P38 | 1, /CS |
| CCLK | P70 | 6, CLK |
| DIN/MISO1 | P65 | 2, DO/IO1 |
| MOSI/MISO0 | P64 | 5, DI/IO0 |
| MISO2 / conditional expansion | **P62** | 3, WP#/IO2 |
| MISO3 / buffered LED | **P61** | 7, HOLD#/IO3 |
| Master SPI straps | P60 / P69 | R7: M1 to GND, R6: M0 to +3V3, both 10 kΩ |
| PROGRAM_B | P37 | Dedicated rail-qualified reset |
| DONE | P71 | STM32 PE3 input and probe access |

Fit 10 kΩ pull-ups to +3V3 on /CS, IO2 and IO3. Keep FPGA-to-flash
traces short. Connect flash pins directly to the FPGA and take only short
buffer-input taps. Place the SN74LVC244A and the existing P61 LED buffer close
to the FPGA. Route expansion wiring from buffer outputs only. Keep CCLK
point-to-point with a minimal buffer tap. Scope CCLK and data at bring-up.

After DONE and completion of FPGA startup, **P61/IO3, P62/IO2, P64/IO0,
P65/IO1 and P70/CCLK** can drive buffered output-only GPIO with the flash idle.
**P39/INIT_B** is also available as a buffered output when configuration and
SEU/readback features release it. Leave `Persist` disabled in images that
reuse these pins. P61's expansion channel uses the output of its existing LED
buffer. Keep **P38/CSO_B** driving high during GPIO use so the flash releases
its data pins. Preserve its pull-up during reconfiguration.

The octal buffer stays high impedance until **DONE and P59/CFG_GPIO_EN**
are both high. P59 has a 4.7 kΩ pull-down and is held low by the programming
bridge. Gateware must disable expansion before flash access and enable it
only after establishing safe output levels. Disable the FPGA outputs on
IO0–IO3 as required before any flash transaction. Keep external drivers off
the buffered output posts.

Use **P69/M0 and P60/M1 as inputs only** after configuration. The FPGA
samples both levels when INIT_B rises. External
drivers on those posts must be high impedance through power-up and every
reconfiguration, including JPROGRAM or unexpected reset. Keep them
disconnected where the external circuit cannot meet that condition. Retain
the 10 kΩ straps and check their levels through startup before connecting any
expansion load. [AMD configuration guide][ug380].

Use SPI x4 with a **20 MHz actual CCLK target**. Start qualification with
ISE `ConfigRate:22`, the nearby nominal setting, and measure the frequency
and timing on hardware. Check the fastest oscillator corner against FPGA setup
and the flash output delay and the slowest corner against HP 21xx auto-boot.
[Existing prototype flash workflow](../toolchain/FLASH.md).

##### 3.2.3.2 JTAG to STM32 and local 14-pin connector

| Signal | STM32 GPIO | STM32 LQFP100 pad | FPGA TQG144 pad | MCU idle / DEV | MCU programming |
| --- | --- | --- | --- | --- | --- |
| TCK | PC0 | 15 | P109 | Input, no pulls | Output |
| TMS | **PE2** | **1** | P107 | Input, no pulls | Output |
| TDI | PC2 | 17 | P110 | Input, no pulls | Output |
| TDO | PC3 | 18 | P106 | Input, no pulls | Input |
| DONE | **PE3** | **2** | P71 | Input, no pulls | Input |

The STM32 uses GPIO to control FPGA JTAG; this is independent of its own
SWD debug port. Keep MCU JTAG, SWO and parallel trace disabled. PA13/PA14
remain dedicated to SWD; PA15/PB3/PB4 are expansion GPIO.

Connect a local **14-pin FPGA JTAG connector**, as requested, in parallel with
the MCU branches. Use the standard keyed **2 × 7, **2.54 mm** Platform
Cable** interface, with these electrical assignments:

| Header pin(s) | Connection |
| --- | --- |
| 1, 3, 5, 7, 9, 11 | GND |
| 2 | `+3V3` target VREF; not an input power source for the board |
| 4 | TMS, FPGA P107 |
| 6 | TCK, FPGA P109 |
| 8 | TDO, FPGA P106 |
| 10 | TDI, FPGA P110 |
| 12 | NC |
| 13 | Cable PGND/pseudo-ground function; leave NC |
| 14 | Cable HALT function in JTAG mode; leave NC |

Check the user's dongle orientation, pin-1 marking and footprint numbering
against the actual 2.54 mm cable. These signal assignments follow
[DS593 figure 14][jtag-cable]. Use the vertical keyed **CONNFLY
DS1013-14SSIBG / TME ZL231-14PG**. Verify key, pin 1 and installed plug height.

**FPGA TCK, TMS, TDI and TDO are dedicated TAP pins**, even with the
dongle disconnected. PROGRAM_B and DONE also remain dedicated. TDO drives scan data during TAP shifts. User logic can
exchange data through the BSCAN primitive while the TAP is active. GPIO
expansion uses the separate configuration and spare I/O pins. Keep HSWAPEN
grounded to preserve pre-configuration I/O bias. The configuration pins
used for AUX or HP 21xx functions follow their existing release constraints.

**100–220 Ω series footprints** go in the three MCU output branches,
not in a way that isolates the dongle from the FPGA. Bias the FPGA-side JTAG
nets deliberately; MCU idle settings remain input/no pull. Series resistors
do not replace programmer ownership: fit DEV before external programming.

DONE's external pull-up belongs on shared `+3V3`; PE3 is input-only.
Claim JTAG only with valid HP 21xx-derived board power and DEV absent.
The DEV contract is specified in **3.3.6**. JPROGRAM supports FPGA reload
without disturbing the common rail qualifier or MCU reset branch.

#### 3.2.4 FSMC interface to STM32 and wire-wrap area

| FSMC signal | STM32 GPIOs, low bit first | FPGA pads, low bit first |
| --- | --- | --- |
| AD0-AD3 | PD14, PD15, PD0, PD1 | P100, P99, P98, P97 |
| AD4-AD12 | PE7, PE8, PE9, PE10, PE11, PE12, PE13, PE14, PE15 | P95, P94, P93, P92, P88, P87, P85, P84, P83 |
| AD13-AD15 | PD8, PD9, PD10 | P82, P81, P80 |
| NOE | PD4 | P79 |
| NWE | PD5 | P78 |
| NADV / FSMC_NL | PB7 | P75 |
| AUX2, fitted; application-defined | PB9 | P74 |
| AUX1, fitted; application-defined | PB8 | P67 |

These are 19 active transport wires plus **two fitted bidirectional auxiliary
nets, AUX1 and AUX2**. Their function is application-defined; neither is
assigned to IRQ or DRQ. Keep both MCU/FPGA ends as inputs until assigned.
No physical NE signal is used by the current single-FSMC-device implementation.
Keep control strobes externally inactive during reset; release the AD bus
outside FPGA read windows. Preserve the documented register protocol initially.
[FSMC implementation and timing](../firmware/stm32/README.md)

**Agreed FSMC release and FPGA-only applications**

Route access to **all 19 FSMC nets**, plus fitted AUX1/P67 and AUX2/P74, to
the expansion area. They remain connected to the STM32; reuse requires its
pins to be in high impedance, not merely an idle FSMC bus. For an application
that does not use the STM32 backend, the loader and application must:

1. Select the released-bus policy **before** configuring an FPGA design that
   drives those nets. Do not briefly initialize FSMC first.
2. Stop transport accesses, DMA and interrupts, then disable FSMC operation.
   Disabling its clock alone is insufficient.
3. Return **every connected MCU pin**—AD0–AD15, NOE, NWE and NADV, plus
   PB8/PB9 auxiliary connections—to GPIO input with **no pull-up/down**, or an
   equivalent documented high-impedance mode. Release the strobes too.
4. Preserve that state through handoff, errors and resets. Before re-enabling
   transport, first load/verify an FPGA design that releases conflicting
   expansion outputs. Do not access the FSMC memory window in expansion mode.

Fixed external bias remains a load when GPIOs are released. Use weak
FPGA-side control pull-ups and omit unnecessary AD pull-ups, with configurable/
DNP footprints where reuse needs flexibility. Provide disconnect-link
footprints at the MCU branches if practical; expansion posts belong on the
**FPGA side** of those links.

A high-impedance MCU is still electrically connected: expansion signals must
stay within both devices' pin ratings, including powered-off conditions.
These are **3.3 V logic nets**; external drivers/receivers handle other levels.
If the MCU is omitted or can be unpowered while expansion drives these nets,
open the links or provide isolation. [GPIO/FSMC reference][stm32-rm].

#### 3.2.5 HP 21xx I/O pins connected to the FPGA

Use [HP21xxReceiverDriver][receiver-repo] as the circuit reference. The upstream
revision inspected for this review is
[`fc92e9d4aa22cc9dab332444d343fde6f802ec13`][receiver-revision]
(retrieved 2026-10-31). Its schematic SHA-256 is
`aa0e1389faad65e0f919ea2b79baefb2bf7e7c6236e3b779a07f916a1f034ae4`.

The exported netlist confirms **R49–R54 are 2 kΩ pull-ups to `PLUS3_3V_IN`**,
supplied on driver-module J1 pin 1. The [upstream README][receiver-readme]
records the design source. The user validated the driver and receiver circuits
with these pull-ups on the wire-wrap prototype.

Integrate the functions into the new board, adapting module power distribution
to the central supplies. Repeated regulator/connector blocks need not be copied
literally. Retain the actual electrical topology unless a change is reviewed:
74ACT04-driven transistor emitter outputs and transistor receivers, with the
source's MMBT2369A/diode/resistor networks.

Both receiver and driver invert voltage. A high FPGA driver-input level is the
inactive HP 21xx output condition. Provide external **3.3 V** driver-input bias so
outputs remain inactive before configuration and during JTAG bridge loading.
Use **2 kΩ** for these driver-input pull-ups and verify loading and inactive
levels in the completed circuit.
The [power review](INTEGRATED_BOARD_POWER.md#4-direct-hp-loads-and-total-input-estimate)
also identifies about **0.49 A direct +5 V driver base-bias current** with all
24 drivers inactive. Use **UNI-ROYAL 0805W8F2200T5E / C17557**, JLCPCB Basic, **220 Ω,
±1%, 125 mW at 70 °C**, for both receiver pull-ups and driver base bias.
The driver nominal loss is **90 mW** at 4.85 V with a 0.4 V clamp drop.
At 5.0 V across the resistor and −1% resistance the bound is **115 mW**.
Check actual voltage and local temperature, including resistor derating.
[JLCPCB resistor](https://jlcpcb.com/partdetail/18245-0805W8F2200T5E/C17557).

HP 21xx backplane signals are emitter-follower driven with pulls toward -2 V;
neither the inactive low nor the active high is an ordinary push-pull 3.3 V
logic output. Account for receiver current, termination and propagation delay.
[HP 21xx interfacing guide, sections 5-8/5-9][hp-io]

Provide **43 receiver channels and 24 driver channels**, including separate
RUN receive/drive paths. Appendix A and the pin table give the allocation.

The initial timing reference remains the user-reported 200 ns shortest HP 21xx
pulse, ten cycles at 50 MHz. Validate propagation, setup/hold and dissipation on the integrated PCB.

#### 3.2.6 Uncommitted pins and wire-wrap area

Provide a small plated-through-hole prototyping area with proper wire-wrap
posts. Use the prototype's **2.54 mm grid, 1.6 mm pads and 0.8 mm plated
drills**. Label supplies and ground. Verify finished-hole tolerances.

| Group | FPGA pins / access | Use |
| --- | --- | --- |
| Uncommitted GPIO | P66, P143 | Direct GPIO |
| Configuration reuse | P39, P61, P62, P64, P65, P70 | Buffered outputs after startup, see 3.2.3.1 |
| Mode straps | P60, P69 | Conditional inputs, see 3.2.3.1 |
| Fitted auxiliary interconnect | P67 ↔ PB8 and P74 ↔ PB9 | Access with both devices released |
| Active FSMC | 19 pins in 3.2.4 | Reuse under the transport-release policy |

Expose every uncommitted STM32 GPIO in 3.3.9, subject to its package and
startup restrictions. Route the available FPGA connections, supplies and
RS-232 access as well. Count shared AUX1/AUX2 once.

Area dimensions, numbered external/top-connector allocation and post part
remain layout choices. The spare RS-232 line side reaches this external I/O
connector; keep it distinct from 3.3 V GPIO posts and HP 21xx backplane signals.

#### 3.2.7 Rail-qualified reset and early configuration

**Release startup from regulator POWER GOOD, independently of HP 21xx PON.** Both
bucks start from HP 21xx +5 V without waiting for PON, MCU firmware, SD or FPGA DONE.
Keep the PON receiver on HP 21xx contact 66 → FPGA P119 for bus protocol behavior.
PON shall not drive PROGRAM_B, NRST, regulator EN or the rail qualifier.
Local PG qualifies the regulated logic rails only; it does not establish that
raw HP 21xx +5 V, −2 V and ±12 V have reached their final values. Keep HP 21xx service
and direct-rail peripheral outputs in their defined inactive state during
the supply ramp and received PON/reset condition, while allowing FPGA/MCU
startup to proceed. Verify these states through partial power and collapse.

Tie both **open-drain** PG outputs into **RAILS_GOOD**. Fit one **10 kΩ
pull-up to +3V3** and **10 nF to GND**. Either converter can pull the node
low. The nominal RC time constant is **100 µs**. The node reaches 70% of
+3V3 in approximately **120 µs** after release from 0 V. The DC PG sink
demand is approximately **0.33 mA** versus the 1 mA rating, plus Schmitt input leakage.

A **SN74LVC1G14** Schmitt inverter converts the RC edge to an active-high
reset drive. Two **2N7002** pull-downs produce separate open-drain
PROGRAM_B and MCU_NRST. The MCU button and debugger can pull NRST low
independently. Both reset branches use +3V3 pull-ups. The **100 µs** RC
time constant is a nominal design value. Release depends on the gate's
threshold and the rail ramp. The PHY has a separate MCU-controlled release.

Measure PG rise and fall and reset timing during cold start, brownout and
fast power cycles. The GD25Q64E specifies **1.8 ms from VCC reaching 2.7 V
to device operation**. Verify that the first flash chip select meets this
interval. The FPGA's internal POR can provide that interval on cold start
with both rails ramping together. PG typically releases above 95% and
asserts below 90%. It goes high impedance with VIN at or below 1.4 V,
so include retained rail charge in the rapid-cycle tests.
[GD25Q64E power-on timing](https://datasheet.lcsc.com/datasheet/pdf/a31f588afce107d61ae8a979f5ece625.pdf?productCode=C2831359#page=37) ·
[Spartan-6 power-on timing][ds162] · [TI buck PG][buck].

| Event | Required behavior |
| --- | --- |
| HP 21xx powers up; PON still asserted | Both rails qualify; FPGA begins SPI boot and MCU starts independently of PON. HP 21xx bus state still follows the received protocol signals. |
| Either regulated rail fails | Assert both reset branches and ensure inactive HP 21xx outputs through collapse/recovery. |
| PON changes with valid rails | Handle as an HP 21xx bus event; preserve configuration and MCU execution. |
| MCU reset button / SWD / MCU NRST | Reset MCU only; FPGA remains configured. |
| JTAG JPROGRAM | Reconfigure FPGA only; common qualifier and MCU keep running. |
| USB connected, HP 21xx off | Board stays unpowered; USB sense/protection/data paths must not feed +3V3 or HP 21xx. |

**Auto-boot timing is a required acceptance measurement.** On 2026-11-24 the
user reported roughly **100 ms minimum from system power-good to PON**, possibly
model-dependent; no measured bound to the first auto-boot access is available.
The board's 1.2 V/3.3 V rails may qualify earlier during the HP 21xx supply rise.
Treat this as expected lead time to measure, not a guaranteed 100 ms deadline
or a documented minimum for every HP 21xx model. Earlier release
removes the PON-dependent delay but does not prove the board is ready in time.
Capture HP 21xx +5 V, both rails, RAILS_GOOD, PROGRAM_B, INIT_B, DONE, NRST, PON,
first HP 21xx boot access and backend-ready indication. Budget regulator ramp,
qualification, FPGA initialization/SPI loading/startup and MCU loader/SD/media
initialization; both paths must finish before the host needs the peripheral.
At **20 MHz actual CCLK** the reference **340,604-byte** payload takes
**34.1 ms** of ideal quad data transfer. Include the serial header, FPGA
startup, oscillator tolerance, MCU loader and SD access in the measured
readiness budget.

Normal boot of matching installed images must avoid reprogramming and unnecessary
FPGA reloads. Image replacement or pendant profile changes are maintenance
operations with a deliberate host restart/retry when needed; their completion
before an already-running auto-boot is not assumed. Failure or missed readiness
must leave the interface inactive/not-ready with defined priority behavior.
See H04, S02 and S06.

#### 3.2.8 Complete FPGA package-pin inventory

This table accounts for **all 144 TQG144 pins**, using the installed Xilinx
`xc6slx9_tqg144.bsd`, the workbooks and the current controller pin-map reader.
The HP 21xx and 19-wire transport assignments are listed explicitly below.
TMS connects to STM32 PE2; DONE connects to STM32 PE3.
**Usage** groups pins by their board function. Direction is relative to the FPGA.
`Conditional` means a connected MCU or
other fixed function must first be released/disconnected. Supply/configuration
pins are accounted for explicitly and are not spare GPIO.

Machine-readable allocation and detailed notes:
[FPGA pin inventory](INTEGRATED_BOARD_FPGA_PINS.csv).

| Pad | Pin | Usage | Function / connection | Direction | Expansion |
| --- | --- | --- | --- | --- | --- |
| 1 | IO_P1 | HP-BUS | HP 21xx IOB2 TX; HP 21xx contact 41 | O | No |
| 2 | IO_P2 | HP-BUS | HP 21xx IOB1 TX; HP 21xx contact 38 | O | No |
| 3 | GND | POWER | GND | Power | No |
| 4 | VCCO_3 | POWER | +3V3 | Power | No |
| 5 | IO_P5 | HP-BUS | HP 21xx SCM_H; HP 21xx contact 37 | I | No |
| 6 | IO_P6 | HP-BUS | HP 21xx IOB0 TX; HP 21xx contact 35 | O | No |
| 7 | IO_P7 | HP-BUS | HP 21xx SCL_H; HP 21xx contact 34 | I | No |
| 8 | IO_P8 | HP-BUS | HP 21xx IRQH; HP 21xx contact 33 | O | No |
| 9 | IO_P9 | HP-BUS | HP 21xx SIR; HP 21xx contact 32 | I | No |
| 10 | IO_P10 | HP-BUS | HP 21xx IOB10 RX; HP 21xx contact 31 | I | No |
| 11 | IO_P11 | HP-BUS | HP 21xx IOB2 RX; HP 21xx contact 30 | I | No |
| 12 | IO_P12 | HP-BUS | HP 21xx IOB1 RX; HP 21xx contact 29 | I | No |
| 13 | GND | POWER | GND | Power | No |
| 14 | IO_P14 | HP-BUS | HP 21xx IOB9 RX; HP 21xx contact 28 | I | No |
| 15 | IO_P15 | HP-BUS | HP 21xx IOB8 RX; HP 21xx contact 27 | I | No |
| 16 | IO_P16 | HP-BUS | HP 21xx IOB0 RX; HP 21xx contact 26 | I | No |
| 17 | IO_P17 | HP-BUS | HP 21xx SFS; HP 21xx contact 25 | I | No |
| 18 | VCCO_3 | POWER | +3V3 | Power | No |
| 19 | VCCINT | POWER | +1V2_FPGA | Power | No |
| 20 | VCCAUX | POWER | +3V3 | Power | No |
| 21 | IO_P21 | HP-BUS | HP 21xx IOI; HP 21xx contact 24 | I | No |
| 22 | IO_P22 | HP-BUS | HP 21xx PRH; HP 21xx contact 23 | I | No |
| 23 | IO_P23 | HP-BUS | HP 21xx STC; HP 21xx contact 22 | I | No |
| 24 | IO_P24 | HP-BUS | HP 21xx CLC; HP 21xx contact 21 | I | No |
| 25 | GND | POWER | GND | Power | No |
| 26 | IO_P26 | HP-BUS | HP 21xx IOO; HP 21xx contact 20 | I | No |
| 27 | IO_P27 | HP-BUS | HP 21xx SRQ; HP 21xx contact 19 | O | No |
| 28 | VCCINT | POWER | +1V2_FPGA | Power | No |
| 29 | IO_P29 | HP-BUS | HP 21xx IOB16_OR_BIOS_N; HP 21xx contact 18 | I | No |
| 30 | IO_P30 | HP-BUS | HP 21xx POPIO; HP 21xx contact 17 | I | No |
| 31 | VCCO_3 | POWER | +3V3 | Power | No |
| 32 | IO_P32 | HP-BUS | HP 21xx SCL_L; HP 21xx contact 16 | I | No |
| 33 | IO_P33 | HP-BUS | HP 21xx IOG; HP 21xx contact 15 | I | No |
| 34 | IO_P34 | HP-BUS | HP 21xx SCM_L; HP 21xx contact 14 | I | No |
| 35 | IO_P35 | HP-BUS | HP 21xx CRS; HP 21xx contact 13 | I | No |
| 36 | VCCAUX | POWER | +3V3 | Power | No |
| 37 | PROGRAM_B | CONFIGURATION | Rail-qualified FPGA reset branch | I | No |
| 38 | CSO_B | CONFIGURATION | Flash /CS pin1 | O | No |
| 39 | INIT_B | CONFIGURATION | INIT_B status and conditional buffered output | I / O | Conditional |
| 40 | IO_P40 | HP-BUS | HP 21xx SKF; HP 21xx contact 12 | O | No |
| 41 | IO_P41 | HP-BUS | HP 21xx T3; HP 21xx contact 11 | I | No |
| 42 | VCCO_2 | POWER | +3V3 | Power | No |
| 43 | IO_P43 | HP-BUS | HP 21xx IAK; HP 21xx contact 10 | I | No |
| 44 | IO_P44 | HP-BUS | HP 21xx STF; HP 21xx contact 9 | I | No |
| 45 | IO_P45 | HP-BUS | HP 21xx IEN; HP 21xx contact 8 | I | No |
| 46 | IO_P46 | HP-BUS | HP 21xx CLF; HP 21xx contact 7 | I | No |
| 47 | IO_P47 | HP-BUS | HP 21xx IRQL; HP 21xx contact 6 | O | No |
| 48 | IO_P48 | HP-BUS | HP 21xx SFC; HP 21xx contact 5 | I | No |
| 49 | GND | POWER | GND | Power | No |
| 50 | IO_P50 | HP-BUS | HP 21xx FLGL; HP 21xx contact 4 | O | No |
| 51 | IO_P51 | HP-BUS | HP 21xx PRL; HP 21xx contact 3 | O | No |
| 52 | VCCINT | POWER | +1V2_FPGA | Power | No |
| 53 | VCCAUX | POWER | +3V3 | Power | No |
| 54 | GND | POWER | GND | Power | No |
| 55 | IO_P55 | HP-BUS | HP 21xx IOB9 TX; HP 21xx contact 56 | O | No |
| 56 | IO_P56 | OTHER | Shared 50MHz reference from CDCLVC1104 Y0 | I | No |
| 57 | IO_P57 | HP-BUS | HP 21xx IOB4 TX; HP 21xx contact 42 | O | No |
| 58 | IO_P58 | HP-BUS | HP 21xx IOB12 TX; HP 21xx contact 57 | O | No |
| 59 | IO_P59 | FPGA-CONTROL | CFG_GPIO_EN for buffered expansion | O | No |
| 60 | M1 | CONFIGURATION | M1 10 kΩ to GND; conditional GPIO input | I | Conditional |
| 61 | IO_P61 | CONFIGURATION | Flash IO3; LED and conditional buffered output | I/O | Conditional |
| 62 | IO_P62 | CONFIGURATION | Flash IO2 and conditional buffered output | I/O | Conditional |
| 63 | VCCO_2 | POWER | +3V3 | Power | No |
| 64 | MOSI | CONFIGURATION | Flash IO0 and conditional buffered output | I/O | Conditional |
| 65 | DIN | CONFIGURATION | Flash IO1 and conditional buffered output | I/O | Conditional |
| 66 | IO_P66 | UNCOMMITTED | Uncommitted GPIO | I/O | Yes |
| 67 | IO_P67 | FPGA-CONTROL | AUX1 ↔ STM32 PB8 | I/O | Conditional |
| 68 | GND | POWER | GND | Power | No |
| 69 | M0 | CONFIGURATION | M0 10 kΩ to +3V3; conditional GPIO input | I | Conditional |
| 70 | CCLK | CONFIGURATION | Flash CCLK and conditional buffered output | O | Conditional |
| 71 | DONE | CONFIGURATION | STM32 PE3; FPGA-side pull-up | I/O | No |
| 72 | CMPCS_B | CONFIGURATION | Reserved: leave NC or vendor-approved bias | Reserved | No |
| 73 | SUSPEND | CONFIGURATION | Tie GND when unused | I | No |
| 74 | IO_P74 | FPGA-CONTROL | AUX2 ↔ STM32 PB9 | I/O | Conditional |
| 75 | IO_P75 | FPGA-FSMC | FSMC_NADV ↔ STM32 PB7 | I | Conditional |
| 76 | VCCO_1 | POWER | +3V3 | Power | No |
| 77 | GND | POWER | GND | Power | No |
| 78 | IO_P78 | FPGA-FSMC | FSMC_NWE ↔ STM32 PD5 | I | Conditional |
| 79 | IO_P79 | FPGA-FSMC | FSMC_NOE ↔ STM32 PD4 | I | Conditional |
| 80 | IO_P80 | FPGA-FSMC | FSMC_AD15 ↔ STM32 PD10 | I/O | Conditional |
| 81 | IO_P81 | FPGA-FSMC | FSMC_AD14 ↔ STM32 PD9 | I/O | Conditional |
| 82 | IO_P82 | FPGA-FSMC | FSMC_AD13 ↔ STM32 PD8 | I/O | Conditional |
| 83 | IO_P83 | FPGA-FSMC | FSMC_AD12 ↔ STM32 PE15 | I/O | Conditional |
| 84 | IO_P84 | FPGA-FSMC | FSMC_AD11 ↔ STM32 PE14 | I/O | Conditional |
| 85 | IO_P85 | FPGA-FSMC | FSMC_AD10 ↔ STM32 PE13 | I/O | Conditional |
| 86 | VCCO_1 | POWER | +3V3 | Power | No |
| 87 | IO_P87 | FPGA-FSMC | FSMC_AD9 ↔ STM32 PE12 | I/O | Conditional |
| 88 | IO_P88 | FPGA-FSMC | FSMC_AD8 ↔ STM32 PE11 | I/O | Conditional |
| 89 | VCCINT | POWER | +1V2_FPGA | Power | No |
| 90 | VCCAUX | POWER | +3V3 | Power | No |
| 91 | GND | POWER | GND | Power | No |
| 92 | IO_P92 | FPGA-FSMC | FSMC_AD7 ↔ STM32 PE10 | I/O | Conditional |
| 93 | IO_P93 | FPGA-FSMC | FSMC_AD6 ↔ STM32 PE9 | I/O | Conditional |
| 94 | IO_P94 | FPGA-FSMC | FSMC_AD5 ↔ STM32 PE8 | I/O | Conditional |
| 95 | IO_P95 | FPGA-FSMC | FSMC_AD4 ↔ STM32 PE7 | I/O | Conditional |
| 96 | GND | POWER | GND | Power | No |
| 97 | IO_P97 | FPGA-FSMC | FSMC_AD3 ↔ STM32 PD1 | I/O | Conditional |
| 98 | IO_P98 | FPGA-FSMC | FSMC_AD2 ↔ STM32 PD0 | I/O | Conditional |
| 99 | IO_P99 | FPGA-FSMC | FSMC_AD1 ↔ STM32 PD15 | I/O | Conditional |
| 100 | IO_P100 | FPGA-FSMC | FSMC_AD0 ↔ STM32 PD14 | I/O | Conditional |
| 101 | IO_P101 | HP-BUS | HP 21xx IOB7 RX; HP 21xx contact 84 | I | No |
| 102 | IO_P102 | HP-BUS | HP 21xx IOB15 RX; HP 21xx contact 83 | I | No |
| 103 | VCCO_1 | POWER | +3V3 | Power | No |
| 104 | IO_P104 | HP-BUS | HP 21xx IOB14 RX; HP 21xx contact 82 | I | No |
| 105 | IO_P105 | HP-BUS | HP 21xx IOB6 RX; HP 21xx contact 81 | I | No |
| 106 | TDO | JTAG | STM32 PC3 and 14-pin header pin8 | O | No |
| 107 | TMS | JTAG | STM32 PE2; header pin4 | I | No |
| 108 | GND | POWER | GND | Power | No |
| 109 | TCK | JTAG | STM32 PC0 and header pin6 | I | No |
| 110 | TDI | JTAG | STM32 PC2 and header pin10 | I | No |
| 111 | IO_P111 | HP-BUS | HP 21xx IOB5 RX; HP 21xx contact 80 | I | No |
| 112 | IO_P112 | HP-BUS | HP 21xx IOB13 RX; HP 21xx contact 79 | I | No |
| 113 | GND | POWER | GND | Power | No |
| 114 | IO_P114 | HP-BUS | HP 21xx IOB12 RX; HP 21xx contact 78 | I | No |
| 115 | IO_P115 | HP-BUS | HP 21xx IOB4 RX; HP 21xx contact 77 | I | No |
| 116 | IO_P116 | HP-BUS | HP 21xx IOB15 TX; HP 21xx contact 74 | O | No |
| 117 | IO_P117 | HP-BUS | HP 21xx SFSB_OR_BIOI_N; HP 21xx contact 73 | I | No |
| 118 | IO_P118 | HP-BUS | HP 21xx BIOO_N; HP 21xx contact 67 | I | No |
| 119 | IO_P119 | HP-BUS | HP 21xx PON; HP 21xx contact 66 | I | No |
| 120 | IO_P120 | HP-BUS | HP 21xx IOB14 TX; HP 21xx contact 65 | O | No |
| 121 | IO_P121 | HP-BUS | HP 21xx IOB3 RX; HP 21xx contact 64 | I | No |
| 122 | VCCO_0 | POWER | +3V3 | Power | No |
| 123 | IO_P123 | HP-BUS | HP 21xx EDT; HP 21xx contact 62 | I | No |
| 124 | IO_P124 | HP-BUS | HP 21xx IOB13 TX; HP 21xx contact 61 | O | No |
| 125 | VCCO_0 | POWER | +3V3 | Power | No |
| 126 | IO_P126 | HP-BUS | HP 21xx IOB11 RX; HP 21xx contact 60 | I | No |
| 127 | IO_P127 | HP-BUS | HP 21xx IOB10 TX; HP 21xx contact 58 | O | No |
| 128 | VCCINT | POWER | +1V2_FPGA | Power | No |
| 129 | VCCAUX | POWER | +3V3 | Power | No |
| 130 | GND | POWER | GND | Power | No |
| 131 | IO_P131 | HP-BUS | HP 21xx IOB11 TX; HP 21xx contact 55 | O | No |
| 132 | IO_P132 | HP-BUS | HP 21xx IOB8 TX; HP 21xx contact 54 | O | No |
| 133 | IO_P133 | HP-BUS | HP 21xx IOB6 TX; HP 21xx contact 53 | O | No |
| 134 | IO_P134 | HP-BUS | HP 21xx IOB7 TX; HP 21xx contact 52 | O | No |
| 135 | VCCO_0 | POWER | +3V3 | Power | No |
| 136 | GND | POWER | GND | Power | No |
| 137 | IO_P137 | HP-BUS | HP 21xx IOB5 TX; HP 21xx contact 51 | O | No |
| 138 | IO_P138 | HP-BUS | HP 21xx RUN_DRIVE; HP 21xx contact 50 | O | No |
| 139 | IO_P139 | HP-BUS | HP 21xx RUN; HP 21xx contact 50 | I | No |
| 140 | IO_P140 | HP-BUS | HP 21xx FLGH; HP 21xx contact 49 | O | No |
| 141 | IO_P141 | HP-BUS | HP 21xx ENF; HP 21xx contact 46 | I | No |
| 142 | IO_P142 | HP-BUS | HP 21xx IOB3 TX; HP 21xx contact 45 | O | No |
| 143 | IO_P143 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 144 | HSWAPEN | CONFIGURATION | Tie GND; enable pre-configuration weak pull-ups | I | No |

### 3.3 STM32 — selected chip

Selected **STMicroelectronics STM32F407VGT6, LCSC C12345**, LQFP100,
**1 MiB flash**. The pin inventory includes Ethernet, FPGA FSMC/JTAG/DONE,
SDIO, USB, serial, SWD and board-control signals. PA9/PA10 serve USART1.
Linker/startup definitions must target this flash density and application layout.

Implement supply pins, VDDA/VREF filtering, VCAP capacitors, VBAT, boot straps
and local decoupling from the [data sheet][stm32-ds] and [hardware guide][stm32-hw].

#### 3.3.1 Power — shared HP 21xx supply

Supply STM32, SD and their support from the same **+3V3** regulator as FPGA
I/O and Ethernet. HP 21xx supplies the complete board. Keep local MCU/SD
decoupling and analog filtering.

USB communications, factory-ROM DFU, SD recovery and SWD remain
available with HP 21xx power on, even if FPGA configuration is invalid. Do not
introduce power from a debugger VREF connection. An off-machine recovery supply
would need a separately designed service arrangement, outside this baseline.

| MCU/SD share of +3V3 | Planning allowance |
| --- | --- |
| STM32, including MAC/DMA review | **150 mA** |
| SD operating/transient allowance, verify actual card | **300 mA** |
| LED, bias and other support | **50 mA** |
| **Total** | **500 mA**, included in the combined **1.71 A** budget |

Use **Samsung CL10A225KO8NNNC/C23630, 2.2 µF/16 V X5R, 0603**, at each
VCAP pin; **100 nF C14663** at every VDD and **4.7 µF C86039** local bulk.
Keep VCAP outputs local. Apply ST VDDA/VREF filtering/decoupling guidance.
The hardware RAILS_GOOD qualifier also controls MCU startup (3.3.7).

#### 3.3.2 Clocks — 8 MHz crystal

Use an **independent 8 MHz HSE crystal** with load capacitors selected for
its specified load capacitance and PCB stray capacitance. MCU startup and ROM
USB DFU must not depend on a configured FPGA or its oscillator.

Use **168 MHz CPU / 48 MHz USB** application clocks. ROM DFU configures its own clocks. The independent
8 MHz reference meets the documented bootloader HSE range and is preferred
over higher-frequency choices for ROM clock detection. The BOM proposes **Lucki L538S080L11L/C5917268**, a passive 8 MHz crystal
with **12 pF load and 50 Ω ESR**, plus two **18 pF C0G capacitors/C1647**
as a starting point (assuming 3 pF combined stray capacitance). Validate
crystal drive level, oscillator gain margin and startup over temperature;
these support selections remain provisional. RTC crystal/battery support is
open; no RTC requirement was agreed. [ST hardware guide][stm32-hw],
[bootloader clock requirements][an2606].

**Bench programming input and reverse-polarity protection**

J2002 matches the HP 9835 RAM/ROM card. Use the vertical through-hole
**JST PH B2B-PH-K-S (LF)(SN)**, 2.00 mm pitch, with a PHR-2 housing.
Pin 1 is regulated 4.85–5.0 V and pin 2 is ground. JST rates the PH
connection for **2 A with 24 AWG**. Set a bench current limit below that
rating and use the connector for standalone programming. The two buck
rails alone can draw about 2.10 A at their combined design load. Use
the backplane supply for full-load testing.

J2001 contacts 39 and 40 feed the common `HP_5V` rail directly.
J2002 pin 1 feeds the drain of **Q2121, AO3401A (LCSC C15127)**.
The source feeds `HP_5V` and the gate is grounded. With correct polarity,
the body diode starts the rail and the PMOS turns on. With the bench leads
reversed and no backplane supply, the diode blocks and the PMOS stays off.

Use the bench input only with the card removed from the HP 21xx. The
circuit protects against reversed bench leads. It provides no isolation
between two live supplies, and the backplane can energize the bench
connector. Verify correct and reversed polarity with a current-limited
supply before connecting the programmer. The bench input supplies only
the 5 V rail for programming.

[JST PH datasheet](https://www.jst.com/wp-content/uploads/2025/06/ePH.pdf) ·
[AO3401A datasheet](https://www.aosmd.com/pdfs/datasheet/AO3401A.pdf).

#### 3.3.3 USB-C and USB protection

Use the user-selected **HRO TYPE-C-31-M-12/C165948** USB-C receptacle,
supplied and soldered by **JLCPCB SMT assembly**, with the selected
**USBLC6-2SC6/C21713975** protection array. Use the exact HRO footprint
and retention details. This restores the original HRO selection and removes
the GCT/TME proposal. The protection code is cataloged as **GOODWORK**, not
STMicroelectronics; use its own data sheet and pinout.
[Selected connector][usb-connector], [selected protection part][usb-esd].

USB remains a USB 2.0 **full-speed device** connection, with PA11 as
D- and PA12 as D+. Wire both plug orientations correctly. Use separate
nominal **5.1 kOhm Rd** terminations on CC1 and CC2 and provide connector-side
ESD protection. No USB PD or host function has been requested.
[ST USB-C guidance][usb-c]

**PA9/PA10 serve USART1; VBUS presence stays on PB0, pad 35.** Use an
active-low transistor detector instead of a direct VBUS-to-GPIO divider:
**VBUS → 47 kΩ → NPN base**, **100 kΩ base-to-GND**, emitter to GND,
collector to **PB0 / USB_VBUS_PRESENT_N**, with **10 kΩ to +3V3**.
The proposed NPN is MMBT2369ALT1G/C94404, reusing the former HP 21xx-power
detector parts. Configure PB0 as a digital input, no internal pulls; low
means USB present when the board is powered. Validate leakage, saturation,
transients and power-off behavior in the completed circuit.

The former PA0 HP 21xx detector and reset gate are unnecessary in the shared
power domain supplied by the HP 21xx; **PA0 becomes spare expansion GPIO**. Remove the old
1.8 kΩ/3.3 kΩ PB0 divider. The collector pull-up is supplied only by the
board, so VBUS has no intended path into +3V3 through this sense circuit.

PB0 provides application attach detection, separate from the peripheral's
dedicated PA9 VBUS input. Configure the application USB stack for this
external active-low sense and self-powered operation. Validate factory ROM
DFU with PA9/PA10 on USART1 and the pendant connected; ROM interface selection
is independent of application software. [ST bootloader interfaces][an2606].

**VBUS connects only to presence sensing and the connector-side protection
reference/bypass required by the selected GOODWORK diagram.** It never powers
a buck, MCU/SD, +3V3 or HP 21xx +5 V. Keep ESD ground returns short. Validate USB
attached/HP off, HP 21xx power cycling with USB attached, and both cable orientations;
protection and D+/D− paths must not backpower the board. Enable USB attach only
with valid VBUS and remove it when VBUS is lost. USB-C must be at the accessible
card edge with room for the full plug/overmould (3.4).

#### 3.3.4 SD card

Use the four-bit SDIO transport.
**Use PC7 for card present and PB1 for write protect.**

| SD signal | STM32 GPIO / package pad |
| --- | --- |
| DAT0, DAT1, DAT2, DAT3 | PC8/65, PC9/66, PC10/78, PC11/79 |
| CLK | PC12/80 |
| CMD | PD2/83 |
| Mechanical card-present switch | **PC7/64** |
| Mechanical write-protect switch | **PB1/36** |
| Supply/return | `+3V3` / GND |

Use **SHOU HAN SD-CARD 11P (C7529393)**, the full-size push-pull SMT
socket fitted to the [paper-tape emulator V2.x][papertape-sd]. Reuse its
FP-100090 A/0 land pattern. Pad 10 remains CD to PC7 and pad 11 remains WP
to PB1, with 10 kΩ pull-ups to +3V3. Verify shell continuity and switch common
on the received socket. [LCSC part][sd-jlc].

| Condition | PC7 card present | PB1 write-protect | Meaning |
| --- | --- | --- | --- |
| Absent | High | High | No card; ignore WP |
| Inserted, locked | Low | High | Treat SD as read-only |
| Inserted, unlocked | Low | Low | SD writes permitted |

Firmware must enforce the advisory write-protect tab for SD disk-image,
configuration and metadata writes. Reading firmware/bitfiles from a locked
card is permitted. Mechanical CD is distinct from SD contact 1 CD/DAT3.
Confirm the switch common and shell continuity on the fitted socket.
Provide local decoupling, bus pull-ups and proper clock routing; access,
ESD and optional switched card power remain to be finalized. Start SDIO at
4 MHz polling; validate higher speeds separately.

#### 3.3.5 Debug and pendant serial port — RS-232

Use the reusable [stm32pendant][pendant-repo] interface. The local baseline is
commit `fd9af2a814a7842c89b95f8a403d7bded5a9bce0`; the matching host wiring is
documented in [mpsi_reimpl][mpsi-pendant], locally at commit
`959205709fc8faf574d192f59e8e0d849a44fcc5`.

Fit one **4P4C right-angle THT jack sourced from TME**: **Molex 95501-2441**,
TME **MX-95501-2441**, is the placement baseline and matches MPSI. **Adam Tech
MTJ-445X1**, TME **MTJ-445X1**, is the permitted alternative used by the pendant.
Use each manufacturer's own numbered land pattern; the alternatives are not
assumed footprint-compatible. The Molex nominal height is 11.50 mm and the
Adam Tech body height is 11.70 mm; both still need the local hood/plug clearance
check. [Molex drawing][pendant-molex-ds] · [Molex at TME][pendant-molex-tme] ·
[Adam Tech at TME][pendant-adam-tme].

Use the same host-to-pendant contact mapping as MPSI for the specified cord:

| Board J1007 contact | Board signal | Pendant contact | Pendant signal |
| --- | --- | --- | --- |
| 1 | RS-232 RX input | 4 | RS-232 TX output |
| 2 | GND | 3 | GND |
| 3 | RS-232 TX output | 2 | RS-232 RX input |
| 4 | Protected +5 V output | 1 | +5 V input |

Contact numbers refer to the respective jack drawings. The cord maps **1↔4
and 2↔3**; do not add another TX/RX swap. Continuity-check the actual cord and
both jack samples before power, especially because the pendant's Adam Tech
tail numbering is provisional. The word “straight” is insufficient to identify
contact continuity. Mark the powered socket PENDANT/RS-232.

Use the MPSI **TPS2553DBVR/C55266** circuit at **U1008**. Feed IN
from the board-side `HP_5V` rail. Only the switched output feeds J1007
contact 4. Fit 100 nF at IN and 4.7 µF at OUT, close to the switch and jack.

| Function | Integrated-board connection |
| --- | --- |
| Current limit | 100 kΩ from ILIM to ground. About **0.27 A nominal** for the pendant's provisional **100 mA continuous** allocation. |
| Enable | **PB10 (MCU pad 47)** drives active-high EN. A 10 kΩ pulldown keeps the switch off during reset. |
| Fault | **PD11 (MCU pad 58)** reads the open-drain active-low fault output, pulled up to +3V3 through 10 kΩ. |

The switch limits current if the cable shorts. The TPS2553 can resume after
thermal shutdown, so integrated firmware should turn the output off on a
persistent fault and apply a controlled retry policy. Configure the enable
low before switching PB10 to output mode, then enable pendant power when
the loader or application needs it. Measure the actual limit, short-circuit
rail droop and recovery, cable voltage drop and pendant startup under load.
[TI TPS2553 datasheet](https://www.ti.com/lit/ds/symlink/tps2553.pdf).

The four cable conductors are **+5 V, GND, RS-232 TX and RS-232 RX**.
Use **USART1 PA9/TX and PA10/RX**, through **TI SN75185DWR/C2671047**,
SOIC-20, powered by HP 21xx +4.85 V/+12 V/−12 V. Use the first driver/receiver
for the pendant. **SN74LVC2G125DCUR/C21404**, on `+3V3`, provides
pendant RX level conversion and controlled TX isolation; its enables default
to disabled during startup/reset. USB/SWD recovery requires HP 21xx power.

**All remaining SN75185 channels are fitted and exposed**:

| Channel | SN75185 logic pin | RS-232 line pin | Destination |
| --- | --- | --- | --- |
| Pendant TX, driver 1 | DA1, pin 16 | DY1, pin 5 | PA9 path to J1007 contact 3 |
| Pendant RX, receiver 1 | RY1, pin 19 | RA1, pin 2 | J1007 contact 1 to PA10 path |
| Expansion TX2 | DA2, pin 15 | DY2, pin 6 | Logic post to external/top I/O connector |
| Expansion TX3 | DA3, pin 13 | DY3, pin 8 | Logic post to external/top I/O connector |
| Expansion RX2 | RY2, pin 18 | RA2, pin 3 | External/top connector to 3.3 V logic post |
| Expansion RX3 | RY3, pin 17 | RA3, pin 4 | External/top connector to 3.3 V logic post |
| Expansion RX4 | RY4, pin 14 | RA4, pin 7 | External/top connector to 3.3 V logic post |
| Expansion RX5 | RY5, pin 12 | RA5, pin 9 | External/top connector to 3.3 V logic post |

Use **SN74LVC125APWR/C7813**, powered by `+3V3`, to translate the four
spare 5 V receiver outputs to **3.3 V** before the logic posts. Bias spare
transmitter logic inputs to UART idle with 10 kΩ to `+3V3`; allow users to
patch them from available MCU/FPGA GPIO. Define the buffer enables for rail
startup and release. All RS-232 line-side signals also reach labelled posts
and the **30-contact external card edge**, with final connector contacts to
allocate. Do not connect bipolar RS-232 levels to the HP 21xx backplane logic or
raw 3.3 V GPIO. [Transceiver][serial-ds], [receiver buffer][serial-exp-buffer].

Provide local bypassing at +5 V, +12 V and −12 V supply pins. Allow **50 mA
on each ±12 V rail** for the three loaded drivers plus static current; verify
actual loads/short-circuit dissipation and cable performance. Physical cable
continuity, baud rate and protected pendant +5 V limit remain in H10.
The connector's contact rating does not define the pendant budget.

#### 3.3.6 BOOT0 mode and DEV mode

**BOOT0 / factory ROM recovery**

Preserve BOOT0 selection and a BOOT1/PB2 pull-down. BOOT0 high with BOOT1 low
at reset selects ST's factory system-memory loader, which supports USB DFU on
PA11/PA12. The independent 8 MHz crystal satisfies the documented clock range.
ROM DFU can install the resident SD loader at `0x08000000` even when application
flash is invalid. Boot with BOOT0 low afterwards. Retain SWD as another recovery
path. [ST bootloader documentation][an2606]

Provide a labelled BOOT0 jumper and MCU reset button. BOOT0 and DEV are
separate controls: BOOT0 selects the MCU boot source, DEV selects FPGA JTAG
ownership. Verify ROM recovery with the pendant connected, HP 21xx power on
and USB attached, including invalid/unconfigured FPGA cases.

**DEV jumper / FPGA JTAG ownership**

**Pin: PC6, STM32 pad 63**, with an external **10 kΩ pull-down** and a
jumper to `+3V3`. Fitted jumper means DEV.

- Read DEV before any possible FPGA JTAG operation.
- With DEV fitted, never drive TCK, TMS or TDI: **no chain scan, IDCODE read,
  USERCODE read, DONE-over-JTAG read, flash probe, JPROGRAM or bridge download**.
- Leave **PC0, PE2, PC2 and PC3** as inputs without MCU pull resistors throughout boot,
  application handoff, normal operation and error/recovery paths.
- Reading the separate DONE input is passive and permitted.
- Pass DEV/ownership state to the application; its JTAG code must obey it too.
- With DEV absent, automatic startup checks/updates may briefly claim JTAG;
  release the MCU outputs afterwards. External development requires DEV fitted.
- DEV inhibits automatic FPGA management; it does not bypass rail-qualified reset. Whether
  DEV also inhibits automatic **STM32 application replacement** is open; the
  user has only specified the FPGA/JTAG restriction so far.

#### 3.3.7 Reset

MCU startup uses the **same two-rail RAILS_GOOD condition** as FPGA startup,
through the separate MCU reset output in 3.2.7. It does not wait for HP 21xx PON,
FPGA DONE, SD or application firmware. The MCU must be able to recover invalid
FPGA flash while the board is powered by the HP 21xx.

At **MCU_NRST**, retain **10 kΩ to +3V3**, **100 nF to GND**, the reset button
to GND and the ST-LINK NRST connection. Proposed parts remain
**C25804** and **C14663**. The nominal RC product is 1 ms, but the internal
pull-up and thresholds affect release; it does not replace the specified
hardware qualification interval. Use an open-drain MCU reset output so button,
debugger and MCU-generated resets coexist without affecting PROGRAM_B.

Verify NRST low/high margins, reset timing on brownouts, and independent local
MCU reset while the FPGA is configured. Retain internal POR/BOR as additional
device protection, with appropriate BOR settings.

#### 3.3.8 Ethernet — 100BASE-TX and internal RMII

**External interface:** RJ45 to a 10/100 Ethernet LAN, maximum 100 Mb/s; no
Gigabit or PoE requirement. **Internal interface:** the F407 Ethernet MAC
supports **MII/RMII**, not RGMII. Select **RMII**, which uses seven clock/data/
control wires plus MDC and MDIO. [STM32 Ethernet capability][stm32-product].

**Selected Ethernet components**

| Function | Part | Source | Implementation notes |
| --- | --- | --- | --- |
| RMII PHY | **Microchip LAN8720A-CP-TR**, 24-QFN 4 × 4 mm | JLCPCB **C45223**, Standard assembly | 10/100 RMII; shared external 50 MHz clock. |
| External magnetics | **Pulse H1102NLT**, 16-pin SMT transformer/choke module | JLCPCB **C18584** | Separate 1:1 TX/RX isolation transformers and common-mode chokes; non-PoE; Pulse lists LAN8720A compatibility. Nominal height **5.969 mm**. |
| Unshielded 8P8C | **Adam Tech MTJ-885X1**, right-angle THT | [TME][ethernet-tme] | Top-mounted, nominal 11.70 mm body height. External magnetics and LEDs. |
| External indicators | Two board-mounted LEDs and separate current-limit resistors | JLCPCB; accepted **KT-0603R/C2286** and **470 Ω/C23179** | Link/activity and speed/status indication; wire LED polarity around PHY strap requirements. Initial red LEDs reduce distinct parts; brightness/current remain to validate. |
| RMII reference clock | Shared source and CDCLVC1104 fan-out, 3.2.2 | **C5203552 / C485518** | Separate buffered PHY/MAC clock branches. |

Mount the MTJ-885X1 on the top surface at the straight service edge. Verify
numbered contact-to-tail continuity, plug release and cable access in the
cage. [Adam Tech drawing][modular-jack].

The expanded BOM separately enumerates magnetics, external LEDs, PHY bias,
terminations, filtering, decoupling, hardware reset and protection candidates.
These are initial support-circuit selections, to be reconciled against the
completed schematic rather than treated as an already validated reference design.

**RMII pin allocation**

| Signal | STM32 pin / pad | Direction at MCU |
| --- | --- | --- |
| REF_CLK, 50 MHz | **PA1/24** | Input |
| MDIO | **PA2/25** | Bidirectional |
| MDC | **PC1/16** | Output |
| CRS_DV | **PA7/32** | Input |
| RXD0 | **PC4/33** | Input |
| RXD1 | **PC5/34** | Input |
| TX_EN | **PB11/48** | Output |
| TXD0 | **PB12/51** | Output |
| TXD1 | **PB13/52** | Output |
| PHY reset, extra GPIO | **PE5/4** | Output, low releases PHY reset |

Use AF11 for the nine MAC/management pins. Keep parallel trace disabled on
PE2–PE5. The LQFP100 pin map also accommodates all 19 FSMC wires, SDIO,
PC7/PB1 card switches, PA9/PA10 serial, USB and SWD.

**Clock, supply, reset and line-side implementation**

Use the PHY's **REF_CLK input mode**. Shared fan-out Y1 feeds PHY
XTAL1/CLKIN and Y2 feeds STM32 PA1; keep PHY XTAL2 unused. Clock power and
routing are defined in 3.2.2 and remain independent of gateware and MCU HSE.
[PHY data sheet][ethernet-phy-ds].

Power PHY analog/I/O supplies from **`+3V3`**, with appropriate filtering,
local decoupling and internal-regulator output capacitors. Do not tie its
internal VDDCR regulator output to FPGA 1.2 V. Allocate **200 mA** on the shared
HP 21xx-side rail for PHY, magnetics drive, LED currents and margin;
the data-sheet chip-current figures exclude magnetics/LEDs, and 10 Mb/s can
consume more transmitter current. This is an engineering allowance requiring
verification, not a guaranteed PHY maximum. It is included in the **1.2134 A**
FPGA/interface/clock/Ethernet subtotal; adding MCU/SD gives **1.7134 A** on the
shared rail. Recheck MAC/DMA demand and combined transient headroom.

Hold PHY nRST low with an NMOS whose gate is pulled high while PE5 is
high impedance. After power and clock are valid, firmware drives PE5 low
to release PHY nRST. Meet the 25 ms supply-to-release and 100 µs minimum
reset-pulse requirements. Drive PE5 high to assert reset again.
Set mode/address/regulator/clock straps deliberately, including **nINTSEL high
for REF_CLK input mode**, and account for LED loads
on strap pins. Fit MDIO bias and choose an MDC rate within the PHY limit.
Poll link status over MDIO initially; a PHY-interrupt connection is optional.

Use the **external H1102NLT** TX/RX centre taps and the Microchip/Pulse
reference circuits. Fit PHY-side terminations, bias/bypass capacitors and a
separate cable common-mode termination network as required; these are no
longer hidden inside a MagJack. There is **no RJ45 shield terminal**.
Review the chassis/ESD reference, cable-side protection and isolation layout
explicitly. Route short, controlled-impedance MDI pairs. Keep RMII and management outputs inactive until the PHY reset/clock
requirements are met. Ethernet
remains on the **STM32 schematic sheet**, preserving the four-sheet plan.

#### 3.3.9 Complete STM32 package-pin inventory and spare access

The table accounts for **all 100 LQFP100 pins**, including power, ground,
VCAP, reset, boot and HSE. Pin numbering follows ST DS8626 and the KiCad
`STM32F407V_E-G_Tx` symbol; peripheral assignments follow ST's AF tables.
[ST package/peripheral reference][stm32-ds].

**Usage** groups pins by their board function. Direction is at the MCU;
FPGA-JTAG outputs become inputs in DEV. The
[CSV inventory](INTEGRATED_BOARD_STM32_PINS.csv) also records detailed notes.

With all **19 FSMC pins active** and **AUX1/AUX2 fitted**, there are
**19 available GPIOs plus five conditional GPIOs**, totaling **24 uncommitted
MCU pins**. PA15/PB3/PB4 are available because debug is **SWD only**;
configure them as GPIO early and keep JTAG/SWO/parallel trace disabled.

The pool is PA0, PA3, PA4, PA5, PA6, PA8, PA15; PB3, PB4, PB5, PB6,
PB14, PB15; PC13, PC14, PC15; PD3, PD6, PD7, PD12, PD13; PE0, PE1,
PE6. The **five conditional pins** are PC13–PC15 (drive/speed restrictions,
no LSE crystal on PC14/15) and PE0/PE1 (optional FSMC byte enables).
**PB8/PB9 are AUX1/AUX2**, excluded from this free pool. AUX and FSMC posts
remain accessible only with both connected devices released.

Route labelled expansion access and observe reset/ROM boot states and
per-pin voltage/load limits.

| Pad | Pin | Usage | Function / connection | Direction | Expansion |
| --- | --- | --- | --- | --- | --- |
| 1 | PE2 | FPGA-JTAG | FPGA_TMS | O | No |
| 2 | PE3 | FPGA-STATUS | FPGA_DONE | I | No |
| 3 | PE4 | LED | MCU_LED_N | O | No |
| 4 | PE5 | ETHERNET | ETH_PHY_RESET_HOLD | O | No |
| 5 | PE6 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 6 | VBAT | POWER | Backup supply; tie to MCU rail if no battery | Power | No |
| 7 | PC13 | UNCOMMITTED | Spare GPIO | I/O | Conditional |
| 8 | PC14 | UNCOMMITTED | Spare GPIO | I/O | Conditional |
| 9 | PC15 | UNCOMMITTED | Spare GPIO | I/O | Conditional |
| 10 | VSS | POWER | Ground | Power | No |
| 11 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |
| 12 | PH0 | CLOCK | HSE_OSC_IN | Analog I | No |
| 13 | PH1 | CLOCK | HSE_OSC_OUT | Analog O | No |
| 14 | NRST | RESET | MCU reset button/SWD and isolated rail-qualified reset | I | No |
| 15 | PC0 | FPGA-JTAG | FPGA_TCK | O | No |
| 16 | PC1 | ETHERNET | ETH_MDC | O | No |
| 17 | PC2 | FPGA-JTAG | FPGA_TDI | O | No |
| 18 | PC3 | FPGA-JTAG | FPGA_TDO | I | No |
| 19 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |
| 20 | VSSA | POWER | Analog ground | Power | No |
| 21 | VREF+ | POWER | Analog reference; filtered MCU analog rail | Power | No |
| 22 | VDDA | POWER | Analog supply; filtered +3V3 | Power | No |
| 23 | PA0 | UNCOMMITTED | Spare GPIO; former HP 21xx-power detector removed | I/O | Yes |
| 24 | PA1 | ETHERNET | ETH_RMII_REF_CLK | I | No |
| 25 | PA2 | ETHERNET | ETH_MDIO | I/O | No |
| 26 | PA3 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 27 | VSS | POWER | Ground | Power | No |
| 28 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |
| 29 | PA4 | UNCOMMITTED | Uncommitted GPIO | I/O | Yes |
| 30 | PA5 | UNCOMMITTED | Uncommitted GPIO | I/O | Yes |
| 31 | PA6 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 32 | PA7 | ETHERNET | ETH_RMII_CRS_DV | I | No |
| 33 | PC4 | ETHERNET | ETH_RMII_RXD0 | I | No |
| 34 | PC5 | ETHERNET | ETH_RMII_RXD1 | I | No |
| 35 | PB0 | POWER-SENSE | USB_VBUS_PRESENT_N; NPN detector, active low | I | No |
| 36 | PB1 | SD-CARD | SD_WRITE_PROTECT | I | No |
| 37 | PB2 | BOOT/DEV | BOOT1 strap low | I | No |
| 38 | PE7 | FPGA-FSMC | FSMC_AD4 | I/O | Conditional |
| 39 | PE8 | FPGA-FSMC | FSMC_AD5 | I/O | Conditional |
| 40 | PE9 | FPGA-FSMC | FSMC_AD6 | I/O | Conditional |
| 41 | PE10 | FPGA-FSMC | FSMC_AD7 | I/O | Conditional |
| 42 | PE11 | FPGA-FSMC | FSMC_AD8 | I/O | Conditional |
| 43 | PE12 | FPGA-FSMC | FSMC_AD9 | I/O | Conditional |
| 44 | PE13 | FPGA-FSMC | FSMC_AD10 | I/O | Conditional |
| 45 | PE14 | FPGA-FSMC | FSMC_AD11 | I/O | Conditional |
| 46 | PE15 | FPGA-FSMC | FSMC_AD12 | I/O | Conditional |
| 47 | PB10 | PENDANT-POWER | PENDANT_PWR_EN | O | No |
| 48 | PB11 | ETHERNET | ETH_RMII_TX_EN | O | No |
| 49 | VCAP_1 | POWER | Internal regulator output; local capacitor only | Power | No |
| 50 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |
| 51 | PB12 | ETHERNET | ETH_RMII_TXD0 | O | No |
| 52 | PB13 | ETHERNET | ETH_RMII_TXD1 | O | No |
| 53 | PB14 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 54 | PB15 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 55 | PD8 | FPGA-FSMC | FSMC_AD13 | I/O | Conditional |
| 56 | PD9 | FPGA-FSMC | FSMC_AD14 | I/O | Conditional |
| 57 | PD10 | FPGA-FSMC | FSMC_AD15 | I/O | Conditional |
| 58 | PD11 | PENDANT-POWER | PENDANT_FAULT_N | I | No |
| 59 | PD12 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 60 | PD13 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 61 | PD14 | FPGA-FSMC | FSMC_AD0 | I/O | Conditional |
| 62 | PD15 | FPGA-FSMC | FSMC_AD1 | I/O | Conditional |
| 63 | PC6 | BOOT/DEV | DEV_MODE | I | No |
| 64 | PC7 | SD-CARD | SD_CARD_PRESENT_N | I | No |
| 65 | PC8 | SD-CARD | SDIO_DAT0 | I/O | No |
| 66 | PC9 | SD-CARD | SDIO_DAT1 | I/O | No |
| 67 | PA8 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 68 | PA9 | SERIAL | USART1_TX | O | No |
| 69 | PA10 | SERIAL | USART1_RX | I | No |
| 70 | PA11 | USB | USB_FS_DM | I/O | No |
| 71 | PA12 | USB | USB_FS_DP | I/O | No |
| 72 | PA13 | SWD | SWDIO | I/O | No |
| 73 | VCAP_2 | POWER | Internal regulator output; local capacitor only | Power | No |
| 74 | VSS | POWER | Ground | Power | No |
| 75 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |
| 76 | PA14 | SWD | SWCLK | I | No |
| 77 | PA15 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 78 | PC10 | SD-CARD | SDIO_DAT2 | I/O | No |
| 79 | PC11 | SD-CARD | SDIO_DAT3 | I/O | No |
| 80 | PC12 | SD-CARD | SDIO_CK | O | No |
| 81 | PD0 | FPGA-FSMC | FSMC_AD2 | I/O | Conditional |
| 82 | PD1 | FPGA-FSMC | FSMC_AD3 | I/O | Conditional |
| 83 | PD2 | SD-CARD | SDIO_CMD | I/O | No |
| 84 | PD3 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 85 | PD4 | FPGA-FSMC | FSMC_NOE | O | Conditional |
| 86 | PD5 | FPGA-FSMC | FSMC_NWE | O | Conditional |
| 87 | PD6 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 88 | PD7 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 89 | PB3 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 90 | PB4 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 91 | PB5 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 92 | PB6 | UNCOMMITTED | Spare GPIO | I/O | Yes |
| 93 | PB7 | FPGA-FSMC | FSMC_NADV | O | Conditional |
| 94 | BOOT0 | BOOT/DEV | Boot selection jumper/pull-down; ROM recovery | I | No |
| 95 | PB8 | FPGA-CONTROL | FPGA_AUX1 | I/O | Conditional |
| 96 | PB9 | FPGA-CONTROL | FPGA_AUX2 | I/O | Conditional |
| 97 | PE0 | UNCOMMITTED | Spare GPIO | I/O | Conditional |
| 98 | PE1 | UNCOMMITTED | Spare GPIO | I/O | Conditional |
| 99 | VSS | POWER | Ground | Power | No |
| 100 | VDD | POWER | +3V3; all pins connected and locally decoupled | Power | No |

### 3.4 Other hardware

This section defines card-cage fit, connector/service access and status indication.

**Mechanical and manufacturing details**

Use [IOB Proto Board.kicad_pcb](../IOB%20Proto%20Board/IOB%20Proto%20Board.kicad_pcb)
and its [project](../IOB%20Proto%20Board/IOB%20Proto%20Board.kicad_pro) as the
mechanical input for layout: **1.6 mm PCB thickness**, with an Edge.Cuts
bounding envelope of **195.980 × 220.8135 mm** in the supplied orientation.
Preserve the shaped backplane end and HP 21xx backplane fingers. Remove the
former external I/O tongue and use the narrower EDAC tongue.
The prototype remains the reference for mounting holes and cage fit.

Card pitch is **5/8 inch = 15.875 mm (approximately 15.9 mm)**. With a
**1.6 mm PCB** and allowance for leads/solder joints protruding from the
**adjacent card's solder side into this card's component space**, the maximum
component-side connector/component height is **12.8 mm above this PCB's top
surface**. This is the resulting height allowance, already accounting for
those adjacent-card protrusions. Include housing, stand-offs and shield/EMI
tabs in each component's maximum installed height, including tolerances.
Check cable mating, latch access and front clearance separately.

**Through-hole connectors are acceptable** and may be hand-soldered after
JLCPCB assembles the PCB. Connector selection is not restricted to SMT or
the JLCPCB/LCSC assembly catalog. Select wire-wrap area size, mounting/keep-outs
and edge plating from this mechanical baseline. Transfer exact component
identities into KiCad fields; add designators/footprints and placement data
after capture.

**Card-edge access and keep-outs**

Reserve an accessible edge service area **before** placing the main ICs or
sizing the wire-wrap region. Check the installed ejector sweep and
mating-socket geometry under H01. The user confirmed
on 2026-11-24 that **the edge that carried the smaller I/O edge connector is the
accessible I/O edge** and that the **card extractors are on that same edge**.
From the left extractor in the KiCad front view, place **RJ45 → 4P4C → EDAC 341 card edge →
SD → USB-C**. Route the hood cable away from the SD slot to keep the
card accessible. USB-C opens next to the right extractor. The
measured clear span between extractors is **145.2 mm**. The former I/O
48-contact tongue is replaced by a narrower 30-contact tongue between the shoulders.
Keep both extractors and the HP 21xx backplane mating socket clear.

The nearby card's **16 mm cable hood** can project into this card's component
space at a 15.875 mm slot pitch. This is a local obstruction in addition to
the 12.8 mm installed height limit. Check its actual offset, installed
envelope and insertion path with the neighboring cable fitted. Putting the
tall RJ45 nearest the extractor moves it toward the end of the hood span.

**J3001 uses 30 gold fingers in two rows of 15 on 2.54 mm pitch.**
The mating socket is **EDAC 341-030-500-202**, with solder-eye contacts
and two **Ø3.25 mm through-hole lugs** for screws into the printed hood.
For the 30-contact variant, the 341 series gives a **60.33 mm body span**,
**52.71 mm lug centres**, **45.09 mm nominal slot width** and **7.49 mm
insertion depth**. The slot accepts **1.37–1.78 mm** PCB thickness, which
includes the 1.6 mm board. Use the lug centres as the hood screw datums and
allow for wire exits, strain relief and cage clearance on both sides.
[EDAC slot section and mounting option drawing][edac341-drawing] ·
[30-contact ordering part][edac341-part].

The 44.60 mm wide tongue projects 8.50 mm from the straight service edge.
The contact pattern has 1.65 × 8.00 mm fingers, with odd pads on the front
and even pads on the back, numbered from low to high X in the PCB top view.
The socket's nominal 3.18 mm contact point from its mouth falls inside
the finger length at full seating. Verify the actual socket stop, machining
tolerances, lead-in bevel and hard-gold stack with the fabricator before
ordering. Confirm socket terminal continuity against the board numbering
and provide an orientation feature in the hood before assigning power and
signals. Wire-wrap posts retain the remaining expansion signals.

In the current KiCad trial the push-pull SD socket opens about **0.9 mm**
behind the straight service edge. With the paper-tape enclosure model's
estimated 17.5 mm seated-card projection, the card would extend about
**16.6 mm past the edge**. The requirement for the seated card to stay
inside the perimeter remains open. Check the actual seat depth and finger
access for withdrawal.

The current trial rotates the 4P4C jack so its mouth faces inward.
Verify how the pendant cable reaches it in the cage. The six status LEDs
sit in a row at Y 36.68 mm behind the card-edge tongue. Check their visibility with the mated socket and cable and
neighboring hood fitted. The vertical IDC14/IDC20 debug headers remain
inboard.

![Board placement with the EDAC card edge and the relocated LED row](../hardware/integrated/connector-placement.svg)

**Two regulator power indicators**

Fit **one +3V3 LED and one +1V2_FPGA-presence LED**, independent of firmware,
near the edge. Use **KT-0603R/C2286** and a separate **470 Ω/C23179** per LED.
The 3.3 V branch runs directly to GND. For core presence use
+3V3 → 470 Ω → LED → MMBT2369ALT1G collector, emitter to GND,
base from +1V2_FPGA through **1 kΩ/C21190**, and **100 kΩ/C25803** base-to-GND.
It needs both rails and indicates presence, not calibrated POWER GOOD.
Remove the former separate MCU-rail power LED. With FPGA, STM32 and the two
Ethernet LEDs the board has **six LEDs total**. Validate current and visibility.

**MCU indication and SWD support**

Use an **active-low PE4 status LED**. The accepted parts are KT-0603R/C2286 and
470 Ω/C23179; validate brightness and GPIO current at capture.
Use the vertical keyed **CONNFLY DS1013-20SSIB1-B-0 / TME
ZL231-20PG** for ST-LINK. Preserve the **SWD-only** allocation below.

| Header pin(s) | Connection |
| --- | --- |
| 1, 2 | `+3V3` target-voltage reference |
| 7 | PA13 SWDIO |
| 9 | PA14 SWCLK |
| 15 | MCU_NRST, at the local RC/button node |
| 3, 5 | GND, as ST recommends for the unused JTAG wires in SWD mode |
| 4, 6, 8, 10, 12, 14, 16, 18, 20 | GND |
| 11, 13, 17, 19 | NC; no SWO or debugger power connection |

MCU JTAG and SWO/parallel trace stay disabled. PA15/PB3/PB4 are expansion
GPIO and have no connection to their JTAG cable positions. The FPGA has its
separate **vertical 2 × 7, 2.54 mm** JTAG header, subject to the same fit review.
Both header voltage references are sense outputs from the board powered by the HP 21xx,
not programmer power inputs. [ST-LINK UM1075][stlink].

Remaining hardware work is listed in **section 5**.

## 4. Software

The resident loader selects and validates a compatible application/FPGA pair.
The pendant shall support dynamic selection of the application and its matching
gateware from SD. Selection and switchover must follow the same compatibility
checks and ownership rules as startup.
Hardware DEV, reset and power/transport ownership apply to both loader and
application. This section specifies the platform firmware to implement.

### 4.1 Configuration

Use **one configuration file**, **`/HP21xx_IO_FPGA.cfg`**, shared by the
resident loader and the selected application. Its `[profile]` section selects
`name`; application-specific settings are in the section with that exact name.
For `name=hp13210`, the application reads **`[hp13210]`** from the same file.

```ini
[profile]
name=hp13210
hardware=hp21xx-integrated
interface_version=1

[hp13210]
stm32_mode=fsmc
stm32_application_id=0x13210001
stm32_build_id=hp13210-20261101-a
stm32_image=/firmware/hp13210.bin
stm32_image_size=<application byte count>
stm32_sha256=<64 hexadecimal digits>
fpga_image=/fpga/hp13210.bit
fpga_image_size=<bitfile byte count>
fpga_usercode=0x13210001
fpga_sha256=<64 hexadecimal digits>
drive0=drive0.img
drive1=none
drive2=none
drive3=none

[hp12566]
stm32_mode=none
fpga_image=/fpga/hp12566.bit
fpga_image_size=<bitfile byte count>
fpga_usercode=0x12566000
fpga_sha256=<64 hexadecimal digits>

```

The example shows the schema; replace the size/hash placeholders with values
from the built artifacts. Keep firmware, bitfiles and disk images as separate
data files, while all platform/application settings live in this one `.cfg`.

- `[profile]` holds board identity and the selected name. The selected named
  section holds its `stm32_*` and `fpga_*` image metadata and application keys.
- `name` selects the application section **case-sensitively**. The loader
  validates the platform and image keys in the selected section. The application
  validates its own keys within that section.
  Other application sections may coexist without being interpreted or rejected
  by the active application's key parser.
- For `[hp13210]`, `drive0`–`drive3` are filenames relative to `/images`.
  Missing keys, empty values or `none` leave a drive offline. Images are opened
  read/write only when the card is present and writable.
- `stm32_mode=fsmc` requires STM32 image metadata and enables the backend
  transport. `stm32_mode=none` leaves the MCU in the resident loader without
  launching an application, requires only FPGA image metadata and keeps MCU
  transport pins released for FPGA-only use.
- Use a shared section-aware parser and reject duplicate keys/sections or a
  missing selected application section. Validate configuration and image files
  before erasing anything or enabling the HP 21xx interface.
- DEV is a physical override: no file setting can authorize FPGA JTAG in DEV.

Application ID identifies the application, build ID its version, and SHA-256
verifies the file contents. FPGA USERCODE identifies the running design/build;
its file has a separate hash. Validate board target and interface version as
well as IDs/hashes. Keep a validated snapshot of the selected configuration
through loader-to-application handoff so both use the same profile.

### 4.2 Boot-loader

Use a resident loader at the normal STM32 flash boot address. Allocate the
**1 MiB STM32F407VG** flash as follows:

| Region | Address range | Capacity |
| --- | --- | --- |
| Resident SD/platform loader | `0x08000000`-`0x0801FFFF` | 128 KiB; sectors 0-4 |
| Application and metadata | `0x08020000`-`0x080FFFFF` | **896 KiB**; sectors 5-11 |

Implement matching linker/startup-vector definitions and measure the final
loader against its allocation. Keep the loader outside every normal application erase operation.
The sector boundaries follow [STM32 RM0090][stm32-rm]. Image validation and
handoff are described below; final metadata allocation is still open.

Normal boot sequence (matching installed images must meet the host-ready
budget in 3.2.7; hash/SD work and any automatic management must be bounded):

1. Establish GPIO defaults with FSMC/JTAG released; read DEV before any
   possible FPGA access and initialize the active-low USB presence input. Keep expansion and HP 21xx bus outputs in
   their defined startup states. FPGA SPI boot proceeds independently; do
   not hold it in configuration reset while mounting SD.
2. Mount SD with bounded retries; read/validate the selected profile and the
   files needed for an update before erasing existing images.
3. In `stm32_mode=fsmc`, compare the installed application with the expected
   hash and program only the application region if needed. Verify the bytes and
   commit the valid marker last. In `stm32_mode=none`, skip application programming.
4. With HP 21xx power present and DEV absent, check FPGA readiness and the running
   design identity; update
   SPI flash when required using a verified JTAG-to-SPI bridge. The bridge can
   be a support file on SD. Verify the flash image and reload from flash.
5. Require the selected firmware/FPGA interface agreement before enabling HP 21xx
   service. Release JTAG and hand off to the application in FSMC mode. In
   FPGA-only mode, stay in the loader with transport released.

On interrupted application programming, the resident loader must still start
and retry from SD. Validate installed images before executing them. A single
application slot gives reinstall recovery, not preservation of the old image;
A/B slots, rollback and a golden FPGA image are optional future extensions.
Default no-card behavior is to boot an already valid installed application,
otherwise wait in recovery. Exact recovery/error indication and last-profile
metadata storage remain open. Avoid flash writes on every matching boot.

#### 4.2.1 Loading application code and application IDs

The resident loader owns normal application installation. Compare the selected
profile's **application ID, build ID, target, interface version, image length
and SHA-256** against installed content. Skip erase/programming when the
expected image is already valid and matches.

Use a linker-retained **application descriptor at a defined offset within
the application image** containing its ID/build/target/interface/length. Keep
the Cortex-M vector table at the application's linked base; do not prepend a
header there without changing the link/vector design. The descriptor need not
contain its own whole-file hash; the manifest supplies that, avoiding a
self-referential hash. Exact descriptor offset/encoding and persistent valid-
marker location remain to be designed.

For a replacement, validate the SD file completely before erasing, enforce
card write-protect policy for any SD changes, erase **only application/metadata
sectors**, program, read back and verify the expected hash/descriptor. Commit
the valid marker last. Reject an application larger than its allocation or
with invalid stack/reset-vector addresses. Keep the resident loader and its
recovery route intact across a power interruption. A single slot recovers by
reinstallation from SD; retaining a runnable old version requires another slot.

For handoff, quiesce loader interrupts/DMA/peripherals, establish the
application's vector table/VTOR, stack and reset entry, and pass the profile,
DEV/JTAG ownership, power state and FSMC-release contract. Application startup
must preserve the relocated-vector arrangement. The 128 KiB loader allocation
includes SD/filesystem/configuration and programming support;
verify its final size fits the assigned sectors.

#### 4.2.2 Updating FPGA SPI flash and bitfile ID

Use the Spartan-6 **32-bit USERCODE**, set by BitGen, for the expected running
design tag. Example: `-g UserID:0x13210001`; JTAG USERCODE instruction is
`001000`/`0x08`. Hardware IDCODE identifies the FPGA part, not its design.
Assign unique non-default build IDs and retain full image hashes in profiles.
[Spartan-6 USERCODE][ug380]

USERCODE identifies the running configuration, which could be a temporary SRAM
download from the dongle. It alone does not prove persistent SPI contents.
Verify flash when updating and check DONE/identity again after reloading from
flash. How to establish persistent-image identity after an external programming
session is an open policy item; a cached ID must not silently certify changed
flash. Correct handling of the `.bit` header, flash byte order and startup
clocks must match the [existing verified programmer](../toolchain/FLASH.md).

DONE can be read directly on **PE3**; JTAG can also report it in Capture-IR bit 5
or the STAT register bit 13. Reading through JTAG is forbidden in DEV mode.
JPROGRAM (`0x0B`) supports internal reconfiguration without disturbing the common
rail qualifier or MCU reset branch. [Spartan-6 JTAG configuration/status][ug380]

Update sequence

- With HP 21xx power present and DEV absent, withdraw peripheral/backend readiness.
- Validate the selected bitfile and target. Claim JTAG and load the SPI programming bridge.
- Identify the installed flash by JEDEC ID and use its part-specific status, erase, program and QE procedures.
- Program the intended bytes and read them back for verification.
- Issue JPROGRAM to reload internally from flash. Verify DONE and the expected USERCODE before returning to service.
- Release the MCU's JTAG outputs after the update. Keep the common PGOOD circuit and physical PROGRAM_B independent of the MCU.
- Treat an image replacement that exceeds the HP 21xx boot budget as maintenance.

A flash interruption can leave FPGA configuration invalid. Recovery through
the independently booting MCU/SD or external JTAG must remain possible; a
golden-image/rollback scheme is not yet selected. Honor the **PB1** SD write-protect input
for any SD metadata updates. DEV mode skips **all** these JTAG operations,
including otherwise harmless identity checks; software reports management
as inhibited rather than attempting to repair the external developer's image.

### 4.3 Application program

The application implements the chosen peripheral's higher-level behavior.
The initial disk application remains HP 13210/7900 emulation using the existing
FSMC register/command protocol and SD disk images; another profile may supply
a different application and matching FPGA image. Application-specific settings live in the section selected by `name` in
`/HP21xx_IO_FPGA.cfg`; the loader and application share that file.

Before enabling HP 21xx service, confirm interface compatibility and establish
backend readiness. Withdraw readiness when the backend is unavailable; DONE
only says the FPGA configured, not that storage or the MCU application is ready.
Respect card removal/write protect, DEV ownership and power-domain limits in
normal operation and error recovery.

An FPGA-only profile still needs a safe MCU policy while its FPGA repurposes
FSMC pins: leave the complete transport released and refrain from initializing
the backend. Whether such profiles run a minimal management application or
remain in the resident loader is open. They must never fall through to the
installed disk application's normal FSMC initialization by accident.

Network-enabled applications need an Ethernet PHY/MAC driver, a suitable
network stack and a persistent unique MAC-address policy. Place Ethernet DMA
descriptors/buffers in DMA-accessible SRAM, not CCM RAM; budget network buffers
against SD/FSMC and application DMA use. Ethernet support need not be in the small resident
SD loader. Experiment-specific DAC and spare-pin functions belong to the selected application;
initialize them without violating released-transport or DEV ownership.

### 4.4 Other software

This section holds software material without a dedicated subsection in the
requested outline, for the user's next allocation pass.

**Recovery/UI and diagnostic policy**

Define pendant/USB/LED messages for missing cards, locked cards, invalid
profiles, incompatible image pairs, failed updates and DEV inhibition. Select
timeouts, retry counts, diagnostic commands and a durable metadata format.
Decide whether DEV also prevents automatic MCU application replacement;
the required restriction concerns FPGA JTAG. Define the no-card
and FPGA-only behavior and whether rollback/golden images are needed.

**Verification and acceptance**

Validate ROM USB DFU/USART recovery, SD switch semantics, descriptor/hash
checking, unchanged-image boot without erase, interrupted application/FPGA
updates, JTAG release and strict DEV behavior across resets/errors. Exercise
leakage with USB attached and the HP 21xx powered off and no-backpower behavior, rail-qualified cold
startup and local MCU reset without clearing the FPGA. Verify all 19 MCU FSMC
pins remain released for expansion profiles and measure peripheral readiness
before the first auto-boot access. Hardware acceptance also needs
rail/reset/flash-ready timing, receiver/driver loads, and HP 21xx bus timing/peripheral
tests on the completed integrated board.

Remaining software decisions and verification work are listed in **section 5**.

## 5. Open issues

Only unresolved decisions and implementation/verification work are listed here.
The component choices, pin map, SWD-only debug policy, HSWAPEN low, SUSPEND
grounded and single configuration file above are the current design.

### 5.1 Hardware

| ID | Section | Open issue |
| --- | --- | --- |
| H01 | 3.4 | Measure the accessible edge span, ejector mount/sweep/finger volumes and all mating female socket envelopes/insertion depths. Review USB-C/SD edge access, RJ45/4P4C plugs and boots, adjacent 16 mm hood, EDAC 341 socket, screws and printed hood, vertical IDC14/IDC20 mated cables, LEDs and adjacent cards in 3D; close outline gaps and verify fingers/plating, slot fit and 12.8 mm maximum height. |
| H02 | 3.2.6 / 3.3.9 | Size the wire-wrap area and choose posts/external connector contacts, using the fixed 1.6 mm pad / 0.8 mm drill geometry. Allocate fitted AUX1/AUX2 and spare RS-232 nodes in the connector pinout; their application functions remain undefined. |
| H03 | 3.2.1 / 3.3.1 | Validate TLV62585 LC and thermal performance, HP 21xx slot input transients and loaded shared +3V3. Establish HP 21xx output/pendant currents. |
| H04 | 3.2.7 / 3.3.7 | Measure the 10 nF PG delay and both isolated reset outputs. Verify thresholds, low-voltage/rapid-cycle behavior, low levels and flash readiness; no dependency on PON. Measure both device startup paths against the first HP 21xx auto-boot access, including SPI rate, MCU/SD latency and brownout recovery. |
| H05 | 3.2.2 / 3.3.2 | Qualify the shared 50 MHz oscillator/fan-out and proposed 8 MHz crystal/load capacitors; verify HSE/USB clock startup. Decide whether RTC crystal/battery support is needed. |
| H06 | 3.3.8 | Verify RMII timing/jitter with the shared oscillator/fan-out; verify MTJ-885X1 numbering, installed height and 100BASE-TX channel performance; validate H1102NLT external magnetics/centre-tap bias, proposed hardware POR, straps, MDIO bias, cable termination/ESD/isolation network, external LED wiring/current and 10/100 current measurements. |
| H07 | 3.2.3 / 3.4 | Verify INIT_B/DONE/flash bias and the selected vertical IDC14/IDC20 key, pin 1 and mated clearance; verify startup bias, configuration rate and inactive HP 21xx states through reset/configuration/JTAG bridge use. |
| H08 | 3.2.5 | Validate receiver/driver thresholds, rise/fall times, transistor/ACT loading, resistor package dissipation and HP 21xx timing under real loads. |
| H09 | 3.3.3 / 3.3.4 | Finalize USB/SD edge footprints and ESD/ground routing. Validate active-low PB0 NPN VBUS sense, self-powered USB behavior, no backpower with HP 21xx off and SD switch/transient behavior on shared +3V3. |
| H10 | 3.3.5 | Verify the installed 4P4C jack, numbered tails and cable continuity; set baud rate and verify the protected +5 V limit and short-circuit behavior. Allocate spare RS-232 channel connector contacts and validate receiver level translation, power-domain isolation and all loaded drivers. |
| H11 | 3.4 | Validate six edge-visible SMT LEDs, including exactly two power indicators; verify viewing angle with cables/card inserted. Reconcile revised quantities/designators/footprints and initial schematic; confirm exact JLCPCB/TME identities before purchase. |

### 5.2 Software and validation

| ID | Section | Open issue |
| --- | --- | --- |
| S01 | 4.1 | Implement the shared section-aware `HP21xx_IO_FPGA.cfg` parser and selected-section handoff; define bounds/defaults/error handling for the schema. |
| S02 | 4.2 / 4.2.1 | Implement loader/application linking, descriptor placement and persistent metadata/valid markers; prove loader capacity, hash checks, unchanged-image boot and interrupted-update recovery. |
| S03 | 4.2 / 4.4 | Define the pendant selection protocol and controlled application/gateware switchover. Finalize recovery indication/timeouts, FPGA-only management/handoff behavior, and whether DEV also inhibits automatic MCU application replacement. Decide whether rollback/golden images are required. |
| S04 | 4.2.2 | Implement GigaDevice flash support, a verified JTAG-to-SPI bridge, ID/hash checks, flash verification and reliable reboot. Define persistent-image verification after external JTAG programming. |
| S05 | 3.2.4 / 3.3.6 / 4.3 | Define AUX1/AUX2 function/direction per application and enforce SWD-only startup, DEV prohibition and JTAG/FSMC/AUX ownership across handoff, errors and resets. Validate complete transport release for FPGA-only profiles. |
| S06 | 3.2.7 / 4.3 | Prove matching-image cold boot is ready before the first HP 21xx boot access. Bound normal loader/SD/identity checks, separate maintenance updates from auto-boot, and define readiness/priority during reset, DEV, updates, missed deadlines and backend failure. |
| S07 | 3.3.3 / 4.4 | Validate ROM DFU/USART/SWD recovery with pendant attached and HP 21xx power on, including invalid FPGA configuration. Implement active-low PB0 VBUS handling and verify USB attach/detach and HP 21xx power cycling with USB connected. |
| S08 | 4.3 | Implement Ethernet MAC/PHY/stack, unique MAC-address policy and DMA/SRAM budgets; leave experiment-specific analog/digital expansion functions to the applications that need them. |

## Appendix A. HP 21xx signal allocation

Directions below are relative to the new board: **IN = computer to board,
OUT = board to computer**. The worksheet's IOB input/output names are from the
computer perspective. Preserve separate physical receiver/driver channels.
The table is transcribed from the two workbooks and the current controller
pin-map reader; it is a compatibility baseline, not a manufactured connector
footprint. HP 21xx connector numbering/orientation still needs mechanical review.

### HP 21xx controls

| Signal | HP 21xx connector pin | Direction | FPGA pad |
| --- | --- | --- | --- |
| PRL | 3 | OUT | P51 |
| FLGL | 4 | OUT | P50 |
| SFC | 5 | IN | P48 |
| IRQL | 6 | OUT | P47 |
| CLF | 7 | IN | P46 |
| IEN | 8 | IN | P45 |
| STF | 9 | IN | P44 |
| IAK | 10 | IN | P43 |
| T3 | 11 | IN | P41 |
| SKF | 12 | OUT | P40 |
| CRS | 13 | IN | P35 |
| SCM_L | 14 | IN | P34 |
| IOG | 15 | IN | P33 |
| SCL_L | 16 | IN | P32 |
| POPIO | 17 | IN | P30 |
| IOB16_OR_BIOS_N | 18 | IN | P29 |
| SRQ | 19 | OUT | P27 |
| IOO | 20 | IN | P26 |
| CLC | 21 | IN | P24 |
| STC | 22 | IN | P23 |
| PRH | 23 | IN | P22 |
| IOI | 24 | IN | P21 |
| SFS | 25 | IN | P17 |
| SIR | 32 | IN | P9 |
| IRQH | 33 | OUT | P8 |
| SCL_H | 34 | IN | P7 |
| SCM_H | 37 | IN | P5 |
| ENF | 46 | IN | P141 |
| FLGH | 49 | OUT | P140 |
| RUN | 50 | IN | P139 |
| RUN_DRIVE | 50 | OUT | P138 |
| EDT | 62 | IN | P123 |
| PON | 66 | IN | P119 |
| BIOO_N | 67 | IN | P118 |
| SFSB_OR_BIOI_N | 73 | IN | P117 |

PON above is the inverted protocol receiver. It is independent of the
rail-qualified configuration reset and remains available to the gateware. RUN and RUN_DRIVE share HP 21xx pin 50 but use separate
FPGA/receiver/driver channels; RUN drive remains inactive in the current image.

### HP 21xx data buses

| Bit | Computer -> board HP 21xx pin | FPGA receiver pad | Board -> computer HP 21xx pin | FPGA driver pad |
| --- | --- | --- | --- | --- |
| 0 | 26 | P16 | 35 | P6 |
| 1 | 29 | P12 | 38 | P2 |
| 2 | 30 | P11 | 41 | P1 |
| 3 | 64 | P121 | 45 | P142 |
| 4 | 77 | P115 | 42 | P57 |
| 5 | 80 | P111 | 51 | P137 |
| 6 | 81 | P105 | 53 | P133 |
| 7 | 84 | P101 | 52 | P134 |
| 8 | 27 | P15 | 54 | P132 |
| 9 | 28 | P14 | 56 | P55 |
| 10 | 31 | P10 | 58 | P127 |
| 11 | 60 | P126 | 55 | P131 |
| 12 | 78 | P114 | 57 | P58 |
| 13 | 79 | P112 | 61 | P124 |
| 14 | 82 | P104 | 65 | P120 |
| 15 | 83 | P102 | 74 | P116 |

### HP 21xx power and unused contacts

| Function | HP 21xx connector pins |
| --- | --- |
| Ground | 1, 2, 85, 86 |
| +5 V | 39, 40 |
| -2 V | 47, 48 |
| +12 V | 43, 44 |
| -12 V | 69, 70 |
| +28 V | 36 |
| Unused in the workbook | 59, 63, 68, 71, 72, 75 |

## References and evidence

- [HP 21xx bus workbook](HP%2021xx%20IO%20bus.xlsx) and [STM32 workbook](STM32F407VET.xlsx).
- [PON circuit photo](IMG_7708.JPG) records the prototype only; its
  PON-dependent configuration-reset circuit is superseded for the integrated board.
- [FPGA implementation](../fpga/hp13210/README.md), [pin-map generator](../scripts/controller_board.py),
  [STM32 transport](../firmware/stm32/README.md), and [disk backend](../firmware/stm32-disk/README.md).
- [Prototype operational history](../HANDOVER.md). New-board intent in this
  document does not change installed firmware or prototype wiring.
- External primary sources are linked at the relevant requirements above.

[receiver-repo]: https://github.com/MattisLind/HP21xxReceiverDriver
[receiver-revision]: https://github.com/MattisLind/HP21xxReceiverDriver/tree/fc92e9d4aa22cc9dab332444d343fde6f802ec13
[receiver-readme]: https://github.com/MattisLind/HP21xxReceiverDriver/blob/fc92e9d4aa22cc9dab332444d343fde6f802ec13/README.md
[ug380]: https://docs.amd.com/api/khub/documents/~cZEJpQs2FyMldtiTCZfOQ/content
[ds162]: https://docs.amd.com/api/khub/documents/5xGMdRIxMi0ioQ1azGBsvQ/content
[stm32-ds]: https://www.st.com/resource/en/datasheet/stm32f407vg.pdf
[stm32-rm]: https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf
[stm32-hw]: https://www.st.com/resource/en/application_note/an4488-getting-started-with-stm32f4xxxx-mcu-hardware-development-stmicroelectronics.pdf
[carrier]: https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F407VGT6_STM32F4XX_M.pdf
[hp-io]: https://www.bitsavers.org/pdf/hp/21MX/02109-90006_21MX_M-Series_and_E-Series_IO_Interfacing_Guide_197707.pdf#page=51
[usb-c]: https://www.st.com/resource/en/application_note/an5225-usb-typec-power-delivery-using-stm32-mcus-and-mpus-stmicroelectronics.pdf
[an2606]: https://www.st.com/resource/en/application_note/an2606-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf#page=161
[gd-flash]: https://download.gigadevice.com/Datasheet/DS-00484-GD25Q64E-Rev1.6.pdf
[modular-jack]: https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/8888/AdamTechCatalog.pdf#page=19
[ethernet-tme]: https://www.tme.eu/se/en/details/mtj-885x1/rj-connectors/adam-tech/
[sd-jlc]: https://www.lcsc.com/product-detail/C7529393.html
[papertape-sd]: https://github.com/MattisLind/hp21xx_papertape_emulator#hardware-revisions
[usb-connector]: https://jlcpcb.com/partdetail/Korean_HropartsElec-TYPE_C_31_M12/C165948
[usb-esd]: https://www.lcsc.com/product-detail/C21713975.html

[buck]: https://www.ti.com/lit/ds/symlink/tlv62585.pdf
[jtag-cable]: https://docs.amd.com/api/khub/documents/TI9ts12CeuAeBtQpR7HWBw/content

[stm32-product]: https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html
[ethernet-phy-ds]: https://ww1.microchip.com/downloads/aemDocuments/documents/UNG/ProductDocuments/DataSheets/LAN8720A-LAN8720Ai-Data-Sheet-DS00002165.pdf
[ethernet-phy-jlc]: https://jlcpcb.com/partdetail/MicrochipTech-LAN8720A_CPTR/C45223
[ethernet-clock-ds]: https://datasheet.lcsc.com/datasheet/pdf/b336a5b52993e15e0134a8f3d7decec7.pdf

[usb-vbus]: https://www.st.com/resource/en/application_note/an4879-introduction-to-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.pdf

[clock-buffer]: https://www.ti.com/lit/ds/symlink/cdclvc1104.pdf
[serial-ds]: https://www.ti.com/lit/ds/symlink/sn75185.pdf
[serial-exp-buffer]: https://www.ti.com/lit/ds/symlink/sn74lvc125a.pdf
[stlink]: https://www.st.com/resource/en/user_manual/um1075-stlink-v2-in-circuit-debugger-stlink-v2-1-stlink-v2-ct-stlink-v3-pg00061083.pdf

[ethernet-magnetics-jlc]: https://jlcpcb.com/partdetail/PulseElec-Pulse_ElecH1102NLT/C18584
[ethernet-magnetics-product]: https://productfinder.pulseeng.com/product/H1102NL
[ethernet-magnetics-ds]: https://productfinder.pulseeng.com/doc_type/WEB301/doc_num/H1102NL/doc_part/H1102NL.pdf

[pendant-repo]: https://github.com/MattisLind/stm32pendant/tree/fd9af2a814a7842c89b95f8a403d7bded5a9bce0
[mpsi-pendant]: https://github.com/MattisLind/mpsi_reimpl/blob/959205709fc8faf574d192f59e8e0d849a44fcc5/hardware/kicad/README.md#pendant-connection
[pendant-molex-ds]: https://www.molex.com/content/dam/molex/molex-dot-com/products/automated/en-us/salesdrawingpdf/955/95501/955012441_sd.pdf
[pendant-molex-tme]: https://www.tme.eu/en/details/mx-95501-2441/rj-connectors/molex/95501-2441/
[pendant-adam-tme]: https://www.tme.com/us/en-us/details/mtj-445x1/rj-connectors/adam-tech/

[edac341-drawing]: https://files.edac.net/edac/content/341/341-024-500-202%20-%20EDAC%20Card%20Edge%20Connector.PDF
[edac341-part]: https://www.mouser.com/ProductDetail/EDAC/341-030-500-202
