# Stations and Playlists

## Stations
Setup builds stations from the genres and styles in your libraries. Tap a station to play it.

### Making or editing a station
Tap **+ New station**, or the pencil on a station:
- **Name:** the station's name.
- **Includes and Excludes:** the genres and styles it plays, and the ones it leaves out. Search under
  **Add a genre or style**, choose **Include** or **Exclude**, and tap one to add it. Tap one in the list to
  take it out.
- **Years:** optional. Limits the station to a year range.
- **Libraries:** All, or only the libraries you pick.
- **Play:** **Shuffle**, or **In order**: album by album, track by track.
- **Resume:** **On** carries on where you left off in every album you started.
- **Plex:** **Add to Plex playlists** makes a smart playlist in Plex from the station. It is kept in step when
  you save the station. Tap again to remove it.
- **Save**, **Cancel** or **Delete**.

Your changes stay when stations are updated from Plex.

### Decades
**+ New decade** makes a station from a year range, for example 1970 to 1979. A year range also works together
with genres, to limit a genre station to those years.

## Plex playlists and Favourites
In **System details > Plex playlists**:
- Switch on **Station** to play a Plex playlist as a station.
- Tap the **heart** next to a playlist to play it as your Favourites station.

## Libraries, order and resume
Each station picks its libraries, whether it shuffles or plays in order, and whether it resumes. This works well
for audiobooks and DJ sets: one station per library, in order, with Resume on.

Saved spots are forgotten when an album ends, or after the number of days set in **Tools** (60 by default).

## The playlist
In **Track details**, tap **Playlist** to see the songs coming up and jump to any of them. Tap the arrow next to
it to shuffle again.

## Station entries
Stations are kept in `~/Homewave/stations.json`. Each station is a list of entries:

| entry | meaning |
|---|---|
| `Rock` | include a genre |
| `style:Name` | include a style |
| `-Name` | exclude a genre |
| `-style:Name` | exclude a style |
| `years:1970-1979` | include tracks from a decade or year range |
| `playlist:<Plex playlist id>` | use a Plex playlist |
