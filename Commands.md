# Commands

Run these as the user who runs the radio, without `sudo`.

| command | does |
|---|---|
| `homewave` | shows the radio in the terminal. See [Terminal Player](Terminal-Player) |
| `homewave-setup` | runs setup again |
| `homewave-setup libraries` | the Plex music libraries to use |
| `homewave-setup speakers` | Bluetooth speakers |
| `homewave-setup network` | the web player's network and port |
| `homewave-setup password` | the web player's [password](Web-Player#password) |
| `homewave-setup ports` | opens the [ports](Installation#3-open-the-ports) in the firewall (ufw) for the networks you pick |
| `homewave-setup folders` | [local folders](Folder-Stations) |
| `homewave-setup schedule` | the [schedule](Schedule-and-Night-Mode) |
| `homewave-setup night` | [night mode](Schedule-and-Night-Mode#night-mode) |
| `homewave-setup voice` | installs or removes [voice control](Voice-Control) |
| `homewave-setup servers` | connects or disconnects [another Plex server](Another-Plex-Server) |
| `homewave-setup signin` | signs in to Plex again |
| `homewave-recache` | reads Plex again and rebuilds every station |
| `homewave-stations` | lists the stations |
| `homewave-report` | a report for asking for help, without passwords and pairing keys |
| `homewave-report 60` | the same, for the last 60 minutes |
| `homewave-uninstall` | turns off the radio and uninstalls it |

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
