# Fusions

DMZ lets **two players merge into a single, much stronger character** for a limited time. There are three ways to fuse — the **Fusion Dance (Metamoru)**, the **Potara Earrings (Pothala)** and the **Medi-Bug Beetles** — and they work differently. In every case one player becomes the **leader** who controls the fused body, while the other rides along; the fusion has a duration, ends on death or disconnect, and grants big bonus stats for its lifetime.

> Fusion timings are server-tunable in [[General Server|general-server]] (`gameplay`). Defaults: **15 min** duration (`fusionDurationSeconds`), **30 min** cooldown (`fusionCooldownSeconds`), boosted stats are **STR / SKP / PWR** (`fusionBoosts`).

---

## Fusion Dance — Metamoru

The classic dance fusion. It uses the **Fusion** skill, costs nothing but timing, but has strict requirements.

**Requirements**

- Both players must have the **Fusion** [[skill|Abilities]] learned (taught by Goku; its level sets how long the fusion lasts).
- **Both players must be the same race.**
- **Both players must be in the same form** — both in base form, or both in the same transformation and the same stack form (e.g. both Super Saiyan 2 with Kaioken). The fusion is born in that form.
- Neither player may be an **upgraded Android** (androids can't dance).
- The two players' total stats must be **close enough** — if the gap is larger than the `metamoruFusionThreshold` (default **50%**), the dance fails with a "level gap" message.
- Neither player may already be fused, be **in combat**, or be on **Fusion cooldown**.

**How to do it**

1. Both players open the **Combat Radial** (**X**) and select the **Fusion** action.
2. Both players **hold the Action key (G)** to charge the dance. While charging you're locked in place and facing is frozen (the pose).
3. Two players charging the dance **within 8 blocks** of each other pair up: both turn to face the same way, side by side, and glide into place so their fingertips meet at the end of the dance (if one of the spots is blocked or has no ground, they only turn). Both charges restart together, so the full dance always plays before the fusion. If the two can't fuse (different race or form, an Android, too big a stat gap), both get the reason right away and nobody moves.
4. When one player reaches a **full charge** while the partner, **within ~5 blocks**, is at least **half-charged and still charging**, the fusion triggers. **The player whose charge fills first becomes the leader** and controls the fused body; the partner rides along as a passenger.

**Result**

- Bonus stats are added from the partner's STR/SKP/PWR, scaled **×1.25 → ×2.0** depending on how evenly matched the two were (closer stats = bigger multiplier).
- Duration scales with the **average Fusion skill level** of the two players (both at max level = the full server duration).
- When it ends, **both** players go on **Fusion cooldown** (default 30 min).

---

## Potara Earrings — Pothala

The earring fusion. It ignores race and stat-gap rules and is **stronger** than the dance, but it needs the **Potara earrings**, which come from a **Porunga wish** (see [[Dragons & Wishes|Dragons-and-Wishes]]).

**Getting the earrings**

- A Porunga wish grants a **full pair** (yellow or green). You receive them as a single **paired item**.
- **Right-click the pair item to split it** into a **left earring** and a **right earring** (both stamped with the same matching pair ID).
- Give one earring to each player. Each player equips their earring in the **head/tech accessory slot** (the [[Curios|Items]] slot).

**How to do it**

1. Both players wear their **matching earrings** (same pair — a left and a right with the same pair ID). Yellow pairs give a yellow fusion aura, green pairs give a green one.
2. Simply **get near each other** (within ~20 blocks). The earrings automatically pull the two players together into the Potara pose — no key press needed. If you get more than 24 blocks apart, the pose is cancelled.
3. When they meet (or after about 10 seconds of pose), they fuse. **The player wearing the *right* earring is the leader** and controls the fused body.

**Result**

- Bonus stats scale **×1.75 → ×2.5** — noticeably stronger than the dance.
- The fusion lasts the full server duration; the **earrings take durability damage** each fusion, and when the fusion timer runs out the earrings **break**.

---

## Medi-Bug Beetles

A Potara-style fusion from the Demon Realm that anyone can afford, no dragon needed.

**Getting the beetles**

- Buy a **Pair of Medi-Bugs (Beetle)** from the bug traders among the **Demon Realm Villagers** (16 emeralds; see [[Demon Realm|Dimension-Demon-Realm]]), or get one from Bulma's repeatable **Medi-Bug Market** side quest (unlocked during the Daima Saga, see [[Sagas|Sagas]]).
- **Right-click the pair to split it** into two identical **Medi-Bug (Beetle)** items sharing the same pair ID. Give one to your partner.

**How to do it**

1. Each player **eats** their beetle. You must both eat beetles **with the same pair ID** within **30 seconds** of each other and be within **20 blocks**.
2. The two players are pulled together into the Potara pose and fuse. **The player who ate first is the leader.**
3. If your partner doesn't eat theirs in time, your beetle wears off.

**Result**

- Bonus stats scale **×1.25 → ×2.0** (like the dance), but **any races** can fuse (like Potara), there is no stat-gap limit, and it lasts the full server duration.

---

## While fused

The fused character is the **leader's** body with both fighters' power:

- **Race, class and stats** stay the leader's, plus the fusion bonus above.
- **Skills** use the higher level of the two players, and **techniques** from both are available (the partner's revive technique excepted). Mastery and technique experience earned while fused are kept when you split.
- **Transformations:** form masteries are combined (the higher of the two). When the two players are **different races**, the leader can also use the **partner's race forms** at the partner's skill levels and mastery — e.g. a Frost Demon fused with a Saiyan can go Super Saiyan. Android forms are never shared, and a Mutant partner only lends its own race's legendary forms.
- **Appearance:** body, hair and aura colors are blended 50/50 and one eye takes the partner's eye color. If both players have hair, the hairstyles are **merged** into a two-tone fused hairstyle; racial traits the leader lacks (a Saiyan tail, ears, antennae, horns, wings…) are borrowed from the partner. Partner-race forms keep their model but use the leader's skin and face, while the extra parts of that model (horns, wings, tails…) keep the partner race's own texture.
- **Name:** the fused character's name combines half of each player's name.
- **TP:** the partner receives **half** of the TP the leader earns.
- You **can't** buy or upgrade skills, create/import/delete techniques, or take Dr. Gero's android upgrade while fused.

The partner is kept with the leader: if they drift more than 5 blocks away or end up in another dimension, they are pulled back.

## Ending a fusion

A fusion ends when its **timer** runs out, or early if either player **dies**, **disconnects** or **changes game mode**. Both players split back apart and their original appearance is restored; any form the leader doesn't own is reverted.

The **Fusion cooldown** only blocks the Fusion Dance. A dance fusion puts both players on cooldown; a Potara or Beetle fusion puts the leader on cooldown when its timer runs out.

---

## Quick comparison

| | **Fusion Dance (Metamoru)** | **Potara (Pothala)** | **Medi-Bug Beetles** |
| :-- | :-- | :-- | :-- |
| Needs | **Fusion skill** on both players | A **pair of Potara earrings** (Porunga wish) | A **pair of beetles** (Demon Realm traders, Medi-Bug Market quest) |
| Same race required? | **Yes** (and the same form) | No | No |
| Stat gap limit | **Yes** (default 50%) | No | No |
| Upgraded Androids | **Can't** fuse | Can fuse | Can fuse |
| How to start | Both select Fusion in the radial and **hold G** close together | Both **wear matching earrings** and get near each other | Both **eat** matching beetles within 30 s, within 20 blocks |
| Who leads (controls body) | Player who **fills the G charge first** | Player wearing the **right earring** | Player who **ate first** |
| Stat multiplier | ×1.25 → ×2.0 (STR/SKP/PWR) | ×1.75 → ×2.5 (STR/SKP/PWR) | ×1.25 → ×2.0 (STR/SKP/PWR) |
| Duration | Scales with Fusion skill level | Full duration | Full duration |
| After it ends | Both get a **Fusion cooldown** | Earrings **break** | Beetles are consumed |

> All fusions end early if either player dies or logs out.

---

Related: [[Skills & Abilities|Abilities]] · [[Dragons & Wishes|Dragons-and-Wishes]] · [[Controls|Controls]] · [[Races|Races]] · [[Transformations & Mastery|Transformations-and-Mastery]] · [[General Server|general-server]]
