# 🔥 Emberdeep — 3 floors, up to 39 chambers, 72 monsters, 1 enraging boss

[![make.fun · best-dungeon-crawler-game-20261226-1200](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![rank](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/rank.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![reward](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/reward.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)

**5 monster kinds with 5 different behaviours. 9 treasure chests. 4 stackable
relic types. Gold-crowned elites that guarantee relic drops. An Ember Nova
panic button. And Malachar, Keeper of Embers, who enrages at half health and
widens his ember ring from 14 to 18 bolts.**

All of it in **one HTML file** (~77 KB) — no build step, no dependencies, no
network, no image or audio assets: every sprite is drawn in code and the sound
is WebAudio. Open `game/index.html` in a desktop browser, press **ENTER**, and
you are playing in under a second. It plays fully offline.

![Floor 2 combo combat: elite cultist, all five monster kinds labelled, loot, minimap and HUD](screenshots/1-emberdeep.jpg)

## The run, by the numbers

Every count below is what the code actually spawns — no rounding up.

| | Floor I · Violet Crypt | Floor II · Teal Depths | Floor III · Crimson Keep | Full run |
|---|---|---|---|---|
| Chambers (procedural, + corridors) | up to 13 | up to 13 | up to 13 | **up to 39** |
| Monsters | 20 | 24 | 28 + boss | **72 + Malachar** |
| Monster kinds fielded | imp, rat, cultist | all five | all five | **5 kinds** |
| Treasure chests (each guarantees a relic) | 3 | 3 | 3 | **9** |
| Spike traps (warn, then bite) | 9 | 11 | 13 | **33** |
| Scattered loot drops | 14 | 14 | 14 | **42** |
| Stair gate | open | **locked — Brass Key on this floor** | boss bars the way | — |

Honesty notes: the generator *targets* 13 chambers per floor and lands there
on the overwhelming majority of rolls; on a crowded roll it settles for 11–12
rather than overlapping rooms, hence "up to 39". Each floor guarantees at
least one of every monster kind it fields. Elites are a 12% roll per monster,
so expect roughly 8–9 gold crowns per run — that one is luck, not a promise.

## Three signature mechanics — try these first

1. **💥 Ember Nova (`R`)** — 18 mana, a 205px blast dealing 1.7× damage with
   heavy knockback, 5-second cooldown. It is the surrounded-button: it breaks
   a rat swarm, shoves a brute out of slam range, clears Malachar's summoned
   imps, and every hit feeds your combo meter. The HUD pip shows when it's back.
2. **👑 Gold-crowned elites** — any monster can roll elite: **2.6× health, +4
   damage, a bigger body, 3× XP and gold, and a guaranteed relic drop**. They
   are visibly crowned and ringed in gold, so the risk/reward call is yours:
   hunt crowns and crack all 9 chests and your build snowballs; skip them and
   floor III will feel it.
3. **🔥 Malachar enrages** — the 520-HP boss cycles three telegraphed attacks
   (radial ember ring, summon 3 imps, charge) plus a 5-bolt spread. Below
   **50% HP he enrages**: faster movement, a tighter attack cycle, a white-hot
   core, and the ring grows **14 → 18 bolts**. Dash through the gaps — you're
   invulnerable mid-dash — and save Nova for the summons.

![Malachar enraged on floor 3: dodge the ember ring](screenshots/2-emberdeep.jpg)

## Judge's quick tour (60 seconds)

1. Press **ENTER** — you spawn on floor 1 with the objective tracker on screen.
2. Click-cast at the nearest monster; **Shift** dashes through it, **R** is Ember Nova.
3. Crack a glowing **treasure chest**, grab the labelled loot, hunt a gold-crowned **elite**.
4. On floor 2, find the **Brass Key** and unlock the stair gate (**F**).
5. Floor 3 is **Malachar**: dodge his ember ring, survive the enrage at half
   HP, then take the stairs to the graded victory screen.

Screenshot 1 is real floor-2 combat (hero, five monster kinds, loot, minimap,
HUD); 2 is the boss enrage; 3 is chest/loot/key; 4 is the title screen. All
four are real renders of staged game state (`game/index.html?shot=1..4` in
headless Chrome) — no mock-ups.

## Five monsters, five behaviours

| Monster | Behaviour | Counterplay |
|---|---|---|
| 🔥 Cinder Imp | **Lunges** at you from mid-range | Sidestep the lunge, punish the landing |
| 🐀 Gloom Rat | **Swarms** — fastest thing in the deep | Ember Nova, or keep backing up while casting |
| 🧙 Hex Cultist | **Kites** — holds range and hexes you | Close the gap with a dash |
| 🪨 Stone Brute | **Telegraphs a floor slam** (dashed ring) | Step out of the ring before it lands |
| 👻 Void Wraith | **Blinks** to your flank in a violet burst | Keep moving; Nova the moment it appears |

Brutes and wraiths join from floor II; floor I fields imps, rats and cultists.
Any of the five can be the gold-crowned elite.

## Relics & progression

Four relic types, and **duplicates stack** — a second Runed Blade is another
+4 damage, not a dead drop:

| Relic | Effect | Where it drops |
|---|---|---|
| 🗡️ Runed Blade | +4 damage | any chest or elite (one relic guaranteed per chest/elite, type random) |
| 🧥 Wardweave Cloak | +2 armor | any chest or elite (one relic guaranteed per chest/elite, type random) |
| 🥾 Swiftwind Boots | +move speed | any chest or elite (one relic guaranteed per chest/elite, type random) |
| 💎 Heart of the Deep | +25 max HP (and heal 25) | any chest or elite (one relic guaranteed per chest/elite, type random) |

Plus XP level-ups (+16 max HP, +3 damage, heal), Ember Draughts (**Q**, +55
HP), Starwater Flasks (**E**, full mana), magnetised gold, and a live
inventory in the HUD. Score = gold×2 + kills×75 + floors×500 + best combo×10,
with the run timer always on screen; death and victory screens grade the run.

![Cracking a chest on floor 1: Brass Key, relic and gold loot](screenshots/3-emberdeep.jpg)

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Move |
| Mouse + click | Aim & cast ember bolts |
| Shift / Space | Dash (brief invulnerability — dash over spikes!) |
| R | Ember Nova: area blast + knockback (18 mana, 5s cooldown) |
| Q | Ember Draught (heal +55) |
| E | Starwater Flask (refill mana) |
| F | Take the stairs |
| P / Esc | Pause |

## What's in the deep

- **Procedural floors** — chambers & corridors, line-of-sight fog of war, an
  explored-floor minimap (you, stairs, chests, loot and the boss are marked),
  torches, banners, pillars, braziers, crystals, patterned rugs, bones, rubble.
  Bright, readable palette: explored tiles stay near full brightness.
- **Combo combat** — hitstop, knockback, 16% crits at 1.9×, projectile trails,
  dash i-frames, Ember Nova, floating damage numbers, a damage-direction
  indicator and a low-HP heartbeat vignette. Your best combo feeds your score.
- **Treasure & traps** — 3 chests per floor burst into gold, a relic and a
  potion/flask; spike traps show a red rim before they bite. Gold is
  magnetised: run through a hoard and vacuum it up.
- **Presentation** — cinematic title scene, floor-intro banners, particles,
  screen shake, drifting dungeon embers and WebAudio sound.

## Tips for delvers

- Save Ember Nova for when you're surrounded — the knockback buys breathing room.
- A red-rimmed trap plate is about to spike. Dash across it; you're invulnerable mid-dash.
- Wraiths blink to your flank — keep moving and watch for the violet burst.
- Don't descend under-levelled: elites and chests on floor 1 pay for floor 3.
- When Malachar enrages, count the ring: 18 bolts means smaller gaps — dash, don't walk.

![Emberdeep title screen](screenshots/4-emberdeep.jpg)

## Run it

- **Play:** open `game/index.html` (Chrome/Edge/Firefox, desktop, keyboard + mouse).
- **Serve:** `node serve.ts`, then <http://localhost:8080>.
- **Package (make.fun dossier):** `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  copies `game/` + `screenshots/` to `out/` and writes `out/dossier.json`.

The whole game is the single file `game/index.html`; `main.ts` / `serve.ts` /
`vendor/` are the make.fun kit harness.

## Make.fun submission notes

Bounty: `best-dungeon-crawler-game-20261226-1200` — entry $1 USDC, ends
2026-12-27 12:00 UTC (19:00 WIB). Entry prepared: kit starter `main.ts` +
`vendor/makefun-game.ts`, 4 screenshots in `screenshots/`, dossier validated
locally with `MAKEFUN_OUTPUT_DIR=out node main.ts`.
