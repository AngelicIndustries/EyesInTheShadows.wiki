Several options change the eyes by dimension or biome. All are in `config/eyesintheshadows.cfg`.

## Names

- A **dimension** is its name, as `printDimensions` logs it at startup: `Overworld`, `Nether`, `The End`, `Limbo`.
- A **biome** is `biome:` and its name, as `printBiomes` logs it: `biome:Swampland`. It means the biome the player stands in.

Names are exact and case-sensitive. The two spawn lists don't trim spaces either.

## Dimension lists

| Option | Entry | Default | Effect |
|---|---|---|---|
| `dimensionSpawnNames` + `dimensionListIsWhitelist` | `Nether` | empty, blacklist | Where eyes spawn. |
| `biomeSpawnNames` + `biomeListIsWhitelist` | `Swampland` (no prefix) | empty, blacklist | Where eyes spawn. |
| `dimensionEyeMultipliers` | `Limbo=10` | `Limbo=10` | Multiplies the spawn rate and both eye caps. |
| `dimensionAggroMultipliers` | `Limbo=60` | `Limbo=60` | Multiplies how fast aggro grows. |
| `white_eye_dimensions` | `Limbo` | `Limbo` | White eyes instead of yellow. |
| `alwaysDarkDimensions` | `Limbo` | `Limbo` | Night at all hours: eyes spawn, show and attack at any time. Only light keeps them away. |
| `glitchedDimensions` | `Limbo` | `Limbo` | Glitched eyes, see below. |

## placeRestrictions

What the eyes may not do to players in a place. One line per place:

```
place=what
```

`what` is any of these, comma-separated:

| Word | Blocks |
|---|---|
| `jumpscare` | The jumpscare screen, its sound and its potion effect. |
| `hurt` | The damage. |
| `approach` | Creeping up on the player. Eyes only watch. |

An eye that reaches a player it may neither jumpscare nor hurt just vanishes. A line with an unknown word is ignored, with a warning in the log.

```
Overworld=jumpscare
biome:Plains=jumpscare,hurt
Nether=approach
```

Touching and looking at eyes still give potion effects; set those with `potionPoolRules`.

## potionPoolRules

Each event draws one effect from a pool:

| Event | Base pool | When |
|---|---|---|
| `attack` | `potionNames` | An eye reaches the player (the jumpscare). |
| `collision` | `potionCollisionNames` | The player walks into an active eye. |
| `look` | `potionLookNames` | The player looks at an eye. |

A rule changes a pool in one place:

```
event@place=effects     replaces the pool there
event@place+=effects    adds to it
```

Effects are comma-separated potion names (`printPotions` lists them; the `potion.` prefix is optional here), each optionally with its own seconds and amplifier: `potion.wither:8:1`. Modded potions work. `none` draws nothing and lowers the odds of the others. Dimension rules apply first, then biome rules.

```
attack@Limbo+=potion.wither,potion.blindness
attack@biome:Swampland=potion.poison:20:1,none
look@Nether+=potion.confusion
collision@Overworld=none
```

The first line is the default: a Limbo jumpscare can also wither or blind.

## Glitched dimensions

Eyes in `glitchedDimensions`:

- tear sideways and flicker for as long as they make a sound,
- mostly whisper, and giggle now and then,
- go out in a glitch instead of a puff of smoke,
- use their own vanish and jumpscare sounds,
- glitch the whole screen during the jumpscare.
