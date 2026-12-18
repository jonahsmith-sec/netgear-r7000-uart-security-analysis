# Phase 04 - Firmware Extraction and Analysis

Goal: Extract the firmware from flash, verify it against the official vendor release,
analyze the extracted filesystem for security-relevant findings, and confirm that a
factory reset clears the previous owner's data.

## Extraction Method

Firmware partitions were dumped directly from the router's UART shell to a FAT32 USB
drive connected to the rear USB 2.0 port.

This firmware's BusyBox 1.7.2 build did not have `dd` available (`/bin/sh: dd: not found`).
`cat /dev/mtdblockN > file` was used instead, which performs an equivalent full-partition
read for this purpose.

| Partition | Size | Dumped To | MD5 (router) | MD5 (laptop, after copy) |
|---|---|---|---|---|
| mtd0 (boot) | 524,288 bytes | `mtd0_boot.bin` | `4d3e0e6c68c6a8f61429d0cce89d204a` | Match |
| mtd1 (nvram) | 1,572,864 bytes | `mtd1_nvram.bin` | `6efab5bca067c9a548d81e8824fa0da7` | Match |
| mtd2 (linux) | 33,554,432 bytes | `mtd2_linux.bin` | `668e015db74b9351978d179e539b18c4` | Match |

MD5 was used for partition integrity verification and comparison. SHA-256 verification was
unavailable because the router's BusyBox environment returned `sha256sum: not found`.

`mtd1` (nvram) was dumped for local analysis only; its contents are never published (see
Factory Reset Verification, below). `mtd4` (board data) and the small mtd5-17 partitions
were not dumped, as they hold factory calibration data rather than software. The OpenVPN
partition (mtd19) was not dumped, as it is user data unrelated to this analysis.

## Firmware Structure (`binwalk`)

`binwalk mtd2_linux.bin` identified:

| Offset | Description |
|---|---|
| 0x0 | TRX firmware header, image size 31,649,792 bytes, CRC32 `0xF97175C3` |
| 0x1C | LZMA-compressed data (kernel), uncompressed size 5,436,480 bytes |
| 0x21E560 | SquashFS filesystem, little-endian, v4.0, xz compression, size 29,423,059 bytes, 1,868 inodes, built 2019-06-24 07:10:17 |

An entry at offset `0x18215E` identified as a "JBOOT STAG header" with an implausible
3.6 GB image size is almost certainly a false-positive signature match inside the
compressed kernel data (a 32 MiB partition cannot contain a 3.6 GB image) and was not
investigated further.

`binwalk mtd1_nvram.bin` found no recognized container format, consistent with NVRAM
being a flat key=value configuration store rather than a structured filesystem.

## Rootfs Extraction (`unsquashfs`)

`unsquashfs -o 2221408 mtd2_linux.bin`

Extracted the rootfs to `squashfs-root/`: 1,577 files, 91 directories, 199 symlinks, 1
hardlink, 109 MB decompressed (expected to be larger than the 29.4 MB compressed size).

Top-level layout: `bin`, `data`, `dev`, `etc`, `lib`, `media`, `mnt`, `opt`, `proc`,
`sbin`, `share`, `sys`, `tmp`, `usr`, `var`, `www`.

`etc/passwd` is a broken symlink to `/tmp/samba/private/passwd`, meaning the account
database is generated at runtime (by the Samba service used for the USB file-sharing
feature) rather than shipped statically in the image. This explains why the live UART
shell showed an `admin:x:0:0:admin:/:/bin/sh` entry that is not present in the static
rootfs. No `etc/shadow` file was present.

## Vendor Firmware Comparison

The official firmware matching the version identified in the boot log (doc 03) was
downloaded from NETGEAR's knowledge base:

