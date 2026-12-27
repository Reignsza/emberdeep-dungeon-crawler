# Emberdeep — a tiny dungeon crawler

[![make.fun · best-dungeon-crawler-game-20261226-1200](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![rank](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/rank.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)
[![reward](https://make.fun/badge/best-dungeon-crawler-game-20261226-1200/Reignsza/emberdeep-dungeon-crawler/reward.svg)](https://make.fun/bounty/best-dungeon-crawler-game-20261226-1200?utm_source=github&utm_medium=readme&utm_campaign=best-dungeon-crawler-game-20261226-1200)


Original, complete dungeon crawler that plays offline in a desktop browser from static files.
Open `game/index.html` in Chrome — no network, no build step, no dependencies.

Descend 3 procedurally generated floors, fight 5 monster types, collect loot and relics,
find brass keys for locked stair gates, and slay **Malachar, Keeper of Embers** on floor 3.

## Controls
- WASD / arrows — move
- Mouse + click — aim & cast ember bolts
- Shift / Space — dash (brief invulnerability)
- R — Ember Nova: area blast + knockback (18 mana)
- Q — Ember Draught (heal) · E — Starwater Flask (mana)
- F — take the stairs · P / Esc — pause

## Features
- Procedural rooms & corridors, fog of war, explored-floor minimap
- Three themed floors (violet crypt, teal depths, crimson keep) with torches, crystals,
  rugs, mushrooms, bones and rubble dressing every room
- Health / mana / XP / level-ups, gold, potions, keys, relic inventory, ability cooldown pips
- Combo combat: hitstop, knockback, crits, projectile trails, dash, Ember Nova, low-HP warning
- Melee + ranged monster AI, particles, screen shake, WebAudio sound
- Loot drops, equipment upgrades (damage / armor / speed / max HP)
- Two-phase boss: Malachar telegraphs radial ember bursts, summons imps, charges,
  and enrages below half HP
- Cinematic title screen, pause, death and victory screens

## Make.fun submission notes
Bounty: best-dungeon-crawler-game-20261226-1200 — entry $1 USDC, ends 2026-12-27 12:00 UTC (19:00 WIB).
Entry prepared: kit starter main.ts + vendor/makefun-game.ts, 4 screenshots in screenshots/
(real renders via game/index.html?shot=1..4 in headless Chrome), dossier validated locally with
`MAKEFUN_OUTPUT_DIR=out node main.ts`. Serve locally with `node serve.ts`.
