# Troubleshooting

Start with the boot report on the serial monitor (see [[Flashing and Setup]]). The `bootlog` command shows how far this and the previous power-on got and why the chip last reset.

## Backlight on, blank screen, no sound (after being off a long time)

**Cause:** on a fully cold start, GPIO0 (the BOOT strap) rose too slowly on the chip's weak internal pull-up, so the chip sampled it low and started in the ROM's download mode instead of running the firmware. Confirmed with a JTAG read (OpenOCD over the native USB port, `board/esp32s3-builtin.cfg`): `GPIO_STRAP_REG` read `0x21`.

**Fix:** a 10 kΩ resistor from GPIO0 to 3V3 (R1), plus 4.7–10 µF from EN to GND (C3). Tested after long power-offs. Pressing RST gets a stuck board going, but the resistor is the real fix.

## No stations (`stations: 0`, `f_mount failed: (3)`)

The SD card wasn't mounted. Check, in order:

1. **SD module power:** it must run from **5 V**, not 3V3. Its regulator and level shifter need the headroom; on 3V3 only some cards worked.
2. **Partitions:** the card must be FAT32 with **one** partition. The radio mounts the first FAT partition, so a small hidden partition in front hides everything. Check with `diskutil list`.
3. **Contents:** `stations/` and `system/` must sit at the card's root. Run `python3 tools/prep/prep.py check /Volumes/<CARD>`.

16 GB and 32 GB cards work. The SD bus runs at 4 MHz; 20 MHz failed mid-stream through the 5 V module.

## The radio resets by itself

If `bootlog` reports a **brownout (supply dipped)**, the 5 V rail sagged. One has been seen, and the rail is known to be marginal. Use a charger rated 5 V ≥2 A, keep C1 (1000 µF) close to the amp, and keep the power wires short and thick.

If it reports a **task watchdog (hang)**, the firmware hung and the watchdog restarted it. The `got as far as` line (e.g. "mounting SD card") shows which startup step it was in.

## Wrong time / station playing the "wrong" thing

The RTC lost power (a flat CR2032, or the battery was removed) and fell back to the firmware's build time. Set it with `time YYYY-MM-DD HH:MM` and replace the battery. Make sure the ZS-042's charging resistor was removed; it isn't meant to charge a CR2032.

## Dial skips stations or turns backwards

Change `kEncoderCountsPerStep` or `kEncoderReverse` in `src/platform/esp32/Pins.h`.

## Round display speckles or has inverted colors

Lower `kTftSpiHz` or flip `kTftInvert` in `Pins.h`.

## A talk episode stops mid-show

Expected in two cases: the 18:00 daily drama cuts in, and the schedule restarts Monday 00:00 every week.