([R7000 Firmware Version 1.0.9.88](https://kb.netgear.com/000061067/R7000-Firmware-Version-1-0-9-88))

The download is `R7000-V1.0.9.88_10.2.88.zip`, which contains the firmware image
`R7000-V1.0.9.88_10.2.88.chk`. That image was compared against the router's `mtd2` dump.

| | Router dump | Vendor download |
|---|---|---|
| TRX image size | 31,649,792 bytes | 31,649,792 bytes |
| TRX CRC32 | `0xF97175C3` | `0xF97175C3` |
| SquashFS size | 29,423,059 bytes | 29,423,059 bytes |
| SquashFS inodes | 1,868 | 1,868 |
| SquashFS build date | 2019-06-24 07:10:17 | 2019-06-24 07:10:17 |
| Extracted SquashFS MD5 | `eb90b501d518931bd1531b225765eb8d` | `eb90b501d518931bd1531b225765eb8d` |

The extracted SquashFS filesystem is byte-for-byte identical between the router and the
official vendor release (the only offset difference, 58 bytes, is the `.chk` file's own
wrapper header).

This strongly supports the conclusion that the router was running the original NETGEAR firmware
filesystem V1.0.9.88. No evidence of filesystem modification or custom firmware was identified.

## Findings

### F-6: ReadySHARE Remote Access Preconfigured but Disabled

`etc/init.d/remote.sh` runs on first boot and writes NVRAM defaults for NETGEAR's
ReadySHARE/"leafp2p" remote access framework, including a `RouterRemote` service rule
covering SMB/CIFS ports 135-139 and 445, and AFP port 548, plus URLs pointing at
NETGEAR's cloud servers (`readyshare.netgear.com`, `peernetwork.netgear.com`).

On this unit, the NVRAM key `leafp2p_run=0`, confirming the feature was never actually enabled
by the previous owner. The presence of the framework in the firmware does not establish that the services were externally reachable or exploitable. The observed NVRAM configuration indicates that the feature was inactive during this assessment.

Proposed severity: Info. Status: Confirmed (present but inactive).

## Factory Reset Verification

The router was factory reset (recessed reset button, held ~7-10 seconds while powered
on) to test whether this clears the previous owner's data identified in F-5. Post-reset NVRAM was inspected using `nvram show` and compared against the previously recorded configuration.

| Verification | Before reset | After reset |
|---|---|---|
| SSID | Custom SSID (Phase 1) | Factory-default SSID (`NETGEARxx-5G` pattern) |
| Previous WPA passphrase | Present | Not found |
| Previous owner's configuration | Present | No longer present in `nvram show` |
| Previous custom SSID | Present | Not found in NVRAM search |
| NVRAM dump MD5 | `6efab5bca067c9a548d81e8824fa0da7` (before) | `25609f24736137de8dc60da87d7df935` (after) |

![NVRAM hash comparison, before and after factory reset](../images/12-nvram-hash-comparison.png)

A search of the post-reset NVRAM dump for the pre-reset custom SSID and WPA
passphrase returned no matches for either value. A further search for the
`ac_mac_list` and `iqos_dev_name` keys (the device-tracking/access-control
entries associated with a previously connected device, identified via its MAC
from the Phase 3 boot log) found neither key present in the post-reset dump,
confirming the device-history list was cleared by the reset.

These observations confirm that the factory reset cleared the identified previous owner's
Wi-Fi credentials and configuration values from active NVRAM.

## Post-Reset Wireless Cross-Check

To independently confirm the reset, a wireless scan was performed the same way as
Phase 1:

`nmcli -f SSID,BSSID,FREQ,CHAN,SIGNAL,RATE,SECURITY dev wifi list`

![Post-reset wireless scan, SSID and BSSID redacted](../images/13-wifi-scan-post-reset-redacted.png)

- Both broadcasts now follow the `NETGEARxx` / `NETGEARxx-5G` factory-default naming
  pattern, and the on-air SSID and WPA2 passphrase match what is printed on the
  device's label.
- The 2.4 GHz BSSID matches the router's base MAC address recorded in Phase 1,
  confirming this is the same physical unit, now running default configuration. The
  5 GHz BSSID differs only in the last digit, consistent with the same pattern
  observed in Phase 1.
- The `NETGEAR-Guest` open network observed in Phase 1 is no longer present,
  indicating the guest network is disabled by default and had been enabled by the
  previous owner.

## Preliminary Assessment

- The extracted SquashFS filesystem is confirmed, through matching MD5 hashes and structural characteristics,
  to be identical to the filesystem contained in the official NETGEAR firmware V1.0.9.88 release.
  This supports F-2's claim that the unit was simply out of date, not running a modified firmware filesystem.
- An additional finding (F-6), not covered in earlier phases, shows a remote-access
  framework is preconfigured by default but was never enabled on this unit.
- A factory reset was confirmed through post-reset NVRAM inspection to clear the previous
  owner's identified Wi-Fi credentials and configuration values from active NVRAM,
  addressing F-5's identified previous-owner configuration exposure.
- This verification establishes removal of the identified configuration data from active
  NVRAM, not guaranteed forensic sanitization of every possible storage location.
- This concludes the technical phases of this analysis.

## Limitations

- Analysis focused on the extracted firmware partitions and filesystem. Not every firmware
  partition was acquired or examined.
- Runtime behavior of every firmware service was not exhaustively tested.
- SHA-256 verification was unavailable in the router's BusyBox environment.
- Factory reset verification focused on the previously identified SSID, WPA passphrase,
  and configuration values visible through NVRAM inspection.
- The factory reset results establish removal of the identified configuration data from
  active NVRAM, not complete forensic sanitization of all storage locations.
- Findings reflect the router's firmware and configuration state during this assessment.

## Evidence Inventory

| Evidence ID | Description |
|---|---|
| FW-001 | `mtd0`/`mtd1`/`mtd2` extraction commands and hashes (router- and laptop-side) |
| FW-002 | `binwalk` output identifying TRX header and SquashFS offset/size/build date |
| FW-003 | `unsquashfs` extraction results and rootfs layout |
| FW-004 | Vendor firmware CRC32 and SquashFS MD5 comparison |
| FW-005 | Pre-/post-factory-reset NVRAM inspection, available MD5 hashes, `nvram show` output, and SSID/passphrase search results |
| FW-006 | NVRAM MD5 hash comparison, before and after factory reset (`12-nvram-hash-comparison.png`) |
| FW-007 | Post-reset wireless scan, SSID and BSSID redacted (`13-wifi-scan-post-reset-redacted.png`) |

Raw firmware dumps are not published in this repository (see `firmware/README.md` for
hash-only metadata). The vendor comparison values (TRX CRC32 and extracted SquashFS
MD5) can be reproduced by anyone who downloads the same official NETGEAR release. The
`mtd0`/`mtd1` and NVRAM hashes are specific to this unit and are recorded as evidence
only.

Sources: [NETGEAR KB: R7000 Firmware Version 1.0.9.88](https://kb.netgear.com/000061067/R7000-Firmware-Version-1-0-9-88)
