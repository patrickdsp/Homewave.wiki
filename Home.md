# Homewave

Homewave turns your Plex server into a radio for the whole house. Turn on a Bluetooth or AirPlay speaker and the
music starts: stations built from your own genres, styles and decades, with no app to open. Anyone at home can
change the station from a phone or computer.

This wiki is the manual. For a quick overview, see the [README](https://github.com/patrickdsp/Homewave#readme) and
the [website](https://patrickdsp.github.io/Homewave/).

## Getting started
1. [Installation](Installation): install the package, run setup and open the ports.
2. [Speakers](Speakers): add your Bluetooth and AirPlay speakers.
3. [Web Player](Web-Player): open the player in a browser and pick a station.

## The manual
- [Installation](Installation): install, set up, update and uninstall
- [Web Player](Web-Player): every button and section of the player
- [Stations and Playlists](Stations-and-Playlists): stations, what they mix, decades, Plex playlists, libraries and resume
- [Voice Control](Voice-Control): say what you want to hear, also with the button on a Bluetooth speaker
- [Podcasts](Podcasts): find, follow and play podcasts, and mix them with your music
- [Local Folders](Folder-Stations): music on the server that is not in Plex
- [Another Plex Server](Another-Plex-Server): play from a Plex server somewhere else
- [Internet radio](Internet-Radio): live stations from all over the world
- [Speakers](Speakers): Bluetooth and AirPlay 2 speakers, and the server's line out
- [AES67](AES67): a stream for AES67 and RAVENNA gear
- [Phones and the Lock Screen](Phones-and-the-Lock-Screen): listening on a phone, lock screen controls
- [Schedule and Night Mode](Schedule-and-Night-Mode): stations at set times, bass cut at night
- [Terminal Player](Terminal-Player): the `homewave` command
- [Home Assistant](Home-Assistant): Homewave in Home Assistant and Apple Home
- [Commands](Commands): every command
- [Files and Settings](Files-and-Settings): where everything is kept
- [Troubleshooting](Troubleshooting): when something does not work

## Plex Pass
Homewave works with a free Plex account. Plex Pass adds Plex's sonic analysis, which a few features use.

| without Plex Pass | with Plex Pass, also |
|---|---|
| stations from genres, styles, moods, decades and ratings | Similar songs and Similar albums |
| your Plex playlists, the schedule and night mode | Sonic Adventure |
| every speaker, crossfade and the line out rates | Guest DJs Stretch, Freeze and Gemini |
| search, browse, star ratings and the mix builder | sound-based picks for **With similar artists** |
| Guest DJs Contempo, Groupie and Twofer | |

Without Plex Pass, **With similar artists** in the mix builder uses Plex's list of similar artists instead.
Lyrics from Plex's online service need Plex Pass; lyric files (`.lrc`) next to your songs show without it.

## Good to know
- Homewave plays to one speaker, or one group of AirPlay 2 speakers in sync, at a time.
- The stream to a browser is lossless: never re-encoded to a lossy format.
- Homewave talks to your Plex server and your speakers. It talks to plex.tv to sign in, to show your account's
  name in Settings, and to find [another Plex server](Another-Plex-Server) you connect. [Voice control](Voice-Control) works on your server;
  only installing it downloads its parts, from pypi.org and huggingface.co.
  Outside services are used only for [podcasts](Podcasts) and [internet radio](Internet-Radio): searching for a podcast
  asks Apple's podcast directory, and the feeds, pictures and episodes of those you follow come from their own servers.
  Searching for a radio station asks radio-browser.info, which sees the words and your server's internet address. A
  station, and the server its logo is on, see that address too when you listen or its logo is shown.
