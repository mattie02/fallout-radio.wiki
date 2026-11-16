# Adding Content

Raw audio goes into `source/`; the prep tool turns it into `content/`, which is copied to the SD card. Both `source/` and the generated files in `content/` are git-ignored. You need Python 3 and `ffmpeg` (`brew install ffmpeg`).

## 1. Put audio in `source/`

Mirror the card layout, in any format ffmpeg reads:

```
source/stations/01_crooner/music/Blue Moon.flac
source/stations/01_crooner/dj/chatter 1.wav
source/stations/03_bigband/ads/soap.mp3
source/system/boot.wav            # optional warm-up hum
```

| Folder | Station | Categories |
|---|---|---|
| `01_crooner` | Crooner Ballads, 91.5 | `music`, `dj`, `ids`, `ads` |
| `02_news` | Galaxy News Radio, 95.3 | `news`, `ids`, `music` |
| `03_bigband` | Big Band, 99.7 | `music`, `ids`, `ads` |
| `04_country` | Country & Western, 103.1 | `music`, `ids`, `dj` |
| `05_talk` | Late Night Talk, 88.9 | `shows`, `whistler` |
| `99_hidden` | ???, 107.9 | `broadcast` |

A category is just a folder name that the station's `station.json` picks from. DJ clips are general chatter, not intros to specific songs.

`python3 tools/prep/make_boot_sound.py` synthesizes a warm-up hum into `source/system/boot.wav`.

## 2. Run the prep tool

```bash
python3 tools/prep/prep.py              # convert + build every schedule
python3 tools/prep/prep.py convert      # convert only
python3 tools/prep/prep.py schedule     # rebuild schedules only
python3 tools/prep/prep.py schedule --station 01_crooner
python3 tools/prep/prep.py demo         # placeholder audio, for testing
```

Every file becomes a **mono, 44.1 kHz, CBR 128 kbps MP3**, normalized to −16 LUFS, with no tags. At a constant 16,000 bytes per second, a time offset maps straight to a byte offset, which makes seeking instant. Only new or changed files are converted; deleting a source file deletes its MP3.

Normalizing takes a few minutes per hour of audio, so the first big batch of talk episodes can take an hour or more.

## 3. Station rules: `station.json`

Each station's `content/stations/<station>/station.json` (tracked in git) sets its name, frequency and programming:

```json
{
  "name": "Crooner Ballads",
  "frequency": 91.5,
  "no_repeat_hours": { "music": 6, "*": 1 },
  "pattern": [
    { "pick": "music", "count": [2, 3] },
    { "pick": "ids" },
    { "pick": { "dj": 2, "ads": 1 }, "count": [1, 2] },
    { "silence": [20, 90], "chance": 0.1 }
  ]
}
```

- `pattern` repeats until the week is full. `pick` names a category, a list, or `{category: weight}`; `count` is `n` or `[min, max]`; `chance` makes a step optional; `silence` inserts dead air.
- `no_repeat_hours`: a clip won't replay within this many hours. With too little audio, the prep tool warns and uses the least recently played clip.
- `daily`: clips at a set time every day, cutting whatever's playing, e.g. `"daily": [{ "at": "18:00", "pick": "whistler", "count": 2 }]`.

### Per-clip metadata: `meta.json`

Optional, next to the source files, keyed by filename:

```json
{
  "Part 1.mp3": { "arc": "whistler", "order": 1 },
  "Part 2.mp3": { "arc": "whistler", "order": 2 },
  "Christmas.wav": { "date": "12-25" }
}
```

`arc` + `order` plays clips in order. `date` keeps a clip out of rotation for date-triggered broadcasts later.

## How "live" works

Each station gets a `schedule.txt` covering **one week from Monday 00:00 local time**. It's made of fixed-width 64-byte records (start ms, duration ms, path), so the firmware can binary-search it straight off the card. To play, the radio computes `(now − last Monday 00:00) mod length`, finds the entry, and seeks into it. Nothing about playback is ever stored. `schedule.txt` is generated: don't edit it by hand.

The same content and `seed` always give the same schedule.

## 4. Load the SD card

The card must be **FAT32 with exactly one partition** (the radio mounts the first FAT partition it finds). To erase a card on a Mac, check `diskutil list` first, since this wipes the disk you name:

```bash
diskutil eraseDisk FAT32 RADIO MBRFormat diskN
```

Copy the content, then check the card:

```bash
rsync -av --delete --exclude='.prep.json' --exclude='clips.json' content/ /Volumes/RADIO/
python3 tools/prep/prep.py check /Volumes/RADIO
```

`check` exits with an error if anything would make the radio misbehave: wrong format, a missing or damaged schedule, missing MP3s, duplicate frequencies, or files that differ from `content/`. Warnings (no boot sound, an empty station) are fine to run with.

### Card size

An 8 GB card holds about 40 talk episodes (~173 MB each) plus the music. 16 GB and 32 GB cards are tested and work.
