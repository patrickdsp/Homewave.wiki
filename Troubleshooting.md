# Troubleshooting

When asking for help, include the output of `homewave-report`. Passwords and pairing keys are left out.

## A Bluetooth speaker won't connect
The player says why, for example "is not paired with the server" or "refused the connection". What the server knows about the
speaker (its address is in the speaker list):

```bash
bluetoothctl info <speaker-address> | grep -E "Paired|Bonded|Trusted|Blocked|Connected"
```

- **`Paired: no`, or `Bonded: no`:** put the speaker in pairing mode and tap **Pair** next to it in **Settings > Speakers**.
- **`Blocked: yes`:** run `bluetoothctl unblock <speaker-address>`, then tap the speaker's button.
- **Paired, but it refuses:** another phone or computer is probably connected to it. Turn off Bluetooth there, switch the speaker
  off and on, and tap its button again.

## A Bluetooth speaker won't pair
- Keep it in pairing mode for the whole pairing, close to the server. Some speakers leave pairing mode after a short time, or when
  another device connects.
- If it still won't, remove it with **×**, then scan and add it again.

## An AirPlay speaker doesn't show or won't play
- It must be on the same network, or your router must forward mDNS (VLANs).
- The [ports](Installation#3-open-the-ports) must be open on the server.
- If it asks for a password or PIN, enter it and tap **Pair**. On a Mac, it's the AirPlay Receiver password.
- A Mac that worked before: a macOS update can set **Allow AirPlay for** back to "Current User". Set it to "Anyone on the same
  network" in System Settings > General > AirDrop & Handoff.

## AES67 doesn't play
- **"No PTP master found"** in **Settings > Speakers**: the network has no PTP master on domain 0, or the
  [ports](Installation#3-open-the-ports) 319 and 320 are closed.
- The stream doesn't show on the receiver: look at **Settings > Connections > Check ports**. The receiver must be on the same
  network as the card shown next to the rate.
- Gear on another network (VLAN) needs multicast and PTP routed to it.

## No sound in the browser
If the player says "The browser blocked the sound", tap **This browser** again, under the speaker button. Browsers only start sound
after a tap.

## The https page shows a warning
The certificate is Homewave's own, so browsers don't know it. Choose to visit the site anyway.

## Lock screen controls do nothing
- They work while the phone itself plays the radio: pick **This browser** under the speaker button.
- Close the Homewave page and open it again.
- Use version 2.5 or newer.

The log shows each press on the lock screen, such as `press nexttrack`:

```bash
journalctl --user -u homewave-gui --since "-10min" --no-pager | grep "lock screen"
```

## The radio doesn't start
If the speaker isn't connected, the radio waits, paused, until it is. Otherwise, look at the services:

```bash
systemctl --user status homewave homewave-gui
```

And restart them:

```bash
systemctl --user restart homewave homewave-gui
```
