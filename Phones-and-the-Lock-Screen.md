# Phones and the Lock Screen

## Opening the player on a phone
Open the player's address in the phone's browser, for example `http://<server-address>:7682`. The player works
the same as on a computer.

The player also answers on `https` at the same address. The browser warns that the connection is not private,
because the certificate is Homewave's own. Choose to visit the site anyway. Both addresses work the same.

## Listening on the phone
Tap the speaker button, in the bar at the bottom or in the player, then **This browser**, to play the radio on the phone. Pick a speaker there to send
the sound back to it.

The stream to the phone is lossless, never re-encoded to a lossy format. On iPhone and iPad the page plays the
raw stream itself. The phone plays it at its own output rate, so a song at another sample rate is converted on
the phone.

## Lock screen controls
From version 1.3.10, the iPhone and iPad lock screen controls the radio while the phone listens:
- **Play and Pause** pause and play the radio.
- **Next and Back** change the song.
- **Scrubbing** moves through the song. The time shows where the song is. It can take a few seconds to work after the
  sound starts.

Holding Next or Back does not fast forward or rewind: the phone does not pass that on to a web page. Scrub instead.

The lock screen shows the song's title, artist and album.

If the lock screen controls do nothing, see [Troubleshooting](Troubleshooting#lock-screen-controls-do-nothing).
