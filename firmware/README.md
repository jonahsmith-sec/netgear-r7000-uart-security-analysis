# Firmware Dumps

This folder is reserved for firmware-related metadata only. The actual flash dumps are
**not** published here or anywhere in this repository — see the root `.gitignore`.

## Extracted Partitions (Pre-Factory-Reset)

| Partition | Size | File | MD5 |
|---|---|---|---|
| mtd0 (boot) | 524,288 bytes | `mtd0_boot.bin` | `4d3e0e6c68c6a8f61429d0cce89d204a` |
| mtd1 (nvram) | 1,572,864 bytes | `mtd1_nvram.bin` | `6efab5bca067c9a548d81e8824fa0da7` |
| mtd2 (linux) | 33,554,432 bytes | `mtd2_linux.bin` | `668e015db74b9351978d179e539b18c4` |

`mtd1` is not published, as it contains the previous owner's configuration data (see
`docs/04-firmware-analysis.md`, Factory Reset Verification).

## Post-Factory-Reset Partition

| Partition | Size | File | MD5 |
|---|---|---|---|
| mtd1 (nvram, post-reset) | 1,572,864 bytes | `mtd1_nvram_post-reset.bin` | `25609f24736137de8dc60da87d7df935` |

## Vendor Reference Firmware

| File | Source | SquashFS MD5 |
|---|---|---|
| `R7000-V1.0.9.88_10.2.88.chk` (inside `R7000-V1.0.9.88_10.2.88.zip`) | [NETGEAR KB 000061067](https://kb.netgear.com/000061067/R7000-Firmware-Version-1-0-9-88) | `eb90b501d518931bd1531b225765eb8d` |

See `docs/04-firmware-analysis.md` for the full extraction, analysis, and comparison
write-up.
