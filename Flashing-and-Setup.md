# Flashing and Setup

You need [PlatformIO](https://platformio.org/).

## Build and flash

Plug into the board's **COM/UART** port.

```bash
pio run -e esp32s3 -t upload
pio device monitor -e esp32s3      # 115200 baud
```

## Boot report

On every power-on the monitor prints how long the radio took to be ready, the RTC state, the stations it found on the card, and a boot log. Roughly:

```
Vintage Radio (ready ... ms after power-on)
stations: 6
   88.9  Late Night Talk          ...
boot #42: reset by power-on or RST button; now ...
previous boot: reset by power-on or RST button; got as far as: ...
watchdog restarts (hangs caught) so far: 0
```

`stations: 0` means the SD card wasn't read. See [[Troubleshooting]].

## Set the clock

The time is the **recipient's local time**. If the RTC ever lost power, it starts at the firmware's build time and the boot report says so. Set it from the monitor:

```
time 2026-12-24 23:58
status
```

## Serial commands

Commands work on either USB port (COM at 115200 baud, or native USB); replies go back to the port the command came in on.

| Command | What it does |
|---|---|
| `time YYYY-MM-DD HH:MM[:SS]` | Set the RTC |
| `tune MHZ` | Move the dial, e.g. `tune 91.5` |
| `volume 0..1` | Override the volume |
| `status` | Time, tuning and what's playing |
| `audio` | Audio stats |
| `display` | Stats for both screens |
| `bootlog` | How far this and the previous power-on got |

## Startup

Power cycling with the volume knob is normal use. On boot the radio restores the last dial position (saved 3 s after you stop tuning), then plays `system/boot.mp3`, a warm-up hum, and fades the station up underneath it. Because the station is clock-driven, it picks up "live" right where its schedule is.

## Tuning the sound

The `audio` section of `system/config.json` on the card sets the sound. Tune it by ear in the [[Desktop Simulator]] first, where C reloads it live.

| Key | Default | What it does |
|---|---|---|
| `volume` | 0.7 | Master volume, 0–1 |
| `static_level` | 0.5 | Static loudness between stations |
| `hiss` | 0.03 | Static left when fully tuned |
| `crackle_per_sec` | 6 | Pops per second in the static |
| `eq_low_hz` / `eq_high_hz` | 250 / 3800 | The "old speaker" band-pass |
| `drive` | 1.4 | Warm saturation on peaks (1 = clean) |
| `boot_level` | 0.7 | Warm-up hum level |

`dial.min` / `dial.max` set the dial range (88–108 MHz). `signal.lock_mhz` and `signal.fade_mhz` set how close you need to be to a station and how quickly it fades into static.
