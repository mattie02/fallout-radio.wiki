# Vintage Radio

A vintage-style tabletop radio built around an ESP32-S3. It plays "radio stations" from an SD card, styled after a 1940s–50s post-apocalyptic broadcast. Every station, DJ and persona is original.

Each station feels **live**: it keeps broadcasting on a weekly schedule driven by a real-time clock, even while you're tuned away or the radio is off. Turning the dial between stations gives static, and a station fades in through the static as you tune closer.

## Stations

| MHz | Station | Content |
|---|---|---|
| 88.9 | Late Night Talk | Whole talk-show episodes back to back, plus a 1942 radio drama at 18:00 daily |
| 91.5 | Crooner Ballads | Ballads with a cheerful DJ |
| 95.3 | Galaxy News Radio | Short news reels |
| 99.7 | Big Band | Big band with parody ads |
| 103.1 | Country & Western | Country with a gravelly DJ |
| 107.9 | ??? | Something at the far end of the dial |

## Pages

- [[Hardware and Wiring]]: parts, pin map, power
- [[Adding Content]]: audio, the prep tool, schedules, loading the SD card
- [[Flashing and Setup]]: building the firmware, setting the clock, serial commands
- [[Desktop Simulator]]: run the radio on a Mac
- [[Troubleshooting]]: known problems and their fixes

## How it works, in short

- The core is plain C++17 with no hardware headers. A thin platform layer runs it on the ESP32 and as a desktop app on macOS, so the same code drives both.
- A Python prep tool converts audio to one fixed MP3 format and builds a week-long `schedule.txt` for each station.
- The firmware computes *now − Monday 00:00*, binary-searches the schedule, and seeks straight into the right file. No playback state is stored anywhere.
- Static is generated in code, mixed with the station by signal strength, and the result goes through a vintage EQ.

Full design notes live in [`CLAUDE.md`](https://github.com/mattie02/fallout-radio/blob/main/CLAUDE.md) in the repo.
