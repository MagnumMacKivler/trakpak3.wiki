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

# Signal Interpretations

Use the tabs at the top to navigate to the `Signal Interpretations` window. Here we see a list of the rules and a list of the signal types we defined earlier, some fields for bodygroups, skins, and animation cycles, and three signal models which are rendered on the right.

The Signal Interpretations window is used to define how each Signal Type expresses each rule. For example, a color light signal will use bodygroups to show the colors red, yellow, and green. A semaphore, however, will use a combination of bodygroups and animation cycle!

![Imgur](https://i.imgur.com/GaCQH42.png)

## Setting the Preview Models

The three signal models on the right will be used to display a preview of the signal aspects. Before we start, be sure to pick a set of models that suit the Signal Type being worked on. To change the preview models, simply paste the model path into the text box and press Enter. The slider can be used to zoom in and out if necessary.

Since we will be starting with the color light Signal Type (cl_high), the default models should be okay for now.

## Configuring the Signal Type

### Color Light

To start, let's configure the color light Signal Type (cl_high).

1. Select "cl_high" in the `Signal Types` list.
2. Select "Stop" in the `Rule Name` list.
3. Pull up our [D&H Signal Aspect Chart](https://railroadsignals.us/rulebooks/dh/index.htm) from earlier and examine the box for the Stop aspect. As expected, Stop is shown with all red signals.
4. In each `Bodygroups` field, type "1".
5. Press `Apply to Selected`. You should now notice each preview model turn on and show a red light.

You have successfully configured the Signal Type cl_high's aspect for Stop. Whenever a signal with the cl_high Signal Type is ordered to show a Stop signal, this is what it will look like.

Now, repeat the process for all the other Rules in the `Rule Name` list. If you don't know what bodygroup to choose to replicate a certain color, you can always consult the [Bodygroup, Animation, and Skin (BGAS) guides](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Signals) for the signal models chosen. Additionally, you can Copy and Paste a bodygroup setup using the `Copy Data` and `Paste into Selected` buttons.

![Imgur](https://i.imgur.com/Z5QPxRS.png)

A few things to note:

* Some Rules may be identical for the same Signal Type. For example, "Stop" and "Stop and Proceed" will both show up as three reds - The "Stop and Proceed" signals are discernible by the number plate affixed to the signal mast, which indicates a permissive signal. We have already partially added provisions for that by adding the "abs" tag; we will finish that later on.
* A Signal Type does not need to be able to display every single aspect. Dwarf signals, for example, sometimes cannot display full speed aspects. It's possible to add checks for that using Tags later on.

### Upper Quadrant Semaphore

Now, let's configure the semaphores. You'll also want to change the preview models: paste `models/trakpak3_us/signals/semaphore_uq/ryg.mdl` into each of the text boxes and press Enter to change the model to a semaphore.

1. Select "uq_high" in the `Signal Types` list.
2. Select "Stop" in the `Rule Name` list.
3. The colors for the semaphores in this case will be identical to the color light colors, so just copy the values over. If you want, you can hop back and forth between the "cl_high" and "uq_high" and use the Copy/Paste functions to make the job quicker.
4. Add the Animation Cycle value for each position:

| Lens Color | Blade Position | Cycle Value |
|---|---|---|
| Red | Horizontal | 0 |
| Yellow | Diagonal | 0.5 |
| Green | Vertical | 1 |

Animation Cycle is a normalized (0 to 1) value representing how far along the animation sequence the model should be at. 0 is at the very start, 1 is at the very end, and intermediate values are partway through (0.5 is halfway through, etc). All animated signals use the same animation sequence (named "range") for consistency.

5. Repeat the process for the rest of the rules as needed.

![Imgur](https://i.imgur.com/NvgKU4b.png)

And don't forget to save!