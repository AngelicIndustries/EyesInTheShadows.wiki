File: `config/eyesintheshadows.cfg`, also editable in game (Mods, Eyes in the Shadows, Config; applies without a restart). Durations are in ticks (20 a second) unless noted. Lists take one entry per line. Place lists and rules are explained in [[Per-place rules]]. Mob AI options only affect mobs and eyes created after the change.

## general

| Option | Default | Effect |
|---|---|---|
| `passiveEyes` | `false` | Eyes never target or approach players. They also spawn in Peaceful. |
| `jumpscare` | `true` | `false` turns jumpscares off everywhere. An eye that reaches a player then only hurts them and vanishes. |
| `placeRestrictions` | empty | Per dimension or biome: no jumpscare, no hurting, or no approaching. |
| `eyesCanAttackWhileLit` | `false` | Artificial light no longer fades or stops eyes. Daylight still does, and spawning still needs darkness. |
| `health` | `1` | Max health. Any damage makes an eye vanish, so it changes nothing. |
| `eyesWander` | `true` | Eyes with no target drift toward dark spots now and then. |
| `idleSoundInterval` | `130` | Ticks after an idle sound before the chance of the next one starts to grow. Vanilla mobs use 80. |
| `glitchedDimensions` | `Limbo` | Dimensions with glitched eyes (see [[Per-place rules]]). |
| `alwaysDarkDimensions` | `Limbo` | Dimensions treated as night at all hours. |
| `debugMode` | `false` | Debug logging. |

## eye_aggression

| Option | Default | Effect |
|---|---|---|
| `enableEyeAggressionEscalation` | `true` | Aggro grows while an eye stalks an unwatching player. |
| `aggroEscalationPerTick` | `0.000167` | Aggro (0 to 1) gained per tick: full in 5 minutes. It drops at twice this rate while watched or without a target. |
| `dimensionAggroMultipliers` | `Limbo=60` | `dimension=multiplier` on `aggroEscalationPerTick`. |
| `eyeAggressionDependsOnLocalDifficulty` | `true` | Eyes start with random aggro up to 0.1 on Easy, 0.2 on Normal, 0.3 on Hard. |
| `eyeAggressionDependsOnLightLevel` | `true` | Aggro grows up to twice as fast in full darkness. |
| `changeColorWithAggro` | `true` | Eyes turn red as aggro grows. Aggro also sets their speed, nothing else. |
| `speedNoAggro` | `0.1` | Speed at no aggro. |
| `speedFullAggro` | `0.5` | Speed at full aggro. |
| `eyeBaseAttackDamage` | `1` | Damage when an eye reaches a player, in half hearts. `0` also stops eyes attacking other mobs. |
| `watchDistance` | `16` | How close a player must be for looking at an eye to make it vanish. |
| `fly` | `true` | Eyes match the player's eye height while approaching. |

## potion

Effects are full potion names such as `potion.poison` (`printPotions` lists them). Durations here are in seconds. One effect is drawn from a pool each time.

| Option | Default | Effect |
|---|---|---|
| `potionNames` | `potion.confusion`, `potion.poison` | Pool for a player an eye jumpscares. Nothing without the jumpscare. |
| `potionDuration` / `potionAmplifier` | `10` / `0` | Their duration and level. |
| `potionCollisionNames` | empty | Pool for a player who walks into a visible eye. |
| `potionCollisionDuration` / `potionCollisionAmplifier` | `10` / `0` | |
| `potionLookNames` | empty | Pool for a player who makes an eye vanish by looking at it. |
| `potionLookDuration` / `potionLookAmplifier` | `10` / `0` | |
| `potionIgnoreDisappearNames` | `potion.blindness`, `potion.invisibility` | A player with one of these can look at eyes without making them vanish. |
| `potionPoolRules` | `attack@Limbo+=potion.wither,potion.blindness` | Changes the pools per dimension or biome. |

## spawning

Eyes spawn through the mod's own spawner, around players who aren't in creative. The Normal values blend toward the Midnight and Halloween values by the server's real-world clock and date; see [[Behavior]].

