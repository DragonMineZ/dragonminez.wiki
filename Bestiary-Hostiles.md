# Bestiary — Hostiles

Hostile mobs that attack on sight. DMZ has no separate "Earth" dimension: the Earth mobs live in the vanilla **Overworld** and target specific vanilla biomes and structures. Other hostiles live on **Planet Namek**, the **Sacred Planet**, in the **Otherworld**'s Hell and in the **Demon Realm**. None of them spawn in Peaceful.

> Drops come from each mob's loot table (`data/dragonminez/loot_tables/entities/`); a mob without a loot table drops nothing. "Looting" means the count is boosted by the Looting enchantment (+0–1 per level). Health and damage are the defaults from `entities.json` (see [[Entities|Entities]]) unless noted.

The predatory animals (dinosaurs, sabertooth tigers, giant fish) are on [[Wildlife|Bestiary-Wildlife]].

## How wild enemies spawn

**Bandits**, the **Red Ribbon Army** (soldiers and robots), **Sabertooth Tigers**, **Frieza's Soldiers** and **Mini Buus** are *wild enemies*. They have their own spawn category (`dragonminez:wild_enemy`) with its own cap of **14** (scaled with the loaded area like vanilla mob caps), separate from vanilla monsters, so the two never take each other's spawn slots. Their natural spawns follow these rules:

