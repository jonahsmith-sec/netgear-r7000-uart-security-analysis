# Phase 02 - Physical Teardown and PCB Inspection

Goal: Open the device, identify the board and its major components, and locate the debug interface.

## Enclosure Disassembly

- Lifted the rubber feet with a guitar pick to expose the screws underneath.
- Removed 5 Phillips-head screws (PH1 bit) from the bottom housing.
- No security screws or tamper-evident seals.
- Separated the shells along the perimeter clips with the guitar pick.
- Removed the RF shield lids (the frames stay soldered to the board) to expose the components underneath.

![PCB top, shield lid removed](../images/04-pcb-top.jpg)
![PCB bottom, shield lid removed](../images/05-pcb-bottom.jpg)

## Board Identification

| Attribute | Value | Source |
|---|---|---|
| Board marking | U12H270 REV.1 GP | PCB silkscreen |

## Major Components

| Component | Details | Source |
|---|---|---|
| SoC | Broadcom BCM4709A0, dual-core, 1 GHz. Marking not readable (thermal pad residue). The model comes from DeviWiki. The device reports 2 CPU cores, and the boot log shows a Northstar-family platform and a 1000 MHz CPU. | DeviWiki; `/proc/cpuinfo`; boot log |
| RAM | 256 MiB per DeviWiki (Samsung K4B2G1646E-BCK0); chip marking not read. The device reports MemTotal of 254,432 kB (approximately 248 MiB), consistent with 256 MiB minus kernel reservations. DDR clock is 800 MHz. | DeviWiki; `/proc/meminfo`; boot log |
| NAND flash | Spansion S34ML01G200TF100, 128 MiB, 3.3 V, 8-bit (manufacturer ID 0x01, chip ID 0xf1) | Chip marking; boot log |

- DeviWiki lists a Samsung NAND part for this model. This unit has a Spansion part, which the boot log confirms, so board revisions may use different NAND suppliers.
- Cross-check: the router's MTD partitions add up to exactly 128 MiB (with `rootfs` counted inside the `linux` partition), matching the NAND size.

## UART Header (J252)

J252 is a 4-pin header that came already soldered. Pin numbering follows the "2" silkscreen mark: pin 1 is to its left, pins 3 and 4 to its right.

![J252 pinout](../images/06-uart-j252-pinout.png)

For voltage and continuity measurements, a black alligator clip was attached to the metal I/O shield of the WAN port to establish a consistent ground reference. A red mini-micro plunger clip was then used to independently contact each J252 pin. This provided a secure connection to each pin and helped ensure stable, accurate readings while testing the header.

| Pin | Signal | Reading | Adapter Connection |
|---|---|---|---|
| 1 | VCC (3.3 V) | Steady ~3.35 V for 60+ seconds | Not connected |
| 2 | GND | 0 Ω continuity to chassis ground | GND |
| 3 | TX (router output) | Idle high; dipped to ~1.57 V during the boot serial burst | Adapter RX |
| 4 | RX (router input) | ~0.04 V at startup, ~0.09 V idle | Adapter TX |

- A multimeter averages a toggling signal, so the dip on pin 3 is the router transmitting.
- The low reading on pin 4 is lower than I expected for an idle input. The assignment was confirmed by function: commands typed through the adapter were accepted.
- Wiring uses 3 wires only (GND, TX, RX). VCC stays disconnected to avoid back-powering the router or the host USB port.

## Preliminary Assessment

- Enclosure opened successfully without damaging the housing or PCB.
- Major components identified through physical inspection, documentation, and device-reported information.
- NAND flash identified as a 128 MiB Spansion device, differing from the Samsung part listed in community documentation.
- J252 UART header identified and electrically tested. TX/RX assignments were confirmed through serial communication.
- Phase 03 will investigate the UART console and boot process.

## Evidence Inventory

| Evidence ID | Description | File |
|---|---|---|
| TD-001 | PCB top, shield lid removed | `04-pcb-top.jpg` |
| TD-002 | PCB bottom, shield lid removed | `05-pcb-bottom.jpg` |
| TD-003 | J252 pinout | `06-uart-j252-pinout.png` |
