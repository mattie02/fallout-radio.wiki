# Hardware and Wiring

## Parts

| Part | Notes |
|---|---|
| ESP32-S3-WROOM-1 **N16R8** dev board | 16 MB flash, 8 MB octal PSRAM, 5VIN pin, COM/UART and native USB ports |
| 1.28" GC9A01 round TFT, 240×240 | The dial face. 4-wire SPI on its own bus |
| 0.91" SSD1306 OLED, 128×32 | Live audio waveform. I2C 0x3C |
| Rotary encoder with button (KY-040 style) | Tuning |
| Micro SD module | Has a regulator and level shifter, so **power it from 5 V** |
| MAX98357A I2S amp, 5-pin (G, V, BCL, LRC, DIN) | Mono, into one 4–8 Ω speaker |
| 10k linear pot with on/off switch | Volume, and the power switch |
| DS3231 + AT24C32 (ZS-042) with CR2032 | RTC at 0x68. **Remove the charging resistor** |
| USB-C breakout with 5.1 kΩ CC resistors | Power input from a 5 V ≥2 A charger |

Both displays are optional; the firmware drives whichever one is connected.

## Pin map

| Function | GPIO | Notes |
|---|---|---|
| I2C SDA | 8 | OLED and RTC share the bus |
| I2C SCL | 9 | The OLED labels this "SCK" |
| Encoder A (CLK) | 11 | |
| Encoder B (DT) | 12 | |
| Encoder button (SW) | 13 | Active low, internal pull-up |
| SD CS | 15 | |
| SD SCK | 16 | |
| SD MOSI | 17 | |
| SD MISO | 18 | |
| I2S BCLK | 5 | |
| I2S LRC (WS) | 6 | |
| I2S DOUT → amp DIN | 7 | |
| Volume pot wiper | 4 | ADC1. Pot ends to 3V3 and GND; 0.1 µF from wiper to GND |
| TFT SCL (SPI clock) | 39 | On this module "SCL/SDA" mean SPI, not I2C |
| TFT SDA (SPI MOSI) | 40 | |
| TFT DC | 41 | |
| TFT CS | 42 | |
| TFT RST | 21 | |
| TFT BLK (backlight) | 14 | PWM brightness, if the module has this pin |

The pins live in [`src/platform/esp32/Pins.h`](https://github.com/mattie02/fallout-radio/blob/main/src/platform/esp32/Pins.h).

**Pins to avoid:** 0, 3, 45, 46 (strapping); 19, 20 (native USB); 26–32 (flash); 33–37 (octal PSRAM); 43, 44 (UART0); 38, 48 (RGB LED on DevKitC-1 boards). Spare: 1, 2, 10 (ADC-capable) and 47.

## Power

```
USB-C charger (5 V, ≥2 A)
  └─ USB-C breakout ── SW1 (switch on the volume pot) ──┬─ ESP32 5VIN
                                                        ├─ Amp V      (C1 1000 µF across V/G)
                                                        └─ SD VCC     (C2 100 µF across VCC/GND)
ESP32 3V3 ── OLED, TFT, encoder, RTC, volume pot
```

- Ground is never switched, and all grounds are shared.
- Turning the volume knob to the bottom clicks the radio off and cuts **all** power. That's normal use, so the firmware never writes to the SD card and boots fast.

### Two parts you must not skip

| Part | Where | Why |
|---|---|---|
| **R1**, 10 kΩ | GPIO0 to 3V3 | Without it, after a long time off, the chip could start in download mode: backlight on, blank screen, no sound until RST. See [[Troubleshooting]]. |
| **C3**, 4.7–10 µF | EN to GND | Delays reset release so the supply and straps settle first |

## Panel settings

If the round display speckles or its colors look inverted, change `kTftSpiHz` (default 40 MHz) or `kTftInvert` in `Pins.h`. If the dial moves two stations per click, or turns the wrong way, change `kEncoderCountsPerStep` or `kEncoderReverse`.
