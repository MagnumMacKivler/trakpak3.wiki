Making switches with Trakpak3 is a much simpler process than in previous trakpaks, and only requires two entities: the switch itself, and a lever to throw it.

![Imgur](https://i.imgur.com/6MM8WEa.png)

1. Spawn a switch (tp3_switch) into the map. Set the switch's model in the `Model (Main/Normal)` keyvalue. Generally, you want this model to have an `_mn` suffix. You can leave the `Model (Diverging/Reverse, Optional)` keyvalue blank if it does.

2. Spawn a lever (tp3_switch_lever_anim) into the map. Set the lever's model to whichever switch stand you want. Models designed to work with switches will have a `_left` or `_right` suffix depending on which way the Diverging/Reverse track is supposed to go. To make sure you have the correct model chosen, check the small chevron located near the switch stand in the top-down view in Hammer.

![Imgur](https://i.imgur.com/oUt15kO.png)