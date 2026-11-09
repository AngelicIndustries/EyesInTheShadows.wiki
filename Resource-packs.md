All paths are under `assets/eyesintheshadows/`.

## Textures

| File | Default size | Use |
|---|---|---|
| `textures/entity/eyes1.png` | 32x32 | The eyes: a 13x5 strip at the top left, open, then four blink frames below it every 5 pixels. White eyes are made from it in game. |
| `textures/jumpscare/eyes_0.png`, `eyes_1.png`, ... | 13x6 to 15x12 | The jumpscare's eyes, opening frame by frame; the last stays. Read from `eyes_0` until a number is missing, so a pack can use any count (up to 64). Each is drawn at its own size, scaled up by whole pixels. |
| `textures/jumpscare/creature.png` | 2048x1024 | The creature in the jumpscare, drawn as tall as the screen. |
| `textures/items/spawn_egg.png`, `spawn_egg_overlay.png` | 16x16 | The spawn egg, tinted. |
| `logo.png`, `background.png` | 512x512, 512x256 | The mod list's logo and background. |

`jumpscareEyes` and `jumpscareCreature` turn the jumpscare's images off.

## Sounds

Events in `sounds.json`, all in the hostile category. Each has a volume slider in the config (see [[Configuration]]).

| Event | Plays | Files |
|---|---|---|
| `mob.eyes.laugh` | Idle | `tickle1` to `tickle4` |
| `mob.eyes.disappear` | Vanishing | `screech` |
| `mob.eyes.jumpscare` | Jumpscare | `screech2` |
| `mob.eyes.glitched.laugh` | Idle, glitched dimensions | `glitched/laugh1` to `4`, `glitched/giggle1` to `5` |
| `mob.eyes.glitched.whisper` | Idle, glitched dimensions | `glitched/whisper1`, `2` |
| `mob.eyes.glitched.disappear` | Vanishing, glitched dimensions | `glitched/disappear` and 12 `disappear_*` takes |
| `mob.eyes.glitched.jumpscare` | Jumpscare, glitched dimensions | `glitched/jumpscare1` to `3` |

Files are `.ogg` in `sounds/`. A pack can replace them or override `sounds.json` to change the lists.

## Jumpscare glitch shader

Used in glitched dimensions:

- `shaders/post/jumpscare_glitch.json`
- `assets/minecraft/shaders/program/eyesintheshadows_jumpscare_glitch.json` and `.fsh`, with the uniforms `Intensity` and `Clock`.
