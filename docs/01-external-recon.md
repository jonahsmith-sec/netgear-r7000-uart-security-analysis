# Phase 01 - External Reconnaissance

Goal: Identify the device, its external interfaces, and its wireless footprint before opening it, without joining any network or sending it traffic, and determine whether it still holds the previous owner's configuration.

## Device Identification

| Attribute | Value | Source |
|---|---|---|
| Manufacturer | NETGEAR | Product label |
| Product | Nighthawk AC1900 Smart WiFi Router | Product label |
| Model | R7000 | Product label |
| FCC ID | PY313200233 | Product label |
| IC | 4054A-13200233 | Product label |
| Power input | 12 V DC, 3.5 A | Product label |
| Manufacturing Origin | Vietnam | Product label |

![Front](../images/01-exterior-front.jpg)
![Back](../images/02-exterior-back.jpg)
![Label](../images/03-bottom-label-redacted.jpg)

## External Interfaces

| Interface | Quantity | Description |
|---|---:|---|
| WAN | 1 | Gigabit Ethernet |
| LAN | 4 | Gigabit Ethernet |
| USB 3.0 | 1 | Front-facing USB port |
| USB 2.0 | 1 | Rear-facing USB port |
| Antennas | 3 | External, removable; RP-SMA female connectors on router, RP-SMA male connectors on antennas |
| Power | 1 | DC barrel power input |

## Physical Controls

- Power switch
- Recessed reset button
- Wi-Fi on/off button
- WPS button

## Power Requirements

The unit was purchased secondhand without its original power supply. Before connecting it, I used a multimeter on a replacement 12 V DC barrel adapter to confirm:

| Parameter | Value |
|---|---|
| Required Voltage | 12 V DC |
| Required Current | 3.5 A |
| Adapter Output | 12 V DC |
| Adapter Current Rating | 5.0 A |
| Polarity | Center-positive |

## Non-Intrusive Wireless Recon

- **Methodology:** I ran `nmcli -f SSID,BSSID,FREQ,CHAN,SIGNAL,RATE,SECURITY dev wifi list` to observe nearby wireless network broadcasts. I recorded the SSID, BSSID, operating frequency, channel, advertised bit rate, reported security configuration, and signal strength. This is a standard client scan: no network association or authentication attempts were performed, and the WAN port stayed disconnected. The raw output contains the SSID and BSSID, so it is kept locally; a redacted screenshot is shown below.

- **Observations:** Three wireless broadcasts associated with the router were observed. The 2.4 GHz custom broadcast BSSID matches the router's base MAC address. The 5 GHz channel BSSID shares the same MAC except for the last digit. The guest BSSID differs from the 2.4 GHz one only in the last digit and in the "locally administered" bit of the first byte.

| Broadcast | Frequency | Channel | Signal (%) | Advertised Rate | Security |
|---|---:|---:|---:|---:|---|
| Custom SSID (2.4 GHz) | 2422 MHz | 3 | 100 | 195 Mbit/s | WPA2 |
| NETGEAR-Guest (2.4 GHz) | 2422 MHz | 3 | 100 | 195 Mbit/s | None (open) |
| Custom SSID (5 GHz) | 5765 MHz | 153 | 100 | 1170 Mbit/s | WPA2 |

![Wireless scan, SSID and BSSID redacted](../images/11-wifi-scan-redacted.png)

## Preliminary Assessment

- The router was broadcasting WPA2 networks on both the 2.4 GHz and 5 GHz bands, with custom SSIDs that differ from the factory SSID printed on the label. The device was not factory reset before resale and retained the previous owner's wireless configuration.
- A guest network (`NETGEAR-Guest`) was enabled on 2.4 GHz with no security. In `nmcli`, `--` in the security column means an open network.
- No guest network was observed on 5 GHz.
- All identifiers (SSID, BSSID, MAC) are redacted in this repository.

## Evidence Inventory

| Evidence ID | Description | File |
|---|---|---|
| EXT-001 | Front exterior | `01-exterior-front.jpg` |
| EXT-002 | Rear interface panel | `02-exterior-back.jpg` |
| EXT-003 | Bottom identification label (redacted) | `03-bottom-label-redacted.jpg` |
| EXT-004 | Wireless scan output (SSID and BSSID redacted) | `11-wifi-scan-redacted.png` | 
