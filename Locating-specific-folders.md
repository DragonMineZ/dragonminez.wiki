# Locating Specific Folders

DMZ splits its editable data across a few different roots depending on **who owns the data** and **when it's read**. Knowing which root you need saves a lot of confusion, especially since some folders only appear after you've run the server/client at least once.

## `config/dragonminez/` — mod config (per-instance, not per-world)

Generated the first time DMZ boots. This is where you tune balance, stats, and add custom races/forms/entities. Except for the two client-only files marked below, the server sends every file in this folder to joining clients (see [[Reloading and updating changes|Reloading-and-updating-changes]]).

| Path | Purpose |
| :-- | :-- |
| `config/dragonminez/general-server.json` | Server-wide gameplay toggles (see [[General Server\|General-Server]]). |
| `config/dragonminez/general-user.json` | **Client-only.** Personal client settings, never sent by the server (see [[General User\|General-User]]). |
| `config/dragonminez/hud_layout.json` | **Client-only.** HUD style and element layout (see [[HUD and HUD Editor\|HUD-and-HUD-Editor]]). |
| `config/dragonminez/radial_layout.json` | Client-side order of the entries in the radial menus, saved when you reorder them. |
| `config/dragonminez/combat.json` | Combat tuning values (see [[Combat\|Combat]]). |
| `config/dragonminez/skills.json` | Skill costs/cooldowns/eligibility, and per-race/master skill offerings — both live in this one file (see [[Skills\|Skills]]). |
| `config/dragonminez/training.json` | TP-training minigame tuning (see [[Training Points and Mastery\|Training-Points-and-Mastery]]). |
| `config/dragonminez/techniques.json` | Ki attack and strike attack tuning (see [[Techniques\|Techniques]]). |
| `config/dragonminez/entities.json` | Per-entity base stats and saga transformation defaults (see [[Entities\|Entities]]). |
| `config/dragonminez/races/<race>/character.json` | Race identity/appearance defaults (see [[Custom Races\|Custom-Races]]). |
| `config/dragonminez/races/<race>/stats.json` | Race base stats and scaling per class. |
| `config/dragonminez/races/<race>/forms/*.json` | Forms that belong only to that race. |
| `config/dragonminez/forms/*.json` | Shared "stack" forms layered on top of a race's own forms (see [[Custom Forms\|Custom-Forms]]). |
| `config/dragonminez/raids/*.json` | Raid definitions (see [[Raids\|Raids]]). |
| `config/dragonminez/tournaments/*.json` | Tournament definitions (see [[Tournaments\|Tournaments]]). |
| `config/dragonminez/oldBackup/` | Copies of config files DMZ upgraded or regenerated, in the same relative layout (e.g. `oldBackup/races/saiyan/stats.json`). DMZ never reads them back. |

Default races generated here: `human`, `saiyan`, `namekian`, `frostdemon`, `bioandroid`, `majin`, `glind`. Any other folder under `races/` is loaded as a custom race.

Reference: `ConfigManager.java` (`loadGeneralConfigs`, `loadAllRaces`, `createOrLoadStackForms`, `loadRaids`, `loadTournaments`).

## `<world save>/dragonminez/` — per-world story & player content

Lives inside the world save, so it's per-world, not per-instance. This is why quest/saga changes don't show up until you point at the right save folder (`saves/<world>/dragonminez/...` in singleplayer, `<server>/<level-name>/dragonminez/...` on a server, `run/saves/<world>/dragonminez/...` in a dev environment).

| Path | Purpose |
| :-- | :-- |
| `dragonminez/sagas/` | Saga manifests (`questFolder` pointer + saga metadata). |
| `dragonminez/quests/<questFolder>/` | Quest files for a saga, loaded alphabetically (`01_...json`, `02_...json`, ...). |
| `dragonminez/sidequests/` | Standalone side quests, loaded when side quests are enabled. |
| `dragonminez/wishes/*.json` | Per-dragon wish lists (`shenron.json`, `porunga.json`, ...; see [[Custom Wishes\|Custom-Wishes]]). |
| `dragonminez/dialogues/*.json` | NPC dialogue trees (see [[NPC Dialogue\|NPC-Dialogue]]). An `_example.json` is written the first time; files whose NPC id starts with `_` are not loaded. |
| `dragonminez/npcs/placements.json` | Master/trainer NPC spawn positions (see [[NPC Placement & Alignment\|NPC-Placement-and-Alignment]]). |
| `dragonminez/npcs/alignment_rules.json` | Per-NPC alignment/hostility thresholds (see [[NPC Placement & Alignment\|NPC-Placement-and-Alignment]]). |
| `dragonminez/playerdata_json/<uuid>.json` | Player save data, only used when `storageType` is `JSON`. |
| `dragonminez/oldBackup/` | Copies of default quest/saga/side-quest files taken before DMZ upgraded them, same relative layout. |
| `dragonminez/quest_update_report.txt` | Summary of the last quest-defaults upgrade: values updated and conflicts kept as your edits. |

