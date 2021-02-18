[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

[Back to Adding Signals To Your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

# Setting Up Signals (Signal Blocks, Signals, and Interlockings)

Once you have your track laid out and a [Signal System defined](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Signal-System-with-SigEdit), you can start placing the Hammer entities necessary to make the signals work. This is probably the most complicated subprocess for making a map work, so we'll break it up further into smaller subsections.

* Signal Blocks and Interlockings
* The Signals Themselves
* Path Loaders

## Signal Blocks and Interlockings

The backbone of all signaling systems is the signal block. The purpose of a signal block is to detect the presence of a train in a given length of track and inform the rest of the signal system so they can convey the proper information to the engineer. Signal blocks are either occupied or clear, making them a simple boolean indicator of a train on the track. A signal system is only worth scrap if it can't stop two trains from hitting each other, so it follows naturally that these should be the first things you set up in your map.

In the real world, block occupancy is checked using a track circuit, which uses the solid metal axles of the train to short a relay coil between the two rails. In Trakpak3, however, the entity responsible for checking the blocks is the `tp3_signal_block`.

![signal block sprite and keyvalues](https://i.imgur.com/uXiEKoh.png)

To place signal blocks in Hammer:

1. Spawn a point entity and open its properties, then change the class to `tp3_signal_block`.

2. Give it a descriptive and unique name. 

3. Change the other keyvalues as required. Most of these can be left alone, though you might need to adjust the Trace Height, Width, and Offset if you're using a track gauge that's significantly different from RSG.

The Starting Mode keyvalue should probably be left as Automatic, though if for some reason you want a block that always shows up as "Occupied" or "Clear" (until told otherwise with Hammer inputs), change that to Force Occupied or Force Clear.

The Scan Speed keyvalue can be left alone now and adjusted later (if needed).

**Note: The location of the entity in Hammer matters! Later on, when you're setting up the block bounds in-game, you'll have to "select" the normally-invisible `tp3_signal_block` entities based on their physical location in the world. Just make sure they are in logical places so you can tell which stretch of track they will apply to!**

While you don't set the exact bounds of the signal blocks in Hammer, you should have a general idea of where you want them to start and end. You are going to need a separate `tp3_signal_block` entity for every separate stretch of track you want to be protected by them. I'll cover some general rules about signal blocks first, then move on to some common examples later.

### Signal Blocks - Rules of Thumb

In general, signal blocks:

* Are long enough to fit an entire train without it overlapping onto other blocks.
* Cover only static track (no switches, movable bridges, etc.). If non-static track is within the block limit, special rules usually apply.
* Are protected by signals for both entry and exit - Trains can't enter or leave a block without having a signal indication that authorizes it.
* Are limited to only one train at a time. Under normal circumstances, trains are forbidden from entering an occupied block at anything more than the slowest speed in the rulebook, typically Restricted speed (in other words, the signals are "Permissive" and not "Absolute").

### Interlockings

Generally speaking, signal blocks exist between interlockings. What is an interlocking, you ask? For the purposes of Gmod railroading, an interlocking can be defined as a group of switches on through-track (typically mainlines) that are protected by signals. In modern times, interlockings are sometimes called Control Points (or CPs).

Compared to signal blocks, interlockings:

* May be as small or as large as needed.
* Cover non-static track (at bare minimum, a single switch can be considered an interlocking), and static track as required.
* Are protected by signals for entry. Some interlockings (such as passing sidings) have signal blocks, and therefore also have exit signals.
* Can contain multiple trains, but only if the switches are set such that the two trains cannot collide. Unlike some signal blocks, Trains are not allowed to enter an interlocking if the signals disallow it (in other words, the entry and exit signals are "Absolute" and not "Permissive").

Trains are only allowed to move through interlockings if the signals allow it, and aren't allowed to change switches or reverse direction until they move to somewhere they can be governed by signals again. Typically, that means trains have to pass all the way through the interlocking. Sometimes, as is the case with passing sidings, the main and passing tracks and the switches are considered one interlocking, but the signals on the main and passing tracks are okay for trains to stop or reverse in.

Now, on to some examples.

### Single Track with One Block

The simplest example of a signal block is a length of single track in between two interlockings. The signal block ensures there's only one train on the single track, thus preventing head-on collisions.

![Single Single](https://i.imgur.com/9jdmWan.png)

In these diagrams, the red signals are Absolute signals (can't be passed if showing a Stop indication), and the green signals are Permissive signals (Stop is actually Stop And Proceed). In this example, all the signals are Absolute because they protect interlockings (the black tracks).

### Single Track with Multiple Blocks

The previous example is a good illustrator of how signal blocks work, but suppose your stretch of single track was longer? Long enough to fit multiple trains, even? You wouldn't want to have one signal block for the whole length of track, because there's no reason why you couldn't have multiple trains follow each other in the same direction.

![Single Multiple](https://i.imgur.com/HsRi0nF.png)

By splitting the long single track into multiple blocks, you can have just as many trains on the single track, going in the same direction! Note how the signals in between the blocks are Permissive? Trains following one another in the same direction can enter the block (at a safe, slow speed) even if the signal is showing a Stop [And Proceed] indication, because it's reasonable to expect the train ahead to get moving again.

### Passing Siding

Occasionally in between lengths of single track, you should have passing sidings or double track to allow trains moving in opposite directions to pass each other. A passing siding is effectively two independent single tracks next to each other, with one designated the "main" and the other for "passing".

![Passing Siding](https://i.imgur.com/o8n4z8b.png)

### Double Track (One-Way)

While passing sidings require coordination (by timetable or dispatcher) to let multiple trains through, double track can let many trains through while requiring coordination only at the ends. In this example, the tracks are set up for Right-Hand Running (RHR), meaning trains are not (normally) allowed to proceed on the lefthand track.

![Double RHR](https://i.imgur.com/KW9umsa.png)

### Double Track (Two-Way)

Two-Way (or ambidextrous) double track is usually set up for one-way running, but has the flexibility to allow for irregular circumstances that one-way double track can't handle. Two-Way double track is functionally the same as two multi-block single track segments side by side.

![Double Ambi](https://i.imgur.com/F7rATpr.png)

### Crossover with Junction

This example shows a typical pair of crossovers with a junction that goes off somewhere else. The interlocking is flanked by two-way double track on both ends.

![Crossover](https://i.imgur.com/jP8etAO.png)

### Double x Single Track Diamond

While most of the previous examples have been simple, requiring no additional entities besides the tp3_signal_blocks, interlockings that must be covered by signal blocks present a problem. Normally, the signals monitor only one tp3_signal_block at a time. In some interlockings, such as a diamond - which are effectively two main lines that must coordinate between each other to prevent collisions - the signals must monitor multiple blocks at once. The solution to this is the `tp3_logic_gate` entity, which behaves like a tp3_signal_block in every way except instead of scanning tracks, it monitors the states of other signal blocks or logic gates and outputs an occupancy state based on the logical combination of them.