[Back to Gmod Tutorials](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Ingame)

[Back to Adding Signals to your Map](https://github.com/MagnumMacKivler/trakpak3/wiki/Tutorials-Adding-Signals-to-your-Map)

[PREVIOUS Tutorial: Place Nodes and Configure Paths](https://github.com/MagnumMacKivler/trakpak3/wiki/Place-Nodes-and-Configure-Paths)

This tutorial will show you how to create dispatch boards, using Trakpak3's Dispatch Board Editor (DispEdit)!

# Table of Contents

[Introduction](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#introduction)

[DispEdit](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#dispedit)

+ [Create the Board](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#create-the-board)
+ [Draw the Track Lines](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#draw-the-track-lines)
+ [Place Switch Controllers](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#place-switch-controllers)
+ [Place Block Detectors](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#place-block-detectors)
+ [Place Signals](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#place-signals)
+ [Decorations](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#decorations)
+ [Dispatch Proxies](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#dispatch-proxies)
    + [Placement in Hammer](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#placement-in-hammer)
    + [Back in Gmod](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#back-in-gmod)
    + [Proxies as Symbols](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#proxies-as-symbols)

[Installing the Dispatch Board File](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#installing-the-dispatch-board-file)

[Testing the Dispatch Board](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#testing-the-dispatch-board)

[Bonus: Physical Dispatch Boards](https://github.com/MagnumMacKivler/trakpak3/wiki/Creating-a-Dispatch-Board-with-DispEdit#bonus-physical-dispatch-boards)

# Introduction

Load the map you want to make a dispatch board for... I'll be using the test map, "signal_tutorial", that we used previously.

Once in-game, you'll want to bind a key to `tp3_dispatch_editor`, because you're going to be pressing it a lot.

# DispEdit

When you run the tp3_dispatch_editor command, DispEdit will open up. It's a lot to take in, but we'll take it one piece at a time.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/53c9e5e7-3285-4ecb-accf-8a2a3748373f)

One thing you should know about first is that the "Reset Window" button can be used to resize and center the window back to default.

## Create the Board

Start by pressing the "Add Board" button in the top left corner. Give the board a descriptive name... we'll do "Tutorial" for this example... and press Confirm.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/4445cf42-bc6a-48e2-b9b7-cc4352035281)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/18c11596-d664-437c-ab31-8890fac1682e)

The map can have multiple boards, which can by cycled through like pages. There are arrow buttons at the bottom left corner that can be used to move between them. Multiple boards can help complex maps stay organized, but for this tutorial, we'll just need the one.

The dispatch board uses a grid system to allow for easy placement of elements. The grid size for each page can be configured using the controls in the top middle, and the grid rendering can be disabled entirely with the Toggle Grid Display button. If desired, the Background (BG) Color can also be changed, using the appropriate RGB color code.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/d0014835-c276-4cec-b0ef-6aadbb1b6096)

And of course, don't forget to save! The Save button is right in the top right corner of the editor.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/9061a669-2bb8-4a6b-bb2d-63d00260a608)

## Draw the Track Lines

The first thing a dispatch board needs is a diagram of the track itself. On the right side of the editor, you should see a selection of buttons labeled "Add Elements". Select the one for "Track Line".

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/fc709a6f-3e32-4869-80b8-5b125add5ed4)

A green box cursor should now appear. Left click to place the first point of the line, then again for the second point, or right click to cancel. We're going to want to place this line up near the top, on the left, and have it be 4 grid spaces wide, like so:

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/750a652a-1fee-486b-b148-d7ff7b38e226)

Clicking either of these two handles will let you move that handle by clicking again. Clicking the background or right-clicking will deselect it. Once that happens, the line can be re-selected again by clicking the handle in the center. If you want to delete an element, select it, then press the "Delete Selected Element" button in the bottom right corner.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/9da1689b-7568-4d1c-8be6-1679bd71d8d0)

There are three blocks of single track on the left end of the map, so we will make two more lines, spaced one grid unit apart. The spacing is optional; you could also just make it one long line instead.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/e92410f2-f51b-4ebc-960d-91f62b811c4b)

Now we'll add the first switch, and the diverging line. Dispatch boards are commonly arranged in an East-West pattern instead of trying to capture the actual direction of the track.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/5a934c0b-f0c7-4f81-89c8-54947f8e6cc7)

Lastly, we'll add the second junction, which includes the unsignaled stub track and the transition to double track, and the righthand crossover.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/50294330-faaa-4642-bb2a-710c2f3dadbe)

If desired, you can use the Toggle Grid and Toggle Helpers buttons to see how the diagram will look in the final dispatch board.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a14f8f77-225a-429e-9ae0-2c96c860caef)

## Place Switch Controllers

Next, you'll want to go back to the Add Elements panel and select "Switch". Place these on the switches you want to control via the dispatch board--not all switches necessarily need them. The crossover only needs one, right in the middle, since the switch stands are linked together (something set up in Hammer).

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/b6e00f98-9ab9-4236-8e3c-9691783d0093)

Now, we have to link the switch controllers to the actual switches. Use the Toggle Map Block Hulls button to turn on `tp3_showhulls 2`. You'll notice that all the switch stands, blocks, and signals are now surrounded by wireframe boxes.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/298b1c85-93ff-4832-99e6-17d8858b93b2)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/b6279003-4737-4ea1-8c36-7c24c1fc5e5a)

This is the first switch we need to link, so noclip into the box. You'll notice that a message saying to press E to copy the name to clipboard. Press E to copy the name to the clipboard.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/0f9b5df9-4215-49f3-a20d-cb41e038d90e)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/164b8d5e-38f2-48a0-ae1e-463b64767e89)

Now, open the Dispatch Board editor again, and click on the corresponding switch controller. An "Element Properties" table will appear. Paste the targetname of the switch stand into the box, and de-select.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/723f4eae-4780-48c4-a231-f551ef0d67d6)

Now, repeat the process for the other switches. For the crossover, you only need to pick one, since the two switch stands are linked.

## Place Block Detectors

Now, we're going to add the block detectors, that will indicate when a section of track is occupied. Placement is just like the switch controllers.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/833da8c6-b821-4e99-8273-aa3dbbbe014a)

These must be linked to tp3_signal_blocks in the same manner as the switch controllers, too. You should be getting the hang of this by now.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/4aa8ab75-d89e-44d8-a114-8ba8039ffbef)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/f8e4a3d4-0d86-4ff8-9521-7aa370eafa2a)

## Place Signals

Now, for something a little more complex. Go to the Add Elements panel and add Signals to the dispatch board, to represent Junction and Home signals. Do not add ABS signals to the dispatch board--they are truly and purely automatic.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/45b16912-90e8-4269-8acf-8e235008e02e)

Take note of the "Orientation" and "Style" properties. Orientation will rotate the signal icon so it makes sense, and Style will give it an alternate icon commonly seen on more modern, computerized dispatch boards.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/fe7b1aa6-51c2-46c4-bf40-837f040fc02c)

If you feel the dispatch board is getting too crowded, don't be afraid to move and extend things to spread out. Remember, you can always add more pages if you need to spread it out.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/8f4921c9-39ee-429c-91d3-b4d95990e9db)

Ahh... much better!

Signals are linked up just like switches and blocks are.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/519e623d-90d6-4871-8408-d7b2aae53b4d)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a24d946c-bb12-47ff-a16e-de1515bec4ac)

## Decorations

There are a couple of options you can use to annotate the dispatch board. Track lines can be recolored and re-weighted (line thickness), and there are also Boxes and Text Labels that you can play with. A well-annotated dispatch board is an easy-to-use dispatch board!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/418e31c4-1434-4ffb-9769-f9ac0976828a)

## Dispatch Proxies

If you want to control something else in the map from a dispatch board, or simply want a generic icon, you can use a Dispatch Proxy. 

### Placement in Hammer

In Hammer, place a `tp3_dispatch_proxy` entity. A Dispatch Proxy is a generic entity that allows for 2-way communication between the dispatch board and the Hammer I/O system.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/cb7465c9-a7d6-457c-abf9-837d07bd2988)

