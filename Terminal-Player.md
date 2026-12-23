# Terminal Player

The `homewave` command shows the same pages as the web player in a terminal, for example over SSH. It works with the keyboard, and
with the mouse in terminals that support it.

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

Pasted text is ignored, except in the search box, so a command meant for the shell can't press these keys.

Settings has the same sections as the web player. Numbers, new stations and Plex playlists are set on the web player.

When the radio is off, the terminal player starts the scheduled (or last) station after 10 seconds.
