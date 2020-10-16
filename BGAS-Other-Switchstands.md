[Back to Switch Stands](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Switch-Stands)

These are for "switch stands" which aren't directly for switches, but could be used for interlocking towers or other applications.

## Armstrong Lever

`models/trakpak3_us/switchstands/armstrong.mdl`

A generic interlocking tower lever that functions well for any short-throw lever-actuated operation, like the lock on a turntable or moveable bridge.

### Bodygroups and Skins:

| Option | Label Digit 1 (BG1) | Label Digit 2 (BG2) | Lever Paint (Skin) |
|----|----|----|----|
| 0 | 0 | 0 | White/Colorable |
| 1 | 1 | 1 | Red |
| 2 | 2 | 2 | Russet |
| 3 | 3 | 3 | Yellow |
| 4 | 4 | 4 | Green |
| 5 | 5 | 5 | Blue |
| 6 | 6 | 6 | Black |
| 7 | 7 | 7 |
| 8 | 8 | 8 |
| 9 | 9 | 9 |
| 10 | Blank | Blank |

### Model Animations

| Sequence | Description |
|---|---|
| idle | Alias of idle_closed |
| idle_close | Lever stays in NORMAL position. |
| idle_open | Lever stays in REVERSE position. |
| throw_open | Lever moves from NORMAL to REVERSE. |
| throw_close | Lever moves from REVERSE to NORMAL. |

All switch stands should have this animation setup.