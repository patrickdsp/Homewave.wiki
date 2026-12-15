# Files and Settings

## Your settings
Each user's settings are in `~/Homewave`:

| file | contents |
|---|---|
| `config.json` | Plex, libraries, web player, schedule, night mode and playlists |
| `stations.json` | the stations |
| `station-opts.json` | each station's libraries, order and resume |
| `spots.json` | saved spots in albums, for stations that play in order with Resume on |
| `speakers.json` | the speakers, in the order of the speaker buttons |
| `token` | the Plex sign-in. Keep this file private |
| `airplay2.conf` | AirPlay 2 settings, including saved speaker passwords. Keep it private |
| `aes67.conf` | the AES67 stream, written by Homewave while AES67 is on |
| `tls/` | the web player's certificate, for `https` |
| `README.md` | the guide, copied here by setup and updates |

The folder also holds generated track lists, years and playback positions.

`config.json` is safe to edit by hand. Counting plays and forgetting resume spots are set in **Tools**. Schedule and
night mode changes are picked up by themselves. Other changes need a restart of the web player:

```bash
systemctl --user restart homewave-gui
```

## The program
| location | contents |
|---|---|
| `/opt/homewave/` | the program |
| `/usr/lib/systemd/user/homewave-*` | the radio's services |
| `/etc/pipewire/` | audio settings |
| `/etc/wireplumber/` | audio and Bluetooth settings |
| `/etc/linuxptp/homewave-ptp4l.conf` | the AES67 clock (PTP), follower only |
