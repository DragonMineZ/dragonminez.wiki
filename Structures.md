# Structures

DMZ generates landmark structures across its worlds. Most of them are the **homes of masters** — the trainer NPCs who teach you [[Skills & Abilities|Abilities]] and [[Techniques|Techniques]]. Others are **world boss lairs**, **raid sites**, **tournament arenas** and **villages**. This page lists each structure, the world it spawns in, who you'll find inside, and the **alignment** you need to talk to them.

> Looking for **who teaches what** (each master's skills, ki/strike techniques and training minigame)? That's on the **[[Masters|Masters]]** page. Not every master lives in a landmark building — **Gohan** and **Krillin** are story NPCs you meet through their [[sagas|Sagas]], and **King Kai, Grand Kai, Enma and Baba** live in the [[Otherworld|Dimension-Otherworld]] — none of them appear in the structure table below.

## Alignment to talk to a master

Some masters only deal with you if your [[Stats & Attributes|alignment]] fits their morality (bands: Good 61–100, Neutral 41–60, Evil 0–40):

- **Good-aligned masters** — **Goku, Gohan, King Kai, Old Kai, Roshi, Krillin** — require **Good alignment (≥ 61)**.
- **Evil-aligned masters** — **Cell, Frieza** — require **Evil alignment (≤ 40)**.
- **Every other master** (Piccolo, Vegeta, Trunks, Yamcha, Grand Elder, Dr. Gero, Babidi, Mr. Popo/Dende, Fortuneteller Baba…) has **no alignment requirement** by default.

(Hostility toward you is a separate, configurable system — `alignment_rules.json`.)

## Masters' structures

| Structure | Id | World | Biome(s) | Master inside | Alignment for Skills, Train & quests |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Goku's House** | `goku_house` | Overworld | Plains | Goku | **Good (≥ 61)** |
| **Roshi's House** | `roshi_house` | Overworld | Oceans (coastal) | Master Roshi | **Good (≥ 61)** |
| **Kami's Lookout** | `kamilookout` | Overworld | Near world spawn (any biome) — also holds the **Time Chamber portal** | Mr. Popo / Dende | None |
| **Piccolo's House** | `piccolo_house` | Overworld | Plains | Piccolo | None |
| **Buu's House** | `buu_house` | Overworld | Plains | Majin Buu | None |
| **Yamcha's House** | `yamcha_house` | Overworld | Deserts | Yamcha | None |
| **Gero's Lab** | `gero_lab` | Overworld | Rocky biome or mountains | Dr. Gero | None |
| **Baba's Palace** | `baba_palace` | Overworld | Oceans | Fortuneteller Baba — hosts **Fortuneteller Baba's Tournament** | None |
| **Cell Arena** | `cell_arena` | Overworld | Plains | Cell — hosts **The Cell Games** | **Evil (≤ 40)** |
| **Babidi's Ship** | `babidi` | Overworld | Mountains | Babidi | None |
| **Trunks' Ship** | `trunks_ship` | Overworld | Land biomes | Trunks | None |
| **Vegeta's Pod** | `vegeta_pod` | Overworld | Rocky biomes | Vegeta | None |
| **Frieza's Ship** | `frieza_ship` | **Planet Namek** | Ajissa Plains | Frieza | **Evil (≤ 40)** |
| **Grand Elder's House** (Elder Guru) | `elder_guru` | **Planet Namek** | Sacred Land | Grand Elder (Guru) | None |
| **Old Kai's Pillar** | `oldkai_pillar` | **Sacred Planet** | Sacred Plains | Old Kai | **Good (≥ 61)** |
| **Time Chamber** | `timechamber` | Overworld | Fixed (at Kami's Lookout) | — (portal to the [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]]) | — |

Each structure is placed **uniquely** per world (one instance, biome-gated), so they don't spawn on top of each other. The `generateCustomStructures` toggle enables/disables them (see [[General Server|general-server]]).

Before placing one, DMZ checks the biome, water and slope over the structure's **whole footprint** and keeps the best spot it finds. The surface buildings are then **fitted to the terrain**: the best rotation is chosen, the building is set on the ground around it, and the land under and around its footprint is filled or trimmed, so houses don't cut square holes into hills or stand on walls of filler blocks. Gero's Lab and Babidi's Ship, which reach underground, keep their own placement.

Some structures have NPCs living in them besides their master, such as **Chi-Chi** in Goku's House. Each one spawns once per structure, also in structures generated before it was added, and doesn't come back if it dies. Server owners can add their own with a datapack: see [Structure NPCs](NPC-Placement-and-Alignment#structure-npcs-structure_npcs).

**Baba's Palace** and the **Cell Arena** are tournament arenas: see [[Tournaments|Tournaments]].

### Masters not tied to a structure

A few masters aren't found by locating a building:

| Master | Where | Alignment to talk |
| :-- | :-- | :-- |
| **King Kai** | [[Otherworld\|Dimension-Otherworld]] — on King Kai's Planet | **Good (≥ 61)** |
| **Grand Kai / Enma / Baba** | [[Otherworld\|Dimension-Otherworld]] (story & services) | None |
| **Gohan** | Story NPC, met through the Gohan [[saga\|Sagas]] on Earth | **Good (≥ 61)** |
| **Krillin** | Story NPC, met through the Saiyan/Vegeta [[saga\|Sagas]] on Earth | **Good (≥ 61)** |

See **[[Masters|Masters]]** for what each of them teaches.

## World boss lairs, raid sites & villages

| Structure | Id | World | Where | What it is |
| :-- | :-- | :-- | :-- | :-- |
| **Tree of Might** | `tree_of_might` | Overworld | Swamps, at least 1000 blocks from 0, 0 (one per world) | A giant tree whose canopy is about 340 blocks wide. Its wood and roots are unbreakable; its rare glowing fruit drops the **Fruit of the Tree of Might**. The clearing under it is the lair of **Turles**. |
| **Saiyan Crater** | `saiyan_crater` | Overworld | Anywhere on land, spread out (kept away from villages) | A crashed Saiyan pod with a Saiyan scout. Killing the scout starts the **Saiyan Assault** raid. |
| **Namekian villages** | `village_ajissa`, `village_sacred` | Planet Namek | Ajissa Plains / Sacred Land | Namekian villages guarded by Namekian Warriors. |
| **Namekian Ruins** | `namek_ruins` | Planet Namek | Spread out, away from Ajissa villages | A Namekian settlement razed by Frieza's army, with a Frieza soldier in the plaza. Killing it starts **Frieza's Invasion**. |
| **Big Gete Star** | `gete_star` | Planet Namek | Ajissa Plains or Sacred Land, at least 1000 blocks from 0, 0 (one per world) | A half-buried mechanical sphere with an unbreakable hull; the **Metal Cooler Core** waits in its inner chamber. |
| **Demon Village** | `demon_village` | Demon Realm | Third Demon World | Adobe houses, farms and lantern-lit paths around a plaza, home of Demon Realm Villagers and a Time Patroller. |
| **Gomah's Horn Cradle** | `gomah_cradle` | Demon Realm | Fixed spot high above the First Demon World, around X −1112, Z −1144 (one per world) | A floating island of red ash and demon rock, about 120 blocks across, caged by giant curved horns that rise from beneath it up toward the rock ceiling. **Gomah** sits on a demon-brick throne in the middle. |
| **Gomah Camp** | `gomah_camp` | Demon Realm | Any of the three Demon Worlds (kept away from demon villages) | A palisade camp with tents, a campfire and a Gomah soldier. Killing it starts **Gomah's Army**. |
| **Red Ribbon Tower** | `rrtower` | Overworld | Most land biomes | A Red Ribbon outpost where Red Ribbon soldiers and robots spawn. |
| **Otherworld Tournament grounds** | `otherworld_tournament` (for `/dmzlocate` only) | Otherworld | Fixed: ring centre at 0, 355, −1200 | The arena of **The Otherworld Tournament**, built automatically when the Otherworld is enabled. |

See [[World Bosses|World-Bosses]], [[Raids|Raids]], [[Tournaments|Tournaments]], [[Planet Namek|Dimension-Namek]] and [[Demon Realm|Dimension-Demon-Realm]].

### Existing worlds

Unique structures that were added in an update (for example Baba's Palace, the Tree of Might or the Big Gete Star) still show up in worlds created before it. If the spot DMZ planned for them is already generated, the structure is placed there when a player loads that chunk. The Tree of Might and the Big Gete Star are too big to place at once, so they're filled in gradually (the tree visibly grows). Chunks where players have spent more than an hour are skipped, so bases are never overwritten. Saiyan Craters only appear in newly generated chunks.

## Protection

- **Master structures** (all the structures in the masters' table) can't be damaged by ki attacks unless the gamerule `allowKiGriefingMasterStructures` is `true` (default `false`).
- **Tournament arenas** (Baba's Palace, the Cell Arena and the Otherworld Tournament grounds) can't be built in or broken by survival/adventure players, explosions or mob griefing unless the gamerule `allowBuildingInArenaStructures` is `true` (default `false`).

See [[Gamerules|Gamerules]].

## Finding structures

### `/dmzlocate`

`/dmzlocate <structure>` finds the nearest DMZ structure with that id in the dimension you're in, and prints the coordinates of the structure itself (its centre, at floor level) and its distance. Click the coordinates to get a ready-made teleport command. It accepts a bare id (`goku_house`) or a full one (`dragonminez:goku_house`), and tab-completes every DMZ structure plus `otherworld_tournament` (only works inside the Otherworld). Requires the `dragonminez:dmzlocate` permission (see [[Permissions|Permissions]]).

If nothing is found nearby, it tells you which dimension and biomes the structure generates in, so you know where to explore. For world boss lairs, use `/dmzworldboss locate` (see [[World Bosses|World-Bosses]]).

### Locator NPCs

These NPCs sell **treasure maps** (red X marker) that point straight to these structures:

- **Capsule Corp Assistant** (Earth villages) → maps to the Earth structures above, including **Baba's Palace** and **Buu's House**.
- **Capsule Corp Namekian** (Planet Namek) → maps to Frieza's Ship and the Grand Elder's House.
- **Namekian Trader** (Planet Namek) → a map to the **Big Gete Star**.
- **Time Patroller** (Demon villages) → maps to the three **Tamagami** lairs and **Gomah's Horn Cradle** (see [[Demon Realm|Dimension-Demon-Realm]]).

See [[Bestiary-NPCs|Bestiary-NPCs]] for their trade costs.

---

Related: [[Masters|Masters]] · [[Dimensions|Dimensions]] · [[Bestiary-NPCs|Bestiary-NPCs]] · [[Skills & Abilities|Abilities]] · [[Stats & Attributes|Stats-and-Attributes]]
