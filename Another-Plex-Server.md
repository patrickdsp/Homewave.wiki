# Another Plex Server

Homewave plays the music of the Plex server it runs on. It can also play from a Plex server somewhere else: your own in another
house, or one that is shared with you.

## Connect it
1. Open **Settings > Audio Sources** and press **Connect another Plex server**. In a terminal, use `homewave-setup servers`.
2. Press **Sign in at Plex** and approve Homewave on Plex's own page. Homewave never sees your password.
3. Pick the server, then the music libraries to use.

Homewave reads the list of songs in the background, and again twice a day. **Audio Sources** shows the server, the account it is
signed in with and how many songs it has.

## Change its libraries
Press **Libraries** next to the server in **Settings > Audio Sources**, tick the ones to use and press **Save**.

## Use it
- Its libraries are in the menu at the side, with the server's name behind them.
- Search and [voice control](Voice-Control) find its artists, albums and songs together with yours.
- In the [station editor](Stations-and-Playlists), turn on **Folders and servers** under **Music** and tick a library. It mixes
  with your own music.

Songs are streamed from the other server, so how well they play depends on its internet connection. They always play in full
quality. Ratings, similar songs, the Guest DJ, and stations by genre, style or year work only with your own Plex.

## Disconnect it
**Disconnect** in **Settings > Audio Sources** removes the server and its song list, and hands the sign-in back to Plex. The
sign-in is kept in `~/Homewave/secrets`, which only your user can read.
