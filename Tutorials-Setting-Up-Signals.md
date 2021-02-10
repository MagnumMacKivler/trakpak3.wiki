[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

[Back to Adding Signals To Your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

# Setting Up Signals (Signal Blocks, Signals, and Interlockings)

Once you have your track laid out and a [Signal System defined](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Signal-System-with-SigEdit), you can start placing the Hammer entities necessary to make the signals work. This is probably the most complicated subprocess for making a map work, so we'll break it up further into smaller subsections.

* Signal Blocks
* The Signals Themselves
* Interlockings (Path Loaders)
* Multi-Block Single Track

## Signal Blocks

The backbone of all signaling systems is the signal block. The purpose of a signal block is to detect the presence of a train in a given length of track and inform the rest of the signal system so they can convey the proper information to the engineer. Signal blocks are either occupied or clear, making them a simple boolean indicator of a train on the track. A signal system is only worth scrap if it can't stop two trains from hitting each other, so it follows naturally that these should be the first things you set up in your map.

In the real world, block occupancy is checked using a track circuit, which uses the solid metal axles of the train to short a relay coil between the two rails. In Trakpak3, however, the entity responsible for checking the blocks is the `tp3_signal_block`.

![signal block sprite and keyvalues](https://i.imgur.com/uXiEKoh.png)

To place signal blocks in Hammer:

1. Spawn a point entity and open its properties, then change the class to `tp3_signal_block`.

2. Give it a descriptive and unique name. 

3. Change the other keyvalues as required. Most of these can be left alone, though you might need to adjust the Trace Height, Width, and Offset if you're using a track gauge that's significantly different from RSG.

The Start Mode keyvalue should probably be left as Automatic, though if for some reason you want a block that always shows up as "Occupied" (until told otherwise with Hammer inputs), change that to Force Occupied or Force Clear.

The Scan Speed keyvalue can be left alone now and adjusted later (if needed).