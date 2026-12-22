# Local Folders

Homewave can play folders of music on the server, also when that music is not in Plex: DJ sets, old recordings, a
friend's collection.

## Add your local folders
In **Settings > Audio Sources**, press **Folders** next to **Local Folders**, then **Add a folder**. Pick a drive or mount of the server, then the folder. Add as many as you
like, on any drive. In a terminal, `homewave-setup folders` does the same and takes any path.

The user that runs Homewave needs read access to the folders. Anyone who can open the web page can add or remove a music
folder, and sees the names of the folders on the drives. Removing one leaves the music itself alone.

## Look through them
Each folder you added is under **Folders** in the menu at the side, and on the Search page of a phone. Open it level by level,
search in it, or play any folder with **Play folder** or **Shuffle**. Homewave reads the songs Plex does not have in the
background; from then on search and [voice control](Voice-Control) find them too.

## Play them in a station
Turn on **Local Folders** under **Music** when you make or edit a station. **Choose folders** opens a browser where you
tick one folder or more, or the whole folder you added. What is in their subfolders plays too, and files you add later play the next time the station
starts.

- **With Plex on as well**, songs from both are mixed, and a song that is in both plays once. The genres, years, ratings
  and libraries you pick go for the songs from Plex. In order plays the songs from Plex first. A station with folders
  cannot be a Plex smart playlist.
- **In order** goes by folder and file name, 2 before 10. Shuffle, Resume, crossfade, podcasts or internet radio between
  the songs, the schedule and Home Assistant work as for other stations.

## What plays and what shows
- **Files:** mp3, flac, m4a, aac, ogg, opus, wav, alac, aiff and wma. Links and hidden files are left out.
- **Titles, artists and covers** come from the files. Without tags the file name is used, such as
  `03 - Artist - Song.mp3`, and a picture called cover, folder, front or album in the same folder.
- **Loudness:** songs play as loud as the rest, by their ReplayGain tag, or else measured from a few pieces of the song.
- **Ratings, play counts and similar music** work for songs Plex also has. For others, those buttons are off.
