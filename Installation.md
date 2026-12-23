# Installation

## What you need
- A Plex server on Ubuntu or Debian, with a music library.
- For Bluetooth speakers: a Bluetooth adapter on the server.
- For AirPlay 2 speakers: Ubuntu 26.04 or Debian 13.

## 1. Install
On your Plex server, as the user who should run the radio, not with `sudo`:

```bash
curl -fsSL https://patrickdsp.github.io/Homewave/install.sh | bash
```

It downloads the package for your system from the [releases](https://github.com/patrickdsp/Homewave/releases), checks it, installs
it with all it needs, and starts the setup. You can read
[the script](https://github.com/patrickdsp/Homewave/blob/main/docs/install.sh) first.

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

To see which one fits:

```bash
. /etc/os-release; echo "$ID $VERSION_ID $(dpkg --print-architecture)"
```

Install it, with the file name you downloaded:

```bash
sudo apt install ./homewave_<version>+ubuntu26.04_amd64.deb
```

Then run the setup, without `sudo`:

```bash
homewave-setup
```

## 2. Setup
Enter accepts the answer in brackets. Setup asks for what the web player needs:
- **Plex:** the server's address and your sign-in. If it can't read the sign-in from this server, it shows a QR code and a link to
  approve access.
- **Libraries:** the Plex music libraries to use. Change them later in **Settings > Audio Sources**.
- **Web page:** which of the server's networks can open it, and its port (7682).
- **Ports:** with UFW on, setup [opens them](#3-open-the-ports).
- **Your password,** once: so that Homewave starts with the server, puts the sound before other programs, and can use the audio
  outputs, AES67 and the signal of Bluetooth speakers. If that needs a restart, setup says so at the end.

The rest is **set up now or skip**, and can be done later in the web player:
- **Bluetooth speakers**, when the server has an adapter
- a **[password](Web-Player#password)** for the web player
- **[voice control](Voice-Control)**

At the end, setup checks that the web player answers and shows its address. Then
[make your stations](Stations-and-Playlists#making-or-editing-a-station).

To run one part again: `homewave-setup libraries`, `speakers`, `network`, `password` or `ports`.

## 3. Open the ports
Incoming ports on the server:

| port | used for |
|---|---|
| 7682/tcp | the web player (can be changed in setup) |
| 5353/udp | finding AirPlay speakers, AES67 streams and Home Assistant (mDNS) |
| 6001-6002/udp | AirPlay control and timing |
| 319-320/udp | AirPlay 2 or AES67 clock (PTP) |
| 6011-6012/udp | AirPlay 2 control and timing, for a Mac and others with NTP timing |
| 9875/udp | AES67: other streams' announcements (SAP), for the Auto rate |
| 7683/tcp | Google Cast speakers fetching the music, once you added one |

Bluetooth needs none, and the AES67 stream only goes out (multicast, UDP 5004). Homewave uses IPv4 only. If ports 6001 and 6002
are in use, PipeWire takes the next ones.

With UFW on, setup asks which networks to let in and opens the ports for them. Enter takes your local network; add others, such as
a VPN, with a comma. It only adds missing rules. `homewave-setup ports` does it again, and
**Settings > Connections > Check ports** shows which ports are open.

By hand, with your own network in place of `<local-network>`:

```bash
sudo ufw allow from <local-network> to any port 7682 proto tcp
sudo ufw allow from <local-network> to any port 5353,6001:6002,319,320,9875,6011,6012 proto udp
```

Everyone on these networks can open the web player, unless you set a [password](Web-Player#password). A
[PIN](Web-Player#pin-lock) can lock the settings. Do not open it to the internet, with or without a password.

### Other names
Over `http`, the player answers to addresses, to names on a home network (`plex`, `plex.local`, `plex.lan`) and to the name your
network's name server has for the server. Under any other name, the page opens over `https`. This keeps websites from reaching your
player by pointing their own name at your server.

**Homewave does not know this address** shows behind a reverse proxy that talks `http` to Homewave. Add the proxy's name to `web`
in `~/Homewave/config.json`: `"names": ["radio.example.com"]`.

## Updating
Run the same line again, or install the newer package [by hand](#by-hand). Your settings are kept, and the radio carries on where
it was.

Coming from Plex Radio Player (the old name)? Install Homewave the same way. Your settings move from `~/Plex-Radio` to
`~/Homewave`. If you weren't logged in at the time, run `homewave-setup` once.

## Uninstalling
```bash
homewave-uninstall
```

This turns off the radio, asks whether to delete your settings, and offers to remove the program. To remove only the program:

```bash
sudo apt remove homewave
```
