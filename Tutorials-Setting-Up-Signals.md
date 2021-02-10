[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

[Back to Adding Signals To Your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

# Setting Up Signals (Signal Blocks, Signals, and Interlockings)

Once you have your track laid out and a [Signal System defined](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Signal-System-with-SigEdit), you can start placing the Hammer entities necessary to make the signals work. This is probably the most complicated subprocess for making a map work, so we'll break it up further into smaller subsections.

* Signal Blocks and Interlockings
* The Signals Themselves
* Path Loaders
* Multi-Block Single Track

## Signal Blocks and Interlockings

The backbone of all signaling systems is the signal block. The purpose of a signal block is to detect the presence of a train in a given length of track and inform the rest of the signal system so they can convey the proper information to the engineer. Signal blocks are either occupied or clear, making them a simple boolean indicator of a train on the track. A signal system is only worth scrap if it can't stop two trains from hitting each other, so it follows naturally that these should be the first things you set up in your map.

In the real world, block occupancy is checked using a track circuit, which uses the solid metal axles of the train to short a relay coil between the two rails. In Trakpak3, however, the entity responsible for checking the blocks is the `tp3_signal_block`.

![signal block sprite and keyvalues](https://i.imgur.com/uXiEKoh.png)

To place signal blocks in Hammer:

1. Spawn a point entity and open its properties, then change the class to `tp3_signal_block`.

2. Give it a descriptive and unique name. 

3. Change the other keyvalues as required. Most of these can be left alone, though you might need to adjust the Trace Height, Width, and Offset if you're using a track gauge that's significantly different from RSG.

The Starting Mode keyvalue should probably be left as Automatic, though if for some reason you want a block that always shows up as "Occupied" (until told otherwise with Hammer inputs), change that to Force Occupied or Force Clear.

The Scan Speed keyvalue can be left alone now and adjusted later (if needed).

**Note: The location of the entity in Hammer matters! Later on, when you're setting up the block bounds in-game, you'll have to "select" the normally-invisible `tp3_signal_block` entities based on their physical location in the world. Just make sure they are in logical places so you can tell which stretch of track they will apply to!**

While you don't set the exact bounds of the signal blocks in Hammer, you should have a general idea of where you want them to start and end. You are going to need a separate `tp3_signal_block` entity for every separate stretch of track you want to be protected by them. I'll cover some general rules about signal blocks first, then move on to some common examples later.

### Signal Blocks - Rules of Thumb

In general, signal blocks:

* Are long enough to fit an entire train without it overlapping onto other blocks.
* Cover only static track (no switches, movable bridges, etc.). If non-static track is within the block limit, special rules usually apply.
* Are protected by signals for both entry and exit - Trains can't enter or leave a block without having a signal indication that authorizes it.
* Are limited to only one train at a time. Under normal circumstances, trains are forbidden from entering an occupied block at anything more than the slowest speed in the rulebook (typically Restricted speed).

### Interlockings

Generally speaking, signal blocks exist between interlockings. What is an interlocking, you ask? For the purposes of Gmod railroading, an interlocking can be defined as a group of switches on through-track (typically mainlines) that are protected by signals. In modern times, interlockings are sometimes called Control Points (or CPs).

Compared to signal blocks, interlockings:

* May be as small or as large as needed.
* Cover non-static track (at bare minimum, a single switch can be considered an interlocking), and static track as required.
* Are protected by signals for entry. Some interlockings (such as passing sidings) have signal blocks, and therefore also have exit signals.
* Can contain multiple trains, but only if the switches are set such that the two trains cannot collide. Unlike some signal blocks, Trains are not allowed to enter an interlocking if the signals disallow it (in other words, the entry and exit signals are "Absolute" and not "Permissive").

Trains are only allowed to move through interlockings if the signals allow it, and aren't allowed to change switches or reverse direction until they move to somewhere they can be governed by signals again. Typically, that means trains have to pass all the way through the interlocking. Sometimes, as is the case with passing sidings, the main and passing tracks and the switches are considered one interlocking, but the signals on the main and passing tracks are okay for trains to stop or reverse in.

Now, on to some examples.

### Single Track (Basic)

The simplest example of a signal block is a length of single track in between two interlockings. The signal block ensures there's only one train on the single track, thus preventing head-on collisions.