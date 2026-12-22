# Terminal Player

The `homewave` command shows the radio in a terminal, for example over SSH, with the same pages as the web
player: Home, Stations, Search and Settings, what plays at the bottom, and the player on a page of its own. It works with the keyboard, and with the mouse in terminals that support it.

```bash
homewave
```

## Keys
Every key is also listed at the bottom of the screen.

| key | does |
|---|---|
| Space or P | play or pause |
| ← / → | previous / next song (hold to rewind or fast forward) |
| ↑ / ↓ or + / - | volume up / down |
| , / . | rating down / up, in half stars |
| S | shuffle |
| R | repeat |
| F | favourite (5 stars, again to put the old rating back) |
| B | similar albums |
| M | similar songs |
| G | Guest DJ: the next one, then Off |
| W | open or close the player |
| V | speaker: volume, speakers, night mode and radio on or off |
| Q | queue |
| L | lyrics |
| D | details |
| N | night mode |
| O | radio on or off |
| C | next speaker |
| H | Home |
| / | search |
| T | Stations |
| I | Settings |
| a number | play that station |
| mouse wheel, Page Up / Page Down | scroll |
| X | exit |

Text pasted into the screen by accident is ignored, so a command meant for the shell can't press these keys. The search
box takes pasted text.

The internet radio stations and podcasts you follow are on the Search page and at the bottom of the Stations page.

Settings has the same sections as the web player, in the same order. It installs [voice control](Voice-Control), connects
[another Plex server](Another-Plex-Server) and adds local folders. It also switches **Crossfade between songs**, **Count as played** and **Forget
resume spots** on or off. Their numbers are set on the web player.

The station groups use the names given on the web player, and the colours follow the web player's dark look:
blue for what is on, grey for the rest.

When the radio is off, the terminal player starts the scheduled (or last) station after 10 seconds.