Dispatch Proxies have 10 states (0 to 9). When a player presses the linked button on the dispatch board, the tp3_dispatch_proxy will fire one of 10 outputs based on which state it's in. For this example, we'll have the Dispatch Proxy control a door on the branch line.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/8f54b8ef-dbde-4e94-9bf8-8cbe9bd44f77)

The proxy itself doesn't need any keyvalues changed except for the name. We'll say the Proxy should have three states... State 0 will be for when the door is shut, State 1 will be for when the door is moving, and State 2 will be for when the door is open.

First, let's set up the outputs to control the door. When the Proxy is in State 0 (shut) and the player presses the button, we want it to open the door. Conversely, when the Proxy is in State 2 (open) and the player presses the button, we want it to shut the door. When the Proxy is in State 1 (moving), we want nothing to happen.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/eabcf23b-f849-40cb-bf3b-ba36e43c7f4f)

Now, we'll set up the outputs for the door to change the state of the Proxy. When the door starts moving, open or close, it sets the state to 1 (moving). When the door is fully opened or fully closed, it sets the state to 2 or 0, respectively.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a1bc00f5-4ba2-481a-ad4c-a72f1cbafdb2)

Now, we recompile the map.

### Back in Gmod

Load the map once again. Once you open DispEdit, press the "Load from Save" button to load the board we were working on before.

