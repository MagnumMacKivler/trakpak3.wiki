[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

Trakpak3 track sets can have a staggering number of models. This guide will go through how to find the piece you need by name.

## Picking a Track Pack

Before you can select a track piece, you need to know what track pack you'll be looking in. Trakpak3 track packs are usually grouped by gauge, but there can be other groups as well. For example, RSG tracks can be found in `models\trakpak3_rsg`, but RSG *bridge* tracks can be found in `models\trakpak3_rsg_bridge`, and RSG *guard* rails in `models\trakpak3_rsg_guard`. Remember that Hammer's model browser uses backslashes ( \ ) to delineate folders.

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

`s1024_0fw_0pg_+1024x00000x0000.mdl`

The breakdown of a straight piece of track is as follows:

* `s` for "straight",
* `1024` for the "length" (may be longer for diagonal track),
* `_0fw` for the direction,
* `_0pg` for the percent grade,
* `_+1024` for the forward length,
* `x00000` for the right length,
* `x0000` for the height.
