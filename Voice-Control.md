# Voice Control

Hold the microphone, say what you want in English, and let go. Everything is worked out on your own server: what you say goes
to no one else.

## Install it
Voice control is an extra. Open **Settings > Voice control** and press **Install voice control**, or run
`homewave-setup voice` on the server. It downloads about 200 MB, once: whisper.cpp to understand speech, Piper to speak, and a
voice. All are free, and no account is needed. It is made for Ubuntu 26.04, Debian 13 and Ubuntu 24.04, on PCs and 64-bit ARM.
**Remove voice control**, in the same place, takes it all away again.

## On the web page
The microphone is in the play bar on every page, and next to Repeat in the player. Hold it, wait for **Speak now**, speak, and
let go. The page shows what it heard and what it did.

The browser gives the microphone only to a page opened with `https`: use `https://<server-address>:7682`. Your browser warns
about the certificate the first time, because it is the server's own.

## With the button on a Bluetooth speaker
Many speakers and headsets have a button that calls Siri or another assistant on a phone. Homewave can use it, with the
speaker's own microphone, so you need no phone or page.

1. Turn on **Settings > Voice control > Button on the Bluetooth speaker**. The sound restarts for a moment.
2. Hold the button as you would for Siri, and speak after the short double tone. Homewave notices when you are done.

A phone that is connected to the same speaker may take the button for itself. The speaker needs the Bluetooth hands-free
profile, which speakers for phone calls have. It is off by default, because Homewave then takes that part of the connection
over from the sound system. Music is not affected.

## What you can say
| to | for example |
|---|---|
| play | "Play something by Miles Davis", "Play the album Kind of Blue", "Play some jazz", or the name of a station |
| play somewhere | "Play jazz and blues on the Bose", "Switch to the kitchen" |
| skip and stop | "Next song", "Go back", "Pause", "Play", "Turn off the radio" |
| volume | "Turn it down a bit", "Louder", "Volume thirty percent" |
| the song | "What song is this?", "Add this to my favourites" |
| the rest | "Shuffle on", "Repeat this song", "Night mode on" |

What it does not understand does nothing. An artist with an unusual name is also looked for by its sound. When a name is a
command as well, say more: "Play something by Next".

## Answers
**Spoken answers** play on the **Speaker**, on **This device** (the one you asked on), or not at all. The music goes down only
while the microphone listens and while an answer is spoken on the speaker.

Pick a voice below that. **Natural** voices sound best and take a second or more for an answer; **Fast** ones answer right
away. The speaker icon plays a sample.

## Your privacy
A recording is kept in the server's memory only, never in a file. It is overwritten as soon as it has been turned into text,
and after one minute at the latest. What was said is not written to the log.
