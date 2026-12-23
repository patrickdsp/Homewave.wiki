# Stations and Playlists

## Stations
Setup can make a station for each kind of music in your libraries, from its genres and styles. If you skipped that,
**Make them for me** on the Stations page does it later. Tap a station to play it. The
[internet radio stations](Internet-Radio) and [podcasts](Podcasts) you follow are at the bottom of the page.

### Making or editing a station
Tap **+ New station**, or **Edit station** in a station's **⋯** menu:
- **Name:** the station's name.
- **Music:** **Plex**, [**Local Folders**](Folder-Stations), or both, mixed in one station.
- **Genres, styles, moods, artists and albums:** what it plays, and what it leaves out. Choose **Include** or **Exclude**, search, and
  tap a name to add it. In the list, **+** is included and **−** excluded: tap a name to switch it, or its × to take
  it out. A mood counts when the track, its album or its artist has it. An artist brings their songs on
  compilations along.
- **Years:** optional rules, like Plex's smart playlists: **Year** is, is not, is greater than, is less than,
  or is between two years. **+ Add a year rule** adds one.
- **Rating:** optional rules: **Track rating** is, is not, is greater than or is less than a number of stars.
  Tap a star to set it, and the same star again for half a star less. Unrated tracks match no rating rule.

A station matches all its year and rating rules, so two rules make a range, for example greater than 2 stars
and less than 5.
- **Libraries:** All, or only the libraries you pick.
- **Play:** **Shuffle**, or **In order**: album by album, track by track.
- **Resume:** **On** carries on where you left off in every album you started.
- **Plex:** **Add to Plex playlists** makes a smart playlist in Plex from the station. It is kept in step when
  you save the station. Tap again to remove it.
- **Podcasts** and **Internet radio:** ones you follow, to play between the songs. Each has a × to take it out, and the ×
  next to the list takes out all. See [Podcasts](Podcasts) and [Internet radio](Internet-Radio).
- **Group:** which group the station is shown in. A new station starts in the group whose
  **+ New** button you pressed.
- **Duplicate** makes a copy with the same rules under a new name.
- **Save**, **Cancel** or **Delete**.

Homewave no longer makes **All Music**, **Favourites** and a station for each decade itself. A new station with every library and no
genre does what All Music did, and one with the rating rule **Track rating is 5 stars** does what Favourites
did. For a decade, see [Years](#years). Ones you already have are kept, and can be edited, moved or deleted like any other
station.

### Groups
The stations are shown in groups, named **Playlists** and **Stations** to start with; a Homewave from before 2.6 also has
**Decades**. **+ New group** adds
one, for each person at home for example. Click a group's name to rename or remove it; the stations of a removed group
move to the Stations group, which always stays. Each group folds away with its arrow, remembered on each device.
**Group** in the station editor moves a station to another group.

Stations in different groups can have the same name. Where no groups are shown, such as the schedule and Home
Assistant, the group is added to the name.

Your changes stay when stations are updated from Plex.

### Years
A station with only a year rule plays everything from those years: **Year is between 1970 and 1979** is the seventies. Year
rules also work together with genres, styles and moods, to limit a station to those years.

## Plex playlists
In **Settings > Audio Sources > Plex playlists as stations**, switch on **Station** to play a Plex playlist as a
station.

## Saving what plays as a station
Open **Queue**. When what plays isn't a station already (a mix, a Sonic Adventure, an
album, an artist, a genre and the like), **Save as station** keeps it: Homewave makes a Plex playlist with the
same songs, marked **(Hw)**, and a station that plays it. Albums and made lists keep their order; the rest
shuffle. Deleting the station deletes that Plex playlist too.

## Libraries, order and resume
Each station picks its libraries, whether it shuffles or plays in order, and whether it resumes. This works well
for audiobooks and DJ sets: one station per library, in order, with Resume on.

Saved spots are forgotten when an album ends, or after the number of days set in **Settings > Playback**
(60 by default). Turn that off there to keep them until the album ends.

## Pictures
Homewave makes a collage of four covers for each station, from its own music. Right after an update it takes a few minutes
to make them all. In the station editor, under **Picture**:
- **Choose** picks a picture of your own. The middle of it is used, as a square.
- **New collage** makes another one. After a picture of your own, **Use a collage** goes back.

Internet radio stations show their logo. A [settings backup](Files-and-Settings) does not hold your own pictures: they are
in `~/Homewave/art`.

## The queue
Tap **Queue** in the player to see the songs coming up and jump to any of them.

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
