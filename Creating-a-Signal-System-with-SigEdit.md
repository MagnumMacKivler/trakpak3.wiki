## (WIP)
[Back to In-Game Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Ingame)

In this tutorial, we'll walk through how to create a simple signaling system using SigEdit, Trakpak3's in-game signal system editor.

# Getting Started

1. You're going to want to figure out what you want your signal system to look like.

In this example, we'll be replicating the [Signals of the Delaware and Hudson Railroad.](https://railroadsignals.us/rulebooks/dh/index.htm) If you're looking to replicate any existing signaling system, many North American signal systems can be found on [Railroadsignals.us](https://railroadsignals.us/). It's a great learning resource, too!

2. You're going to want to bind a key to the console command `tp3_signal_editor`.

I use the forward slash key ( `bind / tp3_signal_editor` ), but you can use any key you want, as long as it doesn't overlap with something else. Typing `bind <key>` (for example `bind /` ) will show what, if anything, is bound to that key.

# Create a New Signal System

Upon pressing the key for the first time, you should be greeted by a small window with a couple of buttons and a text box. 

![New/Load](https://i.imgur.com/2rOgPY7.png)

Since we're making a signal system from scratch, we're going to want to create a new one.

To create a new signal system, press `Create New`.

The text box can be used to load an existing signal system later. To load an existing signal system to edit:

1. Type the filename of the saved signal system (located in `garrysmod/data/trakpak3/signalsystems/` ) without the extension (no ".txt").
2. Press `Load Existing`.

# Create a Save

Immediately after you complete the last step, you should find yourself face to face a much larger window. Before we can start filling out information, it's important to set up a save in case you crash or need to work on this later.

1. Using the tabs at the top of the window, navigate to the `Save Signal System` window.
2. Type in a name for your signal system (avoid using nonstandard characters; it's a file name).
3. Hit the `Save Signal System` button.

If everything is successful, a chat message should appear, indicating that the file is saved correctly.

![Imgur](https://i.imgur.com/zXZGyN7.png)

It is recommended that you save frequently while making signal systems.

# Define Rules

Now that we have a basic save set up, we can start defining the list of rules that the signal system can display. Use the tabs at the top of the window to navigate to the `Define Rules` window.

![Imgur](https://i.imgur.com/zjtxhsf.png)

Each Rule we make corresponds to a signal indication from the railroad's rulebook. Looking at our D&H signal chart, we can see there are a total of 9 rules: Stop, Stop and Proceed, Medium Approach, Approach, Medium Approach Medium, Medium Clear, Advance Approach, Approach Medium, and Clear. Let's start from the most restrictive of the list and work our way up.

1. Start by typing the first rule name into the Rule Name box. In our example, the first rule name will be "Stop".
2. Click on the Signal Speed dropdown and select the signal speed. In our example, select "Stop/Danger" (See Note 1).
3. Type the rule's description into the Rule Description box. This is where you detail exactly what the signal means besides simply maximum permissible speed.
4. Select a Rule Color. For our example, we will choose "Red" (See Note 2).
5. Press `Add New Rule` and the rule will be added to the table above.
6. Repeat steps 1-5 for all the other rules your signal system will be using.

*Note 1: If a signal requires a train to stop (but then allows it to proceed, typically at restricted speed), then it's recommended to set the rule's Signal Speed to "Restricted" instead of "Stop/Danger".*

*Note 2: The Rule Color is **not** what the signal will show (we will configure that later). Instead, this is the color that the engineer will see when he/she uses Signal Vision to decode signals in-game.*

![Imgur](https://i.imgur.com/3645jio.png)

![Imgur](https://i.imgur.com/uyVdM04.png)

Some tips and tricks for defining rules:

* If you click a rule in the table at the top, the information will auto-populate into the boxes at the bottom. If desired, you can make changes and then press `Update Selected` to apply them.
* The text boxes can be cleared by pressing `Clear Data Entry`. This will not affect the rules in the table above.
* The table items can be reordered by selecting the item and pressing the `Move Up` or `Move Down` buttons. Order doesn't matter functionally, but it helps to keep things organized.

Once you're done defining rules, go ahead and Save.

# Defining Signal Types and Tags

Use the tabs again to navigate to the `Define Signal Types & Tags` window. Here we see two sets of buttons and text boxes that are used to generate a simple list.

### Signal Types

Some signal systems use many different signal types to show specific rules. For example, a railroad might use Color Light signals, Semaphores, and Position Light signals - and they all have different ways to show "Stop"! Some might use bodygroups, some may use skins, and some may use animation cycle (fraction), and some may use different values for each one. To organize these, signals should be split up into Signal Types; all the signals in one Signal Type should behave the same for each rule they are expected to show.

![Imgur](https://i.imgur.com/SQ7PNsD.png)

For the purposes of this test, we'll be setting up two different signal types: one for Color Light / Searchlight signals (they use the same system), and one for semaphores.

1. In the Signal Type Name box, type the name of a signal type. For our example, type "cl_high" for wayside (high) color light signals.
2. Press `Add Signal Type`. The signal type should now appear in the list to the left.
3. Repeat steps 1 & 2 for all other signal types your system will support. For our example, add a signal type "uq_high" for upper quadrant semaphore signals.

As always, don't forget to save!

![Imgur](https://i.imgur.com/XJYJlVo.png)

### Tags

Tags are additional information that the mapper can assign to a signal to give it hints as to what rule to display under specific circumstances. For example, tags can be used to make a signal Permissive; instead of displaying Stop, it would display Stop and Proceed instead. Tags can also be used to limit a signal's speed, picking only slow speed aspects for a signal with the "slow" tag set for example. Tags are used later on in the Logic Editor. For now, add the tags "abs" and "medium" using the same method as above:

1. In the Tag Name box, type the name of the tag you wish to add. For our example, type "abs". This will be used to make automatic block signals display Stop and Proceed instead of Stop.
2. Press `Add Tag`. The tag should now appear in the list on the right.
3. Repeat steps 1 & 2 for all the tags your system will support. For our example, add a second tag "medium". This will be used to limit signals to medium speed indications.

Don't forget to save!

![Imgur](https://i.imgur.com/7I59bvY.png)