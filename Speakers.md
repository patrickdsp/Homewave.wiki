# Speakers

Homewave plays to one speaker at a time, or to one group of AirPlay 2 speakers in sync, and only to the speakers you add in
**Settings > Speakers**. For AES67, see [AES67](AES67).

## The speaker list
- **Handle (⠿):** drag it to change the order, or into a group.
- **Dot:** lit when connected.
- **Name:** tap it to rename the speaker.
- **Pair:** for a Bluetooth speaker that is not paired with the server. Put it in pairing mode and tap it.
- **Disconnect:** frees the speaker for other devices. If it is in use, the radio stops. Tap its button in the player to connect it
  again.
- **×:** removes the speaker, with its pairing.

## Bluetooth speakers
1. Put the speaker in pairing mode, and tap **Scan for speakers**.
2. Under **Found nearby (not paired)**, type a short name if you like, and tap **Pair and add**. Keep the speaker in pairing mode
   until it's added.

Devices already paired with the server show under **Paired with the server, not in the radio**, with **Add**.

- The radio starts when a speaker turns on, pauses when it turns off, and carries on with the same song when it's back.
- If the radio is off and the speaker drops out for up to 3 minutes, the radio stays off.
- Speakers stay connected after you switch away, so switching back is instant.
- Each speaker uses its best codec, and a lighter one while the signal is weak. `homewave-report` shows the signal strength.

## AirPlay 2 speakers
AirPlay 2 comes with the packages for Ubuntu 26.04 and Debian 13. It is tested with a Mac; other AirPlay 2 speakers are expected to
work. The speakers on your network show by themselves.

1. Tap **Add**. The radio tests the speaker with a few seconds of a tone too quiet to hear.
2. If it wants to be paired, enter its password or PIN, tap **Pair**, and accept on the speaker if it asks. This is needed once.

**Password** next to a speaker changes a saved password or PIN. To clear it, remove the speaker and add it again.

### A Mac as a speaker
In System Settings > General > AirDrop & Handoff:
1. Turn on **AirPlay Receiver**.
2. Set **Allow AirPlay for** to "Anyone on the same network" or "Everyone".
3. Turn on **Require password**, and enter that password in Homewave.

A macOS update can set **Allow AirPlay for** back to "Current User". Pairing then fails until you change it back.

### Speakers on another network
They need mDNS forwarded by your router (VLAN), and the [ports](Installation#3-open-the-ports) open.

## Groups
AirPlay 2 speakers in a group play in sync, as one speaker with one button. Tap **+ New group**, name it, and drag speakers onto it
by their handles. Drag one out to take it out; **×** removes the group. Bluetooth speakers can't be grouped.

## Google Cast speakers
New in 2.6, and only tested with a simulated speaker. If something does not work on yours, please
[say so](https://github.com/patrickdsp/Homewave/issues).

Chromecast, Nest and other speakers with Google Cast built in show by themselves. Tap **Add**. With a firewall on, open port 7683:
`homewave-setup ports` does that once a Cast speaker is added.

- Songs are sent lossless, as 24-bit FLAC at 44.1 kHz.
- The volume is the same in Homewave and on the speaker.
- Pausing is immediate. Other changes are heard a few seconds later.
- When something else is cast to the speaker, or you stop it there, the radio pauses.
- It can't be in a group of AirPlay 2 speakers. A group made in the Google Home app shows as one speaker.

## Line out
The server's own outputs (line out, headphones, HDMI with a screen connected, a USB interface) show under **Audio outputs on this
server**. Tap **Add**.

The menu in its row sets the sample rate. **Auto** plays each song at its own. Pick one if your amplifier or DAC clicks or mutes
when the rate changes; songs are then converted to it. The menu lists the rates the output supports, read the first time it is idle.

## Playing in a browser
**This browser**, under the speaker button, plays the radio in the browser you are using. Pick a speaker there to send it back.
