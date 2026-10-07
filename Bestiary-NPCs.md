# Bestiary — NPCs

Neutral/friendly characters you can interact with. Besides trading, several of them have a **special role**: the Capsule Corp NPCs, Namekian traders and Time Patrollers sell **treasure maps** that lead to DMZ structures and bosses, Namek Warriors defend their villages, and Demon Realm villagers sell Medi-Bugs.

> NPCs have **no custom drops**. The trainer NPCs (Roshi, Goku, Piccolo, Korin, Dende…) are covered on [[Masters|Masters]].

**Treasure maps:** every map trade points at the nearest structure of its kind with a red X. If that structure hasn't been placed in the world yet, the trade shows as **out of stock** and turns into a real map once the structure can be located (re-open the trade window).

## Capsule Corp Assistant (Earth)

The "CC-Villager". A custom villager profession (`capsule_corp_assistant`) whose job site block is the **Fuel Generator**. Its house generates in **plains villages on Earth (Overworld)**, and any unemployed villager can take the job by claiming a Fuel Generator.

**Function beyond trading — structure locator.** For a price it sells filled **treasure maps** that lead to Earth structures, unlocked across its five trade tiers:

| Tier | Maps to | Cost |
| :-- | :-- | :-- |
| 1 | Goku's House | 10 Cooked Dino Meat |
| 1 | Roshi's House | 8 Cod |
| 2 | Piccolo's House | 1 Water Bucket |
| 2 | Yamcha's House | 1 Bone |
| 3 | Kami's Lookout | 1 Spruce Sapling |
| 3 | Fortuneteller Baba's Palace (always offered) | 6 Glass Bottles |
| 3 | Cell Arena | 1 Tier-1 Radar Chip |
| 4 | Gero's Lab | 16 Iron Ingot |
| 4 | Trunks' Ship | 1 Iron Sword |
| 5 | Vegeta's Pod | 1 Red Scouter |
| 5 | Babidi's Ship | 4 Ender Pearl |
| 5 | Majin Buu's House (always offered) | 1 Cake |

Every map also costs an empty Map. The **Baba's Palace** map is offered by every assistant of tier 3 or higher and the **Buu's House** map by every tier-5 assistant; they're added the next time you open its trades, so assistants that levelled up before get them too. Each map trade can be used up to 8 times.

## Capsule Corp Namekian (Namek)

The Namek counterpart of the Capsule Corp Assistant (`cc_namekian`), found in its own house inside **Ajissa villages on Planet Namek**.

**Function beyond trading — structure locator.** Sells treasure maps to Namek structures:

| Maps to | Cost |
| :-- | :-- |
| Frieza's Ship | 1 Tier-1 Radar Chip |
| Grand Elder's House (Elder Guru) | 1 Healing Bucket |

Each map trade can be used up to 8 times.

## Namekian Trader (Namek)

The general-goods Namekians (`namek_trader`) found in Namekian villages. **Function:** regular trading — e.g. Raw Frog Legs, Healing Buckets, Namek Blocks, Tier-2 Radar Chips and Netherite Scrap in exchange for emeralds and materials. Every trader also sells a **Big Gete Star Map** for **16 Emeralds** (4 uses), pointing to the Big Gete Star.

## Namekian Warrior (Namek)

Namekian defenders (`namek_warrior`) placed in Namekian villages, which also keep spawning a few more inside their walls. **Function:** they do **not** trade — they guard Namekian villages, attacking hostile mobs (village alert/defend AI, ~15 melee damage, 200 health), fly, and return to their village when they wander off. They are the main target of marching [[Gete robots|Bestiary-Hostiles]].

## Demon Realm Villager (Demon Realm)

The residents (`demon_villager`) of the **Demon Villages** in the [[Demon Realm|Dimension-Demon-Realm]], dressed in Demon Realm outfits. About **40%** of them are **bug traders**, selling 2–3 of these for emeralds:

| Item | Cost | Uses |
| :-- | :-- | :-- |
| Medi-Bug (Ant) — restores 85% of your health, ki and stamina | 8 Emeralds | 6 |
| Pair of Medi-Bugs (Beetle) — split into two beetles; two players who eat matching beetles within 30 seconds fuse | 16 Emeralds | 2 |
| Medi-Bug (Rhino) — take 30% less damage for 45 seconds | 6 Emeralds | 6 |
| Medi-Bug (Worm) — +50% form mastery gain for 5 minutes | 6 Emeralds | 6 |

Trades restock once per in-game day. The other villagers don't trade. See [[Fusions|Fusions]] for the beetle fusion.

## Time Patroller (Demon Realm)

One **Time Patroller** (`time_patroller`) stands in the central plaza of every Demon Village. **Function:** sells the maps to the Demon Realm [[world boss|World-Bosses]] lairs — the three Tamagamis, one per Demon World floor, and Gomah:

| Map | Cost | Uses |
| :-- | :-- | :-- |
| Tamagami Number Three Map | 12 Emeralds | 4 |
| Tamagami Number Two Map | 16 Emeralds | 4 |
| Tamagami Number One Map | 20 Emeralds | 4 |
| Gomah's Horn Cradle Map | 24 Emeralds | 4 |

A map stays out of stock until its boss's lair has been located (the lairs are picked while players are in the Demon Realm).

## Quest NPCs

A single data-driven entity (`quest_npc`) that represents the quest givers; model, texture and dialogue are resolved per NPC id from data. **Function:** right-click one to open its dialogue, where the **Quests** option lists the quests it gives (available, in progress, ready to turn in, and locked ones with what's missing) — the same window as the [[Masters|Masters#talking-to-a-master]]. Examples in the default world: **Bulma** at Vegeta's Pod (story deliveries) and the **Hell Ogre** in the Otherworld, who tells you about Janemba and, once its lair is known, gives you its **Location**.

See [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]] for authoring quest NPCs and [[NPC Placement & Alignment|NPC-Placement-and-Alignment]] for placing them.

---

Related: [[Bestiary|Bestiary]] · [[Masters|Masters]] · [[Structures|Structures]] · [[Dimension-Namek|Dimension-Namek]] · [[Items|Items]]
