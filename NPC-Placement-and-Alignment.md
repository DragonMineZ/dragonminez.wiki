# NPC Placement & Alignment Rules

Two related per-world JSON files, both under `<world save>/dragonminez/npcs/`:

| File | Controls |
| :-- | :-- |
| `placements.json` | Where master/trainer NPCs spawn (position, dimension, initial alignment/relation). |
| `alignment_rules.json` | How a **player's** alignment stat affects each NPC's hostility/friendliness/interaction availability. |

Both load at server start and reload with `/dmzreload config` (or `/dmzreload all`) — see [[Reloading and updating changes|Reloading-and-updating-changes]]. A reload also re-applies the placements to every loaded dimension.

Both files are only written with DMZ's defaults when they are **missing**. A world created with an older DMZ version keeps its old files, so it does not get new default entries (for example the v2.2 Otherworld NPCs and their new coordinates). To get the current defaults, delete the file (back it up first if you edited it) and run `/dmzreload config`.

## NPC Placement (`placements.json`)

Source: `src/main/java/com/dragonminez/server/world/npc/NPCPlacementManager.java`.

```json
{
  "schema": 1,
  "placements": [
    {
      "id": "master_roshi",
      "entity": "dragonminez:master_roshi",
      "dimension": "minecraft:overworld",
      "structure": "roshi_house",
      "x": 0.0,
      "y": 0.0,
      "z": 0.0,
      "yaw": 225.0,
      "pitch": 0.0,
      "surface": true,
      "relative_to_spawn": false,
      "enabled": true,
      "override": false
    }
  ]
}
```

| Field | Type | Notes |
| :-- | :-- | :-- |
| `id` | String | Unique placement id. Tagged onto the spawned entity so DMZ can find/update it later. If two placements share an id, the last one in the file wins (a warning is logged). |
| `entity` | String | Entity type registry id. |
| `dimension` | String | Defaults to `minecraft:overworld`. |
| `npc_id` | String | Only meaningful for `dragonminez:quest_npc` entities — links to the quest system's NPC id. |
| `model` / `texture` | String | Only used for `quest_npc` entities. |
| `structure` | String | If set, `x`/`y`/`z` become an **offset** from that structure's origin instead of world coordinates. Valid values: `roshi_house`, `goku_house`, `elder_guru`, `timechamber`, `kamilookout`, `gero_lab`. An unrecognized value falls back to treating `x`/`y`/`z` as raw world coordinates (with a warning logged). |
| `x`, `y`, `z` | Number | World coordinates, or structure-relative offset (see above). Defaults `0.5`, `64.0`, `0.5`. |
| `yaw`, `pitch` | Number | Facing direction in degrees. |
| `surface` | Boolean | If `true`, snaps Y to the terrain surface at load time instead of using the given Y. |
| `relative_to_spawn` | Boolean | If `true`, adds the world's spawn point to `x`/`z` (applied after any structure offset). |
| `enabled` | Boolean | If `false`, this placement is skipped entirely. |
| `override` | Boolean | If `true`, always force-respawns the entity even if one already exists for this `id` — otherwise an existing entity is just updated in place. |
| `alignment` | Integer (0-100) | Optional alignment for this specific NPC: above 60 it is friendly, 41-60 neutral, 40 or less hostile (unless an alignment rule makes it hostile first, see below). |
| `relation` | String | Optional per-instance override (`HOSTILE`/`NEUTRAL`/`FRIENDLY`), stored on the entity itself rather than looked up from alignment rules. |

Unknown keys are reported in the JSON load report.

### Default placements

The default file actively spawns these NPCs:

