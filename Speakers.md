# Speakers

Homewave plays to one speaker, or one group of AirPlay 2 speakers in sync, at a time, and only to the speakers you add.
Manage them in **Settings > Speakers**. For AES67, see [AES67](AES67).

## The speaker list
Each speaker you added has:
- **Handle (⠿):** drag it to change the order, or into a group. The speakers in the player follow this order.
- **Dot:** lit when connected.
- **Name:** tap it to rename the speaker.
- **Pair:** shows on a Bluetooth speaker the server has no pairing with. Put the speaker in pairing mode and tap it.
- **Disconnect:** frees the speaker for phones and other devices. If it's the speaker in use, the radio stops.
  Tap the speaker's button in the player to connect it again.
- **×:** remove and forget. The server forgets the speaker completely, its pairing included.

The list follows connections as they change while it's open.

## Bluetooth speakers
### Adding one
1. Put the speaker in pairing mode.
2. Tap **Scan for speakers**. Speakers found nearby show under **Found nearby (not paired)**.
3. Type a short name if you like, and tap **Pair and add**. Keep the speaker in pairing mode until it's added.

Devices already paired with the server show under **Paired with the server, not in the radio**, with **Add**.

### How Bluetooth speakers behave
- When a speaker turns on, the radio starts on it. When it turns off, the radio pauses, and carries on with the
  same song when it's back.
- Speakers stay connected after you switch away, so switching back is instant.
- Each speaker uses its best codec. On a weak signal it moves to a lighter one, and back once the signal is
  strong.
- The signal strength of every Bluetooth speaker shows in `homewave-report`.

## AirPlay 2 speakers
AirPlay 2 comes with the packages for Ubuntu 26.04 and Debian 13. It is tested with a Mac's AirPlay Receiver; other
AirPlay 2 speakers are expected to work. AirPlay speakers on your network show by
themselves, listed as "AirPlay 2".

### Adding one
1. Tap **Add** next to it. The radio sends a few seconds of a tone too quiet to hear, to test it.
2. If it asks to be paired, a field for its password or PIN appears. Enter it, tap **Pair**, and accept on the
   speaker if it asks. This is needed once per speaker, and only for speakers that ask.

To change a saved password or PIN later, tap **Password** next to the speaker. The saved one is not shown. To clear it,
remove the speaker and add it again.

### A Mac as a speaker
In System Settings > General > AirDrop & Handoff:
1. Turn on **AirPlay Receiver**.
2. Set **Allow AirPlay for** to "Anyone on the same network" or "Everyone".
3. Turn on **Require password**, and enter that password in Homewave.

A macOS update can set **Allow AirPlay for** back to "Current User". Pairing then fails until it is changed back.

### Speakers on another network
AirPlay speakers on another network (VLAN) need mDNS forwarded by your router, and the
[ports](Installation#3-open-the-ports) open.

## Groups
AirPlay 2 speakers in a group play in sync, as one speaker.
1. Tap **+ New group** and give it a name.
2. Drag speakers onto the group by their handles. Drag one out to take it out of the group.

A speaker in a group has no button of its own: the group's button plays them all. A group gets a button once it
has a speaker, and an empty group is kept until you remove it with **×**. Bluetooth speakers can't be grouped.

## Google Cast speakers
New in 2.6, and only tested with a simulated speaker so far. If something does not work on yours, please
[say so](https://github.com/patrickdsp/Homewave/issues).

Chromecast, Nest and other speakers with Google Cast built in show by themselves, listed as "Google Cast". Tap **Add** next to
it. If a firewall is on, open port 7683 for it: `homewave-setup ports` does that once a Cast speaker is added.

- Songs are sent lossless, as 24-bit FLAC at 44.1 kHz.
- The volume is the same in Homewave and on the speaker.
- Pausing is immediate. A Cast speaker keeps a few seconds of sound ready, so other changes are heard after that.
- When something else is cast to the speaker, or you stop it there, the radio pauses.
- A Cast speaker can't be in a group of AirPlay 2 speakers. A group made in the Google Home app shows as a speaker of its own.

## Line out
The server's own audio outputs (line out, headphones, HDMI with a screen connected, a USB interface) show under
**Audio outputs on this server**. Tap **Add**. They need no connecting and play each song at its own rate.

The menu in a line out's row sets its sample rate. **Auto** plays each song at its own rate. Pick one rate if
your amplifier or DAC clicks or mutes when the rate changes; songs are then converted to it. The menu lists only
the rates the output supports, read from its hardware the first time it is idle.

## Playing in a browser
**This browser**, under the speaker button, plays the radio in the browser you are using, as the speaker.
Pick a speaker there to send the sound back.
