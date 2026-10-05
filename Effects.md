# Effects

DMZ adds a number of **status effects** (`MobEffect`s). Some are gameplay effects you'll actually notice — combat control, buffs, food and plant boosts, the Majin mark and the Mutant — while the rest are **internal state/cooldown markers** the mod uses to track transformations, charging, dashes, etc.

Admins can give or remove DMZ's three long-term effects — **Might Fruit**, **Majin** and **Mutant** — with `/dmzeffect give <mightfruit|majin|mutant> <seconds|-1> [targets]`, `/dmzeffect remove <effect> [targets]` and `/dmzeffect clear [targets]` (`-1` = permanent; see [[Commands|Commands]]). The other effects can be handled with vanilla `/effect` using their `dragonminez:<id>`.

## Combat control

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Stunned** | `stun` | You can't move or act. Applied when your **guard is broken** (3 s by default), to the loser of a beam clash, and by some techniques (e.g. Bio-Android Vital Drain). |
| **Staggered** | `stagger` | −25% movement and attack speed. Applied for 3 s to an attacker whose hit you **parry**. |
| **Ki Slow** | `ki_slow` | −90% movement speed for a moment (1.5 s) after being hit by a ki attack (not by small ki blasts). |
| **Candy** | `candy` | Majin Buu's candy beam — the target is turned into candy and left helpless. |

## Buffs

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Might Fruit** | `mightfruit` | The buff granted by eating a **Might Tree Fruit** (see [[Items|Items]]). |
| **TP Multiplier** | `tp_gain` | Boosts your **Training Point** gain (+25% per level; see [[Training Points & Mastery|Training-Points-and-Mastery]]). |
| **Mastery Multiplier** | `mastery_gain` | Boosts your **form mastery** gain (+25% per level). Also given by the **Medi-Bug (Worm)**. |
| **Ki Regeneration** | `ki_regen` | Boosts **Ki / Energy** regeneration (+25% per level). |
| **Stamina Regeneration** | `stamina_regen` | Boosts **Stamina** regeneration (+25% per level). |
| **Medi-Bug Shell** | `medi_shell` | From eating a **Medi-Bug (Rhino)**: you take **30% less damage** for 45 s. |
| **Kami's Blessing** | `kami_bless` | Given by **Dende** to good-aligned players: **×1.2 TP gain** for 5 minutes (30-minute cooldown, configurable in [[General Server|General-Server]]). It also lets you sense **Glind** players (see [[Racial Skills|Racial-Skills]]). |
| **Hero of the World** | `world_hero` | Given to every participant who survives a won **raid**: **+25% TP gain** for 10 minutes (see [[Raids|Raids]]). |
| **Adrenaline** | `adrenaline` | Shown while a Human's **Adrenaline** is active (see [[Racial Skills|Racial-Skills]]). |

## Plant buffs

Eating the special farming plants gives a short boost (see [[Items|Items]]):

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Oozaru Root** | `oozaru_root` | **+15 STR** for 15 s. |
| **Katchin Sprout** | `katchin_sprout` | **+15 RES** for 15 s. |
| **Meteor Flower** | `meteor_flower` | **+15 SKP** for 15 s. |
| **Aura Lily** | `aura_lily` | **+15 PWR** for 15 s. |
| **Hermit's Fern** | `hermit_fern` | **+15 VIT** for 15 s. |
| **Ki Regeneration** (Kaioshin Fruit) | `kaioshin_fruit` | Restores **10% of your max Ki every second** for 5 s. |

## Raids

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Emperor's Wrath** | `raid_wrath` | The omen you get after killing a raid trigger: when it runs out, a **raid** starts around you. Removing it (e.g. with milk) cancels the omen. See [[Raids|Raids]]. |

## The Majin Mark

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Majin Mark** | `majin` | Babidi's mark — a **permanent power boost** (×1.3 by default) that also puts the Majin "M" on your character. |

The Majin mark is obtained from **Master Babidi** (in Babidi's Ship — see [[Structures & Masters|Structures]]). You must be **evil-aligned** to be marked: if your [[Stats & Attributes|alignment]] is 39 or higher, Babidi refuses; below that, he brands you. Once marked it stays with you permanently.

## The Mutant

| Effect | Id | What it does |
| :-- | :-- | :-- |
| **Mutant** | `mutant` | Marks you as one of the server's rare **Mutants**, who carry a **rage meter** that powers up their race's Legendary transformation line. |

**Benefits (defaults):**

- **+25% Training Point gain** and **+50% form-mastery gain** (see [[Training Points & Mastery|Training-Points-and-Mastery]]).
- **Rage meter** — it fills while you fight worthy opponents (taking or dealing big hits; mixing melee, strikes and ki fills it faster) and drains when you're out of combat. With a **full** meter a Mutant can enter the **next Legendary form** even without the `legendaryforms` skill level for it, with **66%** of its normal form bonus; being in a Legendary form with a full meter turns the rage on, and while it lasts (10 s) the bonus of your **owned** Legendary forms is **33% stronger**. When the meter empties, borrowed forms are reverted. Death resets the meter. See [[Transformations & Mastery|Transformations-and-Mastery]].

**How you get it — the Mutant lottery:**

- The server runs a **lottery every 30 minutes** by default. Each roll it picks a player with a **20% chance**, up to **1 Mutant on the server at a time** (`maxHolders`). So it's a rare, random event — one lucky online player becomes the Mutant.
- Admins can grant/revoke it directly with `/dmzeffect give mutant -1 <player>` / `/dmzeffect remove mutant <player>` (see [[Commands|Commands]]).
- **Lost on death** by default — dying frees the slot so the lottery can pick a new holder. (Tunable with `keepMutantOnDeath`.)

All of the above (including the `rage` sub-section) is configurable in the `mutant` section of [[General Server|General-Server]].

## Internal / state markers

These are used by the mod to track state and cooldowns; you normally won't interact with them directly:

`transform`, `transformed`, `stack_transform`, `stack_transformed`, `kicharge`, `fly`, `fused`, `fusion_cd`, `saiyan_passive` (Zenkai cooldown), `bioandroid_passive` (Vital Drain cooldown), `bioandroid_explode_cd` (Self-Destruct cooldown), `dash_cd`, `doubledash_cd`, `teleport_cd`, `ki_blast_cd`, `poise_cd`.

---

Related: [[Commands|Commands]] · [[Skills & Abilities|Abilities]] · [[Racial Skills|Racial-Skills]] · [[Structures & Masters|Structures]] · [[Transformations & Mastery|Transformations-and-Mastery]] · [[Items|Items]]
