# Commands

Run these as the user who runs the radio, without `sudo`.

| command | does |
|---|---|
| `homewave` | shows the radio in the terminal. See [Terminal Player](Terminal-Player) |
| `homewave-setup` | runs setup again |
| `homewave-setup libraries` | picks the Plex music libraries again |
| `homewave-setup stations` | sets up the stations again |
| `homewave-setup speakers` | sets up Bluetooth speakers |
| `homewave-setup network` | changes the web player's network and port |
| `homewave-setup ports` | shows the networks found, and opens the ports for the ones you pick in the firewall (ufw). Other rules are not changed |
| `homewave-setup folders` | adds or removes [music folders](Folder-Stations) |
| `homewave-setup schedule` | changes the [schedule](Schedule-and-Night-Mode) |
| `homewave-setup night` | changes [night mode](Schedule-and-Night-Mode) |
| `homewave-setup voice` | installs or removes [voice control](Voice-Control) |
| `homewave-setup servers` | connects or disconnects [another Plex server](Another-Plex-Server) |
| `homewave-setup signin` | signs in to Plex again (shows the QR code) |
| `homewave-recache` | rebuilds years, stations and all station track lists |
| `homewave-stations` | lists the stations |
| `homewave-report` | one report of the radio's state and recent logs, to paste when asking for help. Passwords and pairing keys are left out |
| `homewave-report 60` | the same, covering the last 60 minutes |
| `homewave-uninstall` | turns off the radio and runs the uninstall |

## Services
Restart the radio, keeping its place:

```bash
systemctl --user restart homewave
```

Restart the web player:

```bash
systemctl --user restart homewave-gui
```

Check on AirPlay 2:

```bash
systemctl --user status homewave-airplay2 homewave-airplay2-engine
```
