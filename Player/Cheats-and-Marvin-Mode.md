# Cheats and Marvin Mode

Gothic 1 and 2 ship with a built-in debug and cheat mode called **Marvin mode**. This page lists the original
Marvin keys, status screen codes and console commands for both games, and shows which of them Gothic Unity supports
in VR and Flat mode.

# Table of Contents
* [Marvin in Gothic Unity](#marvin-in-gothic-unity)
  * [Marvin console (VR)](#marvin-console-vr)
* [Legend](#legend)
* [References](#references)
* [Activation / deactivation](#activation--deactivation)
* [Marvin mode keys](#marvin-mode-keys)
* [Status screen codes](#status-screen-codes)
* [Console commands](#console-commands)


# Marvin in Gothic Unity

> [!NOTE]
> Marvin is currently a **developer feature**. It isn't enabled in release builds yet. Making the cheats available
> to players, like in the original games, is planned.

* **VR:** The Marvin menu is a panel next to the left hand with three tabs: **Logs** (game log with filters),
  **Marvin** (console) and **Inspector** (select an object or the hero and change its values).
* **Flat:** No Marvin menu yet.
* The Marvin tab works only after a game has been started or loaded.

## Marvin console (VR)

The Marvin tab is a console like the original F2 console, with commands typed on a virtual keyboard below the panel.

* **Only valid input:** keys that would lead to an unknown command or value are greyed out. Everything you can
  type is a working command.
* **Auto-complete:** as soon as there is only one way to continue, the line completes itself (e.g. `C` → `CHEAT `).
  Deleting jumps back to the last point with a choice.
* **Suggestions:** tappable buttons below the command line show the matching commands or values (waypoints, items,
  NPCs, guilds), with pages for long lists. If a free value is needed, a placeholder like `<HOUR>` is shown.
* **Recent commands:** the last 5 successful commands are shown as buttons and run again with one tap (current
  session only).
* **Run** is only possible once the command is complete.

| Command | What it does |
|---|---|
| `cheat full` | Fill hit points and mana |
| `cheat level` | Hero gains 5 levels (+50 LP, +60 max HP, +100 max mana, all refilled) |
| `cheat guild <GUILD>` | Set the hero's guild. The list contains the `GIL_*` guilds of the running game (G1 or G2) |
| `goto waypoint <WAYPOINT>` | Teleport to a waypoint of the current world |
| `insert <INSTANCE> [<AMOUNT>]` | Item into the inventory, or NPC/monster spawned in front of the hero (max. 10 at once). Amount 1-999, default 1 |
| `set time <HOUR> <MINUTE>` | Set the game time. NPC routines follow with the next game minute |

> [!NOTE]
> `cheat level` and `cheat guild` only exist in Gothic Unity. `cheat guild` only changes the guild values - it
> doesn't run the scripts that usually come with joining a guild (armor, attitudes, dialogs).


# Legend

| Mark | Meaning |
|---|---|
| ✅ | **G1 / G2:** confirmed for this game by at least one source.<br>**VR / Flat:** available in Gothic Unity |
| 🚧 | **VR / Flat:** in development, developer builds only |
| 🧪 | **VR / Flat:** experimental, not merged yet |
| ≈ | **VR / Flat:** similar, but not the same as the original |
| ? | **G1 / G2:** not confirmed for this game. Both games run on the same engine console, so it likely works |
| – | Not available |
| Ref | Sources mentioning the entry, see [References](#references) |

Sources differ in age and quality (fan cheat sites, partly untested). [1]-[3] are the OpenGothic reimplementation
and confirm that a command or key *exists*, not for which game.


# References

- [1] OpenGothic command table: <https://github.com/Try/OpenGothic/blob/master/common/marvin.cpp>
- [2] OpenGothic F-keys: <https://github.com/Try/OpenGothic/blob/master/common/mainwindow.cpp>
- [3] OpenGothic K / O / F8: <https://github.com/Try/OpenGothic/blob/master/common/game/playercontrol.cpp>
- [4] gothic.wiki, G2 cheat codes: <https://gothic.wiki/w/Cheat_codes_in_Gothic_II>
- [5] mogelpower, G2 keys + commands: <https://www.mogelpower.de/cheats/Gothic-2_PC_23543.html>
- [6] colony-guide, G2 NotR console commands: <https://colony-guide.com/gothic-2-notr/guides/cheats-console-commands/>
- [7] GIGA, G2 overview: <https://www.giga.de/tipp/gothic-2-cheats-fuer-god-mode-geld-der-marvin-mode/>
- [8] dlh.net, G1 keys + commands: <https://www.dlh.net/de/cheats/6786/gothic.html>
- [9] GameRevolution, G1 commands (v1.07): <https://www.gamerevolution.com/?p=29427>

Further lists (World of Gothic):
<https://wiki.worldofgothic.de/doku.php?id=diverses:konsolen-befehle>,
<https://www.worldofgothic.de/gothic/gothic_cheats.htm>


# Activation / deactivation

| How | G1 | G2 | VR | Flat | Notes | Ref |
|---|---|---|---|---|---|---|
| Type `marvin` in the status screen (B), close it | ✅ (from v1.07) | ✅ | – | – | "testmode on" appears top left | [4][5][7][8][9] |
| `Gothic.ini` test mode `0` → `1` | ✅ (before v1.07) | ? | – | – | | [8] |
| Start parameter `-devmode` | ? | ✅ | – | – | | [4] |
| Type `42` in the status screen | ? | ✅ | – | – | Marvin off, tries to undo other cheats ("WHAT WAS THE QUESTION?") | [4] |

> [!WARNING]
> Advice from [4]: activate, make the change, save, deactivate, load - deactivating can have side effects in mods.


# Marvin mode keys

| Key | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| F2 | Open / close console | ✅ | ✅ | – | – | [2][4][5][8][9] |
| F3 | Fullscreen ↔ window | ✅ | ✅ | – | – | [2][5][8] |
| F4 | Normal camera (reset to hero) | ✅ | ✅ | – | – | [2][5][8] |
| F5 | Freeze camera position | ✅ | ✅ | – | – | [2][5][8] |
| F6 | Free camera, hero stays | ✅ | ✅ | – | – | [2][5][8] |
| F7 | "Jump to another section" / pinned camera | ✅ | ✅ | – | – | [2][5][8] |
| F8 | Refill HP + mana, also revives; with a movement key the hero flies (lifted forward/up) | ✅ | ✅ | 🧪 ≈ automatic fall rescue (back to the start point) | – | [3][5][8] |
| F9 | Pause time | ? | ✅ | – | – | [2][5] |
| F10 | Next frame (while paused) | ? | ✅ | – | – | [2][5] |
| K | Move a few metres forward, through walls (G1 site: "sinks into the ground, press repeatedly") | ✅ | ✅ | 🧪 ≈ button "TP +4 m" | – | [3][5][8] |
| O | Take control of the focused NPC; again on yourself to return | ✅ | ✅ | – | – | [3][5][8] |
| H | Hero hurts himself | ✅ | ✅ | – | – | [5][8] |
| Z | Hero walks in circles | ✅ | ✅ | – | – | [5][8] |
| C | Focused NPC attacks | ? | ✅ | – | – | [5] |
| F | First-person view | ? | ✅ | – | – | [5] |
| G | Show frame rate | ? | ✅ | – | – | [5] |
| Alt+P | Show position | ? | ✅ | – | – | [2][5] |
| Alt+O | Debug info | ? | ✅ | – | – | [5] |
| Alt+K | Combat system info | ? | ✅ | – | – | [5] |
| Alt+E | Environment values | ? | ✅ | – | – | [5] |
| Alt+U | Show waynet | ? | ✅ | – | – | [5] |
| Alt+Ü | Toggle active camera | ? | ✅ | – | – | [5] |

**Outside Marvin mode** (G2) [4]: Ctrl+Alt+F8 resets the player's position, Shift+Esc opens the main menu when
it's blocked, F1-F4 change view distance.


# Status screen codes

Typed in the status screen like `marvin`. Only documented for G2, G1 not confirmed.

| Code | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `marvin` / `42` | Marvin mode on / off | ✅ / ? | ✅ | – | – | [4][8] |
| `guardian` | Player invincible | ? | ✅ | 🧪 ≈ button "God mode" | – | [4] |
| `taki` | Fill health + mana | ? | ✅ | – | – | [4] |
| `defoe` | Control the focused NPC | ? | ✅ | – | – | [4] |
| `verne` | Switch to another NPC | ? | ✅ | – | – | [4] |
| `spy` | Info about the focused NPC | ? | ✅ | – | – | [4] |
| `clock` / `realtime` | Show game time / time since start | ? | ✅ | – | – | [4] |
| `frate` | Show FPS | ? | ✅ | – | – | [4] |
| `melville` | Rain | ? | ✅ | – | – | [4] |
| `southpark` / `clerks` | Everything 300 % speed / slow motion | ? | ✅ | – | – | [4] |
| `highlander` / `eowyn` | Focused NPC 300 % speed / slow motion | ? | ✅ | – | – | [4] |
| `garfield`, `shrike`, `godzilla`, `kingkong`, `grommit` | Everyone fat / thin / huge / tiny / flat | ? | ✅ | – | – | [4] |
| `caipirinha` / `maitai` | Render without textures / wireframe | ? | ✅ | – | – | [4] |
| `garrett`, `hesse` | 1 ore nugget | ? | ✅ | – | – | [4] |
| `lares` | Lares' ornament piece | ? | ✅ | – | – | [4] |
| `thequeenisdead` | Scroll: summon undead Mud | ? | ✅ | – | – | [4] |


# Console commands

Opened with F2 in the original games.

## Cheats & player

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `cheat god` | God mode toggle | ✅ | ✅ | 🧪 button "God mode" | – | [1][5][7][8][9] |
| `cheat full` | Full heal (G2: HP + mana) | ✅ | ✅ | 🚧 | – | [1][5][8][9] |
| `cheat eat` | Restore HP | ✅ | ? | – | – | [9] |
| `kill` (G1 also `cheat kill`) | Kill focused NPC, no XP | ✅ | ✅ | – | – | [1][5][8][9] |
| `insert <instance>` | Spawn item, monster or NPC | ✅ | ✅ | 🚧 (max. 10 NPCs at once) | – | [1][5][7][8][9] |
| `edit abilities` (G1 also `eab`) | Edit attributes, level, XP, LP | ✅ | ✅ | 🚧 ≈ `cheat level` (+5 levels); values editable in the Inspector tab | – | [5][7][8] |
| `edit ai`, `edit species` | AI / species settings | ? | ✅ | – | – | [6] |
| `remove` | Back to the hero after transforming into a creature | ✅ | ? | – | – | [8] |
| `firstperson` | First-person view | ? | ✅ | – | – | [5] |
| `cheat guild <GUILD>` *(Gothic Unity only)* | Change the hero's guild | – | – | 🚧 | – | – |

## Teleport & movement

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `goto waypoint <WP>` | Teleport to waypoint | ✅ | ✅ | 🚧 | – | [1][5][7][8][9] |
| `goto pos <x> <y> <z>` | Teleport to coordinates | ✅ | ? | – | – | [1][8][9] |
| `goto vob <name> [n]` | Teleport to VOB / NPC | ✅ | ? | – | – | [1][8][9] |
| `goto camera` | Hero to camera position (with F6, then F4) | ✅ | ? | – | – | [1][8] |
| `aigoto <WP>` | Hero walks there by AI | ✅ | ? | – | – | [1][8] |
| `save position` / `load position` | Store / restore hero position | ✅ (load) | ✅ | – | – | [6][8][9] |
| `toggle turns` | Hero can't turn | ? | ✅ | – | – | [6] |

## Time & world

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `set time <h> <m>` | Set game time | ✅ | ✅ | 🚧 | – | [1][5][8] |
| `toggle time` | Show time | ? | ? | – | – | [1] |
| `ztimer multiplyer <f>` / `ztimer realtime` | Game speed / back to normal | ? | ✅ | – | – | [1][6] |
| `zstartrain`, `zstartsnow` | Weather | ? | ✅ | – | – | [1][5][6] |
| `ztrigger <vob>` / `zuntrigger <vob>` | Fire a VOB trigger (doors, movers) | ? | ? | – | – | [1] |
| `spawnmass <n>`, `spawnmass giga <n>` | Spawn random monsters | ? | ✅ | – | – | [1][5] |
| `save` / `save game`, `load game` | Save / load | ✅ | ✅ | – | – | [1][6][8][9] |
| `save zen` | Export the world | ? | ? | – | – | [1] |
| `LC1`, `LC2` | Switch level (dev leftover) | ? | ? | – | – | [1] |
| `print` | Screenshot | ✅ | ? | – | – | [8][9] |
| `version` | Game version | ✅ | ✅ | – | – | [1][5][8][9] |
| `autocomplement on/off` | Auto-complete commands | ✅ | ? | ≈ always on | – | [8][9] |
| `hurtswampschark`, `harpie`, `lurker`, `lichtbringer` | G1 extras (creatures / quest artifact) | ✅ | – | – | – | [8][9] |

## Camera

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `camera autoswitch`, `camera mode` | Camera switching / mode | ? | ✅ | – | – | [1][6] |
| `toggle camera`, `toggle camdebug`, `toggle inertiatarget` | Camera toggles / debug | ? | ✅ | – | – | [1][6] |
| `toggle noclip` | Camera through walls | ? | ✅ | – | – | [6] |

## Animation

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `play ani <name>` | Play animation on hero | ? | ? | – | – | [1] |
| `play faceani`, `zstartani`, `zoverlaymds apply/remove`, `remove overlaymds` | Face ani / overlays | ? | ? | – | – | [1] |
| `toggle aniinfo`, `ztoggle modelskeleton`, `ztoggle rootsmoothnode`, `ztoggle vobmorph` | Animation debug | ? | ✅ (aniinfo) | – | – | [1][6] |

## Rendering & debug

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `zrmode mat/wire/flat/wmat` | Render modes | ? | ✅ | – | – | [1][6] |
| `zfogzone` | Removes fog - **breaks saves** | ? | ✅ | – | – | [1][6] |
| `set clipfactor` (`set clippingfactor`), `zset levelclipscaler`, `zset vobfarclipscaler`, `zset nearclipz` | View distance | ? | ✅ | – | – | [1][6] |
| `ztoggle vobbox`, `ztoggle showtraceray` | Debug overlays | ? | ✅ | – | – | [1][6] |
| `toggle wayboxes`, `toggle waynet`, `toggle freepoints`, `ztoggle showzones`, `ztoggle showportals`, `ztoggle helpervisuals` | Debug overlays | ? | ✅ (freepoints, showzones) | – | – | [1][6] |
| `toggle frame`, `toggle desktop` | FPS / hide HUD | ? | ? | – | – | [1] |
| `toggle screen`, `zvideores <w> <h> <bpp>` | Screen / resolution | ? | ✅ (zvideores) | – | – | [1][6] |
| `ztoggle timedemo` | Benchmark flight | ? | ✅ | – | – | [1][6] |
| Other `ztoggle …` (lightstat, tnl, rendervob, renderportals, renderorder, ambientvobs, …), `zmark`, `zprogmeshlod`, `zhighqualityrender` | Engine internals | ? | ? | – | – | [1] |

## Sound & video

| Command | What it does | G1 | G2 | VR | Flat | Ref |
|---|---|---|---|---|---|---|
| `toggle music`, `toggle musiccontrol` | Music on/off, location-based music | ? | ✅ | – | – | [6] |
| `stop jingle` / `play jingle`, `stop fx` / `play fx` | Music / sound effects off / on | ? | ✅ | – | – | [5] |
| `play theme <name>`, `play sound <name>` | Play music theme / sound | ? | ✅ | – | – | [6] |
| `play video <name>` (`intro`, `Credits`, `Extro_kdf`, `Extro_pal`, `Extro_djg`, …) | Cutscene videos (names are G2) | ? | ✅ | – | – | [6] |
