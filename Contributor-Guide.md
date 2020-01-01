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

# Modeling

For visual consistency, it is recommended that Trakpak3 models be made in Hammer, and compiled into models via Propper. If you can make it look visually consistent, you can use any modeling program you like, of course. Textures should be tileable (seamless) and shareable between models to the maximum extent possible.

Certain Trakpak3 models (such as switch stands, crossing gates, semaphore signals) should have animations. For that, I use Blender. If you prefer something else, you can go ahead and use that. A guide on how to make Propper models work with Blender (and how to animate them) can be found [HERE].

## The Track

Most Basic Track will be created using John Henry. That includes all straights, arc curves, banked arc curves, Bezier curves, and simple (single) switches. A full guide to John Henry can be located [HERE]. John Henry exports track to VMF format for use with Hammer + Propper. I may also create an SMD exporter for it.

Special Track will have to be manually created. Special Track includes pieces such as bridges, slip switches and crossovers, diamonds, gauntlet track, turntables, bumpers and wheel stops, etc. Of course, you can use the base track that John Henry spits out to make special track.

## Roads

My plan for my own maps is to make roads out of displacements and brushes via the gm_fork method. Of course, this may not be best for everyone, so I do intend on making some road models for general purpose usage.