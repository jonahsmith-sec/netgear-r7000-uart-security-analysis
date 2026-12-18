# Phase 03 - UART Console, Boot Log, and Findings

Goal: Connect to the UART console, record what the device exposes, and document security-relevant findings.

## Serial Connection Setup

| Parameter | Value |
|---|---|
| Adapter | FTDI FT232 USB-UART, jumper set to 3.3 V logic (verified before connecting) |
| Host | Ubuntu laptop, `/dev/ttyUSB0` (confirmed with `sudo dmesg`) |
| Terminal | `picocom -b 115200 /dev/ttyUSB0` (115200 8N1) |
| Wiring | GND to GND, router TX to adapter RX, router RX to adapter TX; VCC not connected |
| Session log | Kept locally and not published (it contains the previous owner's data) |

![Wired setup](../images/07-uart-wired-setup.jpg)

## System Information

| Item | Observed | Source |
|---|---|---|
| Bootloader | CFE for Foxconn Router R7000, v1.0.22 | Boot log |
| Kernel | Linux 2.6.36.4brcmarm+ #30 SMP PREEMPT, built 2019-06-20, armv7l | `uname -a` |
| BusyBox | v1.7.2, built 2019-06-20 | Shell banner |
| Firmware version | V1.0.9.88 | Boot log ("current firmware version") |
| Root filesystem | SquashFS, read-only | `mount` |
| Writable filesystems | JFFS2 on NAND (`/tmp/media/nand`, `/mnt`, `/tmp/openvpn`); `/tmp` is RAM-backed | `mount` |
| Console privilege level | `uid=0(admin) gid=0(root)` | `id` |

![Root shell](../images/08-uart-root-shell-busybox.png)
![Kernel and MTD](../images/09-uart-kernel-and-mtd.png)
![Mounts and root filesystem](../images/10-uart-mounts-and-rootfs.png)

## Flash Layout (`cat /proc/mtd`)

| Device | Name | Size | Notes |
|---|---|---|---|
| mtd0 | boot | 512 KiB | CFE bootloader |
| mtd1 | nvram | 1.5 MiB | Configuration storage |
| mtd2 | linux | 32 MiB | Kernel and firmware image |
| mtd3 | rootfs | ~30 MiB | Read-only SquashFS root, counted inside `linux` |
| mtd4 | board_data | 256 KiB | Likely factory board data (not examined) |
| mtd18 | brcmnand | 85 MiB | JFFS2, mounted at `/tmp/media/nand` and `/mnt` |
| mtd19 | OpenVPN | 5 MiB | JFFS2, mounted at `/tmp/openvpn` |

mtd5-mtd17 are small partitions (POT, T_Meter, ML, QoSRule, debug) that were not investigated.

## Findings Summary

| ID | Finding | Proposed Severity | Status |
|---|---|---|---|
| F-1 | UART console gives a root shell with no login | Info | Confirmed |
| F-2 | Outdated firmware, kernel, and BusyBox | Medium | Confirmed |
| F-3 | Network services run as root; UPnP enabled | Info | Confirmed |
| F-4 | `telnetenabled` daemon running while telnet settings are off | Info | Needs verification |
| F-5 | Previous owner's data persists in NVRAM after resale | High (privacy impact) | Confirmed |

### F-1: Root Shell Without Authentication
No login prompt appeared at any point after connecting. The console went straight to a BusyBox shell. Running `id` returned `uid=0(admin) gid=0(root)`, and `/etc/passwd` contains `admin:x:0:0:admin:/:/bin/sh`. Accessing this console requires physical access to the UART interface. Mitigation: Disable the console or require authentication in production builds.

### F-2: Outdated Software
The unit was running firmware V1.0.9.88, with a 2.6.36.4 kernel and BusyBox 1.7.2. The kernel and BusyBox were both built 2019-06-20. Netgear's advisories [PSV-2019-0201](https://kb.netgear.com/000064755/Security-Advisory-for-Post-Authentication-Command-Injection-on-R7000-PSV-2019-0201) (post-authentication command injection, CVSS 6.3) and [PSV-2019-0241](https://kb.netgear.com/000064757/Security-Advisory-for-Security-Misconfiguration-on-R7000-PSV-2019-0241) (security misconfiguration, CVSS 6.6) state that R7000 firmware before 1.0.11.134 is affected. Both have local attack vectors, require credentials, and have no assigned CVE. Third-party trackers list additional CVEs for this version; those were not independently verified and are not cited here. The WAN was disconnected during analysis (a ping to the vendor's server failed), so this shows what the unit was running, not whether auto-update was configured. NETGEAR now lists the R7000 as End of Service, with no further firmware updates planned ([product page](https://www.netgear.com/home/wifi/routers/r7000/)). Mitigation: Update to the final firmware release; for continued security fixes, replace the router with a supported model.

### F-3: Services Running as Root
`httpd`, `upnpd`, `dnsmasq`, `nas`, and `telnetenabled` all run as UID 0, so a bug in any of them would increase the potential impact of a service compromise. UPnP was enabled (`upnp_enable=1`), allowing LAN clients to request inbound port mappings. A remote-management port value was present in NVRAM, but whether remote management was enabled was not verified. Mitigation: Run services with the minimum privileges necessary and disable UPnP if unused.

### F-4: telnetenabled Daemon
The `telnetenabled` process was running despite `telnet_on=0` and `telnetd_enable=0`. NETGEAR has a publicly documented Telnet activation mechanism involving a specially formatted network packet. Whether this mechanism works on the firmware installed on this unit has not been verified. ([Rapid7 module](https://www.rapid7.com/db/modules/exploit/linux/telnet/netgear_telnetenable), disclosed 2009). Status: Needs further verification.

### F-5: Previous Owner's Data Persists
The router had not been factory reset before resale. NVRAM held, in readable form:
- Wi-Fi network names and WPA2 passphrases for both bands (plaintext)
- A list of previously connected devices (hostnames, MAC addresses, vendor names)
- Access-control device labels and first-use dates
- Password-recovery entries, stored as long non-plaintext strings (not analyzed)

No values are shown or published in this repository. Impact: whoever buys the router and can read its flash gets the owner's Wi-Fi passphrase and device history. Mitigation: Factory reset before selling or donating a router; vendors could encrypt secrets or wipe more thoroughly on reset.

## Preliminary Assessment

- The UART header provides unauthenticated root-level console access, giving anyone with physical access to the interface full control of the device.
- The firmware, kernel, and BusyBox are years out of date, with fixes available in later firmware.
- The most significant finding is data remanence: a resold router carried its previous owner's Wi-Fi credentials and device history in readable form.
- Phase 04 covers firmware extraction and verifying that a factory reset clears the previous owner's data.

## Evidence Inventory

| Evidence ID | Description | File |
|---|---|---|
| UART-001 | Wired UART setup | `07-uart-wired-setup.jpg` |
| UART-002 | Root shell and BusyBox banner | `08-uart-root-shell-busybox.png` |
| UART-003 | Kernel version and MTD layout | `09-uart-kernel-and-mtd.png` |
| UART-004 | Mounts and root filesystem listing | `10-uart-mounts-and-rootfs.png` |

Sources: [NETGEAR R7000 product page (End of Service status)](https://www.netgear.com/home/wifi/routers/r7000/), [Netgear PSV-2019-0201](https://kb.netgear.com/000064755/Security-Advisory-for-Post-Authentication-Command-Injection-on-R7000-PSV-2019-0201), [Netgear PSV-2019-0241](https://kb.netgear.com/000064757/Security-Advisory-for-Security-Misconfiguration-on-R7000-PSV-2019-0241), [Rapid7: netgear_telnetenable](https://www.rapid7.com/db/modules/exploit/linux/telnet/netgear_telnetenable)
