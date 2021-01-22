[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

Trakpak3 track sets can have a staggering number of models. This guide will go through how to find the piece you need by name.

## Picking a Track Pack

Before you can select a track piece, you need to know what track pack you'll be looking in. Trakpak3 track packs are usually grouped by gauge, but there can be other groups as well. For example, RSG tracks can be found in `models\trakpak3_rsg`, but RSG *bridge* tracks can be found in `models\trakpak3_rsg_bridge`, and RSG *guard* rails in `models\trakpak3_rsg_guard`. Remember that Hammer's model browser uses backslashes ( \ ) to delineate folders.

## Deciphering Codes

### Direction

### Grade

### Endpoint Dimensions

## The Main Track Groups

* `straights`: Straight track.
* `arcs`: Arc curves.
* `banked`: Banked arc curves.
* `bends`: Bezier curves which start and end in the same direction (parallel).
* `dynamics`: Bezier curves which start and end in different directions.
* `diamonds`: Intersections between two tracks.
* `switches`: Switches.
* `spl`: Short for "Special", this can contain bridges, bumpers, turntables, etc.

### Straights

`straights\s1024_0fw_0pg_+1024x00000x0000.mdl`

The breakdown of a straight piece of track is as follows:

* `s` for "straight",
* `1024` for the "length" (may be physically longer for diagonal track),
* `_0fw` for the direction,
* `_0pg` for the percent grade,
* `_+1024x00000x0000` for the endpoint dimensions.

### Arcs

`arcs\r2048\a0fw_2lt_left_146pg_+1056x-0256x+016up.mdl`

The breakdown of an arc curve is as follows:

* `r2048\` for the radius (subfolder),
* `a` for "arc",
* `0fw` for the starting direction,
* `_2lt` for the ending direction,
* `_left` for the relative direction of the curve (as seen by the train),
* `_146pg` for the percent grade,
* `_+1056x-0256x+016up` for the endpoint dimensions.

### Banked Arcs

`banked\r2048\ab0fw_8lt_left_0pg_fb_+2048x-2048x0000.mdl`

The breakdown of a banked arc curve is as follows:

* `r2048\` for the radius (subfolder),
* `ab` for "Arc, Banked",
* `0fw` for the starting direction,
* `_8lt` for the ending direction,
* `_left` for the relative direction of the curve (as seen by the train),
* `_0pg` for the percent grade,
* `_f` for the starting bank state (f for "flat", b for "banked"),
* `b` for the ending bank state,
* `_+2048x-2048x0000` for the endpoint dimensions.

### Bends

`bends\b1lt_left_minr4096_226pg_+2000x-0704x+048up.mdl`

The breakdown of a bezier bend curve is as follows:

* `b` for "Bend",
* `1lt` for the starting and ending directions,
* `_left` for the relative direction of the curve (as seen by the train),
* `_minr4096` for the estimated minimum curve radius,
* `_226pg` for the percent grade,
* `_+2000x-0704x+048up` for the endpoint dimensions.

### Dynamics

`(To do once I actually have an example)`

* `d` for "Dynamic Bezier",
* ` ` for the starting direction,
* ` ` for the ending direction,
* ` ` for the relative direction of the curve (as seen by the train),
* ` ` for the estimated minimum curve radius,
* ` ` for the percent grade,
* `_ x x ` for the endpoint dimensions.

### Diamonds