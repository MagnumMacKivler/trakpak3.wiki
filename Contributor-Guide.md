This page will discuss the organization systems and tools we will use to make content for Trakpak3.

# Modeling

For visual consistency, it is recommended that Trakpak3 models be made in Hammer, and compiled into models via Propper. If you can make it look visually consistent, you can use any modeling program you like, of course. Textures should be tileable (seamless) and shareable between models to the maximum extent possible.

Certain Trakpak3 models (such as switch stands, crossing gates, semaphore signals) should have animations. For that, I use Blender. If you prefer something else, you can go ahead and use that. A guide on how to make Propper models work with Blender (and how to animate them) can be found [HERE].

## The Track

Most Basic Track will be created using John Henry. That includes all straights, arc curves, banked arc curves, Bezier curves, and simple (single) switches. A full guide to John Henry can be located [HERE]. John Henry exports track to VMF format for use with Hammer + Propper. I may also create an SMD exporter for it.

Special Track will have to be manually created. Special Track includes pieces such as bridges, slip switches and crossovers, diamonds, gauntlet track, turntables, bumpers and wheel stops, etc. Of course, you can use the base track that John Henry spits out to make special track.

## Roads

My plan for my own maps is to make roads out of displacements and brushes via the gm_fork method. Of course, this may not be best for everyone, so I do intend on making some road models for general purpose usage.