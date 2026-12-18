# 3D Printer Music

Turn the stepper motors of your 3D printer into an instrument. **3D Printer Music** is a single HTML page that converts notes or a MIDI file into G-code. No installation, no dependencies, no server.

> **Warning:** this moves real hardware. Read [Safety](#safety) and [Disclaimer](#disclaimer) before running any file.

## Features

- Two voices (melody and bass), one per motor, on CoreXY and bed slinger printers
- One-voice mode on the X or Y axis
- Creality `MUSIC` command mode and Bambu Lab `M1006` mode
- Built-in songs: Mozart's Turkish March (default) and four Christmas carols
- MIDI import (`.mid`), or type notes by hand
- Audio preview and piano roll in the browser
- Never moves the Z axis; X/Y homing can be switched off
- Download the G-code, or send it to a Klipper printer (Fluidd / Mainsail)
- English and Vietnamese interface

## Quick start

1. Download `index.html` and open it in a modern browser.
2. Pick your printer, a mode and a song.
3. Press **Play preview** to listen.
4. Press **Download G-code** and copy the file to a USB stick or SD card, or enter your printer address and press **Send to printer**.

## Modes

| Mode | How it makes sound | Printers |
|---|---|---|
| Motor moves, 2 voices | Each motor runs at the speed of one note | CoreXY and bed slingers |
| Motor moves, 1 voice | Melody on the X or Y axis | Most FDM printers |
| Motor sound (`MUSIC`) | Creality's `motor_music` Klipper module; one voice, no sharps | Creality printers that have the module |
| Bambu Lab (`M1006`) | Motors sound in place; two voices | Bambu Lab |

On a CoreXY machine the motors follow `A = vX + vY` and `B = vX - vY`; on a bed slinger each voice simply drives its own axis. Choosing the wrong printer type mixes the two voices.

## Settings

| Setting | Meaning |
|---|---|
| Bed X / Bed Y | Bed size in mm. The toolhead stays 20 mm away from the edges. |
| Full steps / mm | Sets the pitch. 5 for a 20-tooth GT2 pulley with a 1.8° motor. Change it if songs sound off-key. |
| Acceleration | Empty by default: the printer keeps its current value. If set (`M204`), it stays until you restart the printer. |
| Home X and Y | On by default (`G28 X Y`). If off, home the printer yourself first; the motors stay enabled at the end. |
| Speed (%) | Tempo multiplier. |

## Note format

`note:beats`, separated by spaces:

```
C4:1 E4:0.5 F#4:0.5 R:1 G4:2
```

`C4` is middle C, `#` is a sharp, `R` is a rest. An apostrophe raises an octave (`C'` = `C5`).

## MIDI files

Free public domain scores are available at [Mutopia](https://www.mutopiaproject.org/). The first track with notes is used as the melody and the second as the bass. Each voice plays one note at a time: chords are reduced to the highest note (melody) or lowest note (bass). Drums are ignored.

Only use and share music you have the right to use.

## Bambu Lab

1. Select your Bambu printer and a song, then press **Copy code**.
2. In Bambu Studio open the printer settings, then **Machine G-code → Machine start G-code**.
3. Replace what is between the two `;=====printer start sound=====` lines, keeping those lines.
4. Save it as a **new** printer preset, slice a small object and print.

Bambu does not document `M1006`. The format comes from community projects tested on a P2S and an A1 mini.

## Sending to a Klipper printer

Enter the address of the web interface (for example `192.168.1.50:4408`). The page uploads the file to Moonraker and never starts the print. It cannot read the printer's reply, so check that the file is there. Printers that require login will reject the upload. The address is saved in your browser.

## Testing status

- G-code generation is checked by automated tests; the interface was checked in Microsoft Edge.
- Development used a rooted Creality K1 Max. **Playback has not been verified on other printers**, including Bambu Lab.
- Printer presets are typical values. Check yours before running.
- Resin printers are not supported.

Reports from real hardware are welcome: open an issue with your printer model, firmware and what you heard.

## Safety

- Clear the bed and make sure the nozzle is **above** it. The file does not move Z, so a low nozzle will scrape the bed.
- Stay next to the printer on the first run and be ready to stop it.
- Start with a short song. On bed slingers, keep acceleration low.

## Disclaimer

This software is provided **as is**, without warranty of any kind. The author is not liable for any printer damage, injury or loss caused by using it, including damage from wrong setup (wrong printer, bed size, steps/mm, acceleration, mode, homing option, or G-code pasted in the wrong place). You use it at your own risk.

## Credits

- Turkish March (Mozart K.331): public domain MIDI from the [Mutopia Project](https://www.mutopiaproject.org/), maintained by Rune Zedeler and Chris Sawer
- `M1006` format: [bambu-midi-gcode](https://github.com/sandopolo928/bambu-midi-gcode) and [bambu-midi-music](https://github.com/bob-takuya/bambu-midi-music)

This project is not affiliated with Creality, Bambu Lab or any other printer maker.
