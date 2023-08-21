[Back to Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Signals)

Crossing Signals include lights, gates, etc. designed to warn pedestrians and motorists of oncoming trains at railroad crossings.

## Gated Posts/Cantilevers

`models/trakpak3_us/signals/xing/post_gated_rh.mdl` / `models/trakpak3_ca/signals/xing/post_gated_rh.mdl`

`models/trakpak3_us/signals/xing/post_gated_lh.mdl` / `models/trakpak3_ca/signals/xing/post_gated_lh.mdl`

`models/trakpak3_us/signals/xing/cantilever_rh.mdl` / `models/trakpak3_ca/signals/xing/cantilever_rh.mdl`

`models/trakpak3_us/signals/xing/cantilever_lh.mdl` / `models/trakpak3_ca/signals/xing/cantilever_lh.mdl`

Both the US and Canadian variants have the same options. The designators `rh` and `lh` are for Righthand and Lefthand.

### Bodygroups and Skins

| Option | Crossbuck (BG1) | Bell (BG2) | Gate Lights (BG3) | Gate Stripes (BG4) | Main Lights (BG5) | Skin |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | One Track | No Bell | None | Rectangular | Has Lights | Crosshatch Off |
| 1 | Two Tracks | Round Bell | Circular | Angled | No Lights | Fresnel Off |
| 2 | Three Tracks | Teardrop Bell | Flat | | | Hex Off |
| 3 | Four Tracks | Electronic Bell | | | | Crosshatch On |
| 4 | | | | | | Fresnel On |
| 5 | | | | | | Hex On |

## Gateless Posts / Griswold Signals

`models/trakpak3_us/signals/xing/post_lights.mdl` / `models/trakpak3_ca/signals/xing/post_lights.mdl`

`models/trakpak3_us/signals/xing/griswold.mdl` / `models/trakpak3_ca/signals/xing/griswold.mdl`

Both the US and Canadian variants have the same options. These are similar to the gated posts, but lack gates. The Griswold signals include a rotating Stop Sign banner.

### Bodygroups and Skins

| Option | Crossbuck (BG1) | Bell (BG2) | Skin |
| --- | --- | --- | --- |
| 0 | One Track | No Bell | Crosshatch Off |
| 1 | Two Tracks | Round Bell | Fresnel Off |
| 2 | Three Tracks | Teardrop Bell | Hex Off |
| 3 | Four Tracks | Electronic Bell | Crosshatch On |
| 4 | | | Fresnel On |
| 5 | | | Hex On |

## Simple Posts

`models/trakpak3_us/signals/xing/post_simple.mdl` / `models/trakpak3_ca/signals/xing/post_simple.mdl`

No lights, no gates, no bells, no problem. A wooden pole with some signs on it. The cheapest solution, for crossings with infrequent road vehicle traffic.

### Bodygroups

| Option | Crossbuck (BG1) | Stop Sign (BG2) |
| --- | --- | --- |
| 0 | One Track | None |
| 1 | Two Tracks | Stop Sign (English) |
| 2 | Three Tracks | Stop Sign (French) **(Canadian Variant Only)** |
| 3 | Four Tracks |

## Light Cluster

`models/trakpak3_us/signals/xing/lights.mdl` / `models/trakpak3_ca/signals/xing/lights.mdl`

These are a separate cluster of lights for you to attach however you please.

# Skins

| Option | Skin |
| --- | --- |
| 0 | Crosshatch Off |
| 1 | Fresnel Off |
| 2 | Hex Off |
| 3 | Crosshatch On |
| 4 | Fresnel On |
| 5 | Hex On |

## Crossbuck

`models/trakpak3_us/signals/xing/crossbuck.mdl`

The familiar X-shaped sign which indicates a railroad crossing.

# Skins

| Option | Skin |
| --- | --- |
| 0 | US "RAILROAD CROSSING" |
| 1 | Canadian Red/White X|

## Multi-Track Sign

`models/trakpak3_us/signals/xing/multitrack.mdl`

Placed below a crossbuck on a crossing gate to indicate the number of tracks, or removed if only one track is present. This is a separate model for nonstandard purposes.

# Bodygroups and Skins

| Option | Tracks (BG1) | Skin |
| --- | --- | --- |
| 0 | Two Tracks | US |
| 1 | Three Tracks | Canadian |
| 2 | Four Tracks |