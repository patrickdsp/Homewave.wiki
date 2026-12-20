# AES67

Homewave can send one 2-channel AES67 stream for AES67 and RAVENNA gear, and Dante gear with AES67 turned on.
It is tested on a RAVENNA network; other AES67 gear is expected to work.

## Turning it on
In **Settings > Speakers > Network output**, set **Network speakers play through** to **AES67**. AirPlay is
switched off completely, and **AES67** is added to the speakers. AirPlay 2 and AES67 both use the PTP ports, so one runs at a time. Switching back to
AirPlay unloads AES67 the same way, and the radio goes back to the speaker it played on before.

## The stream
- 2 channels, Left and Right, 24-bit, multicast.
- Announced on the network (SAP) as "Homewave on" and the server's name. Subscribe to it on your receiver or in
  your network manager.
- Hover over the clock status next to the rate in **Settings > Speakers** to see the stream's address and the
  network card it goes out of.

## Rate
- **Auto** follows the rest of the network. RAVENNA gear announces a rate change on the connection Homewave keeps
  open to it, and other gear announces its streams over SAP; Homewave follows the first stream that changes, at
  once, so it never holds the network back.
- A fixed rate, 44.1 to 192 kHz, can be picked instead.
- At 176.4 and 192 kHz, songs above 48 kHz are converted down to 48 kHz first (a PipeWire limit). Other songs
  play as they are.

## Clock
Homewave follows your network's PTP master (domain 0) and never becomes the master. **Settings > Speakers**
shows "Following the PTP master" with how close it is.

The packages for Ubuntu 26.04 and Debian 13 include a ptp4l that also follows masters that announce the lowest
rank (class 255), as some RAVENNA gear does. The `_all` package uses the system's ptp4l, which ignores those
masters.

## Settings
In `~/Homewave/config.json`:
- `"aes67_iface": "<card>"`: the network card to use. By default, the one multicast goes out of.
- `"aes67_name": "<name>"`: the stream's name.

To check on it:

```bash
systemctl --user status homewave-aes67
systemctl status homewave-ptp
```