| Placement id | Entity | Where |
| :-- | :-- | :-- |
| `master_roshi` | `dragonminez:master_roshi` | Roshi's house |
| `master_goku` | `dragonminez:master_goku` | Goku's house |
| `master_karin`, `master_dende`, `master_popo` | `dragonminez:master_karin`, `master_dende`, `master_popo` | Kami's Lookout |
| `master_gero` | `dragonminez:master_gero` | Gero's lab |
| `master_guru` | `dragonminez:master_guru` | Elder Guru's house (Namek) |
| `master_kaiosama` | `dragonminez:master_kaiosama` | Otherworld, `54.5 299 1031.5` |
| `master_toribot` | `dragonminez:master_toribot` | Otherworld, `50.5 298 1030.5` |
| `master_enma` | `dragonminez:master_enma` | Otherworld, `0.5 150 17.5` |
| `master_baba` | `dragonminez:master_uranai` | Otherworld, `9.5 150 3.5` |
| `master_grandkai` | `dragonminez:master_grandkai` | Otherworld, `-30.5 150 12.5` |
| `npc_hell_ogre` | `dragonminez:quest_npc` (`npc_id` `hell_ogre`) | Otherworld, `9.5 150 16.5` |
| `master_otherworld_announcer` | `dragonminez:master_otherworld_announcer` | Otherworld tournament grounds, `-25.5 352 -1164.5` (only placed once the tournament grounds have been built) |

### Quest NPCs vs. master NPCs

