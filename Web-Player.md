# Web Player

Open the address setup showed you, for example `http://<server-address>:7682`, in any browser at home. Phones
work too; see [Phones and the Lock Screen](Phones-and-the-Lock-Screen).

Home, Search, Stations and Settings each have a page, with the menu at the top. Home has the whole player; on the other
pages a bar under the menu shows what plays. Hover over anything to see what it does.

## The play bar
On Search, Stations and Settings, and on Home once you scroll past the player's buttons.
- **Tap it** to open [Now Playing](#now-playing). On Home it takes you back up to the player.
- **The blue line** shows where the song is. Click or drag it to move through the song.
- A red **Live** shows while a live stream plays, here, on its station and in the list of stations found.
- Previous, play or pause, next, and the speaker with its volume. On a phone: play or pause, and next.

## Home
At the top is the whole player, the same as on [Now Playing](#now-playing), with all its [controls](#controls).

Then:
- **Recent stations:** the last 4 you used, the one playing first. **All stations** opens the Stations page.
- **Continue listening:** stations with Resume on, and podcast episodes you started. The × takes one off the list and
  keeps its place.
- **Recently played:** the last songs. Tap one to play it next.

Swipe the last two rows, or use their arrows with a mouse.

## Now Playing
Tap the play bar to open it. Tap anywhere on its top to close it.
- **Artwork:** tap it to see it large. Tap again to close. The page's background takes its colours from it. A song
  without a cover shows its own sound as a moving wave, flat when paused.
- **Title, artist and album**, with the year, genre, label, your rating and the heart.
- **Waveform:** tap or drag to move through the song.
- **Queue:** the songs coming up. Tap one to jump to it. What isn't a station already (a mix, an album, an artist, a
  genre) can be kept with **Save as station**.
- **Lyrics:** shows the lyrics. When they have timing, the line being sung is highlighted.
- **Details:** styles and moods (tap one to start a radio of it), critic rating, track number, comment, and the file's
  format, sample rate, loudness and library. For internet radio and podcasts, a link to their website when they have one.

A song that can't be played is skipped, and the page says which one and why.

## Controls
| button | tap | hold |
|---|---|---|
| Shuffle | shuffle on or off (off for stations that play in order) | |
| Scrub back (podcasts) | 10 seconds back | rewind |
| Previous | previous song | rewind |
| Play/Pause | pause or play | |
| Next | next song | fast forward |
| Scrub forward (podcasts) | 10 seconds forward | fast forward |
| Repeat | repeat this song | |

- **Volume:** the slider, or minus and plus.
- **Stars:** your rating, 0 to 5 with half stars, saved in Plex. **Details** shows the critic rating when Plex has one.
- **Heart:** 5 stars in one tap. Tap it again to put back the rating the song had before.
- **Similar albums:** a new radio from albums like this one.
- **Similar songs:** a new radio of up to 300 songs that sound like this one, shuffled.
- **Guest DJ:** picks songs to play between the station's songs, like Plexamp's DJs. Pick one from the list,
  or Off. The songs it adds are marked **DJ** in the queue.

  | DJ | after a song, adds |
  |---|---|
  | Stretch | about three songs that lead from it to the next song in the playlist (a short Sonic Adventure) |
  | Freeze | two songs that sound close to it, and keeps going from its own picks, holding the mood |
  | Gemini | the song that sounds closest to it |
  | Contempo | a song from the same years (give or take two), by another artist |
  | Groupie | another song by the same artist, and keeps going from its own picks |
  | Twofer | one more song by the same artist |

  Stretch, Freeze and Gemini, Similar songs, Similar albums and the Sonic Adventure use Plex's sonic analysis,
  which needs Plex Pass. See [Plex Pass](Home#plex-pass).
- **Night:** turns [night mode](Schedule-and-Night-Mode) on or off now.

Grey means off, blue means on.

## Where it plays
- **Browser button:** plays the radio in the browser you are using. Tap it again to send it back to the speaker.
- **Speaker buttons:** one per speaker. Tap one to play there. Blue shows where it plays. The order is set by
  dragging in **Settings > Speakers**. A group of AirPlay 2 speakers has one button for all of them.
- **Radio:** turns the radio on or off.

## Settings
At the top it shows the speaker in use (a red broken chain when it is not connected), the Bluetooth codec and signal, the player's CPU use and the data rate.

- **Audio Sources:** internet radio, local folders, Plex and podcasts, what each can do, and your
  [music folders](Folder-Stations).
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
  - **Settings backup:** **Back up** downloads a file with your stations, groups, schedule, playback, speakers,
    podcasts, internet radio and colours. **Restore** shows what is in a file before it changes anything, and **Undo** takes the last
    restore back. Passwords and the Plex sign-in are never in the file, nor are podcast addresses that hold a personal
    key.
- **Light, Dark, Auto:** the look on this device. Auto follows the device's own setting.
- The version at the bottom links to the website.

Off and On save at once; a number saves when you press Enter or leave the box.

## Search and browse
- **Search:** type at least two letters. **All** finds artists, albums, songs, podcasts and radio stations at once, or
  pick one of them. Results are grouped by library. Tap a result to play it. The × clears the box.
- **Internet radio and Podcasts:** the ones you follow show here while nothing is searched. Press Enter or tap **Find** to
  look for new ones. See [Internet radio](Internet-Radio) and [Podcasts](Podcasts).
- **Mix builder:** tap **+ Mix** next to artists and albums, then **Play mix**: only these, or with similar
  artists. **Clear** starts over.
- **Sonic Adventure:** tap **+ Adventure** next to two songs, a start and an end, then **Play adventure**: a path
  of songs that move from one to the other. Change the start or end and play again.
- **Genres, Styles, Moods:** every one in your libraries. Tap one to play it.
- **Libraries:** one button per library, with its own search. Open a letter, then an artist, then an album to see
  its songs. Tap **Play album** or any song. The play button next to an artist plays everything by them.

Only one of Genres, Styles, Moods and the libraries is open at a time.

## Stations
Stations are sorted into groups. Click a group's name to rename or remove it, and tap its arrow to fold it away (kept on
each device). **+ New group** adds one.

Tap a station to play it. Tap its pencil to edit it: its name, what it includes, its libraries, order and
resume, and its **Group**. See [Stations and Playlists](Stations-and-Playlists).

Below the groups are the internet radio stations and podcasts you follow.

## Colours
Every colour on the page can be changed. In **Maintenance**, pick **User** under Colours: Homewave copies its
colour file to `~/Homewave/colours-user.css`. Edit that copy and reload the page. Each colour is explained
inside the file. Updates never change your copy; pick **Default** to go back.
