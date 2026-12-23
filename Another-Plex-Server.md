# Another Plex Server

Homewave can also play from a Plex server somewhere else: your own in another house, or one that is shared with you.

## Connect it
1. Press **Connect another Plex server** in **Settings > Audio Sources**, or run `homewave-setup servers`.
2. Press **Sign in at Plex** and approve Homewave on Plex's own page. Homewave never sees your password.
3. Pick the server, then the music libraries to use.

Homewave reads the list of songs in the background, and again twice a day. **Libraries** next to the server changes the libraries.

## Use it
- Its libraries are in the menu at the side, with the server's name behind them.
- Search and [voice control](Voice-Control) find its music together with yours.
- In the [station editor](Stations-and-Playlists), turn on **Folders and servers** under **Music** and tick a library.

Songs are streamed from the other server in full quality, so its internet connection has to keep up. Ratings, similar songs, the
Guest DJ, and stations by genre, style or year work only with your own Plex.

## Disconnect it
**Disconnect** in **Settings > Audio Sources** removes the server and its song list, and hands the sign-in back to Plex. Until then,
the sign-in is in `~/Homewave/secrets`, which only your user can read.