Quest NPCs (Bulma, Krillin, Yamcha, Tien, Piccolo, Gohan, Vegeta, Trunks, Chi-Chi, Videl, Shin, the Namek Elder) appear in the default file too, but with `"enabled": false` — they're no longer spawned at runtime through this system. They're baked directly into structure NBT so they live at fixed, hand-placed spots instead of piling up at world spawn. Their entries here are reference/documentation only. NPCs added to a structure after its NBT was made come from [structure NPC files](#structure-npcs-structure_npcs) instead (Chi-Chi in Goku's House is one).

The Otherworld NPCs (`master_kaiosama`, `master_enma`, `master_baba`, `master_toribot`, `master_grandkai`, `master_otherworld_announcer`, `npc_hell_ogre`) always force `override: true` internally regardless of the file's value, since they need to reliably exist in a generated dimension.

## Structure NPCs (`structure_npcs`)

Places NPCs **inside** a DMZ structure without editing its `.nbt`. Unlike the files above these are **datapack** files: `data/<namespace>/structure_npcs/*.json`, one per structure, loaded with the datapacks (and by `/reload`).

```json
{
  "structure": "dragonminez:goku_house",
  "npcs": [
    {
      "id": "npc_chi_chi",
      "entity": "dragonminez:quest_npc",
      "npc_id": "chi_chi",
      "model": "saga_videl",
      "texture": "saga_chichi",
      "pos": [67.5, 5.0, 50.5],
      "yaw": 90.0
    }
  ]
}
```

| Field | Required | Meaning |
| :-- | :-- | :-- |
| `structure` | yes | Structure id the NPCs belong to. |
| `id` | yes | Unique id of this NPC inside the structure. It is also the tracking key, so don't rename it once worlds use it. |
| `entity` | yes | Entity type to spawn (for example `dragonminez:quest_npc` or a master's entity id). |
| `npc_id` | no | Quest NPC id, for `dragonminez:quest_npc`. |
| `model`, `texture` | no | Model and texture names for quest NPCs. |
| `template` | no | Which template of the structure the position is relative to, for structures made of several pieces. |
| `pos` | yes | Position **relative to the structure's template**, so it stays right whatever rotation the structure spawned with. |
| `yaw` | no | Facing, also relative to the template (default `0`). |
| `alignment`, `relation` | no | Initial alignment and relation, as in `placements.json`. |

Each NPC spawns **once** per generated structure when its chunk loads, including structures that were generated before the file existed, and the spawn is remembered: an NPC that dies doesn't come back.

To get the coordinates, stand where the NPC should be and run **`/dmzstructure here`**: it prints the structure, its template and your template-local position and yaw, with a **Copy NPC JSON** button that copies a ready-made entry. **`/dmzstructure npcs`** lists the NPCs of the structure you're in and whether each one has spawned yet. Both need the `dragonminez:dmzstructure` permission (see [[Permissions|Permissions]]).

## NPC Alignment Rules (`alignment_rules.json`)

Source: `src/main/java/com/dragonminez/common/alignment/NpcAlignmentRules.java`.

```json
{
  "npcs": {
    "goku": {
      "default_relation": "FRIENDLY",
      "interaction": { "min_alignment": 61 },
      "hostile_below": 25
    },
    "gero": {
      "default_relation": "NEUTRAL",
      "interaction": { "max_alignment": 60 }
    }
  }
}
```

Keys in `npcs` are the NPC id **with any namespace stripped** (`dragonminez:roshi` -> key `roshi`).

| Field | Type | Notes |
| :-- | :-- | :-- |
| `default_relation` | `HOSTILE` / `NEUTRAL` / `FRIENDLY` | Base relation when no threshold below overrides it. Defaults to `NEUTRAL`. |
| `hostile_below` | Integer | If the player's alignment is below this, the NPC turns hostile regardless of `default_relation`. |
| `hostile_above` | Integer | Same, but for alignment above this value. |
| `interaction.min_alignment` | Integer | Player needs at least this alignment to talk to the NPC — even if the NPC isn't hostile, low-enough alignment still blocks interaction. (Can also be written directly on the rule, without the `interaction` wrapper.) |
| `interaction.max_alignment` | Integer | Same, but as an upper bound. |

All four threshold fields are optional — omit whichever don't apply. Example reading of the `goku` entry above: below 25 alignment Goku is hostile; from 25-60 he's present but won't talk (alignment under the 61 `min_alignment`); at 61+ he's friendly and interactable.

Mechanically, this is checked by `NpcDispositionService.getRelation()`, in this order:

1. A `relation` set on the placement (`placements.json`) wins.
2. The rule's `hostile_below` / `hostile_above` thresholds.
3. An `alignment` set on the placement.
4. The rule's `default_relation`.

### Master NPCs

For **master/trainer NPCs** the rule file decides hostility, but their alignment gate is a fixed rule instead of `interaction`: masters can always be talked to, but Goku, Gohan, King Kai, Old Kai, Roshi and Krillin only unlock their **Skills**, **Train** and new quests at an alignment of at least **61**, and Cell and Frieza at **40 or less**. Every other master has no alignment gate. See [[Masters|Masters]].

### Default-covered NPC ids

`goku`, `roshi`, `karin`, `guru`, `dende`, `popo`, `kingkai`, `gero`, `enma`, `baba`, `toribot`, `grandkai`, `otherworld_announcer`, `bulma`, `krillin`, `yamcha`, `tien`, `chiaotzu`, `gohan`, `trunks`, `chi_chi`, `videl`, `namek_elder`, `shin`, `piccolo`, `vegeta` — most default to `FRIENDLY` with `min_alignment: 41` (or `61` for Goku, Guru, Dende, King Kai and the Namek Elder) and `hostile_below: 25`; `gero` defaults to `NEUTRAL` with `max_alignment: 60`; `enma`, `baba`, `toribot`, `grandkai`, `otherworld_announcer` and `vegeta` default to `NEUTRAL` with no thresholds; and `piccolo` defaults `NEUTRAL` with its own thresholds (`min_alignment: 41`, `hostile_below: 20`).

## Reload and validate

1. Edit the file(s) under `<world save>/dragonminez/npcs/`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload config` (or `/dmzreload all`) — see [[Reloading and updating changes|Reloading-and-updating-changes]].
4. Confirm the NPC spawned/moved as expected, and that alignment-based hostility/interaction behaves as configured (test at a couple of alignment values if you can).

Related: [[NPC Dialogue|NPC-Dialogue]] · [[Masters|Masters]] · [[Bestiary NPCs|Bestiary-NPCs]]
