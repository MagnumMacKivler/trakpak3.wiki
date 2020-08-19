# SNAGROAR
(Simplified North American Gmod Railroad Operations And Rules)

**Page is heavy WIP**

SNAGROAR is a list of operating rules that can be used on North American maps featuring Trakpak3. SNAGROAR is not based exclusively off any real rulebook; instead, it condenses as many generic, universal rules into a system that is easy to follow in Garry's Mod.

Unofficially, SNAGROAR is the rule system used by the Appalachia Northern Railroad.

## Units of Measure
SNAGROAR uses player scale for all measurements and calculations. Player Scale is defined as follows:

`1 Hammer Unit (Source Unit) = 1 Inch`

That means 1 foot = 12 Inches = 12 Hammer Units.

Speeds are expressed in Miles per Hour (MPH).

`1 MPH = 17.6 Hammer Units per Second.`

Additionally, you can convert from World Scale to Player Scale by applying conversion factors. Distances and Speeds using a "Real world" unit (Inches, Feet, MPH, Etc.) uses a factor of 3/4 (or 4/3). For Example,

```
1 Inch (Player Scale) = 3/4 (0.75) Inches (World Scale)
1 Inch (World Scale) = 4/3 (1.3333) Inches (Player Scale)
1 MPH (Player Scale) = 3/4 (0.75) MPH (World Scale)
```

Distance in Hammer Units does not require a conversion factor, because Hammer Units are the base unit for both scales.

`1 Hammer Unit (Player Scale) = 1 Hammer Unit (World Scale)`

## Tracks and Blocks

### What is a Block?

A Block is defined as a length of track, inside which only one train is allowed. A block is considered occupied if there is a train at any point along its length. Signals usually protect entry into a block, preventing other trains from entering if the block is occupied. Blocks can be put together in series or in parallel to increase the number of trains the route can support, but there is a limit - ideally, blocks should be long enough for entire trains to fit into them without overlapping with other blocks.

### Single Track

Single track consists of a single set of rails, and is almost always bi-directional (two-way). For single-track sections of short or medium length, only one signal block should be used. For longer sections, it is sometimes advisable to split the track up into multiple blocks, though this increases the complexity of the system as additional logic must be installed to disallow trains traveling in opposite directions.

### Double Track (Handed)

Double Track is the most common mainline trackage type in Garry's Mod. Double track consists of two parallel sets of rails. On a Left-Handed or Right-Handed double track system, each of the rails allows traffic in only one direction. In a Right-Handed (RHR) system, trains use the right-hand track to travel forward. Conversely, on a Left-Handed (LHR) system, trains use the left-hand track to travel forward. RHR Double Track is the preferred system for SNAGROAR.

Blocks on Handed Double Track systems are often numerous, allowing a very high traffic volume.

### Double Track (Priority)

Priority Double Track is different from Left-Handed or Right-Handed Double Track in that one track has priority over the other; if possible, all trains will use the high-priority track. Otherwise (for example if the high-priority track is occupied), the train will be forced to use the low-priority track. Priority track is ideal for passing sidings; the high-priority "main" track allows trains through at high speed while the low-priority "passing" track can be used to store trains waiting for the track up ahead to clear--or allow a faster train to overtake. Because Priority track behaves similarly to two parallel single track segments, the guidelines regarding blocks is similar: generally, each track should get only one block from one end to the other. For that reason, long stretches of double track are better off as Left-Handed or Right-Handed, rather than Priority.

### Double Track (CTC)

CTC (Centralized Traffic Control) Double Track is Double Track where both of the tracks are bi-directional and share equal priority. Because of the need of an independent controller (for example, a dispatcher) or a complex logic system to regulate traffic (and prevent collisions or traffic jams), CTC double track is seldom used in Garry's Mod.

### Multi Track

Trackage sporting three or more parallel tracks can have any combination of behaviors described above. A three-track mainline, for example, could feature two right-hand tracks and one left-hand, or have the two outer tracks be RHR high priority, with the middle track as a bi-directional low priority passing track.

## Speed Limits

Speed Limits for a stretch of track are denoted by a yellow, rectangular sign by the side of the tracks.

## Signal Indications

Signals in SNAGROAR are of a compound type, conveying both route and speed information. The aspects SNAGROAR uses are: