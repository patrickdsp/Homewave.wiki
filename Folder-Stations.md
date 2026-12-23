# Local Folders

Homewave can play music on the server that is not in Plex: DJ sets, old recordings, a friend's collection.

## Add your local folders
Press **Folders** next to **Local Folders** in **Settings > Audio Sources**, then **Add a folder**. Pick a drive or mount, then the
folder. In a terminal, `homewave-setup folders` takes any path.

The user that runs Homewave needs read access. Anyone who can open the web page can add or remove a folder, and sees the names of
the folders on the drives. Removing one leaves the music itself alone.

## Look through them
They are under **Folders** in the menu at the side, and on the Search page of a phone. Open them level by level, search in them, or
play one with **Play folder** or **Shuffle**. Once Homewave has read the songs, in the background, search and
[voice control](Voice-Control) find them too.

## Play them in a station
Turn on **Local Folders** under **Music** in the station editor, and tick folders under **Choose folders**. Their subfolders play
too, and files you add later play the next time the station starts.

- **With Plex on as well**, both are mixed, and a song that is in both plays once. Genres, years, ratings and libraries go for the
  songs from Plex. In order plays these first. Such a station cannot be a Plex smart playlist.
- **In order** goes by folder and file name, 2 before 10. Everything else works as for other stations.

## What plays and what shows
- **Files:** mp3, flac, m4a, aac, ogg, opus, wav, alac, aiff and wma. Links and hidden files are left out.
- **Titles, artists and covers** come from the files. Without tags, Homewave uses the file name, such as
  `03 - Artist - Song.mp3`, and a picture called cover, folder, front or album in the same folder.
- **Loudness:** by the ReplayGain tag, or else measured, so songs play as loud as the rest.
- **Ratings, play counts and similar music** only work for songs Plex also has.
