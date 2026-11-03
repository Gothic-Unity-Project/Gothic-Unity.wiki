What Gothic-Unity can do on `main`, in the open branches and PRs, and on BoroBongo's branch - and what is still missing. The [[State of Play]] page compares only `main` with BoroBongo's branch; this page adds everything that is built but not merged yet.

- Checked on 2026-11-03.
- `main` at commit dbad206f (2026-11-03).
- Merged since the last check (2026-11-01): #462 chest slots, #468 saving and loading (both 2026-11-02), #456 ledge climbing, #440 slot scale (both 2026-11-03).
- "Our branches": the pushed `feature/…` and `fix/…` branches and the open PRs #458, #460, #465, #466, #467. Nothing of it is on `main` yet. #467 is next to merge.
- BoroBongo's branch [`experimental/game-completion-candidate-vibecoded-borobongo`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/experimental/game-completion-candidate-vibecoded-borobongo) at commit 9debdbda (2026-10-31). Parts of it are open as stacked PRs #471 to #481 ("Wave 2"); #478 (saving and loading) was closed after #468 was merged. A PR number in that column means the feature is in that PR, "branch" means only on the branch so far.
- Made by reading the code and testing in the Unity editor (mostly Gothic 1, little in the headset). BoroBongo's side comes from his code and PR descriptions, not from play tests. Done means it exists and works as far as we know - it can still have bugs.

Legend: ✓ done · ~ partial · ✗ missing · ? not checked · – not applicable

## Summary

