This page will discuss the organization systems and tools we will use to make content for Trakpak3.
# The File System

Because it is expected that Trakpak3 will contain an enormous amount of models, materials, lua, etc., I've had to re-think my previous organization system.

## Models

### Track

When generating track using John Henry, the E2 will take care of most of this for you.

Track will be organized by gauge, signified by a short identifier such as "rsg" for standard gauge, "2ft" for 2-foot narrow gauge, etc. This identifier should be unique, and will be appended onto the end of "modes/trakpak3_" for a folder name. Thus standard gauge track goes in the `models/trakpak3_rsg` folder, and 2-foot goes in the `models/trakpak3_2ft` folder.

The identifier should describe what makes this group of track unique. It is possible to have two sets of track that are different in some way - for example, a 2-foot track pack *with* ballast and a 2-foot track pack *without* ballast (and 3D ties in place of it). The identifier should be different for each group, so you could have "trakpak3_2ft" for the ballasted pack, and "trakpak3_2ft_noballast" for the non-ballasted pack, for example.

Within the individual gauge folder, track should be further organized by piece type. This should be a 3-character identifier: `str` for straights, `arc` for arc curves, `ban` for banked arc curves, `bez` for Bezier curves, `swi` for switches, `spl` for special track.

Straights don't require any further organization past this point, as the model name should be encoded with the rest of the information needed to describe the piece.

Arcs and Banked Arcs are organized by curve radius. A 2048-radius curve goes in the `r2048` folder, and so on. Beyond that, the model name is encoded similar to the straight pieces.

Bezier curves are organized by their *minimum* curve radius. This represents the effective curve radius of the tightest segment joint in the curve, since the tightest one would limit the speed of any train going through it. This is hard to find so John Henry calculates it for you. A curve with a minimum radius of 3072 goes in the `minr_3072` folder, and so on. Once again, the model name is encoded.

Switches are organized by the combination of track pieces that make it up. Switches can be made from a straight and an arc or Bezier curve, or any combination of two arc and Bezier curves. Furthermore, a switch has a Main (MN) and Diverging (DV) component. A switch whose MN path is straight and whose DV path is an arc curve goes in the "str_arc" folder. A switch whose MN path is a Bezier curve and whose DV path is straight goes in the "bez_str" folder, and so on. The model name is encoded with the rest of the info needed.

Special track can have any level of organization deemed necessary, since there is no standardized system for it.

### Everything Else

Non-track models are organized by the nation they are for. As with track, a short identifier should be used, appended to the folder name. So for example, a US-style station platform model would go in `models/trakpak3_us', and a British-style platform walkover would go in `models/trakpak3_uk`, and a Japanese-style crossing gate would go in `models/trakpak3_jap`, etc.

Models that can be used by many nations should go in the `models/trakpak3_common` folder.

From there, most models would fall into several common categories, such as signals, switch stands, roads, stations, etc.

## Materials and Textures

There is an important difference between the two. *Textures* are the .VTF image files that get used and referenced by *Materials*, which are .VMT text files. Multiple materials can use the same texture, thus the same texture can be used on both brushes and models, if you have a separate material file for each. Most models in Trakpak3 are made in Hammer with Propper, so this sharing happens quite a lot.

Textures and Materials are grouped first according to whether they are for use on a model or on a brush. Secondly, they are organized by national applicability. ALL TEXTURES (regardless of whether they're for brushes or models) should go in `materials/trakpak3_xyz`, for example. Brush materials are also stored this way. MODEL MATERIALS are kept in `materials/models/trakpak3_xyz`, for example.

This can all be confusing, so here's an example to illustrate what I mean.

Suppose you're making a stop sign model in Hammer. It needs two textures, one for the pole and one for the bright red stop sign face. Let's say those textures are `materials/trakpak3_common/metal/metal_silver.vtf` and `materials/trakpak3_us/signage/stopsign.vtf`. You need to have one material for each (`materials/trakpak3_common/metal/metal_silver.vmt` and `materials/trakpak3_us/signage/stopsign.vmt`), and these materials reference the two VTFs internally.

So you make the model and compile it, and now the model needs materials. The easy way to do this is to copy the material files (NOT the texture files) into whatever folder the model uses ($cdmaterials in the .QC file) and change the shader. So let's say the model uses `models/trakpak3_us/signage` as its material folder. You'd copy the material files over to get `materials/models/trakpak3_us/signage/metal_silver.vmt` and `materials/models/trakpak3_us/signage/stopsign.vmt`.

> Note: Propper by default will automatically convert materials for you. However if your textures have any kind of material proxies in them (used for animated textures and color-forcing in gmod), they will break because Propper lowercases the whole file. It's better to either delete these material files or tell Propper not to compile them at all by using the "-nomaterials" parameter in the command line.

In order for the model materials to work, they need to be changed slightly.

For LightmappedGeneric materials:

1. Change "LightmappedGeneric" to "VertexLitGeneric".
2. Change any "$color" to "$color2".

For UnlitGeneric materials:

1. Add "$model 1" into the shader.
2. Change any "$color" to "$color2".

## Sounds

Sounds are organized by national applicability like materials, textures, and models are. So a US-style crossing bell goes in `sound/trakpak3_us`, and so on.

## Lua

Most of the lua stuff that devs and mappers will need to worry about goes in `lua/trakpak3`. That's where things like signal system definitions and node files are kept.

# Modeling

For visual consistency, it is recommended that Trakpak3 models be made in Hammer, and compiled into models via Propper. If you can make it look visually consistent, you can use any modeling program you like, of course. Textures should be tileable (seamless) and shareable between models to the maximum extent possible.

Certain Trakpak3 models (such as switch stands, crossing gates, semaphore signals) should have animations. For that, I use Blender. If you prefer something else, you can go ahead and use that. A guide on how to make Propper models work with Blender (and how to animate them) can be found [HERE].

## The Track

Most Basic Track will be created using John Henry. That includes all straights, arc curves, banked arc curves, Bezier curves, and simple (single) switches. A full guide to John Henry can be located [HERE]. John Henry exports track to VMF format for use with Hammer + Propper. I may also create an SMD exporter for it.

Special Track will have to be manually created. Special Track includes pieces such as bridges, slip switches and crossovers, diamonds, gauntlet track, turntables, bumpers and wheel stops, etc. Of course, you can use the base track that John Henry spits out to make special track.

## Roads

My plan for my own maps is to make roads out of displacements and brushes via the gm_fork method. Of course, this may not be best for everyone, so I do intend on making some road models for general purpose usage.