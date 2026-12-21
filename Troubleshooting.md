# Troubleshooting

When asking for help, run `homewave-report` and include its output. Passwords and pairing keys are left out.

## A Bluetooth speaker won't connect
Check what the server knows about the speaker (use its address from the speaker list):

```bash
bluetoothctl info <speaker-address> | grep -E "Paired|Bonded|Trusted|Blocked|Connected"
```

- **`Paired: no`, or `Bonded: no`:** the server has no saved pairing. Put the speaker in pairing mode and tap
  **Pair** next to it in **Settings > Speakers**.
- **`Blocked: yes`:** unblock it with `bluetoothctl unblock <speaker-address>`, then tap the speaker's button.
- **Paired, but it refuses the connection:** another phone or computer is probably connected to it. Turn off
  Bluetooth on the other device, switch the speaker off and on, and tap its button again.

When a speaker doesn't connect, the player says why, for example "is not paired with the server" or "refused
the connection".

## A Bluetooth speaker won't pair
- Keep the speaker in pairing mode for the whole pairing, close to the server. Some speakers leave pairing mode
  after a short time, or as soon as another device connects to them.
- If it still won't pair, remove it with **×**, then scan and add it again.

## An AirPlay speaker doesn't show or won't play
- It must be on the same network, or mDNS must be forwarded by your router (VLANs).
- The [ports](Installation#3-open-the-ports) must be open on the server.
- If it asks for a password or PIN, enter it and tap **Pair**. On a Mac, it's the AirPlay Receiver password.
- A Mac that paired before and now fails: a macOS update can set **Allow AirPlay for** back to "Current User".
  Set it to "Anyone on the same network" again in System Settings > General > AirDrop & Handoff.

## AES67 doesn't play
- **Settings > Speakers** shows "No PTP master found": the network has no PTP master on domain 0, or the
  [ports](Installation#3-open-the-ports) 319 and 320 are closed.
- The stream doesn't show on the receiver: check the ports in **Settings > Connections > Check ports**, and
  that the receiver is on
  the same network as the card shown in the tooltip next to the rate.
- Gear on another network (VLAN) needs multicast and PTP routed to it by your network.

## No sound in the browser
If the player says "The browser blocked the sound", tap **This browser** again, under the speaker button. Browsers only start sound
after a tap on the page.

## The https page shows a warning
The certificate is Homewave's own, so browsers say the connection is not private. Choose to visit the site
anyway. The plain `http` address works the same.

## Lock screen controls do nothing
- Update to version 1.3.10 or newer.
- The phone must be listening, with **This browser** picked under the speaker button. The lock screen controls the radio only while the
  phone plays it.
- Close the Homewave page and open it again.
- Only scrubbing does nothing? Download 2.4.0 again if you installed it before 16:17 (CET) on 21 December 2026: it was fixed
  without a new version number.

The radio's log shows what the phone does with the lock screen:

```bash
journalctl --user -u homewave-gui --since "-10min" --no-pager | grep "lock screen"
```

`handlers registered` means the page set up the lock screen controls. Each press shows as `press`, for example
`press nexttrack` or `press seekto 61 s`.

## The radio doesn't start
Check the services:

```bash
systemctl --user status homewave homewave-gui
```

Restart them with `systemctl --user restart homewave homewave-gui`. If the speaker isn't connected, the radio
waits, paused, until it is.
