[Back to Switch Stands](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Switch-Stands)

Hand-throw stands are commonly found in yards, sidings, service tracks, and even mainlines when the cost of installing remote-controlled power switch machines can't be justified.

## Bethlehem Steel 51A

`models/trakpak3_us/switchstands/bethlehem_51a_right.mdl`

`models/trakpak3_us/switchstands/bethlehem_51a_left.mdl`

These switch stands are named _left and _right depending on which way the switch will go when thrown to the Reverse position. In Hammer, the Top-Down 2D view should show a small chevron that indicates the throw direction.

### Bodygroups, Animations, and Skins:

| Option | Target (BG1) | Lever (BG2) | Ties (BG3) | Connecting Rod (BG4) | Skin (Steel Targets) | Skin (Derail Flag) | Skin (Switch Cube) |
|---|---|---|---|---|---|---|---|
| 0 | Single Circle | Block Handle | Wood | Show Connecting Rod | White/Red | Blue 'Derail' | Straight/Curve with Red Reverse |
| 1 | Double Circle | Ball Handle | Concrete | Hide Connecting Rod | White/Yellow | Blue 'D' | Straight/Curve with Curve Reverse |
| 2 | Rectangle | Ergonomic "Bow" Handle | No Ties | - | Green/Red | Purple 'Derail' | Curve/Curve with Curve Reverse |
| 3 | Pattern F (Percent) | - | - | - | Green/Yellow | Purple 'D' | Derail/Straight (Text) |
| 4 | Arrow | - | - | - | - | - | Derail/Straight (D) |
| 5 | Lantern |
| 6 | Switch Cube (RH)* |
| 7 | Switch Cube (LH)* |
| 8 | Derail Flag |

*RH and LH are "Righthand" and "Lefthand" relative to the facing direction of the switch.

### Model Animations

| Sequence | Description |
|---|---|
| idle | Alias of idle_closed |
| idle_close | Lever stays in NORMAL position. |
| idle_open | Lever stays in REVERSE position. |
| throw_open | Lever moves from NORMAL to REVERSE. |
| throw_close | Lever moves from REVERSE to NORMAL. |

All switch stands should have this animation setup.

## RACOR 112E

`models/trakpak3_us/switchstands/racor_112e_left.mdl`

`models/trakpak3_us/switchstands/racor_112e_right.mdl`

These switch stands are identical to the Bethlehem Steel 51A above, except that they lack a bodygroup for changing the lever.

### Bodygroups, Animations, and Skins:

| Option | Target (BG1) | Lever (Placeholder) (BG2) | Ties (BG3) | Connecting Rod (BG4) | Skin (Steel Targets) | Skin (Derail Flag) | Skin (Switch Cube) |
|---|---|---|---|---|---|---|---|
| 0 | Single Circle | - | Wood | Show Connecting Rod | White/Red | Blue 'Derail' | Straight/Curve with Red Reverse |
| 1 | Double Circle | - | Concrete | Hide Connecting Rod | White/Yellow | Blue 'D' | Straight/Curve with Curve Reverse |
| 2 | Rectangle | - | No Ties | - | Green/Red | Purple 'Derail' | Curve/Curve with Curve Reverse |
| 3 | Pattern F (Percent) | - | - | - | Green/Yellow | Purple 'D' | Straight/Derail (Text) |
| 4 | Arrow | - | - | - | - | - | Straight/Derail (D) |
| 5 | Lantern |
| 6 | Switch Cube (RH)* |
| 7 | Switch Cube (LH)* |
| 8 | Derail Flag |

*RH and LH are "Righthand" and "Lefthand" relative to the facing direction of the switch.

### Model Animations

| Sequence | Description |
|---|---|
| idle | Alias of idle_closed |
| idle_close | Lever stays in NORMAL position. |
| idle_open | Lever stays in REVERSE position. |
| throw_open | Lever moves from NORMAL to REVERSE. |
| throw_close | Lever moves from REVERSE to NORMAL. |

All switch stands should have this animation setup.