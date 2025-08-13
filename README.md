Note: I am uploading this because of JayRaptor's streams, and seeing how poorly Fantasy Creatures runs without updates, I decided to take matters into my own hands and update it myself.




I made a rough update on the mod that purges a lot of the code and reforms it into a purely content-based mod. This comes with the side effect of losing some effects; dragon fire, for example, no longer produces particles (but still deals damage).

Additionally, mob loot has been adjusted to be less generous (temporal gears are more rare, orks drop a bit less meat), all mobs excluding dragons saw a massive speed boost (over 100% in some cases).




Changelog:




Updated Mod Version to 0.7.2

Change: All monsters saw a speed increase up to, or exceeding, 100%. This is to make them actually a threat and not a punching bag.

Change: Dragons have been reworked to not break everything. This costs them their fire particles (from my testing). Sorry. They can still breath attack, but the fire is invisible.

Change: Memory leaks (should be) massively reduced.

Change: (Hopefully) fixed repeating error log spam around Orks/Goblins sharing animations (I'm not sure about the API update code-wise, I'm a novice myself, so my patch may be roughly handled)

Change: Ork health increased massively (7 -> 12)

Change: Hunter Goblins are even faster (over 120% faster) and are more lethal as a result.

Change: Orks have had their seekentity range increased to 30 blocks. This coincidently means you don't always hear their aggro sounds; orks can now ambush because of this, often killing players without armor in 2-3 hits.

Change: The increase to ork seeking range also makes them much harder to outrun, and an actual threat early game, and not just free food (I have died multiple times to orks WITH improvised armor).

Change: Fleeing speed massively increased for all mobs. Mobs will actually try to escape being killed now.

- Note: A lot of mobs didn't really see much adjustment to raw numbers otherwise. Skeletons are still weak, but much faster and can even sneak up on you.

Change: Cave Goblins had massive buffs to their health, damage, and attack tier.

Change: Nearly all mobs saw their chances for dropping Temporal Gears reduced, to help keep game balance. Rusty Gears are still the same.

Change: Goblins and the like saw a few changes to some terminology in their .json files, removing logs regarding pelted goblins and the like.




Known issues:

Logged events for missing attachment points (non-issue in most cases)
Logged events for missing dragon aggro sounds (non-issue as dragons have giant health bars and are very easy to tell when they are, in fact, VERY aggro) (easy fix but not necessary).




Legal notes:

All credit for this amazing mod goes to Kiptrix. I am only hammering out the bugs and refining it for a newer version of the game. Find the original Fantasy Creatures here and give him some love. https://mods.vintagestory.at/fantasycreatures
