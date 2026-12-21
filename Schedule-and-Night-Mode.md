# Schedule and Night Mode

## Schedule
The schedule changes stations, or switches the radio off, at set times every day. Set it in
**Settings > Schedule and night**:
1. Type a start time, 24-hour, for example `06:30`.
2. Pick a station, or Off.
3. Tap **Add**.

Each entry runs until the next one. The entry playing now is highlighted. To change a time, type over
it and press Enter; its station stays. Tap **×** to remove one. With no schedule, the radio stays on the station you pick.

In a terminal, `homewave-setup schedule` changes the times too.

## Night mode
Night mode gently cuts the bass on the speakers. Set it in **Settings > Schedule and night**:
- **Night mode from:** add a time range, for example from `22:00` to `08:00`, and tap **Add**. Night mode turns
  on by itself during it.
  Tap **×** to remove one. With no times, it only turns on by hand.
- **Night mode bass cut:** how many dB the bass is lowered, below a frequency in Hz. The default is -6 dB
  below 150 Hz. It saves by itself.

**Night mode** under the player's speaker button turns night mode on or off at any time.

Schedule and night mode changes made in `~/Homewave/config.json` are picked up by themselves.
