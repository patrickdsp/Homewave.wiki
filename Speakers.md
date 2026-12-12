# Speakers

Homewave plays to one speaker at a time, and only to the speakers you add. Manage them in
**System details > Speakers**.

## The speaker list
Each speaker you added has:
- **Arrows:** move it up or down. The speaker buttons in the player follow this order.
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
AirPlay 2 comes with the packages for Ubuntu 26.04 and Debian 13. AirPlay speakers on your network show by
themselves, listed as "AirPlay 2".

### Adding one
1. Tap **Add** next to it. The radio sends a few seconds of a tone too quiet to hear, to test it.
2. If it asks to be paired, a field for its password or PIN appears. Enter it, tap **Pair**, and accept on the
   speaker if it asks. This is needed once per speaker, and only for speakers that ask.

To see or change a saved password or PIN later, tap **Password** next to the speaker.

### A Mac as a speaker
In System Settings > General > AirDrop & Handoff:
1. Turn on **AirPlay Receiver**.
2. Set **Allow AirPlay for** to "Anyone on the same network" or "Everyone".
3. Turn on **Require password**, and enter that password in Homewave.

### Speakers on another network
AirPlay speakers on another network (VLAN) need mDNS forwarded by your router, and the
[ports](Installation#3-open-the-ports) open.

## Playing in a browser
The browser button at the bottom of the player plays the radio in the browser you are using, as the speaker.
Tap it again, or a speaker button, to send the sound back.
