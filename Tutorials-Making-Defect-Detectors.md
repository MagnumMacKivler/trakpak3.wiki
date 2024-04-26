[Back to Hammer Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Hammer)

For now, until I can get a proper tutorial set up, here's an explanation I gave in the Trakpak3 Discord for how to set these up.

---

So this is what you need for a defect detector setup. The tp3_defect_detector, a trigger_multiple, and a prop_static for the actual detector.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/4c896157-9370-4f82-b463-d00639d6a2f5)

The trigger is nothing special but it needs a targetname and must be set to check for physics objects.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/e118d2c1-34fe-4199-b9d7-2a9e3ecf34c6)
![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/458fd75c-aa3a-417c-a151-7baa6e44ab3d)

The detector itself is a bit more involved. Take note of the Scan Box Size (64x64x4) since that will be important when doing the setup.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/075070e3-019e-4e05-ba5d-5d6930847d08)

make a temporary brush with those dimensions. 64x64x4.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/7e834404-92ec-44e0-a0ff-49f24dd1fb05)

Position it parallel with the rails, as close to them as you can, but it should not go above the railhead.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/f953556c-2ecd-4490-8765-cb8a96746ffd)

Also, don't rotate it. It must be aligned with the world axes.

Next, duplicate the brushes and move them down a ways. These represent the endpoints of the scan path that the defect detector will use to check for dragging equipment. If there's an issue with spurious trips (as in, the detector crying dragging equipment even when everything is fine), you can move these brushes down an inch or two without any problems.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/62ae2ef9-fd39-468f-8f47-8b135c5a9efa)

Now, go into the defect detector and drag its two scan axes to the center top face of each brush. Make sure the lines between the origin points run parallel to the track, not across it.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/0eb68c13-32b0-4d11-ab5b-fdcfbbddb415)

They're kinda hard to see so here's a line:

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/94cde367-cfe3-4da2-a5c0-09346afa1c1b)

In my example here the origin points are actually 2 units below the railhead.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/41eafa9f-b442-43bc-b767-321e37fa487f)

You may need to offset them further down if you install it on a hill, because the box doesn't rotate when it scans.

After that, you can delete the nodraw brushes.

Set the Trigger keyvalue to the trigger_multiple targetname (it'll wire itself automatically).

Set the minimum detection speed. It gives a conversion ratio in the description, 176 u/s = 10 mph. I picked 88 for mine - 5 mph.

The ambient temperature mins and maxes are for the detector readout and don't really affect anything.

Pick a sound font name next. The sound fonts are listed in [cl_defect_detector.lua](https://github.com/MagnumMacKivler/trakpak3/blob/master/Gmod/addons/trakpak3/lua/trakpak3/cl_defect_detector.lua). I was going to make a list of the sounds on the wiki at some point but never got around to it, oops.
The sound fonts currently available are:
1. `ge` (the standard GE defect detector sound font)
2. `paree` (I had a friend of mine record a soundset for me)
3. `tts` (text-to-speech)
4. `sns` (speak-n-spell, good for really old defect detectors from the 1980s)

More may be added in the future.
After that comes the rest of the playback options:
+ Speak Intro Initially - sets whether to play the intro sentence immediately when a train rolls over it. Some high-traffic lines disable this in order to conserve radio bandwidth.
+ Report Defects Instantly - sets whether or not to immediately broadcast news of a defect. Can't think of any reason why this shouldn't be on.

The Sentence keyvalues allow you to customize the words the detector will speak. A list of all words (varies for each sound set though most are shared) can be found in cl_defect_detector.lua as well.

If you want the detector to repeat the intro sentence when reading the results, you can use the variable %intro in the sentence

If there's a defect, the Dragging Equipment and Hot Box sentences can insert variables to tell you where the defect is in the train. Those are %def_axle or %def_car.

The outro is used after the train finishes the detector cycle and can be used to list total train length, train speed, temperature, etc. using %axles, %cars, %feet, %meters, %mph, %kph, and %temp.

There's also 4 generic sentences so you can make preset word sequences and then reference them in the other sentences, but this is unlikely to be used.

Once everything is configured to your liking, the defect detector should be ready to use!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/92c3fc1a-5ddd-4594-baa6-1ee9d4207f49)
