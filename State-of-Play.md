What a game needs, seen from a game director's side, and how far Gothic-Unity is with it. Use it to see what is left to implement.

- Checked on 2026-11-03.
- `main` at commit dbad206f (2026-11-03). Merged since the last check: [#457](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/457) body slots, [#469](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/469) falling through the floor, [#470](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/470) height offset, [#462](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/462) chest slots, [#468](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/468) saving and loading, [#456](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/456) ledge climbing, [#440](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/440) slot scale.
- Branches and open PRs in more detail: [[State of Play Branches]].
- BoroBongo's branch [`experimental/game-completion-candidate-vibecoded-borobongo`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/experimental/game-completion-candidate-vibecoded-borobongo) at commit 5d435e31 (2026-10-26), PR [#391](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/391).
- Made by reading the code and BoroBongo's review notes on his branch, not by play tests. Done means it exists and works as far as we know - it can still have bugs.

Legend: ✓ done · ~ partial · ✗ missing

## Summary

| Area | `main` ✓ / ~ / ✗ | With BoroBongo's branch ✓ / ~ / ✗ |
|---|---|---|
| [1. Core loop](#1-core-loop) | 2 / 2 / 0 | 4 / 0 / 0 |
| [2. Player character](#2-player-character) | 2 / 1 / 1 | 4 / 0 / 0 |
| [3. World](#3-world) | 4 / 1 / 0 | 4 / 1 / 0 |
| [4. Inhabitants](#4-inhabitants) | 2 / 2 / 0 | 4 / 0 / 0 |
| [5. Combat](#5-combat) | 0 / 4 / 0 | 3 / 1 / 0 |
| [6. Story and quests](#6-story-and-quests) | 3 / 2 / 0 | 4 / 1 / 0 |
| [7. Progression](#7-progression) | 2 / 2 / 0 | 4 / 0 / 0 |
| [8. Economy and items](#8-economy-and-items) | 0 / 3 / 1 | 4 / 0 / 0 |
| [9. Player guidance and UI](#9-player-guidance-and-ui) | 3 / 1 / 0 | 4 / 0 / 0 |
| [10. Audio and visuals](#10-audio-and-visuals) | 2 / 2 / 0 | 3 / 1 / 0 |
| [11. Session flow](#11-session-flow) | 3 / 0 / 1 | 3 / 1 / 0 |
| [12. Accessibility and comfort](#12-accessibility-and-comfort) | 0 / 3 / 0 | 0 / 3 / 0 |
| [13. Platform and tech](#13-platform-and-tech) | 1 / 4 / 0 | 1 / 4 / 0 |
| **Total (54)** | **24 / 27 / 3** | **42 / 12 / 0** |

BoroBongo's branch can't be merged as it is. It forked from `main` before HurricaneVR was removed (PR [#459](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/459)), 52 of its script files still use HurricaneVR (the hero body among them), it changes 431 files, and it overlaps with work that was ported or rebuilt since (PR [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465), [#468](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/468), [#457](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/457)). It was played on PC VR only (G2 to the end), never built for Quest or Pico, and flat mode was never compiled. The way forward is porting it in slices, like PR [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465), onto our own VR interaction layer.

## Left to implement

Biggest gaps first.

| # | Gap | Comes from | Notes |
|---|---|---|---|
| 1 | Magic: hero casting, scrolls, transformations, NPC casters | Port from BoroBongo | His VR side is built on HurricaneVR and needs our interaction layer |
| 2 | Bows and crossbows for the hero, archers among NPCs | Port from BoroBongo | NPC archers are switched off on his branch too |
| 3 | Trading | Port from BoroBongo | VR trading counter with the original prices |
| 4 | Reading books, letters and maps | Port from BoroBongo | Maps show where the hero is |
| 5 | Hero death, game over, ending back to the menu | Port from BoroBongo | Today the hero is only knocked out (PR [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465)) |
| 6 | Wearing armor, rings and amulets | Port from BoroBongo | Together with the body slots of PR [#457](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/457) |
| 7 | NPC melee, knockouts, experience for kills | PR [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) | Open |
| 8 | NPC-started dialogs beyond 5 m (gate guards never warn) | Branch [`fix/dialog-pins-hero`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/fix/dialog-pins-hero) | Needs a headset test, then a PR |
| 9 | Perception: break-ins, murder witnesses, sneaking, theft | Port from BoroBongo | |
| 10 | NPC movement: chasing around obstacles, swimming, falling, fleeing | Port from BoroBongo | Builds navigation at runtime, cost on Quest unknown |
| 11 | Music that follows the situation (fight, threat, night) | Port from BoroBongo | |
| 12 | Fires, torches, particles | Port from BoroBongo | Check the cost on Quest 2 |
| 13 | Production: smithing, alchemy, cooking | Port from BoroBongo, then check | Cooking isn't mentioned on his branch |
| 14 | G2 end-game puzzles, G2 Valley of Mines start-up | Port from BoroBongo | Trigger and mover fixes |
| 15 | Accessibility: remapping, text size, colorblind modes, vignette while moving | New work | |
| 16 | Flat mode and gamepad | New work | |
| 17 | Quest 2 performance | Ongoing | Measure every port on Quest 2 |

## Not planned

Left out on purpose, the original Gothic doesn't have them either:

- Difficulty settings.
- A guided first hour or tutorial.

## Details

Open PRs are the ones that change the feature but aren't merged into `main` yet.

### 1. Core loop

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Player actions: move, look, interact, talk, fight | ✓ | | ✓ | Fighting: see [Combat](#5-combat) |
| Goals: quests, chapters | ✓ from the Gothic scripts | | ✓ | |
| Rewards: loot, experience, story | ~ no experience for kills | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) experience for kills | ✓ | Merge [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) |
| Challenge: difficulty curve, failing, retrying | ~ placeholder damage, hero can't die | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) Gothic damage, hero only knocked out | ✓ hero can die | Hero death |

### 2. Player character

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Control: move, turn, jump, ladders, swim | ✓ plus ledge climbing ([#456](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/456)), height offset ([#470](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/470)) | | ✓ | |
| Body: health, mana, status | ✓ | | ✓ plus a full hero body under the headset | Hero body (optional) |
| Abilities: spells, runes, scrolls | ✗ | | ✓ casting by hand, transformations | Port magic |
| Equipment: inventory, weapons, armor, jewelry | ~ weapons only, no armor, rings or amulets; body slots ([#457](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/457), [#440](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/440)) | | ✓ | Port equipping |

### 3. World

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Space: worlds, level changes, barrier | ✓ | | ✓ plus G2 Valley of Mines start-up fix | Port the start-up fix |
| Life: day and night, weather, animals | ~ rain only partly | | ✓ rain follows the player, fires burn by schedule (one G2 rain check missing) | Port rain and fires |
| Interactive objects: doors, chests, beds, ladders, wheels, switches | ✓ chest slots ([#462](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/462)) | [#467](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/467) chest checks | ✓ plus the full trigger system, G2 end-game puzzles | Port trigger fixes |
| Discovery: landmarks, secrets, dig spots | ✓ | | ✓ plus G2 treasure digging | |
| Persistence: the world remembers changes | ✓ [#468](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/468) | | ~ save and load off by default | |

### 4. Inhabitants

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Daily life: schedules, jobs, sleeping | ✓ but a routine change doesn't interrupt the current action | | ✓ | Interrupt on routine change |
| Perception: seeing, hearing, crime, intruders | ~ break-ins not noticed, NPC-started dialogs refused beyond 5 m | Dialog fix on [`fix/dialog-pins-hero`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/fix/dialog-pins-hero), no PR yet | ✓ witnesses, sneaking, entering huts, chest owners (5 m refusal still there) | Port perceptions, open the dialog PR |
| Social: factions, attitudes | ✓ | | ✓ | |
| Monsters: territory, packs, hunting | ~ | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) melee | ✓ chase around obstacles, swim, fall, flee | Port NPC movement |

### 5. Combat

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Attack types: melee, ranged, magic | ~ hero melee and fists only | | ~ hero bows, crossbows and spells; NPC archers off | Port bows and magic, NPC archers |
| Damage rules: hit, armor, knockout, death | ~ placeholder values | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) Gothic rules | ✓ plus finishing moves | Merge [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) |
| Enemy behavior: approach, flee, call for help | ~ | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) NPC melee | ✓ flee, berserk, drink potions | Port |
| Consequences: loot, experience, reputation, law | ~ looting only | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) experience | ✓ plus murder witnesses | Merge [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465), port witnesses |

### 6. Story and quests

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Main plot: chapters, story gates, ending | ~ ending not wired up | | ✓ G2 played to the end (G1 not) | Port the ending |
| Quests: receive, track, finish, fail | ✓ | | ✓ | |
| Dialog: conversations, choices, conditions | ~ NPC-started dialogs refused beyond 5 m | [`fix/dialog-pins-hero`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/fix/dialog-pins-hero), no PR yet | ~ same refusal | Open the dialog PR |
| Presentation: videos, voice, subtitles | ✓ | | ✓ | |
| Journal: quest log | ✓ | | ✓ | |

### 7. Progression

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Experience and levels | ✓ | | ✓ | |
| Learning: teachers | ~ learned magic and archery can't be used | | ✓ | Comes with magic and bows |
| Power growth: gear, spells, attributes | ~ melee only | | ✓ | Comes with magic and bows |
| Unlocks: areas, guilds, story gates | ✓ | | ✓ | |

### 8. Economy and items

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Items: use effects, reading | ~ eating and drinking work, books, letters and maps can't be read | | ✓ documents, maps with the hero's position | Port documents |
| Trading | ✗ | | ✓ VR trading counter, original prices | Port trading |
| Production: smithing, alchemy, cooking | ~ unchecked | | ✓ alchemy, rune tables, anvil (cooking not mentioned) | Port, check cooking |
| Ownership: owned items, stealing, lock picking | ~ lock picking only | | ✓ pickpocketing (G1), owners guard chests | Port |

### 9. Player guidance and UI

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| HUD: health, enemy health, names of what you look at | ✓ | | ✓ plus hit numbers | |
| Menus: inventory, status, quest log, map, save, settings | ~ no map | | ✓ maps as readable items, item details | Comes with documents |
| Onboarding: controls help | ✓ a controls page in the menu | | ✓ | |
| Feedback: haptics, highlights, sounds | ✓ body slots tick ([#457](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/457)) | | ✓ | |

### 10. Audio and visuals

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Music: changes with the situation | ~ music zones only, fight and threat themes never play | | ✓ zones by position, fight and night themes | Port music |
| Sound: effects, ambience, footsteps | ✓ | | ✓ plus hero footsteps, echo, death screams | |
| Voice: NPC and hero lines | ✓ | | ✓ plus Ogg dubbing for mods | |
| Visuals: lighting, animation, particles | ~ particles, decals and eye blinking off | [#460](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/460) no pop-in after loading | ~ lightmaps, caves lit by torches, talking faces; particles still off by default | Port, check on Quest 2 |

### 11. Session flow

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Start: main menu, new game, intro | ✓ | | ✓ plus game profiles | |
| Saving and loading | ✓ [#468](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/468) | | ~ off by default | |
| Settings | ✓ | | ✓ | |
| End: death, game over, ending, credits | ✗ | [#465](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/465) hero only knocked out | ✓ hero death with a death menu, ending back to the menu | Port hero death and ending |

### 12. Accessibility and comfort

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Controls: remapping, one hand, seated | ~ seated or standing only | | ~ | New work |
| Readability: subtitles, text size, colorblind modes | ~ subtitles only | | ~ | New work |
| VR comfort: ways to move, vignette, turning | ~ no vignette while moving, height offset ([#470](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/470)) | | ~ | New work |

### 13. Platform and tech

| Feature | `main` | Open PRs | BoroBongo's branch | Left to do |
|---|---|---|---|---|
| Performance: Quest 2 frame rate, loading | ~ in progress | [#458](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/458) stutter, [#460](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/460) loading | ~ never run on Quest, heavier (lights, runtime navigation, particles) | Measure every port on Quest 2 |
| Input: VR, flat screen, gamepad | ~ flat mode minimal, no gamepad | | ~ flat mode not compiled | New work |
| Languages | ✓ | | ✓ | |
| Stability | ~ known G2 script crash in Khorinis, falling through the floor guarded ([#469](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/469)) | [#467](https://github.com/Gothic-Unity-Project/Gothic-Unity/pull/467) crash fix | ~ many fixes, much untested code | |
| Distribution: builds, updates, mods | ~ automated builds, Ikarus and LeGo mods don't run | | ~ G1 Mroczne Tajemnice playable, G2 Union mods start | Port mod fixes |
