# Web Player

Open the address setup showed you, for example `http://<server-address>:7682`, in any browser at home. Phones
work too; see [Phones and the Lock Screen](Phones-and-the-Lock-Screen).

The player is laid out from top to bottom: the song playing, the controls, the speakers and System details,
search and browsing, and the stations. Hover over anything to see what it does.

## The song playing
- **Artwork:** tap it to see it large. Tap again to close. The page's background takes its colours from it.
- **Artist, title and album**, with the album artist when it differs, the record label and the year.
  Compilations are marked.
- **Track details:** tap to show or hide:
  - Genre, styles and moods: tap one to start a radio of it.
  - Track number, comment, and the file's format, sample rate, loudness and library.
  - **Playlist:** tap to see what's coming up and jump to any song. Tap the arrow next to the name to shuffle
    again. Anything that isn't a station already (a mix, an album, an artist, a genre) can be kept with
    **Save as station**.
- **Previous and Next up:** the songs before and after this one. Tap either to go there.
- **Seek bar:** shows the song's waveform. Tap or drag to move through the song.

## Controls
| button | tap | hold |
|---|---|---|
| Shuffle | shuffle on or off (off for stations that play in order) | |
| Scrub back | 10 seconds back | rewind |
| Previous | previous song | rewind |
| Play/Pause | pause or play | |
| Next | next song | fast forward |
| Scrub forward | 10 seconds forward | fast forward |
| Repeat | repeat this song | |

- **Volume:** minus and plus.
- **Stars:** your rating, 0 to 5 with half stars, saved in Plex. The critic rating shows when Plex has one.
- **Heart:** 5 stars in one tap. Tap it again to put back the rating the song had before.
- **Similar albums:** a new radio from albums like this one.
- **Similar songs:** a new radio of up to 300 songs that sound like this one, shuffled.
- **Guest DJ:** picks songs to play between the station's songs, like Plexamp's DJs. Pick one from the list,
  or Off. The songs it adds are marked **DJ** in the playlist.

  | DJ | after a song, adds |
  |---|---|
  | Stretch | about three songs that lead from it to the next song in the playlist (a short Sonic Adventure) |
  | Freeze | two songs that sound close to it, and keeps going from its own picks, holding the mood |
  | Gemini | the song that sounds closest to it |
  | Contempo | a song from the same years (give or take two), by another artist |
  | Groupie | another song by the same artist, and keeps going from its own picks |
  | Twofer | one more song by the same artist |

  Stretch, Freeze and Gemini, the Sonic Adventure and **With similar artists** in the mix builder use Plex's
  sonic analysis, so they need your music to be sonically analysed in Plex.
- **Lyrics:** shows the lyrics. When they have timing, the line being sung is highlighted.
- **Night:** turns [night mode](Schedule-and-Night-Mode) on or off now.

Grey means off, blue means on.

## Where it plays
- **Browser button:** plays the radio in the browser you are using. Tap it again to send it back to the speaker.
- **Speaker buttons:** one per speaker. Tap one to play there. Blue shows where it plays. The order is set by
  dragging in **System details > Speakers**. A group of AirPlay 2 speakers has one button for all of them.
- **Radio:** turns the radio on or off.

## System details
Tap **System details** to show or hide it. At the top it shows the speaker in use (a red broken chain when it is
not connected), the Bluetooth codec and signal, the player's CPU use and the data rate.

- **Schedule:** change stations or switch off at set times. See [Schedule and Night Mode](Schedule-and-Night-Mode).
- **Playback:**
  - **Crossfade between songs:** on or off, and how many seconds (up to 12). Two players take turns, so one
    song flows into the next. Songs of one album stay gapless.
  - **Forget resume spots after:** on or off, and how many days a saved spot in an album is kept (60 by
    default). When off, spots are kept until the album ends.
  - **Night mode bass cut** and **Night mode from:** how much bass is lowered, and the times. See
    [Schedule and Night Mode](Schedule-and-Night-Mode).
- **Speakers:** add, pair, rename, order, group, disconnect and remove speakers, and whether network speakers
  play through AirPlay or AES67. See [Speakers](Speakers) and [AES67](AES67).
- **Connections:**
  - **Playlist stations:** turn a Plex playlist into a station. See [Stations and Playlists](Stations-and-Playlists).
  - **Count as played after:** on or off, and how much of a song plays before it counts in Plex (5% by
    default). Plex's play history and Plexamp's Recently Played don't show these plays.
  - **Home Assistant:** on or off: Homewave announces itself on the network so Home Assistant finds it. See
    [Home Assistant](Home-Assistant).
- **Maintenance:**
  - **Restart radio:** stops and starts the radio, keeping your place.
  - **Restart web page:** restarts the web player.
  - **Update stations:** reads genres and styles from Plex and updates the stations you haven't edited.
  - **Rebuild caches:** reads years, updates stations and rebuilds every station's track list. It also runs by
    itself every day at 05:00.
  - **Check ports:** shows whether the server's firewall lets in every port Homewave uses. **Details** shows the
    list.
  - **Colours:** Default or User. See [Colours](#colours).
- **Light, Dark, Auto:** the look on this device. Auto follows the device's own setting.
- The version at the bottom links to the website.

Off and On save at once; a number saves when you press Enter or leave the box.

## Search and browse
- **Search:** pick **Artist**, **Album** or **Song**, then type at least two letters. Results are grouped by
  library. Tap a result to play it.
- **Mix builder:** tap **+ Mix** next to artists and albums, then **Play mix**: only these, or with similar
  artists. **Clear** starts over.
- **Sonic Adventure:** tap **+ Adventure** next to two songs, a start and an end, then **Play adventure**: a path
  of songs that move from one to the other. Change the start or end and play again.
- **Genres, Styles, Moods:** every one in your libraries. Tap one to play it.
- **Libraries:** one button per library, with its own search. Open a letter, then an artist, then an album to see
  its songs. Tap **Play album** or any song. The play button next to an artist plays everything by them.

Only one of Genres, Styles, Moods and the libraries is open at a time.

## Stations
The three groups are named **Playlists**, **Decades** and **Stations** to start with. Click a group's name to
rename it. The arrow next to the first group's name folds all the stations away (kept on each device).

Tap a station to play it. Tap its pencil to edit it: its name, what it includes, its libraries, order and
resume, and its **Group**. See [Stations and Playlists](Stations-and-Playlists).

## Colours
Every colour on the page can be changed. In **Maintenance**, pick **User** under Colours: Homewave copies its
colour file to `~/Homewave/colours-user.css`. Edit that copy and reload the page. Each colour is explained
inside the file. Updates never change your copy; pick **Default** to go back.
