# K2 Plus Klipper config

Klipper configuration for a Creality K2 Plus running a **DXC2 extruder upgrade**, kept in git so every change to the printer's settings is tracked, reviewable and reversible.

> Maintained by [Forge & Figures 3D Prints](https://github.com/Forge-Figures-3D-Prints). These are working files from one machine. Read them before copying anything onto your own printer.

## Contents

| File | What it does |
|---|---|
| [`box.cfg`](box.cfg) | Filament box (material changer): cut position, retract after cut, extrude and flush temperatures and speeds, wipe and clean positions, and the `M8200` macro that drives the box. |
| [`gcode_macro.cfg`](gcode_macro.cfg) | Printer macros: load and quit filament, pause and resume, print start and end, fan control, bed mesh and Z calibration, and maintenance helpers. |

## Retraction

The DXC2 upgrade changes the filament path, so the retraction values differ from stock. These are the values that control retraction and filament pull-back.

Stock values come from Guilouz's [extracted K2 Plus firmware](https://github.com/Guilouz/Creality-K2Plus-Extracted-Firmwares/tree/main/Firmware/usr/share/klipper/config/F008_CR0CN240319C13_1) (`F008_CR0CN240319C13_1`, the same config set these files come from). Check the firmware version on your own printer, because stock values can change between releases.

| Setting | File | Current | Stock |
|---|---|---|---|
| `Tn_retrude`: retract after cut (mm) | `box.cfg` | -20 | -10 |
| `Tn_retrude_velocity`: retract speed (mm/min) | `box.cfg` | 600 | 600 |
| `buffer_empty_len`: buffer pull-back allowance (mm) | `box.cfg` | 30 | 30 |
| Quit-material retract, `G0 E-40 F360` | `gcode_macro.cfg` | -40 mm at 360 | `G0 E-10 F360` |
| `PAUSE` extrude, `variable_extrude` (mm) | `gcode_macro.cfg` | 2.0 | 2.0 |
| `PAUSE_EXTERNAL` retract, `G1 E-1.0 F180`, then `E-{E} F360` | `gcode_macro.cfg` | 1.0, then 2.0 at 360 | same |
| `FIRST_FLOOR_PAUSE` retract, `variable_extrude` at `F300` | `gcode_macro.cfg` | 2.0 at 300 | same |
| `RESUME_EXTERNAL` prime, `PAUSE extrude + 80` (mm) | `gcode_macro.cfg` | 82 | same |

Changed from stock: `Tn_retrude` (-10 to -20) and the quit-material retract (E-10 to E-40). Everything else in the table matches stock.

## Using these files

1. Back up the printer's current config before changing anything.
2. Compare against the stock files for your firmware version to see exactly what differs.
3. Copy only the settings you need, and restart Klipper after each change.
4. Test a short print and a filament change before trusting a longer job.

## Changelog

- **Initial import**: the current `box.cfg` and `gcode_macro.cfg`, taken after the DXC2 retraction changes.

## Disclaimer

These files are provided as-is, with no warranty. Wrong retraction or pause values can jam filament, damage the hotend or extruder, or ruin a print. Check every value against your own hardware before you use it.
