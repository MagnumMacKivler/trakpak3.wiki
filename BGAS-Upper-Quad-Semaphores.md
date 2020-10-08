[Back to Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Signals)

Semaphores were the most common signals before the era of electric lighting, and remain a railroading icon. The upper quadrant variety represents the last few iterations of them. These particular ones are GRS Design A upper quadrant semaphores.

## High Signals

`models/trakpak3_us/signals/semaphore_uq/ryg.mdl`

`models/trakpak3_us/signals/semaphore_uq/rlg.mdl`

The model name describes the colors the signals can display; `r` for Red, `l` for Lunar, `y` for Yellow, `g` for Green, and `x` for Any. If a model can't display a color (e.g. ryg.mdl attempting to show Lunar), it will default to Off.

**Bodygroups and Skins:**

| Option | Color (BG1)* | Blade Style (BG2) | Skin |
|-----|-----|-----|-----|
| 0 | Off | Absolute/Home (Rectangular) | Red/White Blades (Yellow/Black Distant)
| 1 | Red | Permissive/ABS (Pointed) | Yellow/Black Blades (CNW Green/Red/White Distant)
| 2 | Flashing Red | Distant (Fishtail) |
| 3 | Lunar | Special (Rounded) |
| 4 | Yellow |
| 5 | Flashing Yellow |
| 6 | Green |
| 7 | Flashing Green |

*Follows the Trakpak3 [Standard Color Arrangement (SCA)](https://github.com/MagnumMacKivler/trakpak3/wiki/Trakpak3-Standard-Color-Arrangement)

**Animation:**

Sequence Name: `range`

| Anim Cycle | Meaning | Appropriate Spectacle Colors |
|---|---|---|
| 0.0 | Horizontal (0°) | Red, Flashing Red |
| 0.5 | Diagonal (45°) | Yellow, Flashing Yellow (ryg.mdl); or Lunar (rlg.mdl) |
| 1.0 | Vertical (90°) | Green, Flashing Green |