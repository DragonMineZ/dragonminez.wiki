# Gamerules

DMZ adds a few vanilla-style **gamerules** (set with `/gamerule <name> <value>`). They control **ki-griefing** — whether ki attacks are allowed to damage/destroy the world — and **building inside arena structures**, so server owners can protect terrain and builds.

| Gamerule | Default | What it does |
| :-- | :-- | :-- |
| **`allowKiGriefingPlayers`** | `true` | Whether ki attacks **fired by players** can break/damage blocks. Set to `false` to stop players blowing up terrain. |
| **`allowKiGriefingMobs`** | `true` | Whether ki attacks **fired by mobs/NPCs** (e.g. saga enemies) can break/damage blocks. |
| **`allowKiGriefingMasterStructures`** | `false` | Whether ki-griefing is allowed **inside master structures**. Off by default, so master homes (Goku's House, etc.) are protected even when the other two are on. |
| **`allowBuildingInArenaStructures`** | `false` | Whether players can **place and break blocks inside arena structures** (Fortuneteller Baba's Palace, the Cell Games Arena and the Otherworld tournament grounds). Off by default. |

## Ki-griefing

**How they combine:** a ki blast can break a block only if the matching player/mob rule is `true` **and** — if the spot is inside a protected structure — `allowKiGriefingMasterStructures` is also `true`.

The structures protected by `allowKiGriefingMasterStructures` are the ones in the structure tag `dragonminez:ki_griefing_protected`:

> Goku's House · Kame House · Grand Elder's House · Kami's Lookout · Piccolo's House · Yamcha's House · Old Kai's pillar (`oldkai_pillar`) · the Hyperbolic Time Chamber (`timechamber`) · Babidi's Spaceship · Cell Games Arena · Frieza's Spaceship · Dr. Gero's Lab · Trunks' Time Machine · Vegeta's Saiyan Pod · Fortuneteller Baba's Palace

The Otherworld tournament grounds count as a protected structure too. Datapacks can add their own structures to the tag.

## Building in arena structures

While `allowBuildingInArenaStructures` is `false`, players in Survival/Adventure can't place or break blocks inside the structures of the tag `dragonminez:build_protected` (Fortuneteller Baba's Palace and the Cell Games Arena) or inside the Otherworld tournament grounds — they get *"This place is protected. You can't build here."*. Explosions don't destroy blocks there either, and mobs can't grief them. Creative and Spectator players are not affected.

## WorldGuard

For finer, region-based control DMZ also integrates with **WorldGuard** if it's installed. It registers two region flags:

| Flag | Type | Effect |
| :-- | :-- | :-- |
| `ki-griefing` | state (allow/deny, default allow) | Whether ki attacks can break blocks in that region. Checked after the gamerules above. |
| `dmz-gravity` | number | Base gravity inside that region (used when it's higher than the dimension's gravity) — see [[Gravity System|Gravity-System]]. |

---

Related: [[General Server|general-server]] · [[Structures & Masters|Structures]] · [[Commands|Commands]] · [[Permissions|Permissions]]
