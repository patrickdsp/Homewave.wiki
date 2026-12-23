# Homewave

Homewave turns your Plex server into a radio for the whole house. Turn on a speaker and the music starts. This wiki is the
manual; for a quick overview, see the [README](https://github.com/patrickdsp/Homewave#readme).

## Getting started
1. [Installation](Installation): one line installs it and starts the setup.
2. [Speakers](Speakers): add yours.
3. [Web Player](Web-Player): make a station and tap it.

## The manual
- [Installation](Installation): install, set up, update and uninstall
- [Web Player](Web-Player): every button and section
- [Stations and Playlists](Stations-and-Playlists): making stations, and Plex playlists
- [Voice Control](Voice-Control): also with the button on a Bluetooth speaker
- [Podcasts](Podcasts): on their own, or between your songs
- [Local Folders](Folder-Stations): music on the server that is not in Plex
- [Another Plex Server](Another-Plex-Server): your own somewhere else, or one shared with you
- [Internet radio](Internet-Radio): live stations from all over the world
- [Speakers](Speakers): Bluetooth, AirPlay 2, Google Cast and line out
- [AES67](AES67): a stream for AES67 and RAVENNA gear
- [Phones and the Lock Screen](Phones-and-the-Lock-Screen): listening on a phone
- [Schedule and Night Mode](Schedule-and-Night-Mode): stations at set times, less bass at night
- [Terminal Player](Terminal-Player): the `homewave` command
- [Home Assistant](Home-Assistant): also for Apple Home
- [Commands](Commands): every command
- [Files and Settings](Files-and-Settings): where everything is kept
- [Troubleshooting](Troubleshooting): when something does not work

## Plex Pass
Homewave works with a free Plex account. Plex Pass adds Plex's sonic analysis, which a few features use.

| without Plex Pass | with Plex Pass, also |
|---|---|
| stations from genres, styles, moods, years and ratings | Similar songs and Similar albums |
| your Plex playlists, the schedule and night mode | Sonic Adventure |
| every speaker, crossfade and the line out rates | Guest DJs Stretch, Freeze and Gemini |
| search, browse, star ratings and the mix builder | sound-based picks for **With similar artists** |
| Guest DJs Contempo, Groupie and Twofer | |

Without Plex Pass, **With similar artists** uses Plex's list of similar artists, and lyrics come only from files (`.lrc`) next to
your songs.

## Good to know
- It plays to one speaker at a time, or to one group of AirPlay 2 speakers in sync.
- The stream to a browser is lossless.
- Homewave talks to your Plex server and your speakers. It contacts plex.tv to sign in, for your account's name and to find
  [another Plex server](Another-Plex-Server).
- [Voice control](Voice-Control) works on your server. Only installing it downloads its parts, from pypi.org and huggingface.co.
- [Podcasts](Podcasts): Apple's podcast directory gets the words you search for. Feeds, pictures and episodes come from their own
  servers.
- [Internet radio](Internet-Radio): radio-browser.info gets the words you search for. It, the stations you play and the servers of
  their logos see your server's internet address.
