# STM32 HP13210 disk backend

This is a separate firmware image for the STM32F407VET6 carrier. It ports the
backend in `hp2116_verilog/tb_hp2116.sv` to polling firmware with FAT-backed
disk images. It has been compiled and tested on the host; **hardware disk
operation remains unverified**. Programming outcomes and remaining hardware
checks are recorded in [outstanding questions](../../requirements/OUTSTANDING_QUESTIONS.md).
The existing [USB/FSMC transport test](../stm32/README.md) remains available;
the user confirmed 19 consecutive passing iterations on 2026-10-25.

The HP 21xx diagnostic with data select code **14**, command **15** (octal) reached
E50 because no drive was ready. This backend marks successfully opened images
ready and services the disk commands; it does not establish that the whole
controller now passes diagnostics. The observed E50 is consistent with the
current bring-up stage, not full hardware acceptance.

The 2026-10-29 run with qualified FPGA FSMC strobes passed the earlier
cylinder-0 short READ and later stopped at cylinder66 on an SD write error.
The retained HAL error was TX FIFO underrun at the default24MHz SDIO clock.
Polling SDIO now uses4MHz (`SD_CLK_DIV=10`), giving more time to refill the
FIFO while interrupts run. A SRAM-only hardware test at4MHz passed1024
2048-byte writes, syncs and verified readbacks of an existing image region.
Full diagnostic acceptance of this storage change remains pending.

## SD card layout

Use a FAT16 or FAT32 card in the carrier's SDIO socket. Copy the example
[hp13210.cfg](sd-card/hp13210.cfg) to the root and place images in `/images`:

```text
/hp13210.cfg
/images/drive0.img
/images/rte.img
```

```ini
# Filenames are relative to /images; comments occupy their own lines.
drive0=drive0.img
drive1=rte.img
drive2=none
drive3=none
```

Keys are `drive0` through `drive3`. Missing keys, empty values and `none` mean
offline. Values are unquoted filenames, up to 63 ASCII letters/digits/dots/
underscores/hyphens, without directory components. Duplicate keys, unknown
keys, duplicate image names (case insensitive), or malformed configuration
leave all drives offline. The configuration file is limited to 1024 bytes.
Edit it on the host and reinsert the card (or reset the STM32) to reload. There is no
USB mass-storage mode.

Each raw image must be exactly **4,988,928 bytes**:
203 cylinders × 4 heads × 24 sectors × 128 16-bit words. Word bytes are
**little endian**, matching the testbench; sectors are ordered by cylinder,
then head, then sector. There are no file headers. The byte offset is:

```text
(((cylinder * 4) + head) * 24 + sector) * 256
```

To create a new blank image on your host without replacing an existing file:

```sh
python3 - <<'PY'
with open('drive0.img', 'xb') as image:
    image.truncate(203 * 4 * 24 * 256)
PY
```

Copy that file to the card's `images` directory. Existing testbench images
with this layout can be used directly. A blank image contains no bootable OS.
For the 32K-word HP 2100S with TBG/TTY/PTR/PTP on select codes 10/11/12/13
and disk on 14/15, see the [RTE image generation and boot instructions](../../software/rte-2100s/README.md).
Configured images are opened read/write without creating, truncating, or
appending. Missing, wrong-sized, or inaccessible images remain offline.
Write protection and cylinder-attribute metadata are deferred. Successful
writes are synchronized to FAT before command completion; this is not an
atomic or power-loss-protected disk store.

## Build and tests

```sh
make stm32-disk-deps   # Explicit network fetch of checksum-pinned libraries.
make stm32-disk-test   # Host C++ tests with address/undefined-behavior sanitizers.
make stm32-disk-build # Native ARM compiler / CMake-generated Makefiles.
```

STM32duino 2.9.0, the GNU Arm compiler, and CMSIS are detected using the same
installed dependencies as the transport test. The new helper uses its own
`build/stm32-disk/` directory. It does not overwrite `build/stm32/firmware/` or
the transport test's build/program receipts. `make stm32-build` and
`make stm32-program` still refer to the old transport test, not this backend.
To install this separate image after transport bring-up, explicitly run:

```sh
make stm32-disk-program
```

This checks the successful-build fingerprints, saves and verifies a fresh
512 KiB STM32 flash backup under `build/stm32-disk/backups/`, then programs,
verifies and resets the processor through ST-Link. The receipt is
`build/stm32-disk/programmed.json`. Build/test commands do not program devices.

