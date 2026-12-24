# Game Design Spec: Bubby’s Zombie Line Defense

## Overview
**Title:** Zombie Defense  
**Credit:** Original idea by Bubbie (December 24, 2026)  
**Genre:** 2D side-view zombie defense / arcade survival  
**Platform:** Single-file HTML5 Canvas game (vanilla JavaScript, no external assets required; use simple shapes/colors)  
**Core fantasy:** Defend your line from waves of goofy but dangerous zombies using lasers, helper bots, drones, and towers.

## Goal
Survive as long as possible by stopping zombies from crossing the defense line. There is no final level; the game gets harder over time. The main goal is fun zombie-stopping action.

## Play Area
- 2D side-view battlefield.
- Zombies spawn on the right side of the screen and move left toward the player’s base.
- A visible vertical **defense line** near the left side marks the danger zone.
- Ground level runs along the bottom; flying zombies travel above it.

## Controls
- **Left Arrow / Right Arrow:** Move the player character left and right along the ground.
- **Space:** Fire the player’s laser (hold for continuous fire, or auto-fire if held down).
- **1 / 2 / 3 / 4** (or clickable buttons): Build/upgrade defenses when enough materials are available.
- **P:** Pause/resume.
- **R:** Restart after game over.

## Player & Health
- The player controls a defender character near the defense line.
- Player starts with **10 hearts (lives)**.
- When **any zombie crosses the defense line**, the player loses **1 heart** and that zombie disappears.
- When hearts reach **0**, the game ends with a **Game Over** screen.
- Display current hearts prominently in the HUD.

## Core Gameplay Loop
1. Zombies spawn from the right in increasing waves.
2. Player moves and shoots lasers to damage zombies.
3. Defeated zombies drop **materials (scrap)**.
4. Player spends materials to deploy bots/towers or upgrade drones.
5. Different zombie types require different counters.
6. Survive as long as possible; difficulty ramps up over time.

## Enemies
| Enemy | Behavior | Threat | Counter |
|---|---|---|---|
| **Walker Zombie** | Walks left along the ground at normal speed. | Crosses the line if not stopped. | Laser, bot, drone, tower. |
| **Flying Zombie** | Flies above ground, can pass over towers. | Harder to block with ground defenses. | Laser, drone/airplane. Worth more points (optional). |
| **Jumping Zombie** | Moves on ground but jumps over towers/walls. Vulnerable while mid-air. | Bypasses walls. | Laser, upper drone, grabber plane while airborne. |
| **Zombie Alchemist** | Ground or slow-moving special zombie that throws damaging potion blobs at nearby drones. Does not damage the upgraded airplane. | Can destroy normal drones. | Player laser, attack bot, or upgraded airplane. |

**Spawn rules (suggested):**
- Start with walkers only.
- Gradually introduce flying, jumping, and alchemist zombies.
- Increase spawn rate and mix over time.

## Defenses & Upgrades
All defenses except the player’s laser are bought/earned with materials.

### 1. Player Laser (default)
- Fires straight forward from the player.
- Reliable basic weapon against all zombie types.
- Can be aimed by player position (move left/right to line up shots).

### 2. Attack Bot (ground helper)
- Costs materials to deploy.
- Automatically runs toward the nearest ground zombie and attacks it on contact.
- Good for handling walkers and distracting alchemists.
- Has limited HP; disappears when destroyed.

### 3. Drone (air helper, base)
- Costs materials to deploy.
- Hovers and automatically attacks zombies at **both high and low** positions (ground and flying).
- Can be damaged/destroyed by Zombie Alchemist attacks.
- Limited HP.

### 4. Airplane Upgrade (drone upgrade)
- Costs materials to upgrade an existing drone.
- Flies and shoots at zombies, prioritizing **Zombie Alchemists**.
- **Immune to Zombie Alchemist damage**.
- Strong all-around air unit.

### 5. Grabber Plane (drone upgrade / special unit)
- Costs materials to build or upgrade into.
- Targets **Jumping Zombies**.
- When a jumping zombie is in mid-air, the grabber plane swoops in, grabs it, and removes it from play.
- Does little/no damage to non-jumping zombies (specialized counter).

### 6. Tower / Wall
- Costs materials to place on the ground.
- Blocks **ground zombies** (walkers, alchemists) from passing until the tower is destroyed or bypassed.
- **Jumping Zombies can jump over towers.**
- **Flying Zombies pass over towers.**
- Has HP and can be damaged by zombies attacking it.

## Materials & Economy
- Defeated zombies drop **material scraps** (small collectible icons).
- Materials are added to the player’s inventory automatically or by touching them.
- Suggested costs (tunable):
  - Attack Bot: 25 materials
  - Tower/Wall: 30 materials
  - Drone: 50 materials
  - Upgrade Drone → Airplane: 75 materials
  - Upgrade Drone → Grabber Plane: 75 materials
- HUD shows current material count and available actions.

## Scoring (optional but recommended for feedback)
- Main objective is survival, not score.
- Show a fun stats counter in the HUD:
  - **Zombies defeated:** total count
  - Optional bonus: Flying Zombie defeats = 100 points, others = 10 points
- Display “Time Survived” and “Zombies Defeated” on the Game Over screen.

## HUD / UI
- Top bar shows: Hearts, Materials, Zombies Defeated, Time Survived.
- Bottom or side panel shows build/upgrade buttons with costs and hotkeys.
- Brief on-screen messages for events (e.g., “Drone upgraded to Airplane!”, “Zombie crossed the line! -1 heart”).
- Start screen with title, controls, and “Play” button.
- Game Over screen with stats and “Restart” button.

## Visual & Audio Style
- Simple, readable 2D graphics (colored shapes/sprites are fine).
- Distinct silhouettes/colors per enemy type (e.g., walker green, flying purple, jumper orange, alchemist dark green with potion).
- Clear projectile and hit effects.
- Optional simple sound effects: laser shot, zombie hit, material pickup, tower break, heart lost, game over.

## Tuning / Balance Notes (for the AI to implement)
- Keep early game easy so the player learns enemy types.
- Introduce one new enemy type at a time.
- Make jumping zombies and alchemists rare at first.
- Cap maximum on-screen enemies/units for performance.
- Ensure every enemy type has at least one clear counter.
- Make values easy to tweak in a config object at the top of the code.

## Stretch Goals (optional)
- Multiple weapon levels for the player laser.
- Boss wave (giant alchemist zombie).
- Different maps or backgrounds.
- Save best survival time/local high score in `localStorage`.
- Mobile touch controls.