| Option | Default | Effect |
|---|---|---|
| `enableNaturalSpawn` | `true` | `false` turns the mod's spawner off, for another spawning mod. The `doMobSpawning` gamerule also stops it. |
| `maxSpawnLightLevel` | `15` | Highest light level at the spawn spot. Spawning also needs the spot dark enough for the eye to show. |
| `spawnUnderCover` | `false` | Only spawn where the sky can't be seen. |
| `maxEyesSpawnDistance` | `64` | Farthest distance from a player eyes spawn at. Eyes within 1.5 times this count toward the player's cap. |
| `maxSpawnedInChunk` | `8` | Eyes per chunk, for other spawners only. |
| `despawnAfterAmountOfTicks` | `2400` | Age after which vanilla despawning applies. |
| `spawnCycleIntervalNormal` / `Midnight` / `Halloween` | `150` / `50` / `50` | Ticks between spawn attempts. |
| `maxEyesAroundPlayerNormal` / `Midnight` / `Halloween` | `2` / `3` / `5` | Eyes around each player. |
| `maxTotalEyesPerDimensionNormal` / `Midnight` / `Halloween` | `15` / `15` / `25` | Eyes per dimension. |
| `dimensionEyeMultipliers` | `Limbo=10` | `dimension=multiplier` on spawn rate and both caps. |
| `dimensionSpawnNames` | empty | Dimension list, by name or ID. |
| `dimensionListIsWhitelist` | `false` | `true`: eyes spawn only in the listed dimensions. `false`: everywhere but them. |
| `biomeSpawnNames` | empty | Biome list, plain biome names (no `biome:`), exact. |
| `biomeListIsWhitelist` | `false` | Same, for biomes. |

## mob_interactions

Mob names as `printMobs` lists them.

| Option | Default | Effect |
|---|---|---|
| `wolvesAttackEyes` | `true` | Tamed wolves attack visible eyes they can see. |
| `mobsAttackDormantEyes` | `false` | They also attack eyes faded out by light. |
| `eyesAttackTamedWolves` | `false` | Eyes attack tamed wolves. |
| `mobStringsAttackingEyes` | empty | Mobs that attack eyes. |
| `mobStringsThatEyesAttack` | empty | Mobs eyes attack. |
| `mobStringsFleeingEyes` | `SnowMan`, `Villager` | Mobs that flee eyes. |
| `mobStringsThatEyesFlee` | `Ozelot` | Mobs eyes flee. Ocelots are fled anyway. |

## visual

| Option | Default | Effect |
|---|---|---|
| `scale_factor` | `1` | Eye size. |
| `eye_glow_strength` | `1.3` | Glow brightness. |
| `eye_glow_passes` | `1` | Glow passes (1 to 4). |
| `blinkChance` | `0.02` | Blinking odds: a tenth of this each tick. |
| `blinkDuration` | `5` | Blink length. `1` or less turns blinking off. |
| `white_eye_dimensions` | `Limbo` | Dimensions with white eyes instead of yellow. They still redden with aggro. |
| `jumpscareSeconds` | `10` | Jumpscare length, 2.5 to 60. |
| `jumpscareEyes` | `true` | Show the eyes in the jumpscare. |
| `jumpscareCreature` | `true` | Show the creature in the jumpscare. |
| `enableDynamicLightApproximation` | `true` | Light sources held, worn or dropped within 7.75 blocks fade eyes, as do burning mobs. Built in, no other mod needed. Set the same on server and client. |
| `eyeArtificialLightSensitivityOpenSky` | `1.25` | How strongly artificial light fades eyes in daylit open air. |
| `eyeArtificialLightSensitivityCovered` | `1.45` | The same elsewhere. At 1.45, block light 11 hides eyes completely. |

## sound_volumes

Sliders from 0 (silent) to 1 (the sound file's full loudness). Each player sets their own; the client scales the sounds as they arrive. The defaults bring the eyes in line with vanilla's mobs, and all eye sounds also follow the Hostile Creatures volume.

| Option | Default | Sound |
|---|---|---|
| `laughVolume` | `0.6` | Giggling. |
| `disappearVolume` | `0.6` | The screech of an eye vanishing. |
| `jumpscareVolume` | `1` | The jumpscare's screech. |
| `glitchedLaughVolume` | `0.5` | Laughs and giggles in `glitchedDimensions`. |
| `glitchedWhisperVolume` | `0.5` | Whispers there. |
| `glitchedDisappearVolume` | `0.5` | Sighs and gasps of eyes vanishing there. |
| `glitchedJumpscareVolume` | `0.6` | The jumpscare there. |

## misc

| Option | Default | Effect |
|---|---|---|
| `printDimensions` / `printBiomes` / `printMobs` / `printPotions` | `false` | Log what the lists above accept, after startup: each dimension's name and ID, and the biome, mob and potion names. |
| `damageFromWet` | `0` | Above 0, eyes vanish in water or rain. |
| `spawnCycleSpawnWarningTime` | `200` | Log a warning when a spawn cycle takes longer, in milliseconds. |
| `waveMotionMinAmplitude` / `MaxAmplitude` / `MinSpeed` / `MaxSpeed` | `0.03` / `0.1` / `0.05` / `0.2` | Range of the eyes' bobbing, picked per eye. |
