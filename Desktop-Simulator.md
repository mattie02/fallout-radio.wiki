# Desktop Simulator

The same core code runs as a macOS app, showing the exact pixels of either screen and playing through your speakers. It's the fastest way to test schedules and tune the sound.

## Build and run

```bash
brew install sdl2
pio run -e desktop -t exec                 # build and run
pio test -e desktop                        # unit tests
```

Or run the built program with options:

```bash
.pio/build/desktop/program --content content --time "2026-12-24 23:58" --screen round
```

| Option | Default | |
|---|---|---|
| `--content DIR` | `./content` | The "SD card" folder |
| `--time "YYYY-MM-DD HH:MM"` | now | Start the clock here |
| `--screen round\|oled` | round | Which display to show |

## Controls

| Control | Action |
|---|---|
| Mouse wheel, ← → | Turn the dial 0.1 MHz (Shift + arrow: 1 MHz) |
| Click, Space | Encoder button |
| D | Switch between the round dial and the OLED waveform |
| P | Pause / resume the clock |
| ] / [ | Clock faster / slower (1×, 10×, 60×, 600×, 3600×, 86400×) |
| R | Back to real time |
| C | Reload `system/config.json` |
| Esc | Quit |

The window title shows the frequency, the station in range and its signal strength, the file playing with its position (e.g. `music/012_blue_moon.mp3 1:23/3:05`), and the simulated date, time and speed. Use it with the clock keys to check schedules, e.g. jump to 17:59 and watch Late Night Talk switch to the 18:00 drama.

The last dial position is kept in `.pio/simulator_dial.txt`.

## Screenshots from tests

`RADIO_DUMP=DIR pio test -e desktop` writes both screens out as images.
