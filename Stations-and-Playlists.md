# Stations and Playlists

The stations are yours: Homewave makes and changes none by itself. Tap one to play it. The [internet radio stations](Internet-Radio)
and [podcasts](Podcasts) you follow are at the bottom of the page.

## Making or editing a station
Tap **+ New station**, or **Edit station** in a station's **⋯** menu:
- **Name**
- **Music:** Plex, [Local Folders](Folder-Stations), or both.
- **Genres, styles, moods, artists and albums:** what it plays, and what it leaves out. Choose **Include** or **Exclude**, search,
  and tap a name to add it. In the list, tap a name to switch it between **+** and **−**, or its × to take it out. A mood counts
  when the track, its album or its artist has it. An artist brings their songs on compilations along.
- **Years** and **Rating:** rules like those of Plex's smart playlists. **Year is between 1970 and 1979** is the seventies,
  **Track rating is 5 stars** your favourites. Tap the same star again for half a star less. A station matches all its rules, so
  two make a range. Unrated tracks match no rating rule.
- **Libraries:** All, or the ones you pick.
- **Play:** **Shuffle**, or **In order**: album by album, track by track.
- **Resume:** carries on where you left off in every album you started.
- **Plex:** **Add to Plex playlists** makes a smart playlist in Plex from the station, kept in step when you save. Tap again to
  remove it.
- **Podcasts** and **Internet radio:** ones you follow, to play between the songs. See [Podcasts](Podcasts) and
  [Internet radio](Internet-Radio).
- **Picture:** see [Pictures](#pictures).
- **Group:** where the station is shown.
- **Duplicate** makes a copy under a new name.

A station with every library and nothing picked plays all your music. New music in Plex that fits a station is in it after the next
rebuild, every day at 05:00.

Stations that a Homewave before 2.6 made stay as they are, and can be changed like any other.

## Groups
The groups **Playlists** and **Stations** are there to start with. **+ New group** adds one, for each person at home for example.
Click a name to rename or remove it. The stations of a removed group move to **Stations**, which always stays.

Stations in different groups can have the same name. In the schedule and in Home Assistant, the group is added to it.

## Plex playlists
In **Settings > Audio Sources > Plex playlists as stations**, switch on **Station** next to a playlist.

## Saving what plays as a station
Open **Queue** and tap **Save as station**, for a mix, a Sonic Adventure, an album, an artist or a genre. Homewave makes a Plex
playlist of these songs, marked **(Hw)**, and a station that plays it. Albums and made lists keep their order, the rest is shuffled.
Deleting the station deletes that playlist too.

## Order and resume
**In order** with **Resume** suits audiobooks and DJ sets. Saved spots are forgotten when an album ends, or after the days set in
**Settings > Playback** (60).

## Pictures
Each station has a collage of four covers from its own music. After an update it takes a few minutes to make them all. In the
station editor, under **Picture**:
- **Choose** picks a picture of your own. Its middle is used, as a square.
- **New collage** makes another one, and **Use a collage** goes back to one.

Internet radio stations show their logo. Your own pictures are in `~/Homewave/art`, not in a [settings backup](Files-and-Settings).

## Station entries
Stations are kept in `~/Homewave/stations.json`. Each station is a list of entries:

| entry | meaning |
|---|---|
| `Rock` | include a genre |
| `style:Name` | include a style |
| `-Name` | exclude a genre |
| `-style:Name` | exclude a style |
| `mood:Name` | include a mood (of the track, its album or its artist) |
| `-mood:Name` | exclude a mood |
| `artist:Name` | include an artist, with their songs on albums of others, such as compilations |
| `album:Title~Artist` | include an album |
| `-artist:Name`, `-album:Title~Artist` | exclude an artist or an album |
| `years:1970-1979` | year is between 1970 and 1979 |
| `year:=1975`, `year:!=1975`, `year:>1975`, `year:<1975` | year is, is not, is greater than, is less than |
| `rating:=4`, `rating:!=4`, `rating:>2`, `rating:<5` | rating is, is not, is greater than, is less than, in stars |
| `playlist:<Plex playlist id>` | use a Plex playlist |
| `source:podcasts~<podcast id>` | play this podcast's episodes between the songs |
| `source:radio~<station id>` | play this internet radio station between the songs, until **Next** |
| `folder:<folder id>` | play this folder and its subfolders; made in the station editor |
| `live:<station id>` | play this internet radio station; made with **Follow** on the Search page |
