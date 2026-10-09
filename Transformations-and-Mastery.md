# Transformations & Mastery

Every race in DMZ has **transformations**, organized into **form groups**. Each transformation multiplies your stats but usually drains a resource (ki, stamina or health) while active, and you build **mastery** in a form by using it.

## How forms work

- Every form belongs to a **group** (e.g. a race's Super forms, its Legendary forms, Saiyan's Super-Saiyan grades…).
- To unlock the **next** form in a group you need **all** of:
  1. Its **Training Point (TP)** cost (each purchase raises the group's form skill by one level).
  2. **25% mastery** on the **previous** form in that group.
  3. Its **story requisite**, if it has one — the form stays locked until you complete a specific saga quest (see [Story requisites](#story-requisites)).
- While transformed you pay an upkeep drain (shown below). **Mastery lowers this cost** — see [Mastery](#mastery).
- Locked forms show what they are waiting for in the Skills menu (e.g. *"Locked until: Frieza Saga - Quest 10"*).
- **Transitions are gradual:** while you charge a form, your colors and model size (hitbox included) blend toward the target form, and a form with a different body (e.g. a buffed or giant model) morphs into shape as the charge fills; reverting shrinks, fades and morphs you back over about a second.

> To **earn** TP and mastery, see the dedicated page: **[[Training Points & Mastery|Training-Points-and-Mastery]]**.
>
> All values are **defaults** — TP costs live in `character.json` and per-form drain/mastery/requisites in each form's config. See [[Custom Forms|Custom-Forms]].

The **Ki drain** column below is energy drained per tick while the form is active. "—" = no ki upkeep.

---

## Story requisites

Most race transformations are tied to your progress in the **story mode** ([[Sagas|Sagas]]): you can't buy them until you have completed the listed quest.

| Complete this quest | To unlock |
| :-- | :-- |
| Classic Saga – Quest 46 *Training at the Lookout* | Human **Buffed** · Saiyan **Super Saiyan** · Namekian **Giant** · Frost Demon **Second Form** · Majin **Kid Majin** · Bio-Android **Semi-Perfect** · Glind **Buffed** |
| Saiyan Saga – Quest 12 *Defeat Oozaru Vegeta* | Human **Full Power** · Saiyan **SSJ Grade 2** · Frost Demon **Third Form** · Glind **Out of Control** |
| Frieza Saga – Quest 5 *Zarbon's True Form* | Saiyan **SSJ Grade 3** · Majin **Evil Majin** · Bio-Android **Perfect** |
| Frieza Saga – Quest 10 *Captain Ginyu* | Human **Overdrive** · Android **Super Android** · Namekian **Full Power** · Frost Demon **Final Form** · Glind **Super** |
| Android Saga – Quest 4 *Three Years of Preparation* | Saiyan **SSJ Mastered** |
| Android Saga – Quest 15 *Super Perfect Cell* | Saiyan **SSJ 2** |
| Buu Saga – Quest 1 *Train with Goten and Gohan* | Saiyan **SSJ 3** and **Golden Oozaru** · Android **Fused Android** · Frost Demon **Full Power** · Majin **Super Majin** · Bio-Android **Super Perfect** · Glind **Absorption** |
| Buu Saga – Quest 35 *Return to Earth* | Human **Solaris** · Saiyan **SSJ 4 [GT]** and **SSJ 4 [D]** · Namekian **Super Namekian** · Frost Demon **Fifth Form** · Majin **Ultra Majin** · Bio-Android **Ultra Perfect** · Glind **True Form** |

The quest number is the one shown in the lock message; quests added later in a saga keep their own number (see [[Sagas|Sagas]]). The last form of each race (the Buu Saga – Quest 35 row) is its **top tier**: it is the strongest form, but [Ultimate](#stackable-forms) never copies it.

Oozaru, the Legendary lines and the stack forms (Kaioken, Ultimate) have no story requisite.

**Server owners:** each form has a `sagaRequisite` (`"<saga id>:<quest number>"`) and a `levelRequisite` (character level; none set by default) in its form file. Story requisites only apply while story mode is on, and both checks can be switched off with `sagaFormRequisiteEnabled` / `levelFormRequisiteEnabled` in the `gameplay` section of [[General Server|general-server]].

---

## Human
Super-form TP ladder: **21,000 · 42,000 · 65,000 · 104,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Super forms** | Buffed | 0.109 |
| | Full Power | 0.25 |
| | Overdrive | 0.618 |
| | Solaris | 0.479 |
| **Android forms** | Android Base → Super Android → Fused Android | — *(Fused Android: ×2.5 stamina drain)* |
| **Legendary forms** | Shiyoken · Shin Shiyoken · Chou Shiyoken | 0.426 · 0.613 · 0.805 |

Android-form TP ladder: **42,000 · 104,000** (Super Android, Fused Android).

> **Androids are a permanent sub-race of Humans**, which is why they get their own **Android forms** group. Dr. Gero's upgrade puts you straight into **Android Base**. The change **can't be undone**: Androids can **only** use the Android forms and lose access to the Super and Legendary lines above. See [[Races|Races]].

## Saiyan
Super-form TP ladder: **13,000 · 21,000 · 31,000 · 42,000 · 52,000 · 65,000 · 78,000 · 104,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Oozaru** | Oozaru · Golden Oozaru · SSJ 4 [GT] | 0.056 · 0.352 · 0.523 |
| **SS Grades** | Super Saiyan · SSJ Grade 2 · SSJ Grade 3 | 0.101 · 0.163 · 0.831 |
| **Super Saiyan** | SSJ Mastered · SSJ 2 · SSJ 3 · SSJ 4 [D] | 0.041 · 0.25 · 0.618 · 0.523 |
| **Mutant** (legendary) | Ikari · SSJ Hybrid · SSJ Full Power | 0.194 · 0.351 · 0.615 |
| **False Form** | False Super Saiyan | — *(see below)* |

The Oozaru forms need your **tail**.

### False Super Saiyan

A hidden Saiyan form you **can't buy or select** — it's triggered by rage:

- **Who:** Saiyans from **level 100 to 199** who are **not** a Mutant and have **not unlocked any Super form** yet.
- **How:** while in base form at **25% health or less**, a red rage meter fills on its own (in about 10 seconds; landing and taking hits speeds it up). When it's full you transform automatically — no Ki cost.
- **Power:** STR/SKP/PWR **×1.4**, DEF **×1.25**, no Ki upkeep. Kaioken can't be stacked on it, and you can't descend out of it.
- **End:** once transformed, only the meter matters (healing up doesn't end it). It drains starting 2 s after the last hit, over about 12 s, and the form ends when it empties — or when you die.

Tuning lives in the `falseSuperSaiyan` section of [[General Server|general-server]].

## Namekian
Super-form TP ladder: **23,000 · 47,000 · 78,000 · 117,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Super forms** | Giant · Full Power · Super Namekian | 0.132 · 0.319 · 0.588 |
| **Legendary forms** | Evil Namek · Evil Giant Namek · Buffed Namek | 0.349 · 0.548 · 0.568 |

## Frost Demon
Evolution TP ladder: **18,000 · 31,000 · 52,000 · 83,000 · 117,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Evolution forms** | Second Form · Third Form · Final Form | — · — · — |
| | Full Power | 0.409 |
| | Fifth Form | 0.62 |
| **Artificial** (legendary) | Mecha · Metal · Metal-Core | — · −0.05 · −0.10 *(Metal forms restore energy)* |

**Evolution floor:** once a Frost Demon reaches its **Final Form** (or higher), the Descend key and running out of energy only drop it back to **Final Form**, not to base. To go lower, use **Descend** from the radial menu. Frost Demons can also feed their forms from their **Power Reserve** racial skill (see [[Races|Races]]).

## Majin
Pure-form TP ladder: **23,000 · 47,000 · 78,000 · 114,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Pure forms** | Kid Majin · Evil Majin · Super Majin | — · — · — |
| | Ultra Majin | 0.479 |
| **Demon** (legendary) | Innocence Demon · Giant Innocence Demon · Super Demon | — · 0.548 · — |

## Bio-Android
Bio-Evolution TP ladder: **26,000 · 57,000 · 88,000 · 125,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Bio-Evolution** | Semi-Perfect · Perfect | — · — |
| | Super Perfect | 0.293 |
| | Ultra Perfect | 0.62 |
| **Bio-Corruption** (legendary) | Xeno · Xeno Full Power · Xeno Max | 0.118 · 0.354 · 0.525 |

A Bio-Android's racial skill changes with its Bio-Evolution form — see [[Races|Races]].

## Glind
Super-form TP ladder: **18,000 · 31,000 · 52,000 · 83,000 · 117,000**

| Group | Forms (in order) | Ki drain |
| :-- | :-- | :-- |
| **Super forms** | Buffed · Out of Control · Super · Absorption · True Form | 0.106 · 0.24 · 0.371 · 0.446 · 0.62 |
| **Legendary forms** | Transcended · Dark King | 0.426 · 0.613 |
| | Time Power: Dark King · Time Power: Realm of Light | 0.805 · 0.805 |

Both **Time Power** forms unlock at the third Legendary level and each needs **25% mastery on Dark King**: you can use either one, or both. They share **50%** of the mastery they gain with each other.

---

## Energy consumption while transformed

The "Ki drain" numbers in the tables above are **base** values. What you actually pay each tick is scaled by several things, so the real cost is usually **higher** than the table figure — and it grows with your own power:

- **Which resource** — most forms drain **Ki (energy)**; a few drain **stamina** or **health** instead (e.g. Kaioken drains health). A **negative** value *restores* the resource (Metal Frost-Demon forms).
- **Power Release** — the drain scales directly with your current **power release** (the % you charge with **C**). Fighting at 100% release costs the most; powering down lowers upkeep.
- **Your offensive power** — once your base STR/SKP/PWR (your stats, class scalings and power release, **not** the form's own multipliers) passes **5× your max Ki**, the form costs proportionally more to hold (forms that drain stamina or health compare against 1.5× that pool instead). A stronger form doesn't cost more just for being stronger: its own drain value sets the price. A percentage of your **max Ki** is also added on top, so bigger pools pay bigger upkeep.
- **Mastery** — this is the discount. As a form's mastery climbs, its cost multiplier drops toward **×0.75** at 100% mastery (see [Mastery](#mastery)), and it discounts the whole upkeep, including the percentage of your max Ki (or stamina/health). With a stack form on top, each form's own mastery discounts its share of the drain. A well-mastered form is much cheaper to sustain.
- **Stacking** — layering a stack form (Kaioken, etc.) multiplies the drain of **both** the base form and the stack (each form's `stackDrainMultiplier`, ×2.0 by default), which is why stacked transformations burn resources fast.
- **Server baseline** — a global `baselineFormDrain` (combat config) and equipped-[[Weights|Weights]] load further scale everything.

**Running out drops you back to base.** Each tick the game checks you can afford the drain; if you can't pay the Ki (or stamina/health), the form — and any stack form — is **forcibly deactivated** and you revert to base (Frost Demons past their Final Form drop to Final Form) with a *"drained"* message. So a form you can't sustain will keep collapsing until you either raise its mastery, power down, or grow your Ki pool.

> Practical takeaway: **mastery + a large Ki pool (ENE) are what let you stay transformed.** Grinding a form's mastery both raises its stat bonus *and* cuts its upkeep, and investing in Energy raises the pool the drain is measured against.

### Descending

The **Descend** key drops you **one form** down the group you're in (a stack form is removed first). Descending from the **radial menu** does the same but ignores the Frost Demon evolution floor. With no form active, Descend releases your power back to 0%.

---

## Stackable forms

Stack forms layer **on top of** your normal transformation for an extra multiplier at a heavier upkeep. They're skills, not race forms:

| Stack form | Tiers | Drain |
| :-- | :-- | :-- |
| **Kaioken** (taught by King Kai) | x2 · x3 · x4 · x10 · x20 | **Health** drain: 0.033 · 0.072 · 0.128 · 0.165 · 0.248 |
| **Ultimate** | 1 tier | none |

TP per Kaioken tier: 1,000 · 1,500 · 2,500 · 4,000 · 7,500. Each Kaioken tier shares **25%** of the mastery it gains with the next tier.

To stack, **both** your current form and the stack form need at least **25% mastery** (`stackOnMastery`); otherwise the stack form is dropped when you transform.

**Ultimate** can't be bought with TP. It's unlocked by clearing **Old Kai's Ultimate Challenge** (see [[Training Points & Mastery|Training-Points-and-Mastery]]) with **alignment above 61** and **Potential Unlock level 10**. It isn't used on top of another form: it takes the multipliers of your **best unlocked form** (with its mastery) and adds **+1.0** to its STR/SKP/PWR multipliers, with no drain. Each race's **top tier** (SSJ 4, Solaris, Super Namekian, Fifth Form, Ultra Majin, Ultra Perfect, True Form) is never copied. Ultimate has no mastery of its own: it charges, and transforms instantly, as fast as the form it copies. Set `ultimateFormFixedValue` in [[General Server|general-server]] to make it a fixed multiplier instead.

---

## About Legendary Forms

Every race has a **Legendary form** line with 3 levels (Glind get two alternative forms on the third), but its default TP cost is `-1` (**not purchasable**):

- **Earn them in the story:** the **Movies Saga** grants the Legendary forms skill one level at a time, each after its Super counterpart: level 1 for *Broly's Second Coming* (opens after Buu Saga #22), level 2 for *Giant Bio-Broly* and level 3 for *Super Hildegarn* (see [[Sagas|Sagas]]).
- **Borrow them as a Mutant:** every 30 minutes the server may pick a random player (20% chance, one Mutant at a time by default) to become a **Mutant** — a status lost on death by default. Mutants gain **×1.25 TP** and **×1.5 mastery**, and fill a green **rage meter** by dealing and taking significant hits (mixing melee, strike and ki attacks fills it faster). With a **full** meter, a Mutant can transform into legendary forms they don't own yet. A borrowed form is worth your **best unlocked non-legendary form** (with its mastery) **+0.5** to each stat bonus (`rageBorrowedFormBonus`, scaled per stat like the legendary form), but never more than the legendary form itself at full mastery. A full meter inside a legendary form turns into **active rage** for 10 seconds, during which legendary forms you **do** own get **+33%** bonus power. When the rage ends, borrowed forms revert down to your highest owned form (or base). The meter drains when you stay out of combat.

Mutant and rage tuning lives in the `mutant` section of [[General Server|general-server]]; server owners can also give the legendary tiers real TP costs in `character.json`. See [[Races|Races]].

---

## Mastery

**Mastery** (0–100% per form) measures how well you control a transformation. As it climbs it unlocks perks (defaults):

| Mastery | Unlocks |
| :-- | :-- |
| **25%** | Lets you unlock the **next form** in the group, and lets you **stack** a stack form (Kaioken) on this form. |
| **40%** | **Instant transformation** — skip the charge-up by paying 4× the form's drain in Ki. |
| **50%** | **Transform straight into it** from base or from another group, without climbing the ladder (the first form of each group never needs this). |
| **100%** | Full mastery: up to **×1.5 stats** and drain reduced to **×0.75**. |

Some forms **share mastery** with related forms. Check/adjust it with **`/dmzmastery`** (see [[Commands|Commands]]).

**How you actually earn mastery (and TP) is on its own page → [[Training Points & Mastery|Training-Points-and-Mastery]].**

---

Related: [[Training Points & Mastery|Training-Points-and-Mastery]] · [[Races|Races]] · [[Fusions|Fusions]] · [[Skills & Abilities|Abilities]] · [[Custom Forms|Custom-Forms]] · [[Commands|Commands]]