Add a Dispatch Proxy element near the end of the branch. You'll notice this one has a lot of properties! There will be an icon and a color option for each state, though we'll only need 0, 1, and 2.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/6c0deac2-614f-409b-a68e-092a75fb459c)

Changing the color for each state is self-explanatory. To change the icon, you can open the Icon Browser located in the bottom left corner of the editor.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/f142327c-6a74-4f63-ac17-241fc1b9d60d)

We'll select the Letter S icon first, for the "Shut" state. Select the appropriate icon, then press Copy to Clipboard. The icon can now be pasted into the "icon0" property. While we're at it, let's change "color0" to light red (255 127 127) to show that the door is shut and impassable. 

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/a95fb519-7021-49d0-913c-6bda77745058)

Now, we can repeat the process for states 1 and 2. Set icon1 to the Hourglass icon (switch_hourglass_lit.png), and leave color1 as white (255 255 255). Set icon2 to the Letter O icon, for "Open", and set color2 to light green (127 255 127).

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/ad3adde9-32d7-484c-b28e-294610e8f0a6)

Lastly, we need to add the Proxy entity's name. There's no easy way to copy this, so just type the name from Hammer into the property box. In this example, it was "proxy_door1".

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/76e3d039-18cf-422e-8ac5-b221fa5d2df5)

### Proxies as Symbols

The Dispatch Proxy elements are unique in that they don't actually need to be linked to anything to exist. You can simply use them as a symbol on the dispatch board with an icon and color of your choice, in the state0/color0 properties.

# Installing the Dispatch Board File

Save the dispatch board one last time. Just like the Node and Path Config files, the dispatch board file must be copied into a new subfolder and changed to .lua. You know the drill.

Make a subfolder in `lua\trakpak3` named "dispatch". Copy the appropriate file from `data\trakpak3\dispatch` into `lua\trakpak3\dispatch` and change that sucker to .lua.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/6c7a8983-cc91-4d5c-bb42-fd9fd4f9b5c5)

# Testing the Dispatch Board

Reload the map one last time, and bind a key to `tp3_dispatch`. If all went well, your dispatch board should look great!

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/92c6f24b-efc7-49b2-a719-78a0b0c3bc49)

Switches and CTC signals should be controllable from the board, as well as that door on the branch we made.

Also, fun fact, you can right click any switch, signal, and even block detectors to teleport to them.

# Bonus: Physical Dispatch Boards

After the Dispatch Board is ready to use, you can add "physical" dispatch boards in Hammer with the `tp3_dispatch_board` entity. Place one in Hammer, set the `Dispatch Board Name` to the name of the page you want to use (ours was "Tutorial"), and drag the moveable origin. The board will be projected as a rectangle with the top left corner being the entity itself, and the bottom right corner being the moveable origin. Try to keep a rough 4:3 aspect ratio and make sure it's big enough that the buttons won't get squished together.

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/ac07b83d-f67a-4b9c-9b36-8db3603a4b31)

![image](https://github.com/MagnumMacKivler/trakpak3/assets/34873760/f6e34239-5473-4edd-8d77-d56a69600c37)

As they say in Looney Toons... That's all, folks!