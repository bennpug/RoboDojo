# Robo Dojo

A two-player local fighting game built in Java with Swing. Two fighters share one keyboard and battle until one runs out of health.

## Features

- **60 FPS game loop** driven by a Swing `Timer` (16 ms ticks) that updates physics, input and rendering each frame
- **Platformer physics**: acceleration-based movement with a speed cap, jumping with gravity, ground collision and screen wrap-around
- **Combat system**: directional punches with rectangle hitbox collision (`Rectangle.intersects`), 10-damage hits, knockback and hit-stun
- **Cooldowns**: separate attack and dodge cooldowns, with a shorter attack cooldown rewarded on a successful hit
- **Dodge dash** that moves the fighter away from the direction they face
- **Screen shake** on hits, applied as a random `Graphics2D` translation for 10 frames
- **HUD**: health bars, attack and dodge cooldown bars, player name tags and a match timer (mm:ss), plus a win screen

## Controls

| Action | Player 1 (red) | Player 2 (blue) |
| --- | --- | --- |
| Move | A / D | Left / Right arrows |
| Jump | W | Up arrow |
| Dodge | S | Down arrow |
| Attack | F | M |

## How to run

Requires Java 8 or later.

```bash
javac -d bin src/RoboDojo/*.java
java -cp bin RoboDojo.GameLauncher2
```

Or import the folder into Eclipse as an existing project and run `GameLauncher2`.

## Project structure

| File | Role |
| --- | --- |
| `GameLauncher2.java` | Creates the 800x600 window and starts the game |
| `Background2.java` | Game panel: main loop, keyboard input, rendering, screen shake, win check |
| `Player.java` (`Player2` class) | Fighter state: movement physics, attacks, dodges, cooldowns, hitboxes |
| `HUD2.java` | Health and cooldown bars, timer, name tags, win message |
| `Sound2.java` | Placeholder for sound effects (audio files are in `SourceFolder/`) |

## Planned

- Wire up the sound effects in `SourceFolder/` (attack, jump, dodge, walk, win)
- Add the dojo background image and character sprites
