# Home Assistant

With the [Homewave integration](https://github.com/patrickdsp/homewave-ha), Homewave is one device in Home Assistant:
- **Media player:** song, artist, album and cover, play/pause, next/previous, seek, volume, shuffle, repeat, radio on/off, and your
  stations as its sources.
- **Speaker:** the speaker or AirPlay 2 group it plays on.
- **Night mode:** a switch.
- **Buttons:** Favourite, Similar albums and Similar songs, while a song from Plex plays.

When something can't be done, such as a speaker that is off, it says why. Use it in dashboards and automations, for example to start
a station in the morning.

## Install
With [HACS](https://hacs.xyz): **HACS > ⋮ > Custom repositories**, add `https://github.com/patrickdsp/homewave-ha` as an
Integration, install **Homewave**, and restart Home Assistant.

Without HACS: copy `custom_components/homewave` from that repository into Home Assistant's `config/custom_components` folder, and
restart Home Assistant.

## Set up
Home Assistant finds Homewave by itself, under **Settings > Devices & services**. Press **Add**.

If it doesn't show, see that **Home Assistant** is **On** in Homewave's **Settings > Connections**. Or choose
**Add integration > Homewave** and enter the address and port shown there. From another network (VLAN), your router has to forward
mDNS.

## Apple Home
Home Assistant's HomeKit Bridge can pass Homewave on to Apple Home, where it shows as a receiver: on/off, play/pause, stations as
inputs, and volume in the Remote. Give it its own bridge in accessory mode, with only the Homewave media player in it.

## Password
With a [password](Web-Player#password) set in Homewave, Home Assistant asks for it when you add Homewave, and by itself when you
change it. This needs version 1.5.0 or newer of the integration.

## PIN lock
With a [PIN](Web-Player#pin-lock) set in Homewave, Home Assistant needs it for what is **Locked** there. Open
**Settings > Devices & services > Homewave**, press the gear and enter the PIN, also after you change it. This needs version 1.3.0 or
newer of the integration.
