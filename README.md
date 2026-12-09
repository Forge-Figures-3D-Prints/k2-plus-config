# K2 Plus config

Klipper config files for the Creality K2 Plus, kept under version control so changes are tracked.

## Files

- `box.cfg`: filament box (material changer) settings and macros, including cut, retract, extrude and flush.
- `gcode_macro.cfg`: printer macros for loading and quitting filament, pausing and resuming, print start and end, and calibration.

## Hardware changes

- DXC2 extruder upgrade installed. Retraction settings were changed from stock to suit it.

## Retraction settings

Every retraction-related value in these files, with the stock value to be filled in.

| Setting | File | Current | Stock |
|---|---|---|---|
| `Tn_retrude` (retract after cut, mm) | `box.cfg` | -20 | _TBD_ |
| `Tn_retrude_velocity` (mm/min) | `box.cfg` | 600 | _TBD_ |
| `buffer_empty_len` (mm) | `box.cfg` | 30 | _TBD_ |
| `QUIT_MATERIAL_RETRUDE_MATERIAL` retract (`G0 E-40 F360`) | `gcode_macro.cfg` | -40 mm @ 360 | _TBD_ |
| `PAUSE` extrude (`variable_extrude`, mm) | `gcode_macro.cfg` | 2.0 | _TBD_ |
| `PAUSE_EXTERNAL` retract (`G1 E-1.0 F180`, then `E-{E} F360`) | `gcode_macro.cfg` | 1.0 then 2.0 @ 360 | _TBD_ |
| `FIRST_FLOOR_PAUSE` retract (`variable_extrude`, `F300`) | `gcode_macro.cfg` | 2.0 @ 300 | _TBD_ |
| `RESUME_EXTERNAL` prime (`PAUSE extrude + 80`) | `gcode_macro.cfg` | 82 mm | _TBD_ |

## Changelog

- Initial import of the current `box.cfg` and `gcode_macro.cfg`, taken after the DXC2 retraction changes.