Reference: `QuestRegistry.loadAll(server)`, `WishManager.loadWishes(server)`, `DialogueRegistry.loadAll(server)`.

DMZ writes its default saga/quest/side-quest files only when they are missing and the default-generation toggles are enabled in `general-server.json` (`storyModeEnabled` + `createDefaultSagas` for sagas and saga quests, `createDefaultSideQuests` for side quests). With `autoUpdateQuests` on (the default), files DMZ generated are upgraded in place when a new DMZ version changes them — your edits are kept, and a copy goes to `dragonminez/oldBackup/` first. Files you created yourself are never touched. See [[Reloading and updating changes|Reloading-and-updating-changes]].

### World data files (`<world save>/data/`)

Some DMZ state is stored as vanilla "saved data" (`.dat` files in the world's `data/` folder, or in a dimension's own `data/` folder). These are binary and not meant to be edited by hand: `dragon_balls_data` (Dragon Ball positions), `dragonminez_mutants`, `dragonminez_parties`, `dragonminez_pothala_pairs`, `dragonminez_raids`, `dragonminez_raid_sites`, `dragonminez_structure_plan`, `dragonminez_worldbosses`, `dragonminez_npc_placements`, `dragonminez_tournaments` and `dragonminez_otherworld_tournament`.

## `<game dir>/dragonballs/` — external dragon ball addon packs

A root next to your world/instance (not inside the world save) used for external, distributable dragon ball definitions: ball sets, radars, dragons and their wishes. Supports both a plain folder and a `.zip` pack per addon. DMZ also checks a `dragonballs` folder in the current working directory and in the parent of the game directory. Loaded by `DragonBallPackManager`. See [[Custom Wishes|Custom-Wishes]].

## `<game dir>/dragonminez/rhythm_charts/` — client cache

Created on the client by the Rhythm training minigame for the charts it generates from music. It is a cache, not configuration.

## Datapacks — `data/<namespace>/...`

Some systems are plain Forge/vanilla reload listeners and follow normal datapack rules instead of living in `config/` or the world save:

- `spacepod/*.json` — Space Pod destination list (see [[Space Pod Destinations|Space-Pod-Destinations]]).
- `weapon_attributes/*.json` — weapon attribute definitions (see [[Weapon Attributes|Weapon-Attributes]]).
- `rhythm_charts/*.json` — charts for the Rhythm training minigame.

These are picked up by the vanilla `/reload`, not by `/dmzreload`. Dragon ball and wish definitions are **not** read from datapacks — use an addon pack in `<game dir>/dragonballs/` or the world's `dragonminez/wishes/` folder instead. See [[Reloading and updating changes|Reloading-and-updating-changes]] for the full breakdown.

## Assets — `assets/dragonminez/...` (resource pack territory)

Models, textures, and animations referenced by config (`customModel` fields) live under the normal resource pack namespace, e.g.:

- `assets/dragonminez/geo/entity/races/`
- `assets/dragonminez/lang/en_us.json` (source language file)

These require a resource reload (`F3+T` client-side) or restart — see [[Reloading and updating changes|Reloading-and-updating-changes]] and [[Custom Models and Assets|Custom-Models-and-Assets]].

## Quick decision guide

- Tuning stats/damage/costs, adding a race/form/entity/raid → `config/dragonminez/`
- Adding/editing story content, wishes, dialogue or NPC placement for **this world** → `<world save>/dragonminez/`
- Shipping a distributable dragon ball pack → `<game dir>/dragonballs/`
- Space pod destinations, weapon attributes, rhythm charts → a datapack
- Adding a model/texture/animation → `assets/dragonminez/...` in a resource pack
