# Schedule and Night Mode

## Schedule
The schedule changes stations, or switches the radio off, at set times every day. Set it in
**System details > Schedule**:
1. Type a start time, 24-hour, for example `06:30`.
2. Pick a station, or Off.
3. Tap **Add**.

Each entry runs until the next one. The entry playing now is highlighted. Tap **×** to remove one. With no
schedule, the radio stays on the station you pick.

## Night mode
Night mode gently cuts the bass on the speakers. Set it in **System details > Playback > Night mode**:
- **Times:** add a time range, for example from `22:00` to `08:00`. Night mode turns on by itself during it.
  Tap **×** to remove one. With no times, it only turns on by hand.
- **Bass cut:** a low shelf, set in dB at a frequency in Hz. The default is -6 dB at 150 Hz. Tap **Save**.

The **Night** button in the player turns night mode on or off at any time.

Schedule and night mode changes made in `~/Homewave/config.json` are picked up by themselves.
