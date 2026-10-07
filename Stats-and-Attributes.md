# Stats & Attributes

Your character is defined by **6 core attributes** you raise by training. Those attributes feed your **derived resources** (Health, Ki, Stamina, Poise), your **damage**, your **defense**, your **speed** and your overall **Battle Power**. This page explains what each one does, plus regeneration, critical hits, power release and alignment.

> The exact numbers depend on your **race** and **class** scalings — see [[Player Classes|Player-Classes]] and [[Races|Races]]. Values below describe *what a stat drives*, not fixed amounts. The `combat.json` / `general-server.json` keys mentioned here are server-tunable — see [[Combat|Combat]] and [[General Server|general-server]].

## The 6 core attributes

| Stat | Key | What it governs |
| :-- | :-- | :-- |
| **Strength** | STR | **Melee (physical) damage**; a quarter of it is also added to strike damage. |
| **Strike Power** | SKP | **Strike damage** — ki-enhanced melee/technique hits. |
| **Resistance** | RES | **Defense** (damage mitigation), **max Stamina**, **Stamina regen**, **max Poise** and your **Speed**. |
| **Vitality** | VIT | **Max Health** (on a growing curve), and your **Health & Stamina regen** rate. |
| **Ki Power** | PWR | **Ki blast / energy-wave damage.** |
| **Energy** | ENE | **Max Ki (energy pool)** and your **Ki regen** rate. |

Your three offensive stats stack: total offense = melee (STR) + strike (SKP) + ki (PWR). RES, VIT and ENE build your survivability and resource pools.

Each stat is raised by spending **Training Points** in the stats menu (see [[Training Points & Mastery|Training-Points-and-Mastery]], [[Weights|Weights]] for faster training, and [[Commands|Commands]] — `/dmzstats`, `/dmzpoints`). Stats can also grow on their own from how you fight — see [[Dynamic Growth|Dynamic-Growth]]; points gained that way don't make buying stats with TP more expensive. A server-side cap (`maxValue` in the `gameplay` section of `general-server.json`) limits how far stats can go.

### Attribute Points and Attributes rewards

**Attribute Points (AP)** are free stat points waiting to be placed: the stats menu spends them first, before any TP. You get them from the **Reallocate Stats** wish and `/dmzstats relocate`, and from **Attributes** rewards.

Saga quests, side quests and the dragons' **Power Boost** wish reward **Attributes** ("x40 Attributes") instead of a fixed amount of TP, so they keep their value however expensive your stats get:

- **Half** of them (`attributeRewardPointRatio`, default `0.5`, rounded down) arrive as **Attribute Points**.
- The other half arrive as the **Training Points those stat points would cost you right now** (worked out after the AP above, so you get the TP for the *next* points). This TP is not multiplied again by your TP boosts and is not shared with your party. If the server turned off buying stats with TP ([[Dynamic Growth|Dynamic-Growth]]), this half gives nothing.

Hovering an Attributes reward in the Quest Tree, the NPC quest sheet or the wish screen shows the split and roughly how much TP it is worth at your current cost. Your difficulty's quest-reward multiplier (Hard ×1.25) and the story-reset penalty apply to the number of Attributes. See [[Sagas|Sagas]] and [[General Server|general-server]].

## Derived resources