The SDIO/FAT libraries are
[STM32SD 1.5.0](https://github.com/stm32duino/STM32SD/tree/9b9bf7053c1d5b61758bd2fa415669233a7f1229)
and [FatFs 4.0.4](https://github.com/stm32duino/FatFs/tree/cef1acad37d563e6b7dfd1c4fd3d48e7ff348947).
[dependencies.json](dependencies.json) pins commits and archive SHA-256 hashes.
Sources and their licenses are downloaded under `build/stm32-disk/deps/`.
The one local adaptation is `src/sd_diskio.c` (with `src/st_license.txt`): it
replaces the upstream driver's unbounded post-transfer waits with timeouts and
makes CTRL_SYNC wait for card readiness. The build records source/dependency hashes
and the ELF checksum in `build/stm32-disk/success.json`.

Outputs are `build/stm32-disk/firmware/disk_backend.{elf,bin,hex,map}`.
The board uses its 8 MHz HSE, 168 MHz CPU, 48 MHz USB, and the same conservative
FSMC setup as the old test. SDIO is explicitly PC8–PC11 (D0–D3), PC12 (clock),
PD2 (command), with no card-detect input. SDIO uses the library's blocking
HAL transport; no SD DMA or RTOS is required.

When eventually loaded, the backend starts automatically without USB/DTR.
USB CDC sends status on connection or `?`, only while the backend is idle.
PA1 has the two-second idle heartbeat and lights during active work. The old
transport test's `t`/`s` commands belong to that separate firmware.

## Startup and card reinsertion

These changes are built and tested offline; hardware acceptance is pending.
The installed firmware does not gain this behavior until explicitly programmed.

The board reference is the DevEBox STM32F4XX-M. Its
[original schematic](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F407VGT6_STM32F4XX_M.pdf)
shows U5 contact 9 (`NC` / `SD_NC`) without an STM32 GPIO connection.
`CD/DAT3` on contact 2 is PC11's SDIO data line, not a mechanical detect input.
This implementation therefore uses software detection and requires no new wire.

The backend starts with all drives not ready and waits 500 ms before the first
SD/FAT initialization. Failed attempts tear down the filesystem registration and
SD peripheral before trying again. The first five attempts are separated by
500 ms; subsequent attempts are separated by two seconds, allowing a card to be
inserted after startup. Intervals start after each attempt finishes. USB and HP 21xx
status polling continue between attempts. Wait for READY before starting HP 21xx tests.

While mounted, a live card-status command runs once per second, only when the
backend has no transfer, pending command, or seek in progress. An image I/O error
immediately makes all four images unavailable. At the next idle opportunity,
either that fault or a failed status probe abandons all old FIL objects, unmounts
FAT and deinitializes SDIO. No old file is closed or flushed onto a replacement
card. Recovery reinitializes the card and reloads `/hp13210.cfg` and `/images/`;
only valid image files return READY. Drive positions, first-status and quarantine
are reset on attachment, but diagnostic command/error/trace counters are retained.
The `?` report includes mount attempts, failures, detected losses and mount state.

Software detection is not instantaneous and cannot guarantee observing a very
brief removal/reinsertion between probes. Stop HP 21xx disk activity before removing
the card: removal during writes can still leave incomplete sectors or FAT damage.
A buffered read may finish before removal is detected. Low-level block operations
and card-ready waits are bounded (one second with the current settings); no SD
status probes or reinitialization calls are added to the per-word handshake path.

## Short USB operation trace

Tracing is enabled by default in the disk-backend firmware. Each record is
one short code followed by CR/LF. `D0`–`D3` identify the drive for the following
operation or result. Drive markers are repeated for results so overlapping
seek workers cannot make a completion look as though it belongs to another
drive. For example, a short write to drive 0 can produce:

```text
D0
WR
D0
TO
D0
ZF
D0
CM
```

This means write started, the normal word-gap timeout ended the transfer,
the remainder of the partial sector was zero-filled, and completion was
signalled. `TO` is not itself a fault: short DMA transfers normally end this
way. `CM` means the backend took its completion path, including on an error;
check for preceding `E` codes rather than interpreting it as proof of success.
Unsupported commands are logged as `??`/`E04` and ignored without status,
attention or completion writes, matching the reference testbench. The initially
programmed firmware incorrectly completed these requests; the correction is
prepared offline and has not yet been downloaded.

| Code | Meaning |
| --- | --- |
| `BT` | STM32 backend boot |
| `SD`, `CF` | SD/FAT mounted; configuration parsed |
| `R0`–`R3`, `N0`–`N3` | Drive ready or offline at backend startup |
| `D0`–`D3` | Drive context for an operation/result |
| `WR`, `RD`, `SK` | Write, read, seek dispatched |
| `RF`, `CK`, `IN` | Refine sector, check data, initialize data dispatched |
| `AR` | Address-record request observed by the backend, if forwarded |
| `??` | Unrecognized command observed |
| `CM` | Command completion path taken |
| `SC`, `SA` | Seek completed, or attention suppressed by the FPGA's seek-aborted latch |
| `TO`, `ZF`, `EC`, `OV` | Word-gap timeout, partial-sector zero-fill, end of two-head cylinder, late-word overrun (word discarded) |

These records describe the STM32's view. Normal status and address-record
operations are handled inside the FPGA and do not generate a backend command
request, so they cannot normally be traced by this firmware. No per-word
records or periodic availability-refresh records are emitted.

The error numbers below are **STM32 trace codes**, separate from the HP 21xx
diagnostic's E codes. Runtime errors also increment the backend's `errors`
counter; startup/configuration errors are reported by their codes and the
status message.

| Code | Meaning |
| --- | --- |
| `E01` | Command addressed an offline or quarantined drive |
| `E02` | Seek requested while that drive was already seeking |
| `E03` | Invalid seek cylinder/head/sector |
| `E04` | Unsupported command; ignored without HP 21xx completion or attention |
| `E05` | Invalid transfer cylinder/head/sector |
| `E06` | Requested cylinder differs from the drive's current cylinder; write/init exits, reference-style read/check may continue |
| `E07` | Image read failed; drive quarantined |
| `E08` | Image write or FAT synchronization failed; drive quarantined |
| `E09` | Pending-command slot already occupied; additional command dropped |
| `E10` | Check-data sector count did not arrive before timeout |
| `E11` | SD/FAT mount failed |
| `E12` | Cannot open `/hp13210.cfg` |
| `E13` | Configuration read/close failed or file exceeds 1024 bytes |
| `E14` | Malformed configuration, including embedded NUL |
| `E15` | Cannot open the configured image read/write; preceding `D` identifies it |
| `E16` | Wrong image size; preceding `D` identifies it |
| `E99` | Trace buffer overflow: some records were dropped |

The engine only enqueues byte-sized events into a fixed 1024-record RAM ring.
It never prints or waits for USB. The main loop drains complete lines using
available transmit-buffer space only while the backend is idle. Long status
reports and partially transmitted trace lines are kept separate. Connecting
USB later drains retained startup/history records; a disconnected or slow
terminal cannot block disk handshakes. Under sustained activity the ring can
fill: new records are dropped, retained records stay in order, and a single
`E99` is emitted after the queue drains. The `?` status report includes the
cumulative `trace_dropped` count. Trace buffering is diagnostic assistance,
not a lossless log or a measurement of physical bus timing.

The updated `?` report also prints hexadecimal FSMC register diagnostics:
`csr` is the most recent CSR poll; `request` is the most recent CSR with command
IRQ set; `command` and `rar` are the raw words for the last dispatched request.
`last_error` retains the latest runtime error code, or `none`. These are retained
observations, not an atomic bus capture: later activity may replace the command
words after an error. Status reports do not perform extra FSMC reads, since a
CSR read acknowledges command IRQ. Capture the report promptly after a failure.

## Testbench correspondence

| Testbench behavior | Firmware implementation |
| --- | --- |
| `stm32_firmware_daemon` | `Backend::step()` polls CSR bits 7/6 instead of relying on unwired IRQ/DRQ pins. |
| Command acknowledgement | Every CSR read acknowledges command IRQ; command and RAR are captured immediately, including during an active transfer. One pending command is retained. |
| Status/attention registers | Same AD register addresses, status masks, drive bits 15:14 and attention bits 3:0. CPU byte offsets are twice the AD addresses. |
| `stm32_seek_worker` | Independent per-drive 4 ms deadlines; busy/seeking clear on completion, and the FPGA seek-aborted latch suppresses attention. |
| READ DATA (`2`) | Preload the rest of the current two-head cylinder into RAM; present one little-endian word at a time using the DATA/CSR handshake. |
| WRITE DATA (`1`) | Collect words in RAM; zero-fill the rest of a partially written sector after transfer timeout; write completed sectors and synchronize before attention. |
| INITIALIZE DATA (`9`) | Same basic write path and zero-valued attention completion; cylinder attributes/protection are not implemented yet. |
| CHECK DATA (`6`) | Accept one six-bit sector count and offer image data to an armed DMA channel, as SIMH and the original Verilog worker do. When DMA stops, finish the sector-count check without Overrun. Exactly the remaining sectors succeeds; exceeding the two-head cylinder boundary sets end-of-cylinder. Zero remains a no-op. No magnetic media/CRC fault simulation. |
| REFINE SECTOR (`5`) | Complete using a zero-valued attention write, as in the model. |
| ADDRESS RECORD (`B`) and status (`0`) | RAR capture and status-word generation remain in the existing FPGA. |
| Data ending at head 2 or head 0 | Stop at the same two-head boundary; never access outside the image or consume the reference write loop's extra word after EOC. |

At startup, valid images clear not-ready and set first-status. Missing images
remain not-ready. The firmware republishes availability every 10 ms while no
data transfer is active, because HP 21xx POPIO resets the FPGA's status vector too.
An image I/O error sets data-error/unsafe/not-ready on the affected drive and
makes all images unavailable. Idle media recovery, rather than this status
refresh, tears down and reopens the card before clearing media quarantine.

A 12 KiB buffer holds the remaining part of a two-head cylinder. SD reads occur
before a read stream; writes and `f_sync` occur after collecting a write stream.
There are no FAT or USB calls during individual word handshakes. This avoids
per-sector SD latency within a transfer, but initial read latency and final
write latency still depend on the card. Image geometry/ranges are checked.

READ, WRITE and INITIALIZE wait **100 microseconds before the first disk data
transfer**, after command capture and any synchronous image read. This is an
emulation startup guard, not measured rotational latency: an immediate two-word
WRITE can finish before DSN151302 observes the DMA count change, sending its
intentional-overrun test into a long fallback wait. CHECK also uses this delay
after its count is consumed and the image data is read; independent seeks
do not use it. The first write word and CHECK count have a separate
**100 microsecond setup timeout**.

Subsequent WRITE words and READ acknowledgements use a **20 microsecond
software response wait**. The manual's 5.9 us limit is measured from the data
channel flag; CSR polling and interrupt delays do not provide that timestamp.
The earlier six-us wait truncated normal transfers under a polling stall.
An already-pending CSR word is accepted before checking the deadline. Only an
expired poll with no pending word closes the valid prefix; subsequent late
words are discarded. A long interrupt can therefore obscure a late arrival;
this remains a best-effort polling model, not exact edge timing. Time is sampled
after FSMC accesses so their latency does not reduce the next response budget.
The manual's 156,250 words/s rate gives a **6.4 us disk word period**.
After an interword timeout, the controller remains busy for the remaining words
of the current sector at that rate. During this closing interval late STCs are
acknowledged and discarded, Overrun is set, and no late word reaches the image.
The accepted prefix is preserved and the rest of a partial write sector is zero
filled. SD writes/sync happen after closing; another poll before command
completion catches late strobes and retains command packets arriving during
blocking media I/O. READ uses the same closing interval without staging more
data. Normal full-cylinder termination retains EOC instead of treating the
continuation request as an overrun.

USB status reports the maximum observed READ/WRITE response waits to guide the
next physical test; these are poll timestamps, not HP 21xx edge measurements. The
[CPU transfer experiment](../../diagnostics/hp13210/transfer-timing.md) records
the timing controls, normal DMA checks and deliberate-overrun tests. Hardware
acceptance of the 100/20-us adjustment is pending.
`OV` records an emulated overrun status condition, without adding an E-code or
backend fault count. The backend retains one pending command; a further
command arriving before it is serviced reports pending-command overrun.

## Verification and next hardware checks

The step35 READ-overrun repair is in the FPGA: it remembers final READ DMA
CLC and rejects a later STC before command completion. This preserves the
20us normal software response window and prevents an extra image word from
being staged. The STM32 CHECK-DMA firmware remains compatible without a code
change. Overrun set by the FPGA may appear in HP 21xx status without a software
`OV` trace event. See [the comparison and validation](../../diagnostics/hp13210/read-overrun.md).

Host tests cover configuration errors and mapping, image geometry/byte order,
ready/offline startup, POPIO availability refresh, independent seeks and abort,
timer rollover, read/write handshakes, partial-sector filling, preservation of
following sectors, final-image boundaries, media failures/quarantine, pending
commands and check-data. Sanitizers check the same C++ engine compiled for the
STM32, using a mock register bus and in-memory images. These tests do not model
physical FPGA timing or exercise the actual SD socket/FAT driver on hardware.

Trace tests additionally cover event ordering, drive context across concurrent
seeks, runtime error codes E01–E10, normal timeout versus failure, ring
wraparound, overflow reporting and dropped-record accounting.

First run the already installed USB/FSMC transport test and confirm repeated
passes. Then test SD mounting and drive mapping with the new image, followed
by non-destructive reads and writes to a disposable disk image. Compare readback
bytes on the host, then rerun the HP 21xx diagnostic. Physical tests, RTE II boot,
precise overrun behavior and write protection remain outstanding.

### Exact-fit writes at the cylinder boundary

WRITE and INITIALIZE can fill the last sector without End of Cylinder status.
The backend waits through the normal response window after storing that last
word. An extra request is acknowledged and discarded, sets End of Cylinder,
and cannot extend the image write beyond the cylinder. With no extra request,
the buffered write completes successfully. This matches SIMH's next-sector
check and fixes DSN151302 step46's final-third write (head1, sector16,
1024 words). CHECK's autonomous count and READ termination are unchanged.
See [step46 investigation](../../diagnostics/hp13210/write-cylinder-boundary.md).
