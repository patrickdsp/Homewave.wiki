# Voice Control

Hold the microphone, say what you want in English, and let go. Everything is worked out on your own server.

## Install it
Press **Install voice control** in **Settings > Voice control**, or run `homewave-setup voice` on the server. It downloads about
200 MB, once: whisper.cpp to understand speech, Piper to speak, and a voice, all free. It is made for Ubuntu 26.04, Debian 13 and
Ubuntu 24.04, on PCs and 64-bit ARM. **Remove voice control** takes it all away again.

## On the web page
The microphone is in the play bar, and next to Repeat in the player. Hold it, wait for **Speak now**, speak, and let go. The page
shows what it heard and what it did.

Browsers give the microphone only to a page opened with `https`: use `https://<server-address>:7682`. The browser warns about the
certificate the first time, because it is the server's own.

### When the same device plays the music
While the microphone is open, an iPhone, iPad or Android device plays everything as in a phone call: louder and thin. No web page
can change that. So the music there is silent until the normal sound is back, and the answer waits for it. On a computer, and on a
speaker, the music only goes down.

## With the button on a Bluetooth speaker
Homewave can use the button that calls Siri or another assistant, with the speaker's own microphone, so you need no phone.

1. Turn on **Settings > Voice control > Button on the Bluetooth speaker**. The sound restarts for a moment.
2. Hold the button, and speak after the short double tone. Homewave notices when you are done.

A phone connected to the same speaker may take the button for itself. The speaker needs the hands-free profile, which speakers for
phone calls have. Homewave takes that over from the sound system, so it is off by default. Music is not affected.

## What you can say
| to | for example |
|---|---|
| play | "Play something by Miles Davis", "Play the album Kind of Blue", "Play some jazz", or the name of a station |
| play somewhere | "Play jazz and blues on the Bose", "Switch to the kitchen" |
| skip and stop | "Next song", "Go back", "Pause", "Play", "Turn off the radio" |
| volume | "Turn it down a bit", "Louder", "Volume thirty percent" |
| the song | "What song is this?", "Add this to my favourites" |
| the rest | "Shuffle on", "Repeat this song", "Night mode on" |

What it does not understand does nothing. An artist with an unusual name is also looked for by its sound. When a name is a command
as well, say more: "Play something by Next".

## Answers
**Spoken answers** play on the **Speaker**, on **This device**, or not at all. The music goes down while the microphone listens and
while an answer is spoken.

**Natural** voices sound best and take a second or more, **Fast** ones answer right away. The speaker icon plays a sample.

## Your privacy
A recording is only kept in memory, until it has been turned into text, for a minute at most. What was said is not logged.
