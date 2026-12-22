# Files and Settings

## Your settings
Each user's settings are in `~/Homewave`:

| file | contents |
|---|---|
| `config.json` | Plex, libraries, web player, schedule, night mode, playlists, crossfade, Guest DJ, station groups and their names, line out rates and colours |
| `stations.json` | the stations |
| `station-opts.json` | each station's libraries, order and resume |
| `spots.json` | saved spots in albums, for stations that play in order with Resume on |
| `art/` | the pictures you picked for stations |
| `recent.json` | the last 60 songs, episodes and radio stations played, for the Home page |
| `sources.json` | the podcasts you follow, and your internet radio stations |
| `places.json` | how far each podcast episode was played |
| `lists/` | saved lists with podcasts in them |
| `backups/` | settings backups made in the terminal, and the copy **Undo** uses |
| `secrets/` | sign-ins of other Plex servers, if any. Keep this folder private |
| `voice/` | the parts of [voice control](Voice-Control), its voices and its speech model, when installed |
| `speakers.json` | the speakers, in the order the player shows them |
| `token` | the Plex sign-in. Keep this file private |
| `airplay2.conf` | AirPlay 2 settings, including saved speaker passwords. Keep it private |
| `aes67.conf` | the AES67 stream, written by Homewave while AES67 is on |
| `tls/` | the web player's certificate, for `https` |
| `colours-user.css` | your own colours for the web player, made when you pick **User** colours. See [Web Player](Web-Player#colours) |
| `README.md` | the guide, copied here by setup and updates |

The folder also holds generated track lists, years and playback positions, and a `cache` folder:

| file | contents |
|---|---|
| `library.json` | every song in your music libraries, for song search, rebuilt every six hours |
| `folders.json`, `folder-gain.json` | titles and loudness of the songs in local folders |
| `podcasts/` | the feeds of the podcasts you follow |
| `remote-….json` | the songs of [another Plex server](Another-Plex-Server) |
| `voice/` | spoken answers made before, so they are quick |
| `line-rates.json` | the rates each line out supports |

`config.json` is safe to edit by hand. Everything in `cache` can be removed with **Clear cache** in **Settings > Maintenance**, which
keeps what cannot be made again quickly. Counting plays, crossfade and forgetting
resume spots are set in **Settings > Playback**. Schedule and night mode changes are
picked up by themselves. Other changes need a restart of the web player:

```bash
systemctl --user restart homewave-gui
```

## The program
| location | contents |
|---|---|
| `/opt/homewave/` | the program |
| `/opt/homewave/colours-default.css` | the web player's built-in colours, each one explained. Copied to `colours-user.css` when you pick **User** colours |
| `/usr/lib/systemd/user/homewave-*` | the radio's services |
| `/etc/pipewire/` | audio settings |
| `/etc/wireplumber/` | audio and Bluetooth settings |
| `/etc/linuxptp/homewave-ptp4l.conf` | the AES67 clock (PTP), follower only |
