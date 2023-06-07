[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

[Back to Adding Signals to your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

This tutorial will teach you how to do set up signals in Hammer, before finishing the setup in Gmod.

# Table of Contents

# Introduction

To demonstrate the process of setting up signals, I made a simple test map consisting of a single track mainline that turns into a double track mainline, a junction, and a stub track that won't be signaled (a good example for industries, branch lines, and yards).

![Imgur](https://i.imgur.com/QO1D2fF.png)

# Make Signal Templates

Spawn an entity and change its class to `tp3_signal_master`. These "master" signals are associated with the top/main head of your signal installations, and they do all of the computation and communication in Trakpak3.

This first signal is going to act as a template, so you're going to want to set a couple keyvalues before you do anything else. 

![Imgur](https://i.imgur.com/TkO4iHc.png)

+ `Model`. Pretty self-explanatory, pick a model that you're probably going to use a lot. I chose `models/trakpak3_us/signals/colorlight/ryg.mdl` here.
+ `Signal System Name`. Set this to the name of the signal system you want to use, of course. Setting this now will save you a lot of typing, but **be sure to double check the spelling so you don't propagate any errors.** In this case, `delaware_and_hudson`.
+ `Signal Type`. Set this to the appropriate Signal Type for the model, this should match one of the Signal Types we made in SigEdit. In this case, `cl_high`.
+ `Skin/Bodygroups`. If you wanted most of your signals to have a specific, common skin or bodygroup setup, you might as well set it now. Bodygroups and Skins for Trakpak3 signals can be found in the [BGAS Guides.](https://github.com/MagnumMacKivler/trakpak3/wiki/BGAS-Guides-Home)
+ `Animation Behavior`. If the model is animated, and you know what you want, you can set these now. This has no effect on the Color Light signal, but if your map used Semaphores or Banjo signals (which are animated), this would be handy to set.

Leave the rest of the keyvalues alone, for now... *especially* the name (unless you choose to make [Hammer Prefabs](https://developer.valvesoftware.com/wiki/Prefab) with them, in which case go ahead and set it using Prefab Tokens). Setting the rest of the keyvalues later will be easier than *changing* the keyvalues each time.

If you're going to use a similar mounting system for all your signals, you can add prop_statics for the mast and bracket. The mast used here is `models/trakpak3_us/signals/generic/mast_type2c_18ft.mdl` and the bracket is `models/trakpak3_us/signals/generic/bracket_1_single.mdl`. This setup is intended to be duplicated a lot, so feel free to Group them or even make a Hammer Prefab out of them, if desired.

We will call this template the "Home" signal.

![Imgur](https://i.imgur.com/VkRCVlQ.png)

Next, you'll probably want to make a template for an Automatic Block Signaling (ABS) signal. These are similar to the single-headed signal, except they will have the "abs" tag and will feature a number plate to distinguish it from Home signals. Unlike Home signals, ABS signals can't show a true Stop aspect; they can only show Stop and Proceed, thus allowing a train to pass the signal at restricted speed and follow any trains that might be in the block ahead of them. Start by cloning the first template (shift+drag), then add a `tp3_sign_auto` entity with the model `models/trakpak3_us/signage/speedsign/rect00_standalone.mdl`. You can leave all the other keyvalues as default for now.

![Imgur](https://i.imgur.com/Bh5yGT4.png)

(note the addition of the tag "abs" in the Tags keyvalue.)

Thirdly, make a template for a Junction Signal, with two heads instead of one. Clone the first template you made (the Home signal). Add the tag "adv" to the tp3_signal_master, since this signal will have two heads. Change the model of the bracket to a "double" model (`models/trakpak3_us/signals/generic/bracket_1_double.mdl`). Then, clone the signal head onto the lower bracket and change its class to `tp3_signal_slave`. Usually, you shouldn't even need to change any of its keyvalues!

![Imgur](https://i.imgur.com/tikLxDM.png)

One last template for this tutorial, an Approach Signal. An Approach signal is a combination of a Junction Signal and an ABS signal... it has two heads, so it can show Approach Medium and such, but it also has the number plate. The tp3_signal_master should have "abs adv" for the Tags keyvalue.

![Imgur](https://i.imgur.com/vOXwIyY.png)

You should be getting the hang of this by now. feel free to make as many signal templates as you want, since you can always hide them with Visgroups and keep them from being put into the final map.

# Place the Rest of the Signals

Clone (shift+drag), copy/paste, or insert as a prefab, do whichever is most natural to you, to place the signals where you want them in the map. My advice to you is to try and place all the signals before setting any more of the keyvalues... this allows you to freely "steal" parts off of other, nearby signals without needing to worry about making sure all the names and what-have-you are correct.

## Start with the Junction Signals

You're going to want to start by placing Junction Signals at all the mainline junctions (sometimes called interlockings or control points) where there are two or more paths, or the only path requires medium speed. Those were the ones with two heads, but no number plate.

What constitutes a mainline junction? Not every switch on the mainline needs to be one... in general, if the switch can lead to another mainline, a yard, a branch line, or a very large industry (such as a coal mine or steel mill), it should be treated as a mainline junction. If the switch leads to a small industry, a short siding, or some other track feature that's not signaled ("dark territory") and not expected to have a lot of traffic, you don't necessarily need to put a junction signal in front of it, as long as your ABS signals can display a restrictive indication like Restricting or Stop and Proceed (our ABS signals can!).

Place the Junction Signals as close as possible to the first switch in a junction, but leave a little bit of room (about 128 to 256 units) between it and the start of the switch. Importantly, **make sure that the signal can be spotted from a good distance away!** Be careful if there are blind curves or obstacles in the way; if an engineer can't see a signal until they're about to pass it, the track speed limit should be reduced.

Here's an example. This junction is pretty simple--a single switch--but both the paths are mainlines, so it's a good place for it.

![Imgur](https://i.imgur.com/ZAkScbs.png)

Now, place another 2-headed Junction Signal on the curved side of the switch, since the only path through the junction from there is at Medium speed. Since the top head is always going to be red, I changed the model of it to `models/trakpak3_us/signals/colorlight/x.mdl`.

The straight side of the switch only needs a 1-headed Home signal, since the only path through the junction is at Full speed.

![Imgur](https://i.imgur.com/CQJKBD4.png)