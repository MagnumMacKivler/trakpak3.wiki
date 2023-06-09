[Back to Gmod Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Ingame)

[Back to Adding Signals To Your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

[PREVIOUS Tutorial: Placing Signals in Hammer](https://github.com/MagnumMacKivler/trakpak3/wiki/Placing-Signals-in-Hammer) | [NEXT Tutorial: Creating a Dispatch Board with DispEdit](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit)

This tutorial will teach you how to finish up the signal installation process, using Trakpak3's custom node and path editing tools.

# Table of Contents

[Table of Contents](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#introduction)

[The Node Editor Tool](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-node-editor-tool)

+ [Place Nodes](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#place-nodes)

[The Node Chainer Tool](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-node-chainer-tool)

[The Path Configurator Tool](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-path-configurator-tool)

+ [The First Junction Signal](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-first-junction-signal)
+ [The Home Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-home-signals)
+ [The Second Junction Signal](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#the-second-junction-signal)

[Install the Node and Path Config Files](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#install-the-node-and-path-config-files)

[Testing the Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Place-Nodes-and-Configure-Paths#testing-the-signals)

# Introduction

If you haven't been following along with the previous two tutorials in the series, I recommend you read up on them before going through this tutorial, since it uses the same example signal system and test map.

Behold, the test map: signal_tutorial.bsp!

![Imgur](https://i.imgur.com/6Q4t6pF.png)

You may notice that the ABS signals are lit up, but the Junction signals are dark. That's because they still need some in-game setup in order to work.

# The Node Editor Tool

The first thing you'll want to do is find the Trakpak3 tools... they are located in the "Trakpak3 Dev Tools" category. Once you find them, select the `Node Editor` tool.

![Imgur](https://i.imgur.com/TNnuOny.png)

![Imgur](https://i.imgur.com/7gRSFbW.png)

Immediately upon selecting the tool, you should notice a few things have appeared:
+ A blue wireframe box where you are aiming. This is a preview of the nodes that the tools place.
+ Yellow wireframe spheres sticking out of the ground. These are projections of where the tp3_signal_block entities are in the map.
+ White boxes with red, green, and blue axes in them, on the tracks. These are the signals' `Cab Signal Pos`itions.

There are some sliders in the tool menu, but you can leave them alone for now.

The Node Editor allows you to place, move, and delete Track Nodes. Track Nodes are 3D boxes that will eventually be chained together to tell the tp3_signal_blocks how to actually look for trains.

## Place Nodes

Start placing nodes onto the track.  We'll start at the single track area, placing nodes right next to the signals, in between the Cab Signal Positions. Make sure there's a good amount of space between them and the white Cab Signal Position boxes.

+ Left click to place a new node.
+ Right click inside the sphere of an existing node to select it. Left click somewhere to move that node, or right click outside it to deselect it.
+ Reload to delete a node.

![Imgur](https://i.imgur.com/r1dAbBL.png)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/63d6a8b9-7d48-4a9a-8560-c6f55aec29d8)

If your map has curves (Of course it will, I stupidly forgot to add any to the actual test map and at this point I don't want to go back and edit everything again), place nodes on them like in the below picture. You don't need a whole lot of them, just enough so that if you were to drag one node in a straight line to the next, it will always touch the correct track and won't overlap with the parallel tracks.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/68705df2-9090-4ab7-aefa-074570a040b6)

Next, we're going to chain the nodes together and assign a tp3_signal_block to them. But first, go ahead and hit the "Save Node File" button in the tool menu. Press Save again when the dialog box pops up.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/904a06ba-4661-4765-96b5-e117284c6131)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/f797da29-67a3-4079-a823-fd2be2e64d20)

# The Node Chainer Tool

The Node Chainer Tool is responsible for linking tp3_signal_blocks to sequences of nodes. Nodes can be used by multiple blocks at once.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/5ad9af83-505b-41ec-9650-221bae342fce)

Left click inside the first of the yellow wireframe spheres (a tp3_signal_block) to select it.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d6c4ca65-bb70-4e22-9a11-aa855ff14ca5)

Now, any nodes you select will be added to that block's node chain. Order is important! Select the first node, then the second.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a5720d75-0f55-48ba-8ebd-1defb4bb4a8e)

Once finished, left click on the ground somewhere to deselect the node chain. One down, many to go! If you want to clear a block's node chain, press Reload while aiming at a block's wireframe sphere.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/567e04b3-9c00-40a9-aaaa-6bd7e6234ae3)

Repeat the process for the next block, and so on. Remember, multiple blocks can reference the same nodes!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/26907c1d-9c4e-45c0-a1d2-32a7b16cf5c6)

Short gaps like these are okay, so you don't need to set up blocks over the Junctions.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/cd995169-5c7c-4b5e-84ea-b74ba995ebe5)

This is how you'd link up the nodes on curves. The more nodes in a chain, the longer it takes the block to fully cycle (the default rate is 10 scans per second), but really don't worry about making blocks with a few dozen nodes in them.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/38804119-a31e-4585-877f-e9cd3ab7311c)

The nodes on the outside track here get a little close to the inside track, so we will move them out a little bit with the Node Editor tool.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d3355cda-6eca-4182-96d9-83c7f29c4993)

Looking better!

And of course, don't forget to save!

Next, we'll start setting up Junction Signals using the Path Configurator tool.

# The Path Configurator Tool

The Path Configurator tool is used to set up all the different switch, block, and next signal combinations that Junction Signals need to function.

## The First Junction Signal

Select the Path Configurator Tool, then left click the tp3_signal_master on the first Junction Signal.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/14244aad-9c2c-4ef1-92fd-0d87943ad062)

A wild Menu appeared!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d59fae07-f831-4afa-a5d0-0cf856aae091)

In the menu, you're going to want to Add a Path for each possible path through the Junction. Since this junction is a single switch with two possible ways to go, we're going to need 2 Paths, so press the "Add Path" button twice.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/0aab915d-ac9d-4b82-97cb-b454720286c9)

Now, select Path 1, and close the window. You'll notice a few more visual elements have appeared...

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/7c8c3b62-0819-40c9-aec9-ff78e8ad6a4b)

+ The signal now has some labels on it to help you keep track of which path we're configuring.
+ The blue boxes are tp3_signal_blocks.

Click on the switch, or the switch stand. A label will appear on it, in green, with an "N" for "Normal" (the default position of the switch). You can click it again to change it to a yellow "R" for "Reverse" (the thrown position of the switch) and again to deselect it, but we want it to be Normal for this path. This tells the signal that Path 1, the main path through the Junction, will be active when that switch is in the Normal position.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/14f1d609-29bc-472a-a1c4-97140d3bf8b2)

Now, noclip into the blue cube that marks the tp3_signal_block for the track ahead. It should turn Cyan once you're inside. When this happens, left click anywhere on the ground to select the block. This tells the signal that when Path 1 is active, it should be monitoring this tp3_signal_block.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d1d0c0ba-c85c-4adf-88b9-96244fcfbeae)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/8861f3bd-3f45-46c8-bc4a-d569a7ab4148)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/49a30a54-bc2f-4461-a8ee-d286c85d4bbd)

Lastly, go to the next tp3_signal_master that a train would encounter after taking that path, and left click it. This tells the signal that when Path 1 is active, it should be monitoring that Next Signal.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/02a31ed2-3911-40bd-835b-35afc2fff69a)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/9210d9c7-4e6a-4e0b-a1d8-6f8e0d9da404)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/2f017792-1476-46e3-8342-e53cb77a731a)

That's all the setup for just the first path!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/186d3f97-3681-477b-b5cc-d882a6ff84fd)

 Now reopen that menu again by right clicking somewhere, and select Path 2. Repeat the process we just went through, except this time we want the switch to be Reverse, and the tp3_signal_block and Next Signal will be down the diverging path.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/0924441b-594a-42e5-ae13-f4006a4766ff)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a4348a43-69ee-4104-9433-f52ba2c29cfd)

Now, there's one more thing we need to do for this Diverging path. In the menu, did you notice the Path Speed combo box and the Diverging checkbox? Make sure the Diverging checkbox is checked, and set the Path Speed to MEDIUM. This will make the signal display a Medium speed indication when lined for that route.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/716ac48c-9163-41ff-85c7-4a17cd015535)

Once we're done, hit Reload to deselect the signal.

Don't forget to save! The path configs are saved in a separate file from the nodes, but the interface is pretty much the same.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/13b49896-c5cc-4e63-9eed-02525a5da029)

## The Home Signals

The two signals on the other side of the switch also need paths configured in order to work! Unlike the first Junction signal, though, these only need one path each.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/fbbc5ee0-d908-47df-be1a-7557caec2195)

Now you might be thinking, what happens to that signal when the switch is in the Reverse position? When none of the defined paths are true, the signal will default to a condition where the Route Speed is 0 (STOP/DANGER) and the block is Occupied--regardless of whether there is a block set up or not. In a properly-designed system, this should produce an absolute Stop signal.

The home signal on the diverging path gets the same treatment, but of course the switch must be in the Reverse position, the Path Speed is Medium, and the divergence is Diverging.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/1027fb16-832b-4221-8548-5847fffcb443)

## The Second Junction Signal

Now, let's move on to the second Junction Signal. This one has not two, but three paths it can take.

Because the main path requires both the switches to be in the Normal position, they must both be selected:

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/6fc14e01-bea1-4611-925a-31168826bda1)

The second path, as expected, needs the first switch in Normal and the second switch in Reverse.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/b9deb4da-8ad8-4221-93ec-e58e1c961d96)

The third path, into dark territory, is a special case. Only the first switch needs to be selected (Reverse) because no matter what the second switch is, the train will always go down Path 3. There is also no block or next signal selected, because they don't exist--it is "dark" territory, after all. On other signal systems, you would probably want to make the Path Speed RESTRICTED, so that the signal gives a Restricting or Stop-and-Proceed indication... but the Delaware and Hudson signals we modeled don't quite support that (only ABS signals can display Stop and Proceed), so the most restrictive speed we can give it is Medium.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d6d15292-09e4-4916-9d90-b36e5e348e31)

The path configurations for the home signals opposite the Junction Signal work much as you'd expect.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d3009bb9-6f01-4246-8379-597d41b9fcc4)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/c1a02c76-1ca0-402a-9312-939b4e987efb)

The righthand searchlight signal here probably should have been a 2-headed signal, oops. We'll just say it's a full speed path so it doesn't display a red all the time.

See, even the masters make mistakes when setting this stuff up... If you find you need to go back and correct something, don't fret! Just save your node and/or path configurator files, fix the error in the map, and load them up next time you launch the map! All the data is stored based on entity names, so even if the entity IDs change, everything still works. **This is why it is so critically important that all Trakpak3 entities have unique names.**

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/442905a0-9a1c-40c7-818a-2b65c53aaaa4)

# Install the Node and Path Config Files

Similar to how we installed the Signal System Config earlier, we must now make new subfolders in the `lua\trakpak3` directory we created before. These subfolders will be called "nodes" and "pathconfig".

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/4d98ccb5-2e89-40f9-8760-6b143b59b346)

Now, we have to copy the appropriate file from the `data\trakpak3\nodes` folder over into the `lua\trakpak3\nodes` folder, and the file from the `data\trakpak3\pathconfig` folder into the `lua\trakpak3\pathconfig` folder. Change both files to .lua.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/69cf6ad7-128d-4fcc-bb41-6d6f5fad05eb)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/34692fb4-abdf-4f54-981c-116dd60b5592)

And with that, the map should be ready to test!

# Testing the Signals

Reload the map, and as they say in New York City... Badda Bing!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/0594c03e-0302-482c-ae59-cf62e1f1185b)

Have fun playing with the signals, seeing how they respond. If you want to get an idea for how the signal block detection works, you can type `tp3_showhulls` (or `tp3_showhulls 2` for an even more detailed view), to see the blocks and how they respond to trains (props) in their way.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/84dd5957-73d2-4689-975f-65566a19c886)

Another command you may find interesting is `tp3_signal_vision`. You're going to want to bind this to a key... `bind h +tp3_signal_vision` will make it so it will turn on when you hold down the key, and turn off when you release it. Signal Vision shows you the name, description, and speed of each signal you look at, so it makes a great aid for people who aren't familiar with whatever signals the map uses.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/521b98a7-ecaf-49ba-8124-f28ccfc76a14)

That's all there is to basic signal setup! Have fun!