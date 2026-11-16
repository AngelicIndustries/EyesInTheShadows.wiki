Option names refer to [[Configuration]].

## Light

- Eyes show only in the dark and fade with light: full in a dark cave, gone in clear daylight under open sky.
- Light that counts: sunlight, block light, and light sources held, worn or dropped nearby (`enableDynamicLightApproximation`). With default settings, block light 11 hides eyes completely.
- The Nether, the End and `alwaysDarkDimensions` have no sunlight.
- A faded-out eye does nothing: it doesn't move, watch, make sounds or vanish when looked at. It reappears when the light goes.

## Spawning

- The mod's own spawner tries every 150 ticks, around players not in creative, in any difficulty but Peaceful (unless `passiveEyes`).
- An eye spawns within 64 blocks of a player, where a hostile mob could, and only where it is dark enough to show.
- Caps: 2 eyes around each player, 15 per dimension. `dimensionEyeMultipliers` raises them and the rate (Limbo: 10 times).
- **Halloween:** from October 2 the rate and caps climb toward the Halloween values, reached on October 31. This uses the server's real date.
- **Midnight:** in the 4 hours either side of midnight on the server's real-world clock, they move toward the Midnight values, reached at midnight.
- After 2 minutes, eyes despawn like vanilla mobs when no player is near.

## Watching

- Looking straight at an eye within 16 blocks (`watchDistance`), with nothing in between, makes it vanish at once with a screech.
- Blindness or Invisibility (`potionIgnoreDisappearNames`) lets a player look without that.
- Creative players only dispel eyes while sneaking.
- Walking into an eye also makes it vanish.
- Any damage makes an eye vanish. Melee and arrows can't hit them; wolves and some mobs can.

## Stalking and the attack

- An eye targets the nearest player within 16 blocks who isn't invisible or in creative.
- While any player faces roughly toward it (within 90 degrees), it freezes, stays silent and its aggro drops.
- Unwatched, it flies to a point 4 blocks behind its target, then closes in from behind.
- Within 2 blocks of the player's head, from behind, it attacks and vanishes:
  - the jumpscare: a 10 second screen (`jumpscareSeconds`) and a sound;
  - one potion effect from the attack pool (confusion or poison, 10 seconds; in Limbo also wither or blindness), with or without the jumpscare;
  - `eyeBaseAttackDamage` damage, half a heart.
- `placeRestrictions` can block the jumpscare, the damage or the approach per dimension or biome. `jumpscare=false` turns the jumpscare off everywhere.

## Aggro

- Aggro runs from 0 to 1. It sets the eye's speed (`speedNoAggro` to `speedFullAggro`) and how red it is. Nothing else.
- Eyes start with a little aggro, more on harder difficulties.
- It grows while an eye stalks unwatched: full in 5 minutes, up to twice as fast in darkness, 60 times as fast in Limbo.
- It drops at twice the base rate while watched or without a target.

## Sounds

- Eyes giggle now and then while visible, but never while stalking unwatched.
- They screech when they vanish from being looked at, touched, or attacking without a jumpscare.
- In `glitchedDimensions` (Limbo by default) they mostly whisper, giggle now and then, glitch while making a sound, and have their own vanish and jumpscare sounds. The jumpscare also glitches the whole screen.

## Mobs

- Tamed wolves attack visible eyes (`wolvesAttackEyes`).
- Eyes flee ocelots. Snow golems and villagers flee eyes.
- Other mobs can be added to attack, flee or be attacked by eyes in `mob_interactions`.

## Other

- **Spawn egg:** "Spawn Eyes", in the Miscellaneous tab.
- **Thaumcraft:** eyes carry Tenebrae 5 and Alienis 2.
- **Shader packs:** with Angelica, shader packs draw the eyes' glow like vanilla's glowing eyes.
- **Dimensional Doors:** the default config makes Limbo's eyes white, glitched, always out, ten times as many and quick to anger.
