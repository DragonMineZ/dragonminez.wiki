# Dragons & Wishes

DMZ has **two wish-granting dragons**. You summon one by gathering that world's **seven Dragon Balls**, then choosing from its list of wishes. After the wish, the balls scatter across the world again.

> Dragons, ball sets and wishes are fully **data-driven** — you can add custom dragons, balls and wishes. To edit them see [[Custom Wishes|Custom-Wishes]]. All wishes below are the **defaults**.

## How summoning works

1. **Collect all 7 Dragon Balls** of a set — they are scattered around the world spawn of the matching world (`dbSpawnRange`, default `1000` blocks; `dragonBallSets` copies of each ball, default `1` — see [[General Server|general-server]] `worldGen`).
2. Use a **Dragon Radar** to locate them (see [[Items|Items]]).
3. **Place all seven balls** within 5 blocks of each other. Once the whole set is together, the balls **light up** with a pulsing glow and chime — then **right-click one** to summon the dragon.
4. **Pick your wishes** in the wish screen: left-click a wish to pick it, right-click to remove your last pick of that wish. Only the player who summoned the dragon can make the wish.
5. The balls scatter again afterwards (controlled by the `generateDragonBalls` toggle).

While a dragon is out, the **sky of that world turns dark** — a starry night sky over the whole dimension. It's only visual: the world's time doesn't change, so it doesn't bring night mobs, and the sky fades back once the dragon leaves. After the wish the weather clears and the dragon fades away in a white flash.

If nobody makes a wish, the dragon leaves after **10 minutes** and the balls scatter again.

Server operators can check and repair the scattered balls with `/dmzdragonballs` (see [[Commands|Commands]]).

---

## Shenron — the Earth Dragon

| | |
| :-- | :-- |
| World | **Overworld (Earth)** |
| Balls needed | **7 Earth Dragon Balls** |
| Wishes granted | **1 per summon** |
| Find the balls with | **Dragon Radar** (Earth) — craft from a T1 Radar Chip + T1 Radar CPU |

**Wishes:**

- **16 Senzu Beans**
- **Power Boost** — **×100 Attributes**: half as Attribute Points and half as the Training Points those Attributes would cost you right now; hover it in the wish screen for the exact amounts (see [[Stats & Attributes|Stats-and-Attributes#attribute-points-and-attributes-rewards]])
- The **Power Pole** (Nyoibo)
- **16 Fruits of the Tree of Might**
- **4 Namek Radar CPUs** (T2 Radar CPU)
- A **Saiyan Space Ship**
- **Reset Passive** — clear your racial passive stacks (see [[Skills & Abilities|Abilities]])
- **Re-customize** your character's appearance
- **Change Difficulty**
- **Reset Story** progress
- **Bring us back to life!** — truly revives **up to 3 dead players** of your choice (see [[Dimension Otherworld|Dimension-Otherworld]])
- **Armor Materials** (32 Kikono Shards and 64 Iron Ingots)
- The **Strongest Armor** set (chestplate, leggings, boots)

## Porunga — the Namek Dragon

| | |
| :-- | :-- |
| World | **Planet Namek** |
| Balls needed | **7 Namek Dragon Balls** |
| Wishes granted | **3 per summon** |
| Find the balls with | **Namek Dragon Radar** — craft from a T2 Radar Chip + T2 Radar CPU |

**Wishes:**

- **32 Senzu Beans**
- **Power Boost** — **×75 Attributes**, split the same way
- The **Brave Sword**
- **Reset Passive**
- **Re-customize** your character's appearance
- **Reallocate Stats** — redistribute your attribute points
- **Change Difficulty**
- **Reset Story** progress
- **Bring someone back to life!** — truly revives **1 dead player** of your choice; can be picked more than once in the same summon
- **Armor Materials** (64 Kikono Shards and 128 Iron Ingots)
- The **Invincible Armor** set (helmet, chestplate, leggings, boots)
- The **Invincible Blue Armor** set
- **Potara Earrings (Yellow)** — a **Pair of Pothalas**; right-click it to split it into the left **and** right earring, so two players can perform a Potara Fusion (see [[Fusions|Fusions]])
- **Potara Earrings (Green)** — a **Pair of Green Pothalas**, split the same way

Because Porunga grants **three wishes** at once and its balls are on Namek, it's the bigger prize — but you'll need Namek-tier radars and a trip off-world. You can spend several of the three wishes on the same entry.

### Revive wishes

The revive wishes only work on players who are dead in the [[Otherworld|Dimension-Otherworld]]. When you open the wish screen it lists the dead players who are online; a revive wish can't be picked while nobody is dead. After confirming, you choose who to revive (up to 3 with Shenron, 1 per pick with Porunga). Revived players lose their halo and are fully alive again.

## Radars

| Radar | Works in | Finds |
| :-- | :-- | :-- |
| **Dragon Radar** | Overworld | Earth Dragon Balls |
| **Namek Dragon Radar** | Planet Namek | Namek Dragon Balls |
| **Bi-Dimensional Radar** | Both | Both sets (a quest reward — fused from an Earth + Namek radar, not craftable) |

See [[Items|Items]] for the radars and [[Dimension-Namek|Planet Namek]] for the Namek trip.

---

Related: [[Custom Wishes|Custom-Wishes]] · [[Fusions|Fusions]] · [[Items|Items]] · [[Dimension-Namek|Dimension-Namek]] · [[Dimension Otherworld|Dimension-Otherworld]] · [[Skills & Abilities|Abilities]] · [[General Server|general-server]]
