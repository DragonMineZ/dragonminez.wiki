# Bestiary — Wildlife

The animals of the DMZ worlds. Many are hunted for food — but careful: **dinosaurs, sabertooth tigers and giant fish are predators** that attack players, villagers and other animals on sight. Only the Giant Turtle and the Namek frogs are harmless.

> Drops come from each creature's loot table (`data/dragonminez/loot_tables/entities/`). "Cooks if on fire" means the meat drops already cooked when the animal dies while burning. "Looting" means the count is boosted by the Looting enchantment (+0–1 per level). Health and damage are the defaults from `entities.json` (see [[Entities|Entities]]).

## Dinosaurs

Two walking dinosaurs, a flying one and a baby share the same spawn table. They spawn like monsters: not in Peaceful, only in dim spots (block light 7 or less), and only about a third of spawn attempts succeed. Predators flee when badly hurt.

| | **Dinosaur** | **Large Dinosaur** | **Flying Dinosaur** | **Baby Dinosaur** |
| :-- | :-- | :-- | :-- | :-- |
| Entity id | `dragonminez:dino1` | `dragonminez:dino2` | `dragonminez:dino3` | `dragonminez:dinokid` |
| Health / damage | 100 / 8 | 150 / 12 | 75 / 10 | 30 / 4 |
| Spawn weight · group | 22 · 1–2 | 18 · 1–2 | 14 · 1–2 | 10 · 1–3 |
| Notes | — | — | Flies, and chases targets through the air | — |

| | |
| :-- | :-- |
| Dimension | Overworld (Earth) |
| Where they spawn | Badlands, mountains, hills, the DMZ **Rocky** biome, and biomes with savanna villages |

**Drops (Dinosaur, Large Dinosaur, Flying Dinosaur):**

- **0–1 Raw Dino Tail** (cooks if on fire, +0–1 Looting)
- **1–2 Raw Dino Meat** (cooks if on fire, +0–1 Looting)

**Drops (Baby Dinosaur):**

- **1–2 Raw Baby Dino Meat** (cooks if on fire, +0–1 Looting)

## Sabertooth Tiger

| | |
| :-- | :-- |
| Entity id | `dragonminez:sabertooth` |
| Health / damage | 30 / 5 |
| Dimension | Overworld (Earth) |
| Where it spawns | Savanna, forest and jungle biomes, and biomes with plains/savanna villages or woodland mansions |
| Spawn weight · group | 18 · 1–2 |
| Notes | Aggressive predator; comes in 3 coat variants. It spawns as a *wild enemy*: under open sky, day or night, away from torches and other light — see [[Hostiles\|Bestiary-Hostiles#how-wild-enemies-spawn]] |

**Drops:**

- **1–2 Raw Beef** (cooks to Steak if on fire, +0–1 Looting)

## Giant Fish

| | |
| :-- | :-- |
| Entity id | `dragonminez:giant_fish` |
| Health / damage | 80 / 8 |
| Dimension | Overworld (Earth) and Planet Namek |
| Where it spawns | Oceans, deep oceans and beaches on Earth; Namekian Rivers on Namek — always at least 2 blocks below sea level, in open water |
| Spawn weight · group | 10 · 1–2 |
| Notes | Hunts swimmers: it speeds up and lunges to bite players and villagers in the water. Comes in several color variants, including a rare (3%) special one. |

**Drops:**

- **1 Raw Giant Fish** (cooks if on fire, +0–1 Looting)

## Giant Turtle

| | |
| :-- | :-- |
| Entity id | `dragonminez:giant_turtle` |
| Health | 40 |
| Dimension | Overworld (Earth) |
| Where it spawns | Beaches — on sand, no higher than 4 blocks above sea level |
| Spawn weight · group | 8 · 1–2 |
| Notes | Passive: it wanders and swims, and panics when hurt. 3 shell variants. |

**Drops:**

- **1 Raw Giant Turtle** (cooks if on fire, +0–1 Looting)
- **1–2 Turtle Scale** (+0–1 Looting)

## Namek Frog

The native amphibian of Planet Namek. There is also a rare **Ginyu variant** (`namek_frog_ginyu`, shown as *Frog (Ginyu)*) — a cosmetic nod to Captain Ginyu; it behaves and drops exactly like a normal frog. Both are harmless and hop away when hurt.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:namek_frog`, `dragonminez:namek_frog_ginyu` |
| Dimension | Planet Namek |
| Where they spawn | Ajissa Plains, Sacred Land and Namekian Rivers biomes |
| Spawn weight · group | Namekian Frog 2 · 1–3 · Ginyu variant 5 · 1 |

**Drops (both):**

- **1–2 Raw Frog Legs** (cooks if on fire, +0–1 Looting)

---

**Vanilla animals:** Planet Namek's waters also hold squid, salmon, cod and other fish, and the Sacred Planet hosts pigs, sheep, chickens, rabbits, horses, donkeys, mooshrooms, fish, axolotls and guardians. They behave as in vanilla Minecraft and aren't listed here.

Related: [[Bestiary|Bestiary]] · [[Bestiary-Hostiles|Bestiary-Hostiles]] · [[Bestiary-NPCs|Bestiary-NPCs]] · [[Dimension-Namek|Dimension-Namek]] · [[Dimension-Sacred-Planet|Dimension-Sacred-Planet]]
