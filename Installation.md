# Installation

## What you need
- A Plex server on Ubuntu or Debian, with at least one music library.
- For Bluetooth speakers: a Bluetooth adapter on the server.
- For AirPlay 2 speakers: the package for Ubuntu 26.04 or Debian 13.

## 1. Install
On your Plex server, as the user who should run the radio, not with `sudo`:

```bash
curl -fsSL https://patrickdsp.github.io/Homewave/install.sh | bash
```

This finds the latest version, downloads the package for your system from the
[releases](https://github.com/patrickdsp/Homewave/releases), checks it, and lets APT install it with everything the radio
needs, including mpv, PipeWire and BlueZ. Then it starts the setup. [The script](https://github.com/patrickdsp/Homewave/blob/main/docs/install.sh)
is short, if you want to read it first.

### By hand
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

Then run the setup as the user who should run the radio. Do not use `sudo`.

```bash
homewave-setup
```

## 2. Setup
Setup does what the web player needs, and asks what it has to know for that:
- **Plex:** your server address and sign-in. If the Plex token can't be read from the server on this machine,
  setup shows a QR code and a link. Scan the code with your phone or open the link, sign in to Plex and approve
  access.
- **Libraries:** which Plex music libraries to use. You can change them later in **Settings > Audio Sources**, and each
  station can pick its own.
- **Web page:** which of the server's networks can open the web player, and its port (7682). When another program has that
  port, setup says so and suggests a free one.
- **Ports:** which ports the player and the speakers need. With UFW on, setup [opens them](#3-open-the-ports).
- **What it needs from the server:** starting with the server, the sound before other programs such as Plex, the server's
  audio outputs, AES67 and the signal of Bluetooth speakers. This takes your password. When a restart is needed for it, setup
  says so at the end.

The rest is **set up now or skip**, and can be done later in the web player:
- **Bluetooth speakers:** only asked when the server has a Bluetooth adapter.
- **[Voice control](Voice-Control)**

Press Enter to accept the suggested answer in brackets. At the end, setup checks that the web player answers and shows its
address. Homewave starts without stations: you [make your own](Stations-and-Playlists#making-or-editing-a-station) there.

To run one part of setup again: `homewave-setup libraries`, `speakers`, `network` or `ports`.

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
| 7683/tcp | Google Cast speakers fetching the music, only once you added one |

The AES67 stream itself only goes out (multicast, UDP 5004), so it needs no open port.

Bluetooth needs no network ports, and Homewave uses IPv4 only, so it needs no IPv6 rules. PipeWire uses ports 6001 and
6002 first, and moves up one port only if one is already in use.

If UFW is enabled, setup shows the networks this server is on, asks which ones to let in, and opens the ports for them.
Press Enter for your local network, or type others, such as a VLAN with speakers or a VPN, separated by commas. It adds
only the rules that are missing; your other rules are never changed or removed. `homewave-setup ports` does it again at
any time, and **Settings > Connections > Check ports** shows which ports those networks can reach.

By hand, with `<local-network>` replaced by your own:

```bash
sudo ufw allow from <local-network> to any port 7682 proto tcp
sudo ufw allow from <local-network> to any port 5353,6001:6002,319,320,9875,6011,6012 proto udp
```

The web player has no login: anyone on the networks you let in can use it, so do not open it to the internet. A [PIN](Web-Player#pin-lock) can lock the settings. Other
websites open in a browser on your network cannot control it.

### Other names
Over plain `http`, the player answers to addresses and to names on a home network (`plex`, `plex.local`, `plex.lan`). If
you reach it by a name of your own, for example through a reverse proxy, add that name to `web` in
`~/Homewave/config.json`: `"names": ["radio.example.com"]`. Over `https` any name works.

An address it doesn't know gets **Homewave does not know this address**. This keeps other websites from reaching your
player by pointing their own name at your server.

## Updating
Run the line that installed it again, or install the newer package of the same kind [by hand](#by-hand).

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