- **Out in the open.** They spawn on the surface under open sky (leaves don't count as cover), **day or night**, but never where any block light from torches, lamps and the like reaches. They don't spawn in caves or under roofs.
- **Inside their structures.** Structures that define wild-enemy spawns — the **Red Ribbon Tower** — also spawn them indoors, in dim spots (block light 7 or less).
- They need solid ground and enough free space for their whole body, and never spawn in Peaceful.
- Like monsters, they despawn when no player is around.

Monster spawners and other non-natural spawns skip the light and sky checks; they only need the free space.

## Bandit

| | |
| :-- | :-- |
| Entity id | `dragonminez:bandit` |
| Health / damage | 75 / 10 |
| Dimension | Overworld (Earth) |
| Where it spawns | Savanna, forest and jungle biomes, and biomes with plains/savanna villages or woodland mansions (shares the sabertooth spawn table), following the [wild enemy rules](#how-wild-enemies-spawn) |
| Spawn weight · group | 12 · 1–2 |

**Drops:**

- **1–2 Raw Beef** (+0–1 Looting) — drops **cooked** (Steak) if the bandit dies while on fire.

## Red Ribbon Army

Red Ribbon soldiers and robots patrol the land around Earth's villages and garrison the **Red Ribbon Tower** structure, which keeps spawning them inside its walls (vanilla monsters don't spawn in it). They also attack villagers. Both follow the [wild enemy rules](#how-wild-enemies-spawn).

### Red Ribbon's Soldier

| | |
| :-- | :-- |
| Entity id | `dragonminez:red_ribbon_soldier` |
| Health / damage | 40 / 5 |
| Dimension | Overworld (Earth) |
| Where it spawns | Biomes with savanna, plains or snowy villages (weight 30 · group 1–3), and inside the Red Ribbon Tower (weight 100 · group 2–4) |

**Drops:**

- **1–3 Redstone** (+0–1 Looting)
- **1–3 Iron Nugget** (+0–1 Looting)

### Red Ribbon Robots

Three robot models share the same stats, drops and spawn conditions; they differ in model and spawn rate.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:robot1`, `dragonminez:robot2`, `dragonminez:robot3` |
| Health / damage | 120 / 15 |
| Dimension | Overworld (Earth) |
| Where they spawn | Biomes with savanna, plains or snowy villages (robot1: weight 5; robot2 and robot3: weight 10; always alone), and inside the Red Ribbon Tower (weights 43 / 42 / 41 · group 1–2) |

**Drops (each model):**

- **1–2 Iron Ingot** (+0–1 Looting)
- **1–2 Redstone** (+0–1 Looting)

## Saibamen

The Saiyans' plant-grown soldiers sprout in Earth's **Rocky** biome. When a Saibaman drops below 25% health it has a small chance (5%) to latch onto its target's back and **self-destruct** 3 seconds later.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:saga_saibaman1` … `saga_saibaman6` (six color variants) |
| Dimension | Overworld (Earth) |
| Where they spawn | Rocky biome, in dim spots (block light 7 or less); about a third of spawn attempts succeed |
| Spawn weight · group | Variants 1–2: 80 / 70 · 2–4 — variants 3–4: 60 / 45 · 1–3 — variants 5–6: 35 / 25 · 1–2 |

**Drops:** none.

## Frieza's Soldiers

Frieza's army occupies **Planet Namek**. Three soldier models share identical drops and spawn conditions; the first model also fires ki blasts.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:saga_friezasoldier01`, `...02`, `...03` |
| Dimension | Planet Namek |
| Where they spawn | Ajissa Plains and Sacred Land biomes, following the [wild enemy rules](#how-wild-enemies-spawn) |
| Spawn weight · group | 2 · 1 each |

**Drops (each model):**

- **1–2 Iron Ingot** (+0–1 Looting)
- **Blaster Cannon** — rare (~5% chance, slightly increased by Looting)

## Gete Robots

Robots from the **Big Gete Star** march on the Namekian villages. While you are near a Namekian village (Ajissa or Sacred), small waves of 1–2 robots can appear outside it every so often (up to 3 per village) and walk toward its center, fighting the Namekian Warriors on the way. Their hits launch you into the air. Patrols of Gete robots led by a Metal Cooler scout also roam around the Big Gete Star — see [[World Bosses|World-Bosses]].

| | |
| :-- | :-- |
| Entity id | `dragonminez:saga_gete_robot` |
| Health / damage | 400 / 25 (base attributes) |
| Dimension | Planet Namek |

**Drops:** none.

## Mini Buu

A tiny, flying Majin Buu that roams the **Sacred Planet** and fires pink ki blasts.

| | |
| :-- | :-- |
| Entity id | `dragonminez:mini_buu` |
| Health / melee / ki damage | 60 / 8 / 6 |
| Dimension | Sacred Planet |
| Where it spawns | Sacred Kai Plains, Hills and Rivers, following the [wild enemy rules](#how-wild-enemies-spawn) |
| Spawn weight · group | 4 · 1 |

**Drops:** none.

## Hell's Ogres

Red and blue ogres walk the floor of **Hell**, below the Otherworld. They are **only hostile to Evil-aligned players** (alignment 0–40) — anyone else is left alone unless they hit an ogre first, which brings the nearby ogres in too.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:saga_ogre_red` (*Red Ogre*), `dragonminez:saga_ogre_blue` (*Blue Ogre*) |
| Health / damage | 200 / 20 |
| Dimension | Otherworld |
| Where they spawn | On Hell's ground and stone blocks, at most 4 ogres within 48 blocks |
| Spawn weight · group | Red 60 · 1–2 · Blue 40 · 1–2 |

**Drops:** none.

## Mini Janemba stampede

Linger in **Hell** for **8 to 14 minutes** in a row (a random time, rolled again each time you enter Hell and after every stampede) and a herd of **20 Mini Janembas** comes charging at you from about 20 blocks away ("You've lingered in Hell too long… a Mini Janemba stampede is coming!"). As soon as one of them lands a hit, knocking you back, the whole herd scatters and vanishes in a puff of smoke; any that are left disappear after 40 seconds. Being in creative or spectator mode, or leaving Hell, resets the timer, and there are no stampedes in Peaceful.

| | |
| :-- | :-- |
| Entity id | `dragonminez:mini_janemba_stampede` |
| Health / damage | 20 / 2 |
| Dimension | Otherworld (Hell) |

**Drops:** none.

## Gomah's Soldiers

King Gomah's soldiers raid the **Demon Villages** of the [[Demon Realm|Dimension-Demon-Realm]]. While you are near a Demon Village, waves of 1–3 soldiers can appear on its outskirts every so often (up to 4 per village). Some are resized (85–135% scale), and their health and damage scale with their size. They fight with melee and small ki blasts. During the [[Gomah world boss|World-Bosses]] fight, Gomah also calls bigger, much stronger soldiers to guard his back.

| | |
| :-- | :-- |
| Entity ids | `dragonminez:saga_gomah_soldier_1`, `dragonminez:saga_gomah_soldier_2` |
| Health / melee / ki damage | 600 / 16 / 12 at normal size |
| Dimension | Demon Realm |

**Drops:** none.

---

Raid enemies (Saiyan invaders, Gomah's assault camp) are covered on [[Raids|Raids]]; story bosses on [[Sagas|Sagas]].

Related: [[Bestiary|Bestiary]] · [[Bestiary-Wildlife|Bestiary-Wildlife]] · [[Bestiary-NPCs|Bestiary-NPCs]] · [[Dimension-Namek|Dimension-Namek]] · [[Dimension-Otherworld|Dimension-Otherworld]] · [[Entities|Entities]]
