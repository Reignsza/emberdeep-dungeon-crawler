# 🔥 Emberdeep — descend, loot, slay Malachar

[![make.fun · best-dungeon-crawler-game-20261226-1200](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![rank](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/rank.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![reward](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/reward.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)

An original, complete dungeon crawler in **one HTML file** — no build step, no
dependencies, no network. Open `game/index.html` in a desktop browser and press
**ENTER**. It plays fully offline.

![Floor 2 combo combat: elite cultist, labelled monsters and loot, minimap and HUD](screenshots/1-emberdeep.jpg)

Descend three procedurally generated floors — **the Violet Crypt**, **the Teal
Depths**, **the Crimson Keep** — crack treasure chests, dodge spike traps, hunt
gold-crowned elites for relics, find the Brass Key for the locked stair gate,
and slay **Malachar, Keeper of Embers** before he enrages.

![Malachar enrages: dodge the ember ring](screenshots/2-emberdeep.jpg)

## Judge's quick tour (60 seconds)

1. Press **ENTER** — you spawn on floor 1 with the objective tracker on screen.
2. Click-cast at the nearest monster; **Shift** dashes through it, **R** is Ember Nova.
3. Crack a glowing **treasure chest**, grab the labelled loot, hunt a gold-crowned **elite**.
4. Find the **Brass Key**, unlock the stairs (**F**), repeat deeper — floor 3 is **Malachar**:
   dodge his ember ring, survive the enrage at half HP, and claim the graded victory screen.

Screenshot 1 is real floor-2 combat (hero, five monster kinds, loot, minimap, HUD);
2 is the boss enrage; 3 is chest/loot/key; 4 is the title screen.

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Move |
| Mouse + click | Aim & cast ember bolts |
| Shift / Space | Dash (brief invulnerability — dash over spikes!) |
| R | Ember Nova: area blast + knockback (18 mana) |
| Q | Ember Draught (heal +55) |
| E | Starwater Flask (refill mana) |
| F | Take the stairs |
| P / Esc | Pause |

## What's in the deep

- **Procedural floors** — rooms & corridors, line-of-sight fog of war, an
  explored-floor minimap (stairs, chests and the boss are marked), torches,
  banners, pillars, braziers, crystals, patterned rugs, bones and rubble.
- **Five monster kinds, five behaviours** — Cinder Imps *lunge*, Gloom Rats
  swarm, Hex Cultists keep their distance and hex you, Stone Brutes telegraph
  a floor *slam*, Void Wraiths *blink* behind you.
- **Elites** — gold-crowned, 2.6× health, triple rewards, and a guaranteed
  relic drop. Worth the risk.
- **Treasure & traps** — three chests per floor burst into gold and gear;
  spike traps warn (red rim) before they bite. Gold is magnetised: run
  through a hoard and vacuum it up.
- **Combo combat** — hitstop, knockback, crits, projectile trails, dash
  i-frames, Ember Nova, a damage-direction indicator and a low-HP heartbeat
  vignette. Your best combo feeds your score.
- **Progression** — XP and level-ups, potions, keys, and relics that raise
  damage, armor, speed and max HP. Score + run timer are always on screen;
  death and victory screens grade the run.
- **A real boss** — Malachar telegraphs radial ember bursts, summons imps,
  charges, and enrages below half HP: faster, denser rings, white-hot core.
- **Presentation** — cinematic title scene, floor-intro banners, particles,
  screen shake, drifting dungeon embers and WebAudio sound. Every sprite is
  drawn in code; there are no image or audio assets to download.

![Cracking a chest on floor 1: Brass Key, relic and gold loot](screenshots/3-emberdeep.jpg)

## Tips for delvers

- Save Ember Nova for when you're surrounded — the knockback buys breathing room.
- A red-rimmed trap plate is about to spike. Dash across it; you're invulnerable mid-dash.
- Wraiths blink to your flank — keep moving and watch for the violet burst.
- Don't descend under-levelled: elites and chests on floor 1 pay for floor 3.

![Emberdeep title screen](screenshots/4-emberdeep.jpg)

## Run it

- **Play:** open `game/index.html` (Chrome/Edge/Firefox, desktop, keyboard + mouse).
- **Serve:** `node serve.ts`, then <http://localhost:8080>.
- **Package (make.fun dossier):** `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  copies `game/` + `screenshots/` to `out/` and writes `out/dossier.json`.

Screenshots are real renders of the game (`game/index.html?shot=1..4` in
headless Chrome, staged game state, no mock-ups). The whole game is the single
file `game/index.html` (~77 KB); `main.ts`/`serve.ts`/`vendor/` are the
make.fun kit harness.

## Make.fun submission notes

Bounty: `best-dungeon-crawler-game-20261226-1200` — entry $1 USDC, ends
2026-12-27 12:00 UTC (19:00 WIB). Entry prepared: kit starter `main.ts` +
`vendor/makefun-game.ts`, 4 screenshots in `screenshots/`, dossier validated
locally with `MAKEFUN_OUTPUT_DIR=out node main.ts`.
