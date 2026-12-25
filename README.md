# Zombie Defense

Original idea by Bubbie (December 24, 2026).

A single-file HTML5 canvas game. Zombies march in from the right; stop them from crossing the red defense line using your laser, bots, drones, planes and towers. You have 10 hearts, and there is no final level. The game just gets harder.

## Play

Open `index.html` in a browser. No build step or server needed.

## Controls

| Key | Action |
|---|---|
| ← / → | Move |
| ↑ / ↓ | Aim laser |
| Space | Fire laser (hold to auto-fire) |
| 1 / B | Attack Bot (25) |
| 2 / T | Tower (30) |
| 3 / D | Drone (50) |
| 4 / A | Upgrade a drone to Airplane (75) |
| 5 / G | Upgrade a drone to Grabber Plane (75) |
| P | Pause / resume |
| M | Mute |
| R | Restart after game over |

The buttons under the game do the same as the keys. You can buy as many units as you can afford, up to the caps in `CFG.caps`.

## Zombies

| Zombie | Behavior | Counter |
|---|---|---|
| Walker (green) | Walks along the ground | Laser, bot, tower, drone |
| Flyer (purple) | Flies over towers; worth 100 points | Laser, drone, airplane |
| Jumper (orange) | Jumps over towers; takes double damage mid-air | Laser, grabber plane |
| Alchemist (dark green) | Throws potions at drones | Laser, bot, airplane (immune to potions) |

Defeated zombies drop scrap, which flies to you and pays for new defenses.

## Tuning

All balance values (costs, health, speeds, spawn rate, caps) are in the `CFG` object at the top of the script in `index.html`.

The full design is in [`zombie-line-defense-game-plan.md`](zombie-line-defense-game-plan.md).
