# K2 Plus DXC2 upgrade kit: Klipper config

Klipper configuration for a Creality K2 Plus with the **DXC2 extruder upgrade kit** installed. It's kept in git so every change to the printer's settings is tracked, reviewable and reversible.

> Maintained by [Forge & Figures 3D Prints](https://github.com/Forge-Figures-3D-Prints). These are working files from one machine. Read them before copying anything onto your own printer.

## Contents

| File | What it does |
|---|---|
| [`box.cfg`](box.cfg) | Filament box (material changer): cut position, retract after cut, extrude and flush temperatures and speeds, wipe and clean positions, and the `M8200` macro that drives the box. |
| [`gcode_macro.cfg`](gcode_macro.cfg) | Printer macros: load and quit filament, pause and resume, print start and end, fan control, bed mesh and Z calibration, and maintenance helpers. |

## Stock firmware reference

The stock versions of these files are not copied into this repo. They are Creality's firmware, so use the extracted copies in Guilouz's repo instead:

- [`box.cfg`](https://github.com/Guilouz/Creality-K2Plus-Extracted-Firmwares/blob/main/Firmware/usr/share/klipper/config/F008_CR0CN240319C13_1/box.cfg)
- [`gcode_macro.cfg`](https://github.com/Guilouz/Creality-K2Plus-Extracted-Firmwares/blob/main/Firmware/usr/share/klipper/config/F008_CR0CN240319C13_1/gcode_macro.cfg)

These are from the F008 firmware (March 2023). Check the firmware version on your own printer, because stock values can change between releases.

## Retraction

The DXC2 upgrade changes the filament path, so two retraction values differ from stock.

| Setting | File | Current | Stock |
|---|---|---|---|
| `Tn_retrude`: retract after cut (mm) | `box.cfg` | -20 | -10 |
| Quit-material retract, `G0 E-40 F360` | `gcode_macro.cfg` | -40 mm at 360 | `G0 E-10 F360` |

## Importing to the printer

These steps use the Fluidd web UI on the printer. Other Klipper web UIs such as Mainsail work the same way.

1. **Back up first.** In the Configuration tab, copy the current `box.cfg` and `gcode_macro.cfg` into a text file or download them. Keep your `printer.cfg` too.
2. **Check the firmware matches.** These files come from the F008 firmware (March 2023). If your printer's stock `box.cfg` or `gcode_macro.cfg` differs, don't replace the whole file. Change only the lines in the table above.
3. **Replace the files.** In the Configuration tab, open `box.cfg`, paste in this repo's version, and save. Repeat for `gcode_macro.cfg`. Check that `printer.cfg` still includes both files.
4. **Restart Klipper.** Use Save & Restart, or Restart Klipper from the Fluidd menu.
5. **Check for config errors.** Klipper reports errors in the console after a restart. If it won't start, restore the backed-up files and restart again.
6. **Test before a real print.** Run a short filament change and check the retract length and speed.

To change only the two values from the table, edit these lines in your existing files instead of replacing them:

- `box.cfg`: `Tn_retrude: -20`
- `gcode_macro.cfg`: the `G0 E-40 F360` line in `QUIT_MATERIAL_RETRUDE_MATERIAL`

## Changelog

- **Initial import**: the current `box.cfg` and `gcode_macro.cfg`, taken after the DXC2 retraction changes.

## Disclaimer

These files are provided as-is, with no warranty. Wrong retraction or pause values can jam filament, damage the hotend or extruder, or ruin a print. Check every value against your own hardware before you use it.
