# Hulk Mod (Fabric, Minecraft Java 1.21.1)

## Controls
| Key | Move | What happens |
|-----|------|--------------|
| **G** | Transform / revert | Heartbeat, clothes tearing, then a huge roar. You grow 1.5x, turn green, gain +10 hearts, 2x speed, giant leaps, no fall damage until ~43 blocks, extra armor and reach. |
| **H** | Thunderclap | Hands sweep apart, then CLAP: thunder, sonic boom, flash. A shockwave ring expands (16 blocks), jagged cracks race across the ground, and mobs are damaged and flung. Glass, leaves and plants are flattened. 8s cooldown. |
| **J** | Super Punch | Lunge + heavy punch (7 block reach). Direct hit = 40 damage and launched. Carves a wide crater, throws debris, cracks radiate out, and a shockwave hits everything nearby. 5s cooldown. |

Bonus: big leaps end with a **landing slam** (small shockwave + cracks), every stride thumps, and the camera shakes with each impact.
Rebind keys in Options > Controls > "Hulk Mod".

## Build
1. Install JDK 21.
2. In this folder run `gradle wrapper --gradle-version 8.10.2` once (or copy the `gradle/` folder and `gradlew` scripts from the Fabric example mod), then:
   `./gradlew build`
3. Take `build/libs/hulkmod-1.0.0.jar`, put it in your `mods` folder along with
   **Fabric Loader 0.16.x** and **Fabric API 0.102.0+1.21.1** (Minecraft 1.21.1).
   For multiplayer, both server and clients need the jar.
   For development: `./gradlew runClient`.

## Tuning
Everything (size, speed, jump, cooldowns, damage, radii) lives in `HulkConfig.java`.
Set `BREAK_BLOCKS = false` for no terrain damage (also respects the `doMobGriefing` gamerule).

## Sounds
All sound effects are layered vanilla sounds (Ravager + Warden + Ender Dragon roars, lightning, explosions,
sonic boom, anvils, iron golem steps...), pitched down so they sound enormous. No audio files needed.
To use custom audio later, add `.ogg` files + `sounds.json` under `assets/hulkmod/` and register SoundEvents.

## Skin
`tools/generate_skin.py` generates `textures/entity/hulk.png`. Replace it with any 64x64 skin you like.
