# Player Classes

When you create a character you pick a **class** (on the last tab of the [[Character Customization|Character-Customization]] screen, which shows each class's starting stats, scalings and passive). A class does three things:

1. **Starting attributes** — how your first stat points are distributed.
2. **Stat scalings** — how efficiently each attribute contributes as you train (this is what defines the class's playstyle).
3. **A class passive** — a unique combat/utility effect.

DMZ ships **8 classes**, available to every race: Warrior, Martial Artist, Spiritualist, Berserker, Paladin, Tank, Cleric and Unversed.

> **These are the default values.** Everything below (starting stats, scalings, regen, TP multipliers and the passive tuning values) lives per race in the race stats config (`config/dragonminez/races/<race>/stats.json`) and can be changed by server owners/addons. Class ids used in config: `warrior`, `martialartist`, `spiritualist`, `berserker`, `paladin`, `tank`, `cleric`, `unversed`.

**Changing class later:** the **Re-Customize Character** wish (Shenron or Porunga, see [[Dragons & Wishes|Dragons-and-Wishes]]) reopens the customization screen and lets you pick another class without resetting your stats or skills; admins can use `/dmzclass <class> [targets]` (see [[Commands|Commands]]).

**Stat keys:** STR = Strength · SKP = Strike Power · RES = Resistance · VIT = Vitality · PWR = Ki Power · ENE = Energy · (scalings also include DEF = Defense and STM = Stamina). Regen values are amounts **per 5 seconds**: e.g. HP regen = `baseHp5 + VIT × hp5Scaling`, and stamina regen grows with both VIT and RES (see [[Stats & Attributes|Stats-and-Attributes]]).

---

## Warrior (`warrior`)

The melee bruiser — balanced physical stats and the best sustained stamina in the game.

**Passive — Fury.** Landing **3 consecutive unblocked melee hits** grants **1 Fury stack** (max **5**). Each stack gives **+10% stamina regen**, and at **max stacks** you gain **+10% defense penetration**. A blocked hit resets the combo; the combo resets after 3s without hits (60 ticks) and stacks fade after 5s without dealing damage (100 ticks).

- Starting stats: STR 10 · RES 5 · VIT 5
- Regen: HP 1.75 (+0.06/VIT) · EP 4.0 (+0.08/ENE) · SP 12.0 (+0.045/VIT, +0.06/RES)

## Martial Artist (`martialartist`)

The technical striker — hits harder the more hurt the enemy is.

**Passive — Executioner Strikes.** **Strike** attacks deal up to **+25%** damage based on the **target's** missing health: no bonus above **75%** target HP, rising to the full bonus at **25%** target HP or below (`maxBonus 0.25`, `hpHigh 0.75`, `hpLow 0.25`). Great for finishing weakened foes.

- Starting stats: SKP 10 · VIT 10
- Regen: HP 1.5 (+0.0525/VIT) · EP 4.0 (+0.08/ENE) · SP 9.0 (+0.03375/VIT, +0.045/RES)

## Spiritualist (`spiritualist`)

The ki caster — enormous energy scaling, weak body.

**Passive — Ki Mastery.** Damaging ki attacks get **−20%** cooldown (`cdPrimary`). Damaging ki attacks that also apply a **debuff** get **−15%** cooldown instead (`cdSecondary`), but their debuff lasts **+25%** longer (`durationBonus`).

- Starting stats: PWR 10 · ENE 10
- Regen: HP 0.5 (+0.015/VIT) · EP 8.0 (+0.20/ENE) · SP 5.0 (+0.01875/VIT, +0.025/RES)

## Berserker (`berserker`)

The glass cannon — the closer to death, the stronger.

**Passive — Bloodlust.** Scales with **your** missing HP:
- Below **66%** HP → **+25% HP regen** and **+10% crit chance**.
- Below **33%** HP → **+75% HP regen** and **+25% crit chance**.

- Starting stats: STR 10 · VIT 10
- Regen: HP 1.0 (+0.0375/VIT) · EP 2.0 (+0.04/ENE) · SP 14.0 (+0.04875/VIT, +0.065/RES)

## Paladin (`paladin`)

The protector — high defense scaling, built to guard its party.

**Passive — Guardian.** While in a [[party|Commands]] (`/dmzparty`), **15%** of the damage your party members take is redirected to you (`redirectPct`), and you heal for **15%** of the damage your party members deal (`lifestealPct`). Only members in the same dimension and within 50 blocks count, and hits smaller than 1% of the target's max health are ignored. The redirected share is reduced by **your own defense**, never takes you below 1 HP (whatever you can't take stays on your ally) and doesn't flash your screen; your own hits never heal you or get redirected to you.

- Starting stats: SKP 5 · RES 10 · VIT 5
- Regen: HP 2.0 (+0.0675/VIT) · EP 4.0 (+0.08/ENE) · SP 8.0 (+0.03/VIT, +0.04/RES)

## Tank (`tank`)

The wall — best defense/vitality scaling, sustains through stamina.

**Passive — Fortress.** **50%** of your stamina regen is granted as bonus **HP regen** (`stmToHpRegenRatio`, not a conversion), and healing you receive from passives or ally skills (not from eating) is **+25%** more effective (`healingBonus`). Below **30%** HP, both bonuses are **doubled** (`lowHpMultiplier 2.0`).

- Starting stats: RES 10 · VIT 10
- Regen: HP 2.25 (+0.075/VIT) · EP 5.0 (+0.10/ENE) · SP 9.0 (+0.03375/VIT, +0.045/RES)
- **TP gain ×1.25** (trains faster than average).

## Cleric (`cleric`)

The support caster — huge energy pool and healing uptime.

**Passive — Blessing.** **Healing** ki attacks get **−20%** cooldown (`cdPrimary`). Healing ki attacks that also grant an ally **buff** get **−15%** cooldown instead (`cdSecondary`), but their buff lasts **+25%** longer (`durationBonus`).

- Starting stats: RES 5 · ENE 15
- Regen: HP 0.5 (+0.015/VIT) · EP 12.0 (+0.24/ENE) · SP 16.0 (+0.045/VIT, +0.06/RES)
- **TP gain ×1.25** and **TP cost ×0.9** (cheapest, fastest to train).

## Unversed (`unversed`)

The all-rounder — no weak stat, no standout stat, rewarded for mixing ki attacks and melee.

**Passive — Resonance.** Alternating between ki and melee empowers the other style:
- **Firing a ki attack** empowers your next **3 melee hits** (or your next **Strike**) to deal **+15%** damage (`physicalBonus`, `physicalCharges`).
- **Landing 3 melee hits** (within 5 s of each other, `meleeHitsToPrime`, `comboResetTicks`) or **a Strike** empowers your next damaging **ki attack** to deal **+15%** damage (`kiBonus`). Healing ki attacks neither use nor waste it.
- Each charge lasts **8 seconds** (`chargeDurationTicks` 160) and can't be renewed while it is still active.

- Starting stats: STR 4 · SKP 3 · RES 3 · VIT 4 · PWR 3 · ENE 3
- Regen: HP 1.4 (+0.048/VIT) · EP 5.0 (+0.10/ENE) · SP 10.0 (+0.0375/VIT, +0.05/RES)

---

## Default stat scalings (comparison)

Higher = that attribute contributes more for this class. Bold marks each class's standout stat(s).

| Class | STR | SKP | DEF | STM | VIT | PWR | ENE |
| :-- | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Warrior | 1.4 | 1.0 | 0.24 | **1.6** | 1.8 | 0.5 | 1.5 |
| Martial Artist | 0.8 | **1.8** | 0.18 | 1.3 | **2.2** | 0.6 | 1.6 |
| Spiritualist | 0.3 | 0.5 | 0.156 | 0.7 | 1.4 | 1.9 | **3.7** |
| Berserker | **1.7** | 0.8 | 0.18 | 1.1 | **3.0** | 0.4 | 1.3 |
| Paladin | 0.8 | 1.2 | **0.336** | 1.2 | 2.0 | 0.6 | 1.2 |
| Tank | 0.6 | 0.7 | **0.384** | 1.5 | **2.5** | 0.5 | 0.8 |
| Cleric | 0.5 | 0.5 | 0.168 | **2.6** | 1.2 | 0.8 | **3.0** |
| Unversed | 0.9 | 0.9 | 0.22 | 1.35 | 1.9 | 0.85 | 1.75 |

The **VIT** and **DEF** values above are the *starting* per-point rates: both grow on a curve as you invest more Vitality/Resistance, up to `VIT_scaling_max` / `DEF_scaling_max` — by default **4×** the values in this table (see [[Stats & Attributes|Stats-and-Attributes]]).

---

Related: [[Stats & Attributes|Stats-and-Attributes]] · [[Character Customization|Character-Customization]] · [[Skills & Abilities|Abilities]] · [[Races|Races]] · [[Weights|Weights]] · [[Transformations & Mastery|Transformations-and-Mastery]]
