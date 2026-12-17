# Installation

## What you need
- A Plex server on Ubuntu or Debian, with at least one music library.
- For Bluetooth speakers: a Bluetooth adapter on the server.
- For AirPlay 2 speakers: the package for Ubuntu 26.04 or Debian 13.

## 1. Install the package
Download the package for your server from the
[latest release](https://github.com/patrickdsp/Homewave/releases/latest):

| your server | package |
|---|---|
| Ubuntu 26.04, PC (amd64) | `homewave_<version>+ubuntu26.04_amd64.deb` |
| Ubuntu 26.04, ARM such as a Raspberry Pi 4 or 5 (arm64) | `homewave_<version>+ubuntu26.04_arm64.deb` |
| Debian 13, PC (amd64) | `homewave_<version>+debian13_amd64.deb` |
| Debian 13, ARM (arm64) | `homewave_<version>+debian13_arm64.deb` |
| any other Debian or Ubuntu (no AirPlay 2) | `homewave_<version>_all.deb` |

To see which one fits your server:

```bash
. /etc/os-release; echo "$ID $VERSION_ID $(dpkg --print-architecture)"
```

Install it from the folder you downloaded it to, with the file name you downloaded:

```bash
sudo apt install ./homewave_<version>+ubuntu26.04_amd64.deb
```

APT installs everything the radio needs, including mpv, PipeWire and BlueZ.

## 2. Run setup
Run setup as the Linux user who should run the radio. Do not use `sudo`.

```bash
homewave-setup
```

Setup asks about:
- **Plex:** your server address and sign-in. If the Plex token can't be read from the server on this machine,
  setup shows a QR code and a link. Scan the code with your phone or open the link, sign in to Plex and approve
  access.
- **Libraries:** which Plex music libraries to use. Each station can pick its own later.
- **Stations:** created from the genres and styles in your libraries.
- **Bluetooth speakers:** optional. You can add them later in the player.
- **Web page:** the web player's network and port (7682 by default).
- **Real-time priority** for the sound, so busy programs such as Plex can't break it up. It needs your password
  and takes effect after the next restart of the server.

Press Enter to accept the suggested answer in brackets. At the end, setup starts the radio and shows the web
player's address.

To run one part of setup again: `homewave-setup libraries`, `stations`, `speakers`, `network` or `ports`.

## 3. Open the ports
Incoming ports on the server:

| port | used for |
|---|---|
| 7682/tcp | the web player (can be changed in setup) |
| 5353/udp | finding AirPlay speakers, AES67 (RAVENNA) streams and Home Assistant (mDNS) |
| 6001-6002/udp | AirPlay control and timing, sent back by the speaker |
| 319-320/udp | AirPlay 2 or AES67 clock (PTP) |
| 6011-6012/udp | AirPlay 2 control and timing, for speakers that use NTP timing (a Mac) |
| 9875/udp | AES67: other streams' announcements (SAP), for the Auto rate |

The AES67 stream itself only goes out (multicast, UDP 5004), so it needs no open port.

Bluetooth needs no network ports. If UFW is enabled, setup offers to open them for your local network;
`homewave-setup ports` does it again at any time, and **System details > Maintenance > Check ports** shows which are
open. By hand, with
`<local-network>` replaced by your own:

```bash
sudo ufw allow from <local-network> to any port 7682 proto tcp
sudo ufw allow from <local-network> to any port 5353,6001:6002,319,320,9875,6011,6012 proto udp
```

## Updating
Download the newer package of the same kind and install it the same way:

```bash
sudo apt install ./homewave_<new-version>+ubuntu26.04_amd64.deb
```

Your settings are kept. The update restarts the web player and the radio, which carries on where it was.

Coming from Plex Radio Player (the old name)? Install Homewave the same way. Your settings move from
`~/Plex-Radio` to `~/Homewave`. If you weren't logged in to the server at the time, run `homewave-setup` once
afterwards.

## Uninstalling
```bash
homewave-uninstall
```

This turns off the radio for your user, asks whether to delete your settings in `~/Homewave`, and offers to
remove the program. To remove only the program and keep your settings:

```bash
sudo apt remove homewave
```
