# Folder stations

- Stations can play folders of music on the server, also when that music is not in Plex: DJ sets, old recordings,
  a friend's collection.
- First add your music folders in **Settings > Audio Sources > Music folders**: pick a drive or mount of the server, then
  the folder. Add as many as you like, on any drive. In a terminal, `homewave-setup folders` does the same and takes any
  path.
- Then choose **Folders** under **Music** when you make or edit a station. **Choose folders** opens a browser where you
  tick one folder or more. What is in their subfolders plays too. Files you add later play the next time the station
  starts.
- Shuffle, In order (by folder and file name, 2 before 10), Resume, crossfade, podcasts between the songs, the schedule
  and Home Assistant work as for other stations.
- Titles, artists and covers come from the files. Without tags the file name is used, such as `03 - Artist - Song.mp3`,
  and a picture called cover, folder, front or album in the same folder.
- Songs play as loud as the rest: by their ReplayGain tag, or else measured from a few pieces of the song.
- What Plex also has keeps its rating, play count and similar music. Without Plex a song has none of these, and those
  buttons are off while it plays.
- Only mp3, flac, m4a, aac, ogg, opus, wav, alac, aiff and wma files in your music folders can play. Links and hidden files
  are left out. Anyone who can open the web page can add or remove a music folder, and sees the names of the folders on
  the drives. Removing one leaves the music itself alone.
- The user that runs Homewave needs read access to the folders.

