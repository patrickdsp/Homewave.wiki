# Home Assistant

With the [Homewave integration](https://github.com/patrickdsp/homewave-ha), Homewave shows in Home Assistant as
one device:
- **Media player:** song, artist, album and cover, play/pause, next/previous, seek, volume, shuffle, repeat,
  radio on/off, and your stations as its sources: Plex music, podcasts, internet radio and local folders.
- **Speaker:** the speaker or AirPlay 2 group it plays on.
- **Night mode:** a switch.
- **Buttons:** Favourite, Similar albums and Similar songs. Similar songs needs Homewave 2.0.1 or newer.
  They work while a song from Plex plays.

With Homewave 2.5 and version 1.4.0 of the integration, Home Assistant also shows why something could not be done, such as a
speaker that is off.

Use them in dashboards and automations, for example to start a station on a speaker in the morning.

## Install
With [HACS](https://hacs.xyz): **HACS > ⋮ > Custom repositories**, add `https://github.com/patrickdsp/homewave-ha`
as an Integration, install **Homewave**, and restart Home Assistant.

Without HACS: copy `custom_components/homewave` from that repository into Home Assistant's
`config/custom_components` folder, and restart Home Assistant.

## Set up
Home Assistant finds Homewave on the network by itself: it shows under **Settings > Devices & services**. Press
**Add**.

If it doesn't show, choose **Add integration > Homewave** and enter the address and port from the web player's
**Settings > Connections > Home Assistant** row.

Homewave announces itself only while **Home Assistant** is **On** in **Settings > Connections**. Home
Assistant on another network (VLAN) needs mDNS forwarded by your router, or the address entered by hand.

## Apple Home
Home Assistant's HomeKit Bridge can pass Homewave on to Apple Home, where it shows as a receiver: on/off,
play/pause, stations as inputs, and volume in the Remote. Give it its own bridge in accessory mode, with only the
Homewave media player in it.

## PIN lock
With a [PIN](Web-Player#pin-lock) set in Homewave, Home Assistant needs it too for what is **Locked** there. At first that
is picking a speaker and the Favourite button. You need version 1.3.0 or newer of the integration: open **Settings > Devices &
services > Homewave**, press the gear and enter the PIN.

When you change the PIN in Homewave, enter the new one here as well. With an older version, leave open what you use from
Home Assistant.
