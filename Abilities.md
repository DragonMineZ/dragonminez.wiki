# Skills & Abilities

This page lists the **skills** you can learn in DMZ and what they do. Every race also has its own **racial skill** — those have their own page: **[[Racial Skills|Racial-Skills]]**.

> ⭐ **Learn Ki Control first.** **Ki Control** is the single most important skill — it's the foundation for **channeling ki**, so ki attacks, strike attacks and other ki-based actions won't work until you have it. Every master teaches it.

> **Skills** are learned from **[[Masters|Masters]]** and leveled up with training points (TP). Each master only teaches a specific set (see [[Skills|Skills]] for the full `skillOfferings` and costs). "Levels" below is how many times a skill can be upgraded with the default costs. Ki Infusion, Ki Protection and Ki Manipulation only work while switched on in the Skills menu.

---

## Movement & utility

| Skill | Levels | What it does |
| :-- | --: | :-- |
| **Jump** | 10 | Higher jumping (scales with level). |
| **Sprint** | 10 | Faster sprinting (scales with level). |
| **Fly** | 10 | Ki flight (toggle with **F**; levels increase speed). It has **two modes you can switch with `Alt + F`**: **Search Fly**, a fast, free-steering 360° flight for travel, and **Combat Fly**, a momentum-based hover tuned for fighting. By default, taking or dealing damage in Search Fly switches you to Combat Fly for 8 seconds (`combatFly*` keys in [[Combat|Combat]]). In the Utility Menu (**X → Movement → Fly**) you can also switch the mode, cap your flight speed (5%–100%) and turn on **Mode Lock**, which puts you back in your chosen mode once that combat switch ends. See [[Controls|Controls]] and [[Menu|Menu]]. |
| **Ki Sense** | 10 | Sense the ki of living beings around you. **F4** cycles through **Combat** mode, **Search** mode and off. **Combat:** every being you can see within **10 blocks + 3 per level** gets a panel above its head with its health (plus ki and stamina for players), its Battle Power and the damage it takes — see [[HUD|HUD-and-HUD-Editor#ki-sense-panels]]. **Search:** the world turns grey and every being within **30 blocks + 20 per level** shows through walls as an aura — red/orange if it's stronger than you, yellow if it's about as strong, blue if it's weaker or passive; stronger beings have bigger auras. Androids sense 10 blocks further and don't need line of sight in Combat mode. A lock-on sound warns you when something stronger than you comes into range (or powers up) out of your sight. Ki Sense also sets your **lock-on range** for homing ki attacks: **15 blocks + 5 per level** (+25 for Androids). |
| **Meditation** | 10 | Passive **+5% Ki & Stamina regeneration per level**. It also gives you a chance to **passively dodge melee attacks**: against players it depends on how much faster you are, against other enemies on how much higher your Battle Power is. Each level lowers the advantage you need and raises the maximum chance (see the speed-dodge keys in [[Combat|Combat]]). |
| **Ki Control** | 1 | The foundation for channeling ki — required to charge and use ki and strike techniques. |
| **Potential Unlock** | 13 | Raises your maximum **Power Release** by **5% per level** (from 50% up to 100% at level 10) and makes releasing faster. Levels 1–10 are bought from masters; **level 11** is granted by **Grand Elder Guru** if your alignment is 50 or higher, after which levels 12–13 can be bought (up to 115%). Level 10 is also required for Old Kai's **Ultimate** unlock. |
| **Instant Transmission** | 10 | **Tap** the key (default **H**) to teleport behind the target you're looking at within **25 blocks + 10 per level** (costs Ki and shares the dash cooldown). From **level 5**, **hold** the key to open a menu and warp to **any master whose Ki you've learned** (by talking to them), to **party members**, or to other players within **200 blocks per level** whose Battle Power is close to yours (90%–125%). From **level 10** masters and party members in other dimensions can be reached too. |
| **Fusion** | 5 | Learn the **Fusion Dance (Metamoru)** — merge with a same-race player into a single stronger character; its level sets how long the fusion lasts. See [[Fusions|Fusions]]. |

## Passive combat abilities

These are the "abilities" that quietly modify your combat (bought and leveled like skills):

| Ability | Levels | Effect |
| :-- | --: | :-- |
| **Ki Boost** | 4 | **+25% Ki regeneration per level** while actively charging Ki. Does not affect passive regeneration. |
| **Ki Manipulation** | 10 | Lets you form **ki weapons** (Ki Blade, Ki Scythe, Ki Claw Lance) from the **Ki Weapons** entry of the radial menu while your main hand is empty; their damage is your Ki Damage × the weapon's scaling × **10% per level** (see `kiWeaponsConfig` in [[Combat|Combat]]). It also raises basic ki-blast damage (**+5% of your Ki Damage per level**). At **level 5+** it unlocks shadow-dummy sparring. |
| **Ki Infusion** | 10 | Adds bonus melee damage equal to **2.5% of your max Ki per level** (up to +25%), spending **2.5%–7.5% of max Ki per hit** (scales with level) — only triggers if you have enough Ki. |
| **Ki Protection** | 10 | Reduces incoming damage by **2.5% per level** (up to 25%), at a Ki cost of **15% of the incoming damage**. With too little Ki the reduction is scaled down to what you can pay. |
| **Defense Penetration** | 10 | Ignores **2.5% of enemy defense per level**. Together with the [[Enchantments|enchantment]] of the same name and other sources it is capped at 50%. |
| **Healing Reduction** | 10 | Your hits reduce the target's healing (health regeneration and food healing) by **2% per level** for 6 seconds. Stacks with the enchantment of the same name, capped at 40%. |

> The Ki Infusion and Ki Protection percentages are the defaults from [[Combat|Combat]] (`kiInfusion*` and `kiProtection*` keys).

## Offensive & evasive techniques

Ki attacks (Kamehameha, Galick Gun…), strike attacks (Dragon Fist, Meteor…) and evasion techniques (Solar Flare, Afterimage…) have their own page, with the full list and which master teaches each: **[[Techniques|Techniques]]**.

## Stack forms & transformations

**Kaioken** and **Ultimate** (stack forms), and the Super/God/Legendary/Android transformation skills, are covered in **[[Transformations & Mastery|Transformations-and-Mastery]]**.

---

# Racial skills

Every race has a **racial skill** made of several passives and, for most races, an active ability used from the action menu (**X**, then **G**). Quick overview:

| Race | Racial skill highlights |
| :-- | :-- |
| **Human** | Blood-Fueled Ki (cheaper ki attacks paid partly with health), Fast Learner, Adrenaline. Androids get Android Core and the Absorption Barrier instead of Blood-Fueled Ki. |
| **Saiyan** | Zenkai (survive a lethal blow and come back stronger) and Limitless Power. |
| **Namekian** | Assimilation, Regeneration, Water Affinity. |
| **Frost Demon** | Prodigious Strength (+25% TP), Evolutionary Mastery, Hardened Body, Power Reserve. |
| **Bio-Android** | Bio-Evolution: Vital Drain, Self-Destruct or Summon Cell Jr. depending on your form. |
| **Majin** | Absorption, Sweet Tooth, Healing Magic. |
| **Glind** | All passive: Divine Ki (hidden from Ki Sense, Scouters and Instant Transmission), Celestial Body, Divine Punishment, Light and Darkness. |

Full details, limits, resets (wish or `/dmzracial reset`) and every config key: **[[Racial Skills|Racial-Skills]]**.

---

Related: [[Masters|Masters]] · [[Skills|Skills]] · [[Techniques|Techniques]] · [[Racial Skills|Racial-Skills]] · [[Races|Races]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Transformations & Mastery|Transformations-and-Mastery]]