| Area | `main` ✓ / ~ / ✗ | With our branches ✓ / ~ / ✗ | BoroBongo ✓ / ~ / ✗ |
|---|---|---|---|
| [World](#world) | 5 / 2 / 10 | 16 / 1 / 0 | 11 / 3 / 3 |
| [Hero](#hero) | 4 / 1 / 8 | 12 / 0 / 1 | 7 / 1 / 4 |
| [Combat](#combat) | 1 / 2 / 9 | 12 / 0 / 0 | 10 / 2 / 0 |
| [NPCs](#npcs) | 1 / 4 / 19 | 24 / 0 / 0 | 18 / 4 / 1 |
| [Story, dialog, items](#story-dialog-items) | 2 / 2 / 4 | 6 / 0 / 2 | 7 / 1 / 0 |
| [Sound and visuals](#sound-and-visuals) | 0 / 4 / 2 | 6 / 0 / 0 | 2 / 1 / 1 |
| [Session, comfort, platform](#session-comfort-platform) | 2 / 3 / 7 | 7 / 3 / 2 | 3 / 3 / 5 |
| **All** | **15 / 18 / 59** | **83 / 4 / 5** | **58 / 15 / 14** |

## Same ground in two places

Our branches and BoroBongo's Wave 2 PRs build several features twice, in different ways. They should be compared and one way chosen before either is merged. Saving and loading is settled: #468 is on `main`, #478 was closed.

| Area | Our side | BoroBongo's side |
|---|---|---|
| Knockout, death, experience | #465, `feature/hero-death`, `feature/vr-knockout-view` | #474, #476 |
| NPC fights, archers, spell casters | #465, `feature/npc-ranged-attacks`, `feature/magic` | #479, #481 |
| NPC chase, falling, swimming, climbing | `feature/npc-chase-waynet` (waynet), `feature/npc-fall`, `feature/npc-water`, `feature/npc-ledge-climb` | #479 (NavMesh paths, one jump/fall/climb component) |
| Perceptions, rooms, theft | `fix/passive-perceptions`, `feature/rooms`, `feature/theft-and-mob-use` | #472, #473 |
| Equipment, NPC armor | `feature/equipment`, `feature/ai-equip-armor` | #477 |
| Hero parry, bow and crossbow | `feature/parry`, `feature/vr-bow` | #480, #481 |
| Sound effects from the SFX folder | `fix/sfx-from-sfx-folder` | #479 |
| Smaller script functions | `feature/og-small-externals`, `feature/npc-ai-externals`, #467 | #471 |

## Left to implement

**On BoroBongo's branch, not in ours:**
- Rain that follows the player.
- Pickpocketing (Gothic 1).
- Back to the main menu after the ending.
- The hero's full body under the headset (#476).
- Choosing Gothic 1, Gothic 2 or a mod at start - game profiles (#475).
- Ogg voice files, for mods dubbed in other languages.

**Nowhere yet:**
- Measurements on a native Quest 2 build. Our branches limit the per-NPC checks to the NPCs near the player, but nothing is measured.
- Free key binding and flat-screen mode with gamepad (parked).

**Waiting until the open PRs are merged** (they change code many branches touch):
- One place that sets an NPC's body state and fight mode.
- Splitting the big script-function file by topic.
- Controller vibration through one service.
- The VR player's parts as prefab parts instead of added in code.
- No saving while hanging on a ledge or knocked out; saving a spell transformation.

## Not planned

- Difficulty settings and a guided first hour - Gothic has neither.
- Homing arrows, target markers and hit numbers - comfort aids that aren't in Gothic.

## Code health

Every PR branch was reviewed by the architecture and Gothic reviewer agents, and the obvious findings were fixed in the branches. A separate audit of the whole merged code scores performance, code quality, extendability and how much one must read to make a change, from 1 to 10 (latest: 6, 6, 5, 6). Decisions, reviews and audits: [gothic-unity-dev.todi.wtf](https://gothic-unity-dev.todi.wtf).

## Details

### World

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Worlds, level changes, barrier | ✓ | | ✓ | |
| Saving and loading without gaps | ✓ #468 | ✓ `fix/savegame-codemaster`, `fix/savegame-new-game-spawn` | ~ #478 closed | |
| Gothic 2 subtitles and videos on Linux | ✗ | ✓ `fix/linux-path-case` | ✗ | |
| Gothic 2's Valley of Mines loads fully | ✗ | ✓ `fix/wld-insert-item-missing` | ✓ | |
| Day, night, sky | ✓ | | ✓ | |
| Rain | ~ | | ✓ follows the player, branch | rain that follows the player |
| Trees and grass sway in the wind | ✗ | ✓ `feature/wind-sway`, with a menu option | ✗ | measure on Quest |
| Particle effects: smoke, sparks, flames | ✗ off | ✓ `feature/world-particles`, `feature/fires` | ~ off by default | still behind a developer switch; measure on Quest |
| Fires lit and put out by the scripts' routine | ✗ | ✓ `feature/fires` | ✓ | |
| Animated lights | ✗ | ✓ `feat/animated-lights` (another developer's) | ✓ | |
| Doors, chests, beds, wheels, switches | ✓ #462 | ✓ #467 | ✓ #479, two NPCs never share a bench | |
| Triggers, movers, code masters, message filters | ~ | ✓ `fix/codemaster-like-engine`, `fix/message-filter-enable`, `fix/nested-movers`, `feature/damage-triggers` | ✓ | |
| Logic objects under far objects (Gothic 2's Irdorath) | ✗ | ✓ `fix/irdorath-logic-vobs` | ✓ | |
| Objects that need an item to work (Jharkendar) | ✗ | ✓ `fix/mob-target-needs-item` | ✓ | |
| Damage zones and traps | ✗ | ✓ `feature/touch-damage` | ✗ | |
| Earthquakes and screen effects from the scripts | ✗ | ✓ `feature/world-effects`, controller rumble instead of a shaking view | ~ rumble only | |
| Dig spots and treasure | ✓ | | ✓ | |

### Hero

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Move, turn, jump, swim, dive | ✓ | ✓ `fix/g2-hero-swim` | ✓ | |
| Ladders | ✓ | | ✓ | |
| Ledge climbing with Gothic's rules | ✓ #456 | | ✗ | |
| Drowning | ✗ | ✓ `fix/hero-drowning` | ✗ | |
| Fall damage | ✗ | ✓ `feature/hero-fall-damage` | ✗ | |
| Sneaking | ✗ | ✓ `feature/hero-sneak` | ✓ | |
| Armor, rings, amulets, belts | ~ weapons only | ✓ `feature/equipment` | ✓ #477 | choose between both |
| Torches: lit torch kept in saves, flame rises | ✗ | ✓ `feature/torches` | ~ needed the removed HurricaneVR | |
| Speed potions | ✗ | ✓ `feature/speed-potions` | ✓ | |
| Knockout, death, game over | ✗ | ✓ #465, `feature/hero-death`, `feature/vr-knockout-view` | ✓ #474, #476 | choose between both |
| Full body under the headset | ✗ | ✗ | ✓ #476 | |
| Camera height offset | ✓ #470 | | ✗ | |
| A picked-up weapon counts as drawn after a moment | ✗ | ✓ `feature/hero-weapon-perception` | ? | |

### Combat

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Hero melee | ✓ | | ✓ | |
| Gothic's damage rules, knockouts, finishing moves, experience | ~ | ✓ #465 | ✓ #474, #479 | choose between both |
| NPC melee | ~ | ✓ #465 | ✓ #479, NPCs also fight each other | choose between both |
| Parry and block | ✗ | ✓ `feature/parry` | ✓ #479 for NPCs, #480 for the hero | choose between both |
| Hero bow and crossbow | ✗ | ✓ `feature/vr-bow` | ✓ #481 | choose between both |
| NPC archers | ✗ | ✓ `feature/npc-ranged-attacks` | ✓ #481 | choose between both |
| Hero magic: runes and scrolls | ✗ | ✓ `feature/magic` | ✓ branch | |
| NPC spell casters | ✗ | ✓ `feature/magic` | ✓ #479 | |
| Transformations | ✗ | ✓ `feature/magic` | ✓ | saving while transformed |
| Spell effects: sleep, freeze, light, burning, throw-back, chain lightning | ✗ | ✓ `feature/magic` | ~ #479: sleep, freeze, burning | |
| Arrows and spells set off damage triggers | ✗ | ✓ `feature/damage-triggers` | ✓ | |
| Hit sounds and sparks by material | ✗ | ✓ `feature/hit-sounds` | ~ parry clash only | |

### NPCs

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Routines, jobs, sleeping | ✓ | ✓ `fix/npc-route-resume`, `fix/routine-change-ends-state` | ✓ #479 | |
| Perceptions and witnesses | ~ | ✓ `fix/passive-perceptions` | ✓ #472 | choose between both |
| Rooms, break-ins, chest owners, theft | ✗ | ✓ `feature/rooms`, `feature/theft-and-mob-use` | ✓ #473 | choose between both |
| NPCs start a dialog from up to 8 m, the hero is held in place | ~ | ✓ `fix/dialog-pins-hero` | ~ | |
| Seeing through leaves | ✗ | ✓ `fix/sight-through-leaves` | ? | |
| Bodies: monsters eat corpses, humans react to the dead | ✗ | ✓ `feature/assess-body` | ✓ | |
| Chasing around obstacles | ~ | ✓ `feature/npc-chase-waynet`, on the waynet | ✓ #479, NavMesh | choose between both |
| Fleeing | ✗ | ✓ `feature/npc-flee` | ✓ | |
| Falling, stopping at deep edges | ✗ | ✓ `feature/npc-fall` | ✓ #479 | |
| Swimming | ✗ | ✓ `feature/npc-water` | ✓ #479 | choose between both |
| Sliding along walls | ✗ | ✓ `feature/npc-wall-slide` | ✓ | |
| Climbing ledges | ✗ | ✓ `feature/npc-ledge-climb` | ✓ #479 | |
| Footsteps by ground material | ✗ | ✓ `feature/npc-footsteps` | ✓ #479 | |
| Faces: talking, blinking | ✗ | ✓ `feature/npc-faces` | ✓ | |
| Size set by the scripts | ✗ | ✓ `fix/npc-model-scale` | ✓ | |
| Fatness, see-through ghosts | ✗ | ✓ `feature/npc-fatness-ghosts` | ~ fatness only | |
| Random idle animations | ✗ | ✓ `feature/npc-random-anis` | ~ | |
| Armor put on by the scripts | ✗ | ✓ `feature/ai-equip-armor` | ✓ #477 | |
| Eating and drinking with the item's animation | ✗ | ✓ `feature/npc-ai-externals` | ✓ #471 | |
| Picking up items, monsters eating off the ground | ✗ | ✓ `feature/npc-take-items` | ✓ | |
| Remarks while busy, pointing, smaller AI commands | ✗ | ✓ `feature/og-small-externals`, `fix/g1-small-externals`, #467 | ✓ #471 | |
| Monsters' own effects (fire shadowbeast, undead dragon) | ✗ | ✓ `feature/world-effects` | ✗ | |
| Sleeping resets the NPCs | ✗ | ✓ `fix/sleep-resets-npcs` | ✓ | |
| No stutter in crowded places | ~ | ✓ #458 | ~ | |

### Story, dialog, items

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Dialogs and choices like the engine | ✓ | ✓ `fix/dialog-like-engine` | ✓ | |
| Quest log, chapters, videos, subtitles | ✓ | | ✓ | |
| Books, letters, maps | ✗ | ✓ `feature/documents` | ✓ | |
| Trading | ✗ | ✓ `feature/trading` | ✓ | |
| Smithing, cooking, alchemy | ~ | ✓ `feature/mob-item-exchange` | ✓ | |
| Lock picking with Gothic's rules | ~ coin flip | ✓ `fix/lockpick-rules` | ~ coin flip | |
| Pickpocketing (Gothic 1) | ✗ | ✗ | ✓ branch | port it |
| Back to the main menu after the ending | ✗ | ✗ | ✓ branch | port it |

### Sound and visuals

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Music follows the situation: day, night, threat, fight | ~ zones only | ✓ `feature/situational-music` | ✓ | |
| Sound effects from Gothic's SFX folder first | ~ | ✓ `fix/sfx-from-sfx-folder` | ✓ #479 | choose between both |
| Water splash | ✗ | ✓ `feature/water-splash` | ✗ | |
| No pop-in after loading | ~ | ✓ #460 | ~ | |
| Menu pictures blended correctly | ~ | ✓ `fix/menu-picture-blend` | ? | |
| No colour flash when an NPC is highlighted | ✗ | ✓ `fix/dynamic-shader-sync-compile` | ? | |

### Session, comfort, platform

| Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|
| Main menu, new game, intro | ✓ | ✓ `fix/savegame-new-game-spawn` | ✓ | |
| Choose Gothic 1, Gothic 2 or a mod at start | ✗ | ✗ | ✓ #475 | |
| Menu pauses the world | ✗ | ✓ `fix/menu-pauses-game` | ~ videos only | |
| Body slots tick, quick stash, items keep their size in slots | ✓ #457, #440 | | ~ | |
| Movement vignette, text size | ✗ | ✓ `feature/vr-comfort-vignette-text-size` | ✗ | |
| Colour modes for colour-weak eyes | ✗ | ✓ `feature/color-vision` | ✗ | |
| Controller layout: handedness, jump button, menu button | ✗ | ✓ `feature/vr-controls` | ✗ | free key binding |
| Flat screen, gamepad | ~ unfinished | ✗ | ✗ | parked |
| Ogg voice files for dubbed mods | ✗ | ✗ | ✓ branch | port it |
| Mods (Ikarus, LeGo; Union isn't possible) | ~ | ~ | ~ | |
| The editor keeps playing with the headset off | ✗ | ✓ #466 | – | |
| Quest 2 performance | ~ | ~ per-NPC checks limited to NPCs near the player, not measured | ✗ never run on Quest | measure a native Quest build |
