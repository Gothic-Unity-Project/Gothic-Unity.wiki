What Gothic-Unity can do on `main`, in the open branches and PRs, and on BoroBongo's branch - and what is still missing. The [[State of Play]] page compares only `main` with BoroBongo's branch; this page adds everything that is built but not merged yet.

- Checked on 2026-11-03.
- `main` at commit dbad206f (2026-11-03).
- Merged since the last check (2026-11-01): #462 chest slots, #468 saving and loading (both 2026-11-02), #456 ledge climbing, #440 slot scale (both 2026-11-03).
- "Our branches": all of Todi's pushed branches not merged into `main` (97 on 2026-11-03), among them the open PRs #458 (`fix/npc-stutter`), #460 (`fix/load-pop-in`), #465 (`fix/npc-melee`), #466 (`feature/editor-without-headset`) and #467 (`fix/missing-externals`). #467 is next to merge. 24 branches were missing here until 2026-11-03 and are now in the tables, among them the Destiny of Myrtana fixes (`fix/dom-…`), `fix/texture-array-mips` and `feature/torch-hero-light`.
- BoroBongo's branch [`experimental/game-completion-candidate-vibecoded-borobongo`](https://github.com/Gothic-Unity-Project/Gothic-Unity/tree/experimental/game-completion-candidate-vibecoded-borobongo) at commit 9debdbda (2026-10-31). Parts of it are open as stacked PRs #471 to #481 ("Wave 2"); #478 (saving and loading) was closed after #468 was merged. A PR number in that column means the feature is in that PR, "branch" means only on the branch so far.
- Made by reading the code and testing in the Unity editor (mostly Gothic 1, little in the headset). BoroBongo's side comes from his code and PR descriptions, not from play tests. Done means it exists and works as far as we know - it can still have bugs.
- Update 2026-11-03 evening: steps 1 to 4 are merged (#484 with #460 and #467, #466, #458), step 6 is decided (#474 is the base, #465 is closed), and Todi's branches now go straight into Boro's Wave 2 PRs. BoroBongo added #482 (VR magic) and #483 (favorites ring). See [Progress](#progress-2026-11-03-evening).

Legend: ✓ done · ~ partial · ✗ missing · ? not checked · – not applicable

## Summary

| Area | `main` ✓ / ~ / ✗ | With our branches ✓ / ~ / ✗ | BoroBongo ✓ / ~ / ✗ |
|---|---|---|---|
| [World](#world) | 5 / 3 / 11 | 18 / 1 / 0 | 12 / 3 / 3 |
| [Hero](#hero) | 4 / 1 / 10 | 14 / 0 / 1 | 7 / 2 / 5 |
| [Combat](#combat) | 1 / 2 / 9 | 12 / 0 / 0 | 10 / 2 / 0 |
| [NPCs](#npcs) | 1 / 4 / 26 | 31 / 0 / 0 | 20 / 6 / 1 |
| [Story, dialog, items](#story-dialog-items) | 2 / 2 / 5 | 7 / 0 / 2 | 7 / 2 / 0 |
| [Sound and visuals](#sound-and-visuals) | 0 / 4 / 2 | 6 / 0 / 0 | 2 / 1 / 1 |
| [Session, comfort, platform](#session-comfort-platform) | 2 / 3 / 9 | 9 / 2 / 3 | 4 / 3 / 6 |
| **All** | **15 / 19 / 72** | **97 / 3 / 6** | **62 / 19 / 16** |

## Merge order

A recommendation from the open PRs, checked on 2026-11-03 with test merges against `main` (dbad206f). The **Order** column in the Open tables says at which step a feature comes. Merge from 1️⃣ upwards. "Alignment needed" is counted from the script functions both sides register and the files both change - the same function on both sides means one version has to be chosen first.

| Step | What | Whose | Alignment needed (Boro PR `branch` ↔ Todi branch/PR) | Why here |
|---|---|---|---|---|
| 1️⃣ | #467 chest checks, Damarok's routine check | Todi (`fix/missing-externals`) | **No.** Boro has neither function (`Mob_HasItems`, `Npc_IsInRoutine`). Shared files only, plain rebase for: #471 `split/08-vm-engine-fixes`, #472 `split/09-perceptions`, #473 `split/10-hero-perceptions`, #474 `split/11-death-knockout`, #477 `split/14-backpack`, #479 `split/16-npc-ai` (`VmExternalDomain`, `VobService`, `NpcRoutineService`) | Small (+103), merges cleanly, fixes the G2 crash in Khorinis |
| 2️⃣ | #466 editor without headset | Todi (`feature/editor-without-headset`) | **No.** Shared files only (`DeveloperConfig`, `VRContextInteractionService`, `ReflexVRSceneInstaller`), plain rebase for #475 `split/12-game-profiles`, #476 `split/13-vr-body`, #477 `split/14-backpack`, #479 `split/16-npc-ai`, #480 `split/17-vr-melee`, #481 `split/18-ranged` | Small, no conflicts |
| 3️⃣ | #460 no pop-in after loading, then `fix/loading-feedback-headset` | Todi (`fix/load-pop-in`, `fix/loading-feedback-headset`) | **No.** Boro has nothing like it. Shared files only (`NpcService`, `VobService`, `ContextInteractionService`), plain rebase for #471 `split/08-vm-engine-fixes`, #474 `split/11-death-knockout`, #475 `split/12-game-profiles`, #476 `split/13-vr-body`, #477 `split/14-backpack`, #479 `split/16-npc-ai`, #480 `split/17-vr-melee` | `fix/loading-feedback-headset` is stacked on #460 |
| 4️⃣ | #458 NPC stutter | Todi (`fix/npc-stutter`) | **Light.** #471 `split/08-vm-engine-fixes` and #479 `split/16-npc-ai` change the same NPC culling files (`NpcMeshCullingDomain`, `NpcMeshCullingService`) - their rebase has to keep #458's faster checks. Plain rebase in `AiHandler`/`NpcAiService` for #472 `split/09-perceptions`, #474 `split/11-death-knockout`, #481 `split/18-ranged` | Conflicts with #465 in `NpcAiService.cs` - the small one first, #465 adapts |
| 5️⃣ | #471 VM robustness and small externals | Boro (`split/08-vm-engine-fixes`) | **Yes.** Same script functions:<br>• `feature/og-small-externals` - `AI_PointAtNpc`, `AI_StopPointAt`, `Npc_GetLookAtTarget`, `Npc_IsInCutscene`, `Npc_SetKnowsPlayer`<br>• `feature/npc-ai-externals` - `AI_UseItem`, `Npc_GetInvItemBySlot`<br>• `feature/npc-take-items` - `Npc_CanSeeItem`<br>Same goal, other way: `fix/dom-external-guard` (VM survives failing functions) | The base of Boro's stack, merges cleanly. Pick one version per function; the other side drops its copy |
| 6️⃣ | **Decision: who leads damage, knockout and NPC melee** | Both: #465 `fix/npc-melee` or #474 `split/11-death-knockout` | **Yes - the step is the alignment.**<br>• #465 `fix/npc-melee` ↔ #474 `split/11-death-knockout` (`FightService`, `NpcAiService`, `AiHandler`, `GlobalEventDispatcher`...)<br>• `feature/npc-random-anis` ↔ #474 `split/11-death-knockout` (`Mdl_ApplyRandomAni`, `Mdl_ApplyRandomAniFreq`)<br>• `fix/player-lock-owners` ↔ #474 `split/11-death-knockout` (idea only: "counted player lock" follow-up)<br>Waiting on #465: `feature/damage-triggers`, `feature/hero-death`, `feature/hero-fall-damage`, `feature/hit-sounds`, `feature/magic`, `feature/npc-chase-waynet`, `feature/npc-fall`, `feature/npc-ranged-attacks`, `feature/npc-water`, `feature/parry`, `feature/torch-hero-light`, `feature/torches`, `feature/vr-bow`, `feature/vr-knockout-view`, `feature/water-splash`, `feature/world-effects`, `fix/routine-change-ends-state` | Boro's #475 to #481 sit on #474 |
| 7️⃣ | Perceptions, rooms, theft | Boro (#472 `split/09-perceptions`, #473 `split/10-hero-perceptions`) | **Yes.**<br>• #472 `split/09-perceptions` ↔ `fix/passive-perceptions` (same job), `feature/npc-take-items` (`Wld_DetectItem`, `Npc_GetDistToItem`, `Npc_GetHeightToItem`, `AI_GotoItem`), `feature/npc-ai-externals` (`AI_TurnAway`, `AI_WhirlAround`), `fix/ai-quicklook` (`AI_Quicklook`)<br>• #473 `split/10-hero-perceptions` ↔ `feature/rooms` (`Npc_GetPortalGuild`, `Npc_IsInPlayersRoom`, `Wld_GetPlayerPortalGuild`, `Wld_GetFormerPlayerPortalGuild`); `feature/theft-and-mob-use`, `fix/world-item-inserted`, `feature/hero-sneak`, `feature/hero-weapon-perception` (`Npc_GetDetectedMob`, `Npc_IsDetectedMobOwnedByNpc`, `Npc_IsDetectedMobOwnedByGuild`); `fix/one-rule-per-npc-check` (idea only: `NpcInstance.IsHero`) | First area of Boro's stack after the fork |
| 8️⃣ | Game profiles, hero body | Boro (#475 `split/12-game-profiles`, #476 `split/13-vr-body`) | **Little.**<br>• #475 `split/12-game-profiles` ↔ `fix/simulator-grip` (the same fix in `XriHvrStyleSimulator`, take one)<br>• #476 `split/13-vr-body` ↔ `feature/hero-death`, `feature/vr-knockout-view` (knockout view, death menu: `FightService`, `XriRig`, `IVrRig`)<br>• #476 `split/13-vr-body` ↔ `fix/player-lock-owners` (player lock: `ContextInteractionService`) | Unique features, but stacked on #474 |
| 9️⃣ | Equipment and items | Boro (#477 `split/14-backpack`) | **Yes.**<br>• #477 `split/14-backpack` ↔ `feature/documents` and `feature/npc-ai-externals` (all 11 `Doc_*` functions)<br>• #477 `split/14-backpack` ↔ `feature/equipment` → `feature/ai-equip-armor` → `fix/dom-head-armor` (equipping, helmets: `NpcInventoryService`, `VmGothicEnums`)<br>• #477 `split/14-backpack` ↔ #440 on `main` (slot size, shoulder grab area) | Conflicts with `main` (#440) |
| 🔟 | NPC AI, VR melee, ranged | Boro (#479 `split/16-npc-ai`, #480 `split/17-vr-melee`, #481 `split/18-ranged`) | **Yes, the most.**<br>• #479 `split/16-npc-ai` ↔ same script functions: `feature/world-effects` (23), `feature/magic`, `feature/torches`, `feature/torch-hero-light` (22), `feature/damage-triggers` (20), `feature/vr-bow`, `feature/npc-ranged-attacks` (11), `feature/hero-death` (8), #465 `fix/npc-melee`, `fix/routine-change-ends-state`, `feature/water-splash`, `feature/vr-knockout-view` (7)<br>• #479 `split/16-npc-ai` ↔ same job: `feature/npc-chase-waynet`, `feature/npc-fall`, `feature/npc-water`, `feature/npc-ledge-climb` (NPC movement), `feature/npc-footsteps`, `fix/sfx-from-sfx-folder`, `fix/savegame-mob-state-model`, `fix/one-rule-per-npc-check`, `fix/set-time-minute-counter` (idea only: time jump)<br>• #480 `split/17-vr-melee` ↔ `feature/parry`, `feature/hit-sounds` (`VRHeroBlock`, `VRWeaponService`)<br>• #481 `split/18-ranged` ↔ `feature/vr-bow`, `feature/npc-ranged-attacks` (`VRWeaponService`, `NpcAiService`) | The biggest PR (#479: +12,368 lines, 119 files); NavMesh chasing needs a Quest measurement |

Other marks in the Order column:
- **⏩ any time** - only on our side and not on #465: open it as a small PR whenever there is review time, best before 6️⃣ (they don't wait for the decision).
- **after 6️⃣** - only on our side, but the branch carries #465's commits: it can go once #465 is merged, or must be rebuilt if #474 wins.
- **port** - only on BoroBongo's branch, no PR yet. **–** - nowhere yet.

Recommendation for 6️⃣: take #465 as the base. It merges cleanly today, it is about a tenth of the size of Boro's #474 to #479 together (+2,026 against +21,471 lines), and it unlocks most of our finished branches. Boro's stack from #472 on conflicts with `main` already (`AiHandler.cs`, `ReflexProjectInstaller.cs`) and needs a rebase either way; on top of #465 it would keep what only he has (#475 profiles, #476 body, VR blocking in #480) and drop the doubles. This is a team decision - align on Discord first.

### Progress (2026-11-03 evening)

- **Steps 1 to 4 merged:** #484 (with #460 and #467, plus `fix/loading-feedback-headset`, `fix/texture-array-mips` and the Destiny of Myrtana loading fixes), #466 and #458 are on `main`.
- **Step 6 decided:** Boro's #474 is the base for damage, knockout and NPC melee; #465 is closed. What #465's line had and #474 lacked went into #474 (the hero can die, his death ends the game, player locks with owners), three small rules follow with #479.
- **The rest of the order stays:** Todi's branches go straight into BoroBongo's Wave 2 PRs, no extra PRs. Each Wave 2 PR contains the ones below it and the newest `main`, so they are merged in the order of the stack - the **Order** column below continues after the four merged steps and replaces steps 5 to 10 above. Where both sides built the same thing, one version was chosen by the reference engine (OpenGothic) and the code, see the **Decided** column in [Same ground in two places](#same-ground-in-two-places).

| Order | PR | Status | What of Todi's is in it |
|---|---|---|---|
| 5 | #471 `split/08-vm-engine-fixes` | ✓ in the PR, tested in G1 | Guard for every script function; Destiny of Myrtana functions; pointing, cutscene and "knows player" instead of stubs; `Npc_ClearInventory`, `Hlp_GetNpc(SELF)`, `AI_UnequipWeapons`; stopping an NPC's AI stops his running walk (escorts wait); Nek dead at the start; NPCs saved where their body is (a `main` bug: they were saved at height 0). Also the branches that touch none of Boro's files: NPC faces, fatness and ghosts, random animations, situational music, dialogs like the engine (pinned by default), small G1/G2 functions, model scale, movers, savegame and DoM fixes |
| 6 | #472 `split/09-perceptions` | ✓ in the PR, tested in G1 | Passive perceptions in the receivers' next update instead of nested (Boro's receiver rules kept), `AI_Quicklook` as a 2 s glance, `Npc_SetAttitude` sets the temporary attitude too, guards for turning and sensing; AI loop rate, sight through leaves |
| 7 | #473 `split/10-hero-perceptions` | ✓ in the PR, tested in G1 | Theft: taking an item that lay in the world is noticed; sneaking into a room isn't; one mob scheme rule; trading |
| 8 | #474 `split/11-death-knockout` | ✓ in the PR, tested in G1 and the editor | The hero dies to monsters and humans hostile to him, his death ends the game; player locks with owners (dialog, seat, knockout, death); a load ends a knockout; knocked out NPCs can be robbed and lie down after loading; damage zones and drowning kill through the same rule |
| 9 | #475 `split/12-game-profiles` | ✓ in the PR | Linux path case |
| 10 | #476 `split/13-vr-body` | to do | Knockout view and death menu combined (Boro's body camera, our veil and heartbeat, menu after death), his in-place lock on our lock owners, our VR settings (controls, colour vision, comfort vignette, wind sway) |
| 11 | #477 `split/14-backpack` | to do | Our equipment as the base with Boro's helmet, armor and VR parts; documents combined; `main`'s slot size; lock picking: our rules, his gesture; menu pauses the game, focus without renderer |
| 12 | #479 `split/16-npc-ai` | to do | Boro's melee and archers plus three rules from #465 (no damage to the downed from arrows and spells, archer friendly fire, hero fight position at the head); NPC magic combined; our waynet chase (NavMesh off), ladders and ledges; Boro's falling, water and wall slide with our rules and distance limits; bench occupancy plus `Wld_IsMobAvailable`/`Wld_GetMobState`; our time jump; footsteps and SFX combined; taking items, splash, fires, particles, speed potions, mob item exchange, fleeing, routine change, route resume |
| 13 | #480 `split/17-vr-melee` | to do | Boro's parry and NPC vs NPC; hit sounds combined |
| 14 | #481 `split/18-ranged` | to do | Boro's bow and crossbow (`feature/vr-bow` dropped) |
| 15 | #482 `split/19-magic` | to compare | Hero magic (`feature/magic`), then damage triggers, torches, torch light and world effects on top |
| 16 | #483 `split/20-ring` | to compare | Nothing of Todi's known yet |

Where Todi's branches go (the Order column in the tables below is from the morning):
- **#471:** `feature/og-small-externals`, `feature/npc-ai-externals` (the documents part goes to #477), `fix/dom-external-guard`, `fix/dom-missing-externals`, `fix/dom-output-before-prefab`, `fix/g1-small-externals`, `fix/codemaster-like-engine`, `fix/dynamic-shader-sync-compile`, `fix/g2-hero-swim`, `fix/nested-movers`, `fix/savegame-new-game-spawn`, `fix/irdorath-logic-vobs`, `fix/message-filter-enable`, `fix/npc-model-scale`, `fix/npc-spawn-own-body`, `fix/wld-insert-item-missing`, `feature/npc-faces`, `feature/npc-fatness-ghosts`, `feature/npc-random-anis`, `feature/situational-music`, `fix/dialog-like-engine`, `fix/dialog-pins-hero`
- **#472:** `fix/passive-perceptions`, `fix/ai-quicklook`, `fix/dom-ai-loop-rate`, `fix/sight-through-leaves`; `feature/assess-body` dropped (Boro's)
- **#473:** `feature/theft-and-mob-use`, `fix/world-item-inserted` (its fires part goes to #479), `fix/one-rule-per-npc-check`, `feature/trading`; `feature/rooms` dropped (Boro's)
- **#474:** `feature/hero-death` (its VR part goes to #476), `fix/player-lock-owners`, `feature/touch-damage`, `fix/hero-drowning`, `fix/menu-picture-blend`
- **#475:** `fix/linux-path-case`; `fix/simulator-grip` dropped (Boro's)
- **#476:** `feature/vr-knockout-view`, `feature/vr-controls`, `feature/color-vision`, `feature/vr-comfort-vignette-text-size`, `feature/wind-sway`
- **#477:** `feature/equipment`, `feature/ai-equip-armor`, `fix/dom-head-armor`, `feature/documents`, `fix/lockpick-rules`, `fix/menu-pauses-game`, `fix/dom-focus-without-renderer`
- **#479:** `feature/npc-chase-waynet`, `feature/npc-ledge-climb`, `feature/npc-fall`, `feature/hero-fall-damage`, `feature/npc-water`, `feature/npc-wall-slide`, `fix/sfx-from-sfx-folder`, `fix/savegame-mob-state-model`, `fix/sleep-resets-npcs`, `fix/set-time-minute-counter`, `feature/npc-footsteps`, `feature/npc-take-items`, `feature/water-splash`, `feature/fires`, `feature/world-particles`, `feature/speed-potions`, `feature/mob-item-exchange`, `feature/npc-flee`, `fix/routine-change-ends-state`, `fix/npc-route-resume`, `fix/mob-target-needs-item`, `fix/savegame-codemaster`, `feature/hero-sneak`, `feature/hero-weapon-perception`; `feature/npc-ranged-attacks` and #465 `fix/npc-melee` dropped (Boro's)
- **#480:** `feature/hit-sounds`; `feature/parry` dropped (Boro's)
- **#481:** `feature/vr-bow` dropped (Boro's)
- **#482:** `feature/magic`, `feature/damage-triggers`, `feature/torches`, `feature/torch-hero-light`, `feature/world-effects`
- **Own PRs later:** `feature/vr-behaviour-tests`, `feature/codebase-health-agent`

## Same ground in two places

Our branches and BoroBongo's Wave 2 PRs build several features twice, in different ways. They should be compared and one way chosen before either is merged. Saving and loading is settled: #468 is on `main`, #478 was closed.

| Area | Our side | BoroBongo's side | Decided |
|---|---|---|---|
| Knockout, death, experience | #465, `feature/hero-death`, `feature/vr-knockout-view` | #474, #476 | Boro's #474 as the base; from ours: the hero can die, his death ends the game, recovery guards (in #474) |
| NPC fights, archers, spell casters | #465, `feature/npc-ranged-attacks`, `feature/magic` | #479, #481 | Boro's melee and archers (#479), three rules from #465 on top; magic combined |
| NPC chase, falling, swimming, climbing | `feature/npc-chase-waynet` (waynet), `feature/npc-fall`, `feature/npc-water`, `feature/npc-ledge-climb` | #479 (NavMesh paths, one jump/fall/climb component) | Our waynet chase (NavMesh off) and climbing; Boro's falling, water and wall slide with our rules (#479) |
| Perceptions, rooms, theft | `fix/passive-perceptions`, `feature/rooms`, `feature/theft-and-mob-use`, `fix/world-item-inserted`, `fix/ai-quicklook` (both add `AI_Quicklook`) | #472, #473, #477 | Boro's receiver rules with our next-frame delivery (#472); Boro's rooms with our sneak rule, our theft (#473); our `AI_Quicklook` |
| Equipment, NPC armor, helmets | `feature/equipment`, `feature/ai-equip-armor`, `fix/dom-head-armor` | #477 | Our equipment as the base with Boro's helmet, armor and VR parts (#477) |
| Hero parry, bow and crossbow | `feature/parry`, `feature/vr-bow` | #480, #481 | Boro's (#480, #481) |
| Sound effects from the SFX folder | `fix/sfx-from-sfx-folder` | #479 | Combined (#479) |
| Smaller script functions | `feature/og-small-externals`, `feature/npc-ai-externals`, #467 | #471 | Combined: Boro's base, our real pointing, cutscene and "knows player" (#471) |
| Script VM robustness | `fix/dom-external-guard` (every function guarded) | #471 (checks the kind of object handed over) | Both (#471) |
| "Is the hero", "is dead" rules | `fix/one-rule-per-npc-check` | #473, #479 | Boro's `IsHero(vm)`, our two fixes (#472, #473) |
| Player locks | `fix/player-lock-owners` (locks have owners) | #476 (lock that allows turning), #474 follow-up | Ours, with knockout and death owners (#474); Boro's in-place lock maps onto it (#476) |
| Mob state for `Wld_GetMobState` | `fix/savegame-mob-state-model` | #479 | `main`'s mob state in the model, Boro's occupancy (#479) |
| Time jump: routines and fires | `fix/set-time-minute-counter` | #479 | Ours (#479) |
| Books, letters, maps | `feature/documents` | #477 | Combined (#477) |
| Hero knockout view and death menu | `feature/hero-death`, `feature/vr-knockout-view` | #476 | Combined: Boro's body camera, our veil and menu after death (#476) |
| Hit sounds and sparks | `feature/hit-sounds` | #480 (parry clash) | Combined (#480) |
| Footsteps by ground material | `feature/npc-footsteps` | #479 | Combined: Boro's events, a real ground material lookup (#479) |
| Desktop simulator grip | `fix/simulator-grip` | #475 - the same fix twice, take one | Boro's (#475) |
| Item size in slots, shoulder grab area | #440, on `main` | #477 sets them again and will conflict | `main`'s (#477 takes it) |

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

Tooling branches, no game feature:
- `feature/vr-behaviour-tests` - behaviour scenarios run in the editor (known bugs tagged), docs in `Docs/behaviour-tests.md`.
- `feature/codebase-health-agent` - the audit agent behind the scores above; only run when asked.
- `todis-magical-wonderbranch` - `main` with all open PRs and pushed branches merged and fixed together, to test them as one build.

## Details

Each area has two tables: **Open** - not fully on `main` yet, with the step from [Merge order](#merge-order) - and **✅ Done on `main`** - merged and working as far as we know (the "Still open on top" column names branches that still add to it).

### World

**Open** (14)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| ⏩ | Gothic 2 subtitles and videos on Linux | ✗ | ✓ `fix/linux-path-case` | ✗ |  |
| ⏩ | Gothic 2's Valley of Mines loads fully | ✗ | ✓ `fix/wld-insert-item-missing` | ✓ |  |
| port | Rain | ~ |  | ✓ follows the player, branch | rain that follows the player |
| ⏩ | Trees and grass sway in the wind | ✗ | ✓ `feature/wind-sway`, with a menu option | ✗ | measure on Quest |
| ⏩ | Particle effects: smoke, sparks, flames | ✗ off | ✓ `feature/world-particles`, `feature/fires` | ~ off by default | still behind a developer switch; measure on Quest |
| ⏩ | Fires lit and put out by the scripts' routine | ✗ | ✓ `feature/fires` | ✓ |  |
| ⏩ | Animated lights | ✗ | ✓ `feat/animated-lights` (another developer's) | ✓ |  |
| 🔟 | A mob's state lives in the world model (`Wld_GetMobState`) | ~ kept on the Unity side | ✓ `fix/savegame-mob-state-model` | ✓ #479, set through `NpcHelperService` | choose between both |
| ⏩ (damage triggers after 6️⃣) | Triggers, movers, code masters, message filters | ~ | ✓ `fix/codemaster-like-engine`, `fix/message-filter-enable`, `fix/nested-movers`, `feature/damage-triggers` | ✓ |  |
| ⏩ | Logic objects under far objects (Gothic 2's Irdorath) | ✗ | ✓ `fix/irdorath-logic-vobs` | ✓ |  |
| ⏩ | Objects that need an item to work (Jharkendar) | ✗ | ✓ `fix/mob-target-needs-item` | ✓ |  |
| ⏩ | Damage zones and traps | ✗ | ✓ `feature/touch-damage` | ✗ |  |
| ⏩ | Hidden objects stay hidden (world marks them invisible) | ✗ | ✓ `fix/dom-hidden-vob-visuals` | ? |  |
| after 6️⃣ | Earthquakes and screen effects from the scripts | ✗ | ✓ `feature/world-effects`, controller rumble instead of a shaking view | ~ rumble only |  |

**✅ Done on `main`** (5)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Worlds, level changes, barrier | ✓ |  | ✓ |
| ✅ Saving and loading without gaps | ✓ #468 | ✓ `fix/savegame-codemaster`, `fix/savegame-new-game-spawn` | ~ #478 closed |
| ✅ Day, night, sky | ✓ |  | ✓ |
| ✅ Doors, chests, beds, wheels, switches | ✓ #462 | ✓ #467 | ✓ #479, two NPCs never share a bench |
| ✅ Dig spots and treasure | ✓ |  | ✓ |

### Hero

**Open** (11)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| ⏩ | Drowning | ✗ | ✓ `fix/hero-drowning` | ✗ |  |
| after 6️⃣ | Fall damage | ✗ | ✓ `feature/hero-fall-damage` | ✗ |  |
| ⏩ | Sneaking | ✗ | ✓ `feature/hero-sneak` | ✓ |  |
| 9️⃣ | Armor, rings, amulets, belts | ~ weapons only | ✓ `feature/equipment` | ✓ #477 | choose between both |
| after 6️⃣ | Torches: lit torch kept in saves, flame rises | ✗ | ✓ `feature/torches` | ~ needed the removed HurricaneVR |  |
| after 6️⃣ | Hand torch lights the world, its flame glows | ✗ | ✓ `feature/torch-hero-light` (stacked on `feature/torches`), option on a new "More" immersion page | ✗ |  |
| ⏩ | Speed potions | ✗ | ✓ `feature/speed-potions` | ✓ |  |
| 6️⃣ | Knockout, death, game over | ✗ | ✓ #465, `feature/hero-death`, `feature/vr-knockout-view` | ✓ #474, #476 | choose between both |
| 6️⃣ | Player locks have owners: a dialog ending no longer frees a seated player, knocked out the hero can't grab | ✗ | ✓ `fix/player-lock-owners` | ~ #476 lock that allows turning; #474 lists a counted lock as follow-up | choose between both |
| 8️⃣ | Full body under the headset | ✗ | ✗ | ✓ #476 |  |
| ⏩ | A picked-up weapon counts as drawn after a moment | ✗ | ✓ `feature/hero-weapon-perception` | ? |  |

**✅ Done on `main`** (4)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Move, turn, jump, swim, dive | ✓ | ✓ `fix/g2-hero-swim` | ✓ |
| ✅ Ladders | ✓ |  | ✓ |
| ✅ Ledge climbing with Gothic's rules | ✓ #456 |  | ✗ |
| ✅ Camera height offset | ✓ #470 |  | ✗ |

### Combat

**Open** (11)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| 6️⃣ | Gothic's damage rules, knockouts, finishing moves, experience | ~ | ✓ #465 | ✓ #474, #479 | choose between both |
| 6️⃣ | NPC melee | ~ | ✓ #465 | ✓ #479, NPCs also fight each other | choose between both |
| 🔟 | Parry and block | ✗ | ✓ `feature/parry` | ✓ #479 for NPCs, #480 for the hero | choose between both |
| 🔟 | Hero bow and crossbow | ✗ | ✓ `feature/vr-bow` | ✓ #481 | choose between both |
| 🔟 | NPC archers | ✗ | ✓ `feature/npc-ranged-attacks` | ✓ #481 | choose between both |
| after 6️⃣ | Hero magic: runes and scrolls | ✗ | ✓ `feature/magic` | ✓ branch |  |
| 🔟 | NPC spell casters | ✗ | ✓ `feature/magic` | ✓ #479 |  |
| after 6️⃣ | Transformations | ✗ | ✓ `feature/magic` | ✓ | saving while transformed |
| 🔟 | Spell effects: sleep, freeze, light, burning, throw-back, chain lightning | ✗ | ✓ `feature/magic` | ~ #479: sleep, freeze, burning |  |
| after 6️⃣ | Arrows and spells set off damage triggers | ✗ | ✓ `feature/damage-triggers` | ✓ |  |
| 🔟 | Hit sounds and sparks by material | ✗ | ✓ `feature/hit-sounds` | ~ #480: parry clash only |  |

**✅ Done on `main`** (1)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Hero melee | ✓ |  | ✓ |

### NPCs

**Open** (30)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| 7️⃣ | Perceptions and witnesses | ~ | ✓ `fix/passive-perceptions` | ✓ #472 | choose between both |
| 7️⃣ | A thief gets a quick glance (`AI_Quicklook`) | ✗ | ✓ `fix/ai-quicklook`, head turns back after 2 s | ~ #472, keeps looking | choose between both |
| 7️⃣ | Rooms, break-ins, chest owners, theft | ✗ | ✓ `feature/rooms`, `feature/theft-and-mob-use`, `fix/world-item-inserted` (items a script put into the world) | ✓ #473, theft with #477 | choose between both |
| ⏩ | NPCs start a dialog from up to 8 m, the hero is held in place | ~ | ✓ `fix/dialog-pins-hero` | ~ |  |
| ⏩ | Seeing through leaves | ✗ | ✓ `fix/sight-through-leaves` | ? |  |
| 7️⃣ | One rule for "is the hero" and "is dead" (monsters measured to the hero's head) | ✗ | ✓ `fix/one-rule-per-npc-check` | ✓ #473, #479 | choose between both |
| ⏩ | Bodies: monsters eat corpses, humans react to the dead | ✗ | ✓ `feature/assess-body` | ✓ |  |
| 🔟 | Chasing around obstacles | ~ | ✓ `feature/npc-chase-waynet`, on the waynet | ✓ #479, NavMesh | choose between both |
| ⏩ | Fleeing | ✗ | ✓ `feature/npc-flee` | ✓ |  |
| 🔟 | Falling, stopping at deep edges | ✗ | ✓ `feature/npc-fall` | ✓ #479 |  |
| 🔟 | Swimming | ✗ | ✓ `feature/npc-water` | ✓ #479 | choose between both |
| ⏩ | Sliding along walls | ✗ | ✓ `feature/npc-wall-slide` | ✓ |  |
| 🔟 | Climbing ledges | ✗ | ✓ `feature/npc-ledge-climb` | ✓ #479 |  |
| 🔟 | Footsteps by ground material | ✗ | ✓ `feature/npc-footsteps` | ✓ #479 | choose between both |
| ⏩ | Faces: talking, blinking | ✗ | ✓ `feature/npc-faces` | ✓ |  |
| ⏩ | Size set by the scripts | ✗ | ✓ `fix/npc-model-scale` | ✓ |  |
| ⏩ | Fatness, see-through ghosts | ✗ | ✓ `feature/npc-fatness-ghosts` | ~ fatness only |  |
| ⏩ | Random idle animations | ✗ | ✓ `feature/npc-random-anis` | ~ |  |
| 9️⃣ | Armor put on by the scripts | ✗ | ✓ `feature/ai-equip-armor` | ✓ #477 |  |
| 9️⃣ | Helmets: own slot next to the body armor | ✗ | ✓ `fix/dom-head-armor`, plus null checks in the armor and inventory script functions | ✓ #477 | choose between both |
| 5️⃣ | Eating and drinking with the item's animation | ✗ | ✓ `feature/npc-ai-externals` | ✓ #471 |  |
| ⏩ | Picking up items, monsters eating off the ground | ✗ | ✓ `feature/npc-take-items` | ✓ |  |
| 1️⃣, rest 5️⃣ | Remarks while busy, pointing, smaller AI commands | ✗ | ✓ `feature/og-small-externals`, `fix/g1-small-externals`, #467 | ✓ #471 |  |
| after 6️⃣ | Monsters' own effects (fire shadowbeast, undead dragon) | ✗ | ✓ `feature/world-effects` | ✗ |  |
| ⏩ | Sleeping resets the NPCs | ✗ | ✓ `fix/sleep-resets-npcs` | ✓ |  |
| 🔟 | Routines and fires follow a time jump (sleeping, `Wld_SetTime`, Marvin) | ✗ | ✓ `fix/set-time-minute-counter` | ~ #479 `GameTimeSkipped` event | compare both |
| 4️⃣ | No stutter in crowded places | ~ | ✓ #458 | ~ |  |
| ⏩ | NPCs appear on their spot, not 1 m beside it | ✗ | ✓ `fix/npc-spawn-own-body` | ? |  |
| ⏩ | Idle NPCs don't run their state loop every frame | ✗ | ✓ `fix/dom-ai-loop-rate` | ? | measure on Quest |
| ⏩ | An NPC doesn't freeze in an action that failed; a finished line stops its gesture once | ✗ | ✓ `fix/dom-output-before-prefab` | ? |  |

**✅ Done on `main`** (1)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Routines, jobs, sleeping | ✓ | ✓ `fix/npc-route-resume`, `fix/routine-change-ends-state` | ✓ #479 |

### Story, dialog, items

**Open** (7)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| 9️⃣ | Books, letters, maps | ✗ | ✓ `feature/documents` | ✓ #477 | choose between both |
| ⏩ | Trading | ✗ | ✓ `feature/trading` | ✓ |  |
| ⏩ | Smithing, cooking, alchemy | ~ | ✓ `feature/mob-item-exchange` | ✓ |  |
| ⏩ | Lock picking with Gothic's rules | ~ coin flip | ✓ `fix/lockpick-rules` | ~ coin flip |  |
| port | Pickpocketing (Gothic 1) | ✗ | ✗ | ✓ branch | port it |
| port | Back to the main menu after the ending | ✗ | ✗ | ✓ branch | port it |
| 5️⃣ | A failing script function doesn't break the script VM | ✗ | ✓ `fix/dom-external-guard`, every function guarded, first failure logged | ~ #471 checks the kind of object a function is handed | compare both |

**✅ Done on `main`** (2)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Dialogs and choices like the engine | ✓ | ✓ `fix/dialog-like-engine` | ✓ |
| ✅ Quest log, chapters, videos, subtitles | ✓ |  | ✓ |

### Sound and visuals

**Open** (6)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| ⏩ | Music follows the situation: day, night, threat, fight | ~ zones only | ✓ `feature/situational-music` | ✓ |  |
| 🔟 | Sound effects from Gothic's SFX folder first | ~ | ✓ `fix/sfx-from-sfx-folder` | ✓ #479 | choose between both |
| after 6️⃣ | Water splash | ✗ | ✓ `feature/water-splash` | ✗ |  |
| 3️⃣ | No pop-in after loading, the loading screen stays until the world is built | ~ | ✓ #460, `fix/loading-feedback-headset` (stacked on #460) | ~ |  |
| ⏩ | Menu pictures blended correctly | ~ | ✓ `fix/menu-picture-blend` | ? |  |
| ⏩ | No colour flash when an NPC is highlighted | ✗ | ✓ `fix/dynamic-shader-sync-compile` | ? |  |

**✅ Done on `main`** (0)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|

### Session, comfort, platform

**Open** (12)

| Order | Feature | `main` | Our branches | BoroBongo | Left to do |
|---|---|---|---|---|---|
| 8️⃣ | Choose Gothic 1, Gothic 2 or a mod at start | ✗ | ✗ | ✓ #475 |  |
| ⏩ | Menu pauses the world | ✗ | ✓ `fix/menu-pauses-game` | ~ videos only |  |
| ⏩ | Movement vignette, text size | ✗ | ✓ `feature/vr-comfort-vignette-text-size` | ✗ |  |
| ⏩ | Colour modes for colour-weak eyes | ✗ | ✓ `feature/color-vision` | ✗ |  |
| ⏩ | Controller layout: handedness, jump button, menu button | ✗ | ✓ `feature/vr-controls` | ✗ | free key binding |
| – | Flat screen, gamepad | ~ unfinished | ✗ | ✗ | parked |
| port | Ogg voice files for dubbed mods | ✗ | ✗ | ✓ branch | port it |
| ⏩ | Mods (Ikarus, LeGo; Union isn't possible) | ~ | ~ Destiny of Myrtana (Gothic 2, Ikarus) gets further: `fix/dom-ikarus-signatures`, `fix/dom-missing-externals`, `fix/dom-compiled-model-scripts`, `fix/dom-focus-without-renderer`, `fix/dom-hidden-vob-visuals`, `fix/mod-item-zen-visual` | ~ #471: Mroczne Tajemnice crash |  |
| 2️⃣ | The editor keeps playing with the headset off | ✗ | ✓ #466 | – |  |
| ⏩ | The desktop VR simulator's grip grabs again | ✗ | ✓ `fix/simulator-grip` | ✓ #475, the same fix | take one of them |
| – | Quest 2 performance | ~ | ~ per-NPC checks limited to NPCs near the player, not measured | ✗ never run on Quest | measure a native Quest build |
| ⏩ | Worlds load faster with gigabytes less memory (texture array mip levels) | ✗ | ✓ `fix/texture-array-mips` | ✗ | measure on Quest |

**✅ Done on `main`** (2)

| Feature | On `main` | Still open on top | BoroBongo |
|---|---|---|---|
| ✅ Main menu, new game, intro | ✓ | ✓ `fix/savegame-new-game-spawn` | ✓ |
| ✅ Body slots tick, quick stash, items keep their size in slots | ✓ #457, #440 |  | ~ #477 also sets slot sizes and the shoulder grab area - conflicts with #440 on `main` |
