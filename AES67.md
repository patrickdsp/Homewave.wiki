# AES67

Homewave can send one 2-channel AES67 stream for AES67 and RAVENNA gear, and Dante gear with AES67 turned on. It is tested on a
RAVENNA network; other AES67 gear is expected to work.

## Turning it on
In **Settings > Speakers > Network output**, set **Network speakers play through** to **AES67**. **AES67** then shows in the speakers,
and AirPlay is off: both use the PTP ports, so one of them runs at a time. Switching back returns to the speaker from before.

## The stream
- Left and right, 24-bit, multicast.
- Announced (SAP) as "Homewave on" and the server's name. Subscribe to it on your receiver or in your network manager.
- Its address and network card show when you hover over the clock status in **Settings > Speakers**.

## Rate
- **Auto** follows the first stream on the network that changes its rate, at once. It learns that from RAVENNA gear directly, and from
  other gear over SAP.
- Or pick a fixed rate, 44.1 to 192 kHz.
- At 176.4 and 192 kHz, songs above 48 kHz are converted to 44.1 or 48 kHz first (a PipeWire limit).

## Clock
Homewave follows your network's PTP master (domain 0) and never becomes the master. **Settings > Speakers** shows how close it is.

The packages for Ubuntu 26.04 and Debian 13 also follow masters that announce the lowest rank (class 255), as some RAVENNA gear does.
The `_all` package uses the system's ptp4l, which ignores those.

## Settings
In `~/Homewave/config.json`:
- `"aes67_iface": "<card>"`: the network card to use. By default, the one multicast goes out of.
- `"aes67_name": "<name>"`: the stream's name.

To check on it:

```bash
systemctl --user status homewave-aes67
systemctl status homewave-ptp
```
