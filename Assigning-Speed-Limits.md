# Assigning Speed Limits

Speed limits on railroads are set by a large number of factors, but the chief one is the radius of curvature of the trackage. The tighter the curve, the slower a train must proceed through it to prevent derailments. Typically, speed limits are applied to long sections of track, so that engineers don't need to make frequent speed adjustments--trains are heavy, after all, and they can't speed up and slow down quickly. **For a given section of track, the speed limit should be such that a train traveling through it can safely traverse the tightest curve in that section without needing to slow down.** So, for example, if a section has one curve good for 30 MPH, one curve good for 40 MPH, and one curve good for 50 MPH, the entire section must be rated for 30 MPH.

## Quick & Dirty
Below some quick reference tables for the default principal Trakpak3 curve radii. Speed values are given in **Player Scale** MPH/KPH! KPH Values are calculated from the MPH values and rounded to the nearest 5. All track curve radii given are in hammer units (Player Scale inches) and assuming **non-superelevated** (not banked) curves.

### Natural Speed Limits
These are speed limits that will look and feel natural for each radius of curve.
| Radius | MPH | KPH |
| --- | --- | --- |
| r2048 | 30 | 50 |
| r3072 | 40 | 65 |
| r4096 | 50 | 80 |
| r6144 | 65 | 105 |
| r8192 | 80 | 130 |

### Maximum Safe Speed Limits
These are speed limits that are the highest a train can safely navigate a curve of the specified radius. There is an approximate +20MPH safety factor to these values, which allows for some pretty egregious overspeeding without running into issues (more on that below).
| Radius | MPH | KPH |
| --- | --- | --- |
| r2048 | 40 | 65 |
| r3072 | 50 | 80 |
| r4096 | 60 | 95 |
| r6144 | 80 | 130 |
| r8192 | 100 | 160 |

### Other Curve Radii

If you're trying to determine the speed limit of a double track radius (for example, r2240), use the speed limit of the associated principal radius (r2048 in this example). Parallel tracks running along the same right of way are usually rated for the same speed.

If you're trying to determine the speed limit of another radius, you can get a rough calculation by linear approximation.

`Max Safe Speed (MPH) = (Radius / 102.4) + 20`

![Imgur](https://i.imgur.com/s3Jlrc1.png)

## Where did I get these numbers from?

From science, of course!

### Method

I made a test map consisting of circular rings of track with curve radii 2048, 3072, 4096, 6144, and 8192 (the default principal radii available in Trakpak3 RSG). Then, a test train consisting of three cars (Magtrains 50' Boxcars on Magtrains Barber S2 trucks) was accelerated around each of the circular loops and the speed, in Player Scale MPH, was monitored. The approximate speed at which the train derailed was recorded.

### Hypothesis

