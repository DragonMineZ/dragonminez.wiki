# Training Points & Mastery

The two things you grind in DMZ: **Training Points (TP)** — the currency for stats, skills, techniques and transformations — and **Mastery** — how well you control each transformation. This page lists **every way** to earn both.

---

## Training Points (TP)

TP is stored on your character and spent on your [[stats|Stats-and-Attributes]], [[Skills & Abilities|Abilities]], [[Techniques|Techniques]] and [[Transformations & Mastery|Transformations-and-Mastery]]. Every source below is run through your **TP boosts** (see [Boosts](#tp-boosts)) before being added.

### Ways to earn TP

Default amounts are from the `gameplay` section of [[General Server|general-server]].

| Source | How |
| :-- | :-- |
| **Training minigames** | Five minigames taught by [[Masters|Masters]] — see [Training minigames](#training-minigames) below. |
| **Defeating enemies** | Killing a mob or player grants `tpPerHit` + **25%** of the target's **max health** (`tpHealthRatio`). A regular Shadow Dummy gives half. |
| **Hitting enemies** | Every hit of 1+ damage you land grants `tpPerHit` (**2** TP). The punch machine works the same way. |
| **Your own Shadow Dummy** | Kills and hits on a Shadow Dummy you summoned from the Minigames tab give **+25% to +75%** extra TP, matching the stat share you gave it. |
| **Passive training** | **1** TP every 5 seconds just for playing (`passiveTpGain`). |
| **Traveling** | **1** TP per 20 blocks moved (`tpPer20BlocksTraveled`). |
| **Mining** | **1** TP per block broken (`tpPerBlockMined`), plus 25% of that per point of XP the block drops. |
| **Crafting** | **1** TP per item crafted (`tpPerItemCrafted`), multiplied by the item's rarity or tool/armor tier. |
| **Story & side quests** | Quests reward **Attributes**: half as Attribute Points, half as the TP those stat points cost you right now (see [[Stats & Attributes|Stats-and-Attributes]]). Quest lists: [[Sagas|Sagas]] and [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]]. |
| **World bosses, raids & tournaments** | Big lump sums for taking part — see [[Raids|Raids]]. |
| **Wishes** | Shenron's **Power Boost** grants **x100 Attributes**, Porunga's **x75** (same split as quest Attributes) — see [[Dragons & Wishes|Dragons-and-Wishes]]. |
| **Party sharing** | Party members receive **50%** of the TP you earn (`partyTpShareRatio`, see [[Commands|Commands]] — `/dmzparty`). Sharing needs you to know **Instant Transmission**: members must be in the same dimension and within its range (200 blocks per skill level). |
| **Fusion** | While fused, the partner receives half of the TP the leader earns — see [[Fusions|Fusions]]. |

Combat TP (kills and hits) is also scaled by the [[Dynamic Growth|Dynamic-Growth]] `naturalCombatTpMultiplier` when Dynamic Growth is enabled.

### TP boosts

The amount from every source is scaled by your active boosts, once. Boosts **add up** (each adds its bonus on top of ×1.0). The TP half of an **Attributes** reward is already worked out from your stat cost, so it is not boosted again:

| Boost | Default |
| :-- | :-- |
| **Class** | Tank and Cleric ×1.25 (see [[Player Classes|Player-Classes]]). |
| **Racial skill** | Frost Demon **Prodigious Strength** ×1.25 (see [[Races|Races]]). |
| **Hyperbolic Time Chamber** | ×1.75 while inside it (`HTCTpMultiplier`) — see [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]]. |
| **Otherworld (dead)** | ×2.0 while you are dead in the Otherworld (`otherworldDeadTpMultiplier`) — see [[Otherworld|Dimension-Otherworld]]. |
| **Gravity** | Training under extra gravity — see [[Gravity System|Gravity-System]] and [[Gravity Device|Gravity-Device]]. |
| **Weights** | Training with the right weight load — see [[Weights|Weights]]. |
| **Global** | `tpGainMultiplier` (×1.0). |
| **Effects** | **TP Multiplier** effect (+25% per level), **Hero of the World** (+25% for 10 minutes after winning a raid) and **Kami's Blessing** (×1.2 for 5 minutes, given by Dende to Good-aligned players, 30-minute cooldown) — see [[Effects|Effects]]. |
| **Mutant** | ×1.25 while you hold the Mutant effect. |
| **Quest difficulty** | Quest TP rewards and other lump sums (raids, tournaments, TP wishes) only: ×1.25 on Easy and on Hard. |
| **Progression** | Up to **+75%** as your stats get more expensive (`increaseTPGainRelativeToTPCost`), reaching the full bonus at the stat cost of level **10,000** (`progressionReferenceLevel`), so late-game TP keeps pace with stat costs. Not applied to training minigames, which already scale with your stat cost. |

Which boosts apply to which source is configurable per source in `tpGainBoosts` (sources `story`, `passive`, `travel`, `mined`, `crafted`, `kill`, `hit`, `training`; boosts `class`, `racialskill`, `htc`, `otherworld`, `gravity`, `weights`, `global`, `potion`, `mutant`, `difficulty`).

### Training minigames

Five [[Masters|Masters]] each teach one minigame:

| Minigame | Master |
| :-- | :-- |
| **Rhythm** | Mr. Popo |
| **Ki Control** | Krillin |
| **Shadow Boxing** | Gohan |
| **Precision** | Trunks |
| **Gravity** | Vegeta |

- **Learning a game:** play it from its master **3 times**, reaching **level 5** each time. Once learned, you can also play it any time from the **Minigames** tab of your menu.
- **Rewards** depend on how long you train, the level you reach and your grade, and scale with your current **TP cost per stat point** — so they stay worthwhile as you grow. There is no per-game TP cap by default (`tpsLimitPerGame`).
- **Mentor bonus:** a game you already know, started from its master's menu, pays **+25%** (`mentorBonus`).
- Rhythm can also be played with music discs; finishing a disc's song with at least **75%** accuracy "learns" it so you can replay it without the disc.
- **Old Kai's Ultimate Challenge** chains every minigame into one run; clearing it with the right requirements unlocks the **Ultimate** form (see [[Transformations & Mastery|Transformations-and-Mastery]]).

All minigame tuning lives in `config/dragonminez/training.json`.

### Best way to train (fastest TP)

No single source is "the" answer — the fastest grind **stacks** a high-yield activity with every multiplier at once. In rough order of value:

1. **Training minigames.** The biggest deliberate TP source. Learn all five from their masters and rotate through them; start known games from the master's menu for the +25% mentor bonus.
2. **Fight things that take a while to kill.** Kill TP scales with the target's **max health**, and you also gain TP **per hit**, so a long fight with a tough enemy (or your own **Shadow Dummy**) beats farming weak mobs. This trains TP *and* [mastery](#mastery) at the same time — see [Best way to farm mastery](#best-way-to-farm-mastery).
3. **Passive/travel training — but multiplied.** The trickle you get for playing, moving and mining is small at base, so only lean on it **inside a multiplier**:
   - **[[Gravity Device|Gravity-Device]] / [[Gravity System|Gravity-System]]** — higher gravity = more TP.
   - **[[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]]** — ×1.75 TP inside.
   - **[[Weights|Weights]]** — training while wearing weights improves gains.
4. **Keep your boosts running the whole time.** Everything above is multiplied by your **class**, your **racial skill** (Frost Demon ×1.25), a **TP Multiplier** effect and **Kami's Blessing** — so get blessed by Dende and pop a TP buff before a minigame or a gravity session, not after.
5. **Quests, raids and wishes for lump sums.** Story/side [[quests|Custom-Quests-Sagas-and-Sidequests]] and the **Power Boost** wish hand out Attributes (stat points plus TP that grows with your stat cost), and [[Raids|Raids]] and world bosses hand out big one-off TP — cheap progress that doesn't depend on the grind.

> Fastest realistic loop: wear **weights**, train inside the **Gravity Device** or **Time Chamber** with a **TP Multiplier** buff active, and break it up by running the **master minigames** and sparring a **Shadow Dummy** — which banks mastery alongside the TP.

---

## Mastery

**Mastery** is earned **per transformation**, only while that form is active. You raise a form's mastery by:

| Source | Default gain |
| :-- | :-- |
| **Dealing hits while transformed** | +0.025% per hit, up to **×4** for heavy hits. |
| **Taking hits while transformed** | +0.025% per hit, up to **×4** for heavy hits. |
| **Just staying transformed** | +0.004% every 5 seconds (passive). |
| **Mastery Capsule** | +5% to your active form (see [[Items|Items]]). |
| **Quest rewards** | Custom quests can grant a form at a set mastery (see [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]]). |

Hit mastery only counts at **50% Power Release or more**, and grows with the size of the hit: a hit up to 20% of the target's max health gives the base amount, rising to **×4** for a hit of 80% or more. Hits against some training targets (e.g. silverfish) give no mastery (`masteryBlacklistEntities` in `combat.json`). Training under extra gravity adds **+0.25%** hit mastery per point of bonus gravity.

So the fastest way to master a form is to **fight in it** — trade heavy blows while transformed rather than sitting idle.

### Best way to farm mastery

Passive gain (+0.004% every 5s) is tiny — you'd wait hours just standing around. Combat is **~6× per hit** (and up to 4× more for heavy hits), and both *dealing* and *taking* hits count, so the goal is to be in a transformation and exchanging as many hits as possible:

1. **Transform first, then fight — at high release.** Mastery only ticks up while that specific form is active, and hit mastery needs **50%+ Power Release**.
2. **Pick a punching bag that hits back.** Because taking hits also grants mastery, the ideal target is something that survives a while and keeps swinging at you — a tanky mob you don't one-shot, a Shadow Dummy, or a sparring partner. Trading blows fills the bar from both directions at once.
3. **Hit hard, but don't one-shot.** Big hits (relative to the target's health) are worth up to 4× more, but if you delete enemies in one hit you get one hit's worth of mastery and then have to find another. A fight that lasts many heavy exchanges is best.
4. **Stack the multipliers below** — a **Mastery Multiplier** effect, Frost Demon **Evolutionary Mastery**, or the Mutant bonus.
5. **Exploit shared mastery.** Some forms share part of their mastery with related forms — e.g. every Kaioken tier passes **25%** of its gains to the next tier.
6. **Top it up with Mastery Capsules** — +5% each, no fight needed.

> In short: put on the form, release your power, find something that trades heavy hits with you for a long time, and keep a mastery buff running.

### Mastery multipliers

- **Mastery Multiplier** (`mastery_gain`) effect — +25% per level (see [[Effects|Effects]]).
- **Frost Demon — Evolutionary Mastery** — +25% (see [[Races|Races]]).
- **Mutant** — ×1.5 while you hold the Mutant effect (`mutant.masteryGainMultiplier` in [[General Server|general-server]]).
- **Gravity** — +0.25% per point of bonus gravity (hit mastery only).
- **Shared mastery** — forms can be configured to share a part of their gains with related forms (`shareMasteryWith` / `shareMasteryMultiplier`, see [[Custom Forms|Custom-Forms]]).

### Checking and resetting

Use **`/dmzmastery`** to check or set mastery (see [[Commands|Commands]]). Mastery is tied to your forms; racial bonuses (Zenkai, Assimilation, Absorption) are separate and can be reset with `/dmzracial reset` — see [[Races|Races]].

---

What mastery **unlocks** for each form (25% → next form, 40% → instant transform, 50% → transform straight into it, 100% → max bonus) is covered in **[[Transformations & Mastery|Transformations-and-Mastery]]**.

---

Related: [[Transformations & Mastery|Transformations-and-Mastery]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Weights|Weights]] · [[Gravity System|Gravity-System]] · [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]] · [[Masters|Masters]] · [[Commands|Commands]]
