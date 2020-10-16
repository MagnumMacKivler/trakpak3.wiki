[Back to Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Signals)

Type G signals, also known as "Tri-Lights", are a functionally identical alternative to standard [color light signals.](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Color-Light-Signals)

## High Signals

`models/trakpak3_us/signals/tri-light/rlyg.mdl`

`models/trakpak3_us/signals/tri-light/ryg.mdl`

`models/trakpak3_us/signals/tri-light/rlg.mdl`

`models/trakpak3_us/signals/tri-light/ryl.mdl`

`models/trakpak3_us/signals/tri-light/rg.mdl`

`models/trakpak3_us/signals/tri-light/yg.mdl`

`models/trakpak3_us/signals/tri-light/ry.mdl`

`models/trakpak3_us/signals/tri-light/x.mdl`

The model name describes the colors the signals can display; `r` for Red, `l` for Lunar, `y` for Yellow, `g` for Green, and `x` for Any. If a model can't display a color (e.g. ryg.mdl attempting to show Lunar), it will default to Off.

### Bodygroups:

| Option | Color (BG1)* | Disable Target (BG2) | Housing/Backing (BG3) |
|-----|-----|-----|----|
| 0 | Off | Yes Target | Rectangular Housing |
| 1 | Red | No Target | Cylindrical Housing^ |
| 2 | Flashing Red |
| 3 | Lunar |
| 4 | Yellow |
| 5 | Flashing Yellow |
| 6 | Green |
| 7 | Flashing Green |

*Follows the Trakpak3 [Standard Color Arrangement (SCA)](https://github.com/MagnumMacKivler/trakpak3/wiki/Trakpak3-Standard-Color-Arrangement)

^`rlyg.mdl` does not have a Cylindrical Housing option.