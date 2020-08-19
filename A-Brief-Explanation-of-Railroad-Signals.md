Before you jump into the fascinating rabbit hole that is adding signals to a map, it's important that you have a good grasp of what exactly signals are for and how they work.

# Introduction

A signal's primary purpose is to prevent accidents resulting from trains hitting things they should not hit. This includes other trains, but also broken rails, workmen and their equipment, or improperly-thrown switches. If a signaling system does absolutely nothing else, it should prevent accidents.

A signal's secondary purpose is to help the railroad run more efficiently. This is a pretty broad category because it encompasses everything from keeping trains from blocking other trains to ensuring trains get through certain stretches of track as quickly as possible. Some really basic signaling systems don't need to do this, but you'd be hard-pressed to find an operating railroad today that doesn't employ signals to help the railroad run smoothly, and not just safely.

Compared to computer systems, signals are often quite simple for the ease of design, use, and maintenance. The systems used by each railroad often varied widely, however, to suit the railroad's needs. Some smaller railroads don't use them at all, due to the traffic volume being too small to justify the expense.

## Terminology

__Rule vs. Aspect__

Strictly speaking, the "Aspect" is what the signal is physically showing (colors, arm positions, etc). The "Rule" is how you're supposed to interpret the Aspect, and is expectedly found in the railroad's rulebook.

For example, take a single red light. The "Aspect" is red, and the "Rule" is (probably) Stop.

It's not uncommon, however, for the term "Aspect" to be used to describe the Rule, rather than the actual appearance of the signal. The context will determine which form of the word is being used.

__Signal Aspects__

Most modern signals transmit information to the engineer by way of a colored light of some sort. Examples are the Color Light (CL), and Searchlight (SL) signals found on almost many railroads worldwide. You may recognize Red, Yellow, and Green if you've ever rode in an automobile. Note that the Green often has a slight aqua/bluish component to it, and that the Yellow has a noticeable reddish component, making it look more golden than actual, pure yellow. A fourth common color is Lunar White (Lunar for short), which appears as a cool, slightly bluish white. It is noticeably different from "Regular" white, which has a very slight reddish/yellowish tint to it.

Less common signal colors include Blue, Purple, Lemon Yellow, and White (*not* Lunar White). Blue was used by a few railroads for miscellaneous purposes (track pans, derails, doll posts). Purple was used as a substitute for Red in some signals, though as of the 1950s has fallen out of usage in the US. Lemon Yellow is used in PRR Position Light signals since it cuts through fog better than any other color. White was once used before Green was invented (no really, green glass wasn't reliably manufacturable when signals were first introduced) and as a miscellaneous light in other systems, such as B&O Color Position Light (CPL) signals.

Earlier signals, such as the semaphore, Hall Disc, banner, and ball signals used lamps (or lanterns) only during the night, when their "primary" form of indication wasn't visible. Semaphores used the position of a rotating arm, which could be vertical, diagonal, or horizontal. Hall Disc signals used a disc of cloth that was rotated out of view by an electromagnet. Banner signals used a rotating target (just like a switch stand), and ball signals used a ball that was raised and lowered by a pulley.

__Heads and Arms__

Most signals are referred to as having multiple "Heads." These multiple heads are shown together, often vertically arranged. The combination of aspects shown on the different heads can be used to indicate many different rules.

Semaphores are the exception: their "Heads" are usually referred to as "Arms" since they are a long, physical object that rotates. The premise, however, is the same.

# How Signals Work

## Basic Signaling System

There are four fundamental rules that all other signaling rules are based off of. The simplest signaling systems use only two or three of them.

Remember how I said the primary purpose of a signal is to prevent trains from hitting things? The most basic signaling system has to be able to do that. Back in the old days, when labor was cheap, signals were all manually-controlled. Most train control was done by train orders and timetables, but on heavily-trafficked stretches of mainline, the track would be subdivided into __blocks__, and only one train would be allowed in the block at once. Entrance into the block was controlled by an operator who would manually set signals to allow or disallow entry. Thus the first two of the fundamental rules were born: __Stop__ and __Clear__. Stop was self-explanatory: it meant to stop and wait until you received the other rule: Clear, which allowed you to proceed as fast as the track (or the timetable or the train order) permitted.

These stop-and-go signals were termed __Home__ signals. However, there was a problem. Trains are very heavy and can take miles to stop, unlike your car which can probably do it in 100 feet if you've gotten your brakes serviced recently. The faster the trains went, the greater the stopping distance. If the train was going too fast, it might not be able to see the Stop signal in time and might roll right past it! There had to be some way to let the engineer know ahead of time that they needed to stop, and for this purpose, the __Distant__ signal was created. Unlike Home signals, which could only show Clear and Stop, Distant signals could only show Clear and Approach, a third fundamental rule. An Approach signal told the engineer to slow down and prepare to stop at the next signal; Distant signals were placed far enough in advance of their Home signal that the engineer would be able to stop the train comfortably even when traveling at the maximum allowable speed.

But there was another problem. The Distant signal only told the engineer what the next signal was going to be, and didn't indicate what the condition of the track ahead was. So signal designed put a Home signal and a Distant signal on the same pole. The top arm was the Home signal, indicating the occupancy of the track immediately ahead, and the bottom arm was the Distant signal, indicating the aspect of the next signal. Problem solved. There's no official term for these signals, but I'm going to call them __Combo__ signals, since they are a combination Home and Distant signal. Most signals of the Home/Distant/Combo scheme were semaphores or Hall Disc signals, since they could be implemented using only two aspects on each head/arm.

## Automatic Block Signaling (ABS)

Fast forward a few more years, and something called a Track Circuit is invented. The Track Circuit applies a small Voltage to one of the rails at one end of the block, and has a sensor (such as a relay coil) at the other end of the block, which returns current through the other rail back to the Voltage source. Normally, this forms a complete circuit and current is flowing through the sensor coil. Now suppose a wheel axle is placed on the rails. Train axles are solid pieces of steel, so it forms a short circuit from one rail to the next. All the current bypasses the sensor coil and it de-energizes, and that tells the track circuit that something is in the block. If you were to break one of the rails, the same result would happen: instead of being shorted away, the current flow stops entirely, but the coil is still de-energized. Thus track circuits can detect the presence of trains as well as damaged rails, making them fail-safe.

Now that you have a relay indicating track occupancy, you can use that in place of a human operator and have the Home signal display track occupancy automatically! This is called __Automatic Block Signaling__, or __ABS__. For the purposes of this article, I'm going to refer to any signal logic that doesn't require human intervention as ABS.

## Route Signaling