- **Health (HP)** — the vanilla 20 HP plus a bonus from **VIT** (× your class VIT scaling and form multipliers). VIT is **not linear** — see [Vitality curve](#vitality-curve) below.
- **Ki / Energy (EP)** — a pool of `20 + ENE × ENE scaling`; used to cast ki skills and to power transformations.
- **Stamina (SP)** — a pool of `20 + RES × STM scaling`; spent on sprinting, blocking, combat flight and melee actions (see [[Combat|Combat]]).
- **Poise** — `25` plus a value derived from your defense; poise resists being staggered/stunned in combat.

### Vitality curve

The health each point of VIT gives **grows as you invest more VIT**. Your class `VIT_scaling` is the starting rate per point; it ramps up quadratically until VIT reaches the **knee** (`vitCurveKnee`, default **16,000 VIT**), where it reaches the class maximum `VIT_scaling_max` (by default **4×** the starting rate), and it stays at that maximum for every point after the knee.

> Example (Warrior, VIT scaling 1.8): at 16,000 VIT a flat 1.8 per point would give 28,800 bonus HP; the curve gives **57,600**, and every VIT point past 16,000 is worth 7.2 HP.

`VIT_scaling_max` is set per class in each race's `stats.json` (see [[Custom Races|Custom-Races]]). A race file that doesn't have the key yet keeps the flat (linear) scaling until it is regenerated.

## Regeneration

**Regeneration** (per second) is driven by your class's base "per 5 seconds" values plus your attributes:

- **HP regen** = `baseHp5 + VIT × hp5Scaling`, ÷5.
- **Ki regen** = `baseEp5 + ENE × ep5Scaling`, ÷5 — ×1.5 while actively **charging ki**, plus **+25% per level** of the **Ki Boost** skill while charging.
- **Stamina regen** = `baseSp5 + VIT × sp5StmScaling + RES × sp5ResScaling`, ÷5 — reduced while an action is draining stamina. Both VIT and RES count with your form and effect multipliers.

Regen is further modified by armor recovery enchantments, the **Meditation** skill (+5% Ki and Stamina regen per level), potion effects, racial and class passives (e.g. the Warrior, Berserker and Tank passives), and active transformation drain.

## How Defense works

**Defense** is your damage-mitigation value — DMZ replaces vanilla armor math with its own server-side calculation. Your defense is built from:

- your **Resistance (RES)** × your class **DEF scaling** (plus any flat/percent DEF bonuses from forms, effects, etc.);
- your worn **armor**, weighted as `armor × 0.5 + toughness × 0.7`;
- any secondary DEF attributes/effects.

That total is then **multiplied by your current Power Release %** — so a character who isn't charged up defends far more weakly than one at full release — and by your form's DEF multiplier. Keeping your ki charged is part of tanking.

DMZ uses that defense in two ways:

- **Flat defense** follows the same kind of **curve** as Vitality: the DEF scaling of each RES point ramps up quadratically until RES reaches `defCurveKnee` (default **20,000 RES**), where it reaches `DEF_scaling_max` (by default **4×** the class `DEF_scaling`). Flat defense drives the flat absorption, the "negate the hit" check and the adaptive mitigation below.
- **Percent defense** stays **linear** (class `DEF_scaling` only) and drives the percentage reduction and blocking.

When you take a hit, defense is applied in stages:

1. **Penetration & guard state.** The attacker's **defense penetration** is subtracted from your defense first — from the Defense Penetration skill and weapon enchantment (2.5% per level each), a ki technique's armor penetration, or the Warrior passive; capped at **50%** in total. If your **guard was broken**, your defense for that hit is cut by `defenseDecayOnGuardBreak` (default **66%**).
2. **Negation.** If your flat defense is at least `cancelDamageMitigationThreshold` (default **2.5×**) the incoming damage, the hit is **negated entirely (0)**.
3. **Flat mitigation.** Your flat defense is absorbed straight off the hit — up to `flatMitigationMaxAbsorbFraction` (default **82%** of the incoming damage).
4. **Percent reduction (diminishing returns).** The remainder is reduced by the curve `defense / (k + defense)`: more defense always helps, but with diminishing returns, hard-capped at `baseDamageReductionCap` (default **88%**). `k` scales off the expected max defense via `defenseReductionScale`.
5. **Enchantment protection.** Protection enchantments add their own reduction on top, with the combined total capped at `enchantmentDamageReductionCap` (default **93%**).
6. **Adaptive mitigation.** Hits that are small compared to your flat defense are reduced further: a hit equal to your flat defense loses another **35%** (`adaptativeMitigationParityValue`), shrinking to nothing once the hit is **14×** your flat defense (`adaptativeMitigationZeroRatio`), and never more than **65%** (`adaptativeDefenseMitigationCap`).
7. **Blocking & Ki Protection.** While actively **blocking**, an extra block multiplier applies (between `blockDamageReductionMin` and `blockDamageReductionCap`, scaled by your defense). The **Ki Protection** skill can additionally spend energy to shave off more of the hit (2.5% per level by default).

All of these values are configurable in `combat.json` — see [[Combat|Combat]].

> **Takeaways:** raise **RES** (and wear armor) to tank harder — your flat defense grows faster and faster up to ~20,000 RES; keep your **Power Release** high in a fight since defense scales with it; and note the caps — percent reduction stops at **88%** base / **93%** with enchantments.

## Speed

With the speed system enabled (`enableSpeedSystem`, on by default), **Resistance** also makes you faster:

`Speed = 1 + (RES ÷ speedReferenceStat) × form speed multiplier × Power Release`

- `speedReferenceStat` defaults to **10,000** — every 10,000 RES at full release adds +1.0 Speed.
- While **transformed**, the RES part is also multiplied by `transformedSpeedCap` (default **×2**), on top of the form's own speed multiplier (e.g. Kaioken).
- Your **movement speed** bonus follows your Speed, capped at `speedMovementCap` (default **×3**).
- At Speed **2.0** or more (`speedStepAssistThreshold`) you also get a **+0.5 block step-up** (`speedStepAssistBonus`), so you don't get stuck on single blocks while running.
- Speed is also what decides your chance to **dodge** attacks automatically — see [[Combat|Combat]].

## Critical hits

Melee hits can **crit**. Every player has a base **5% crit chance** and **×1.5 crit damage** (the `dragonminez:crit_chance` and `dragonminez:crit_damage` attributes). The **Critical Chance** and **Critical Damage** enchantments on your main-hand weapon add **+5%** each per level (see [[Enchantments|Enchantments]]), weapons can carry their own crit values (see [[Weapon Attributes|Weapon-Attributes]]), and the **Berserker** class passive adds crit chance at low health (see [[Player Classes|Player-Classes]]).

## Battle Power

**Battle Power (BP)** is your overall "power level". It adds up your four combat stats (**STR + SKP + RES + PWR**, each with its class scaling, form multipliers and bonuses) plus your **VIT and ENE at half weight**, runs that through a growth curve, then multiplies it by your current **Power Release**:

`BP = 1,200 × (raw power ÷ 100)^1.2 × Power Release`

BP is a decimal value, so it keeps growing smoothly even at very high stats. Upgraded **Androids** always report the maximum possible Battle Power.

## Power Release (Ki charge)

**Power Release** is the percentage of your power you're currently channeling. Charging ki raises it; it acts as a **multiplier** on your melee, strike and ki damage, your defense, your speed and your Battle Power. Releasing more power costs energy upkeep.

- Your **maximum** release starts at **50%**, and each level of the **Potential Unlock** skill adds **+5%**.
- **Saiyans** can push that limit further with their **Limitless Power** racial skill (see [[Races|Races]]).
- The instant-release key jumps straight to your maximum, costing **1% of your max Ki for every 5%** of release gained.

## Alignment

**Alignment** is a **0–100** value (**default 100**) representing how good or evil your character is. It falls into three bands:

| Band | Range |
| :-- | :-- |
| **Good** | 61–100 |
| **Neutral** | 41–60 |
| **Evil** | 0–40 |

**What it affects — NPC disposition.** Your alignment decides which masters and NPCs will deal with you:

- **Good-aligned masters** (Goku, Gohan, King Kai, Old Kai, Roshi, Krillin) only teach you if your alignment is **≥ 61**.
- **Evil-aligned masters** (Cell, Frieza) only deal with you if your alignment is **≤ 40**.
- NPCs can also turn **hostile** or refuse interaction based on configurable alignment thresholds (see [[NPC Placement & Alignment|NPC-Placement-and-Alignment]]).

Alignment is managed with **`/dmzalignment set|add|remove`** (see [[Commands|Commands]] and [[Permissions|Permissions]]). See [[Masters|Masters]] for who teaches what.

---

Related: [[Player Classes|Player-Classes]] · [[Races|Races]] · [[Training Points & Mastery|Training-Points-and-Mastery]] · [[Weights|Weights]] · [[Transformations & Mastery|Transformations-and-Mastery]] · [[Combat|Combat]] · [[Dynamic Growth|Dynamic-Growth]] · [[Masters|Masters]]
