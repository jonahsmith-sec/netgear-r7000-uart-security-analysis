# Netgear Nighthawk R7000 - UART & Embedded Linux Security Analysis

A hardware teardown, UART serial console extraction, and embedded Linux security
analysis of a secondhand Netgear Nighthawk AC1900 R7000 wireless router, purchased
from a thrift store with its previous owner's configuration still intact.

![FT232 USB-UART adapter wired to the R7000's J252 debug header](images/07-uart-wired-setup.jpg)

## Summary

This project covers identifying the device, opening the enclosure, locating and
wiring a UART debug header, obtaining an unauthenticated root shell over serial,
extracting and analyzing the firmware from flash, and verifying that a factory
reset clears the previous owner's data. Six security-relevant findings were
identified and documented (F-1 through F-6), and the extracted firmware was
independently verified against the official NETGEAR release.

## Device Information

| Attribute | Value |
|---|---|
| Manufacturer | NETGEAR |
| Product | Nighthawk AC1900 Smart WiFi Router |
| Model | R7000 |
| FCC ID | PY313200233 |
| Board | U12H270 REV.1 GP |
| SoC | Broadcom BCM4709A0, dual-core, ~1 GHz |
| RAM | 256 MiB (reported MemTotal ~248 MiB) |
| NAND Flash | Spansion S34ML01G200TF100, 128 MiB |
| Bootloader | CFE v1.0.22 |
| Kernel | Linux 2.6.36.4brcmarm+, built 2019-06-20 |
| Firmware | V1.0.9.88, verified unmodified against the official release |
| Support status | End of Service: NETGEAR plans no further firmware updates ([product page](https://www.netgear.com/home/wifi/routers/r7000/)) |

## Findings Summary

| ID | Finding | Severity | Status |
|---|---|---|---|
| F-1 | UART console gives a root shell with no authentication | Info | Confirmed |
| F-2 | Outdated firmware, kernel, and BusyBox (pre-dates NETGEAR advisories PSV-2019-0201, PSV-2019-0241) | Medium | Confirmed |
| F-3 | Network services run as root; UPnP enabled | Info | Confirmed |
| F-4 | `telnetenabled` daemon running while telnet settings are off | Info | Needs verification |
| F-5 | Previous owner's Wi-Fi credentials and device history persisted in NVRAM after resale | High (privacy impact) | Confirmed; identified credentials and device history cleared by factory reset |
| F-6 | ReadySHARE remote-access framework preconfigured in firmware, but disabled on this unit | Info | Confirmed |

See `docs/03-uart-console.md` and `docs/04-firmware-analysis.md` for full detail,
evidence, and sourcing on each finding.

## Methodology / Docs Map

| Phase | Doc | Covers |
|---|---|---|
| 1 | [`docs/01-external-recon.md`](docs/01-external-recon.md) | Device identification, external interfaces, non-intrusive wireless recon |
| 2 | [`docs/02-teardown.md`](docs/02-teardown.md) | Enclosure disassembly, PCB/component identification, UART header location |
| 3 | [`docs/03-uart-console.md`](docs/03-uart-console.md) | UART console access, boot log, flash layout, F-1 through F-5 |
| 4 | [`docs/04-firmware-analysis.md`](docs/04-firmware-analysis.md) | Firmware extraction, vendor comparison, F-6, factory reset verification |

## Ethics and Scope

This router was purchased secondhand from a thrift store and had not been reset by
its previous owner. This project's scope and rules:

- No network traffic was sent to or received from the router's WAN port at any
  point; all access was through the physical UART console.
- The previous owner's Wi-Fi passphrase, device history, and any other personal
  data found on the device are never shown, quoted, or published in this
  repository, in any form (including screenshots or logs).
- No credentials or data found on the device were used anywhere (no logging into
  accounts, no connecting to networks).
- Raw firmware and NVRAM dumps are not published; only reproducible hashes and
  the researcher's own written descriptions are included (see `firmware/README.md`).
- All screenshots and photos in this repository have been reviewed for personal
  information and stripped of EXIF/GPS metadata before being committed.
- The router was factory reset at the end of this analysis, and the reset was
  independently verified to have cleared the previous owner's configuration
  (see `docs/04-firmware-analysis.md`).

## Tools Used

Multimeter, a black alligator clip and red mini-micro plunger clip (UART
pin testing), FTDI FT232 USB-UART adapter, a PH1 Phillips screwdriver, a guitar pick
(enclosure opening), `picocom`, `binwalk`, `unsquashfs`, `exiftool`, ImageMagick,
`nmcli`, Flameshot, `md5sum`, `nano`, `git` and a FAT32 USB drive for firmware extraction.

## Repository Structure

```
docs/       - Phase write-ups (01-04)
images/     - Photos and screenshots, redacted/stripped of PII and metadata
firmware/   - Hash-only firmware metadata (no binaries)
notes/      - Local working notes (not published; see .gitignore)
LICENSE     - CC BY 4.0
```

## Disclaimer

This is independent research on a device I own, published for educational and
defensive purposes. It is not affiliated with or endorsed by NETGEAR. Opening a
device and connecting to its debug interfaces can damage it and void any
warranty. Only test hardware you own or are authorized to test.

## License

Text and images in this repository are © 2026 Jonah Smith and licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0).
You may share and adapt them, including commercially, as long as you give
appropriate credit, link to the license, and indicate if changes were made.

Product names and trademarks belong to their respective owners.
