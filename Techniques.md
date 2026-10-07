# Techniques

The combat techniques you can learn from **[[Masters|Masters]]**, earn from bosses, or design yourself. There are three kinds:

- **Ki Attacks** — ranged energy attacks; their damage scales with your **Ki Damage (PWR)**.
- **Strike Attacks** — close-range rush/technique attacks; their damage scales with your **Strike Damage (SKP)**.
- **Evasion Techniques** — utility moves such as Solar Flare and Afterimage that blind, reposition, heal or push enemies away.

Each predefined technique is learned from a specific master and costs training points (TP) to unlock. See [[Stats & Attributes|Stats-and-Attributes]] for how PWR/SKP work, and [[Skills|Skills]] to retune costs, master offerings and technique tuning.

> ⭐ **You need Ki Control.** Ki and strike attacks rely on channeling ki, so the **Ki Control** skill is a prerequisite — without it you can't charge or use them. You also need at least **5% Power Release** and an **empty main hand** (see [[Skills & Abilities|Abilities]]).

---

## Using techniques

- Unlocked techniques are equipped into **8 technique slots** from the Skills menu (up to 256 techniques can be unlocked).
- Default slot keys: **Alt + 1–4** for slots 1–4 and **Ctrl + 1–4** for slots 5–8 (see [[Controls|Controls]]).
- **Ki attacks:** hold the slot key to charge and release it to fire. If you're **locked on** (Ki Sense required), homing attacks follow your target.
- **Strike attacks and evasion techniques** activate as soon as you press the slot key.
- Every technique has its own cooldown. Riding an entity blocks the beam-type attacks that root you while charging.

### Charging and overcharge (ki attacks)

- **Small Ball** and **Laser** attacks are **instant**. Every other type charges up to **100%** over its cast time (see the table below).
- Keep holding past 100% to **overcharge** up to **175%** (+25% per extra cast time). **Medium Ball** and **Giant Ball** attacks fire on their own when they reach the cap; the others fire when you release the key. Releasing below 10% fizzles.
- The charge percentage scales the attack's **damage and cooldown**. Overcharging costs more Ki: going from 100% to 175% doubles the cost.
- Ki is spent gradually while charging and the rest when the attack fires; sustained beams also drain Ki while they're out.
- During a **Ki Surge** (see [[Combat|Combat]]) you charge 20% faster.
- A ki attack's **size** grows with your **Ki Power** (bigger caps while transformed), so the same technique looks and hits bigger as you get stronger.
- Ki attack damage is: your Ki Damage × the technique's damage multiplier × the type's `damageMultiplier` in `techniques.json` × charge.

### Ki attack types

| Type | Base cast time | XP upgrades available | Notes |
| :-- | --: | :-- | :-- |
| Small Ball | instant | Damage, Speed, Cooldown | Can be a **heal**. |
| Laser | instant | Damage, Speed, Armor Pen., Cooldown | |
| Medium Ball | 1.5 s | Damage, Speed, Armor Pen., Cooldown | Fires automatically when fully charged. |
| Disk | 1.5 s | Damage, Speed, Armor Pen., Cooldown | |
| Barrage | 2 s | Damage, Speed, Cooldown | |
| Shield | 2 s | Damage, Cooldown | Can be a **heal**. |
| Area | 2 s | Damage, Cooldown | Can be a **heal**. |
| Wave | 2.5 s | Damage, Speed, Armor Pen., Cooldown | Clashes with other beams. |
| Beam | 2.5 s | Damage, Speed, Armor Pen., Cooldown | Clashes with other beams. |
| Giant Ball | 3 s | Damage, Size, Armor Pen., Cooldown | Fires automatically when fully charged. |
| Explosion | 3 s | Damage, Armor Pen., Cooldown | |

Cast times are the `techniques.json` defaults (see [[Skills|Skills]]).

---

## Ki Attacks

Cooldowns are at 100% charge, before XP upgrades.

| Technique | Type | Taught by | TP cost | Cooldown |
| :-- | :-- | :-- | --: | --: |
| **Ki Barrage** | Barrage | Gohan, Piccolo, Krillin, Trunks, Cell, Yamcha | 1,000 | 10 s |
| **Masenko** | Wave | Gohan, Piccolo, Cell | 1,500 | 10 s |
| **Kamehameha** | Wave | Roshi, Goku, Gohan, Cell, Yamcha | 2,000 | 10 s |
| **Galick Gun** | Wave | Vegeta, Trunks, Cell | 2,000 | 10 s |
| **Death Beam** | Laser | Frieza, Cell | 2,500 | 10 s |
| **Kienzan** (Destructo Disc) | Disk | Piccolo, Krillin, Cell | 3,000 | 10 s |
| **Special Beam Cannon** (Makankosappo) | Beam | Gohan, Piccolo | 3,500 | 20 s |
| **Burning Attack** | Medium Ball | Trunks | 3,500 | 10 s |
| **Big Bang Attack** | Medium Ball | Vegeta | 4,000 | 10 s |
| **Spirit Ball** (Sokidan) | Medium Ball | Yamcha | 4,000 | 12 s |
| **Double Kienzan** | Disk | Krillin, Frieza | 4,000 | 10 s |
| **Emperor's Death Beam** | Laser | Frieza | 5,000 | 10 s |
| **Final Flash** | Wave | Vegeta | 5,000 | 10 s |
| **Heat Dome Attack** | Wave | Trunks | 6,000 | 12 s |
| **Hellzone Grenade** | Barrage | Piccolo | 6,000 | 15 s |
| **Spirit Bomb** | Giant Ball | Goku, King Kai | 10,000 | 10 s |
| **Supernova** | Giant Ball | Frieza | 12,000 | 10 s |
| **Final Explosion** | Explosion | Vegeta | 20,000 | 10 s |
| **Soul Punisher** | Medium Ball | Old Kai | 25,000 | 45 s |

Special behaviour:

- **Emperor's Death Beam** fires a rapid chain of 10 death beams; the follow-up shots deal 20% of the first one's damage.
- **Heat Dome Attack** launches the closest enemy in front of you (within 8 blocks) into the air before the beam hits.
- **Hellzone Grenade** needs a target (lock on or aim at one): the ki blasts surround it and then close in.

## Strike Attacks

When you use a strike attack you rush to the target in front of you — your lock-on target first, then the last enemy you hit, otherwise the one closest to your crosshair — within a **6-block** cone (**12 blocks** while flying). If nothing is in range you dash forward and connect with whatever you reach; missing completely refunds 40% of the Ki and halves the cooldown. Only one strike attack can run at a time, and every strike starts a short shared cooldown (3 s by default, `strikeGlobalCooldownTicks` in [[Combat|Combat]]).

| Technique | Taught by | TP cost | Damage mult. | Cooldown |
| :-- | :-- | --: | --: | --: |
| **Meteor** | Frieza, Trunks, Cell | 3,000 | ×1.25 | 8 s |
| **Wolf Fang** | Yamcha | 3,500 | ×1.25 | 7 s |
| **Kaioken Attack** | King Kai | 5,000 | ×1.75 | 12 s |
| **Dragon Fist** | Goku | 6,000 | ×2.5 | 16 s |
| **Deadly Dance** | Krillin, Frieza, Cell | 8,000 | ×1.25 | 8 s |
| **Shining Sword Attack** | Trunks | 9,000 | ×2.4 | 8 s |
| **Super God Fist** | Goku | 10,000 | ×2.0 | 12 s |
| **Deadly Dance (Vegetto)** | Vegeta | 12,000 | ×1.5 | 10 s |
| **Spirit Breaking Cannon** | Vegeta | 12,000 | ×2.2 | 12 s |
| **Oozaru Fist** | Goku | 15,000 | ×2.25 | 14 s |

> **Shining Sword Attack** can only be used while holding the **Brave Sword** (see [[Special Weapons|Special-Weapons]]).

## Evasion Techniques

Evasion techniques must be equipped in a technique slot and need an empty main hand, the **Ki Control** skill and at least **5% Power Release**. After using one, **all** your evasion techniques share a short lockout (the technique's duration + 3 s).

| Technique | Taught by | TP cost | Cooldown | Effect |
| :-- | :-- | --: | --: | :-- |
| **Solar Flare** (Taiyoken) | Krillin | 2,000 | 45 s | A blinding flash: everyone within **20 blocks** who can see you and is looking your way is blinded for **6–12 s** (longer the more directly they look and the closer they are; halved for allies). Blinded mobs lose their target. |
| **Afterimage** | Roshi, Krillin, Cell | 2,500 | 10 s | With a locked-on target within 24 blocks, you blink around it a few times and end up behind it; without one, you leave an afterimage behind and step a few blocks forward. Mobs targeting you within 16 blocks lose track of you. |

---

## Techniques not taught by default

These techniques exist in the mod but no master offers them in the default `skillOfferings`. Some come from other sources; server owners can add any of them to a master's list in `skills.json` (see [[Skills|Skills]]), and admins can grant them directly with `/dmztech add <technique> [targets]` (see [[Commands|Commands]]).

| Technique | Kind | TP cost | Cooldown | How to get it |
| :-- | :-- | --: | --: | :-- |
| **Supernova (Cooler)** | Ki — Giant Ball | 15,000 | 10 s | 20% drop from the **Metal Cooler Core** world boss. |
| **Kill Driver** | Ki — Disk | 16,000 | 12 s | 25% drop from the **Turles** world boss. |
| **Meteor Burst** | Strike | 24,000 | 30 s | 15% drop from the **Turles** world boss. A long combo (6 s) that mixes strikes, a slam and ki blasts; it scales with both SKP and PWR. |
| **Dimensional Warp** | Evasion | 12,000 | 4 s | 20% drop from the **Janemba** world boss. Teleports you behind your locked-on target within 64 blocks (or a few blocks forward without a target). |
| **Mouth Blast** | Ki — Wave | 4,500 | 12 s | Granted while in Great Ape form (see below). While it fires you can **steer** the beam by turning; the turn is smoothed and limited to 60° per second. |
| **Oozaru Slam** | Strike | 4,000 | 6 s | Granted while in Great Ape form. |
| **Rage Scream** | Evasion | — | 4 s | Granted while in Great Ape form. A roar that repeatedly damages and pushes back everything around you for 3 s. |

World boss drop chances are the defaults from the `worldBoss.rewards` section of [[General Server|General-Server]]; see [[World Bosses|World-Bosses]].

### Great Ape (Oozaru) loadout

While you are in the **Oozaru** or **Golden Oozaru** form, your first three technique slots are replaced with **Mouth Blast**, **Oozaru Slam** and **Rage Scream** (they're added temporarily if you don't own them). Your normal slots come back when you leave the form.

### More techniques

The mod also includes these techniques: **Dodon Ray**, **Tri-Beam**, **Neo Tri-Beam**, **Assault Rain**, **Blaster Meteor**, **Gum Punch**, **Blue Hurricane**, **Grab Throw**, **Meteor Combo**, **Dimensional Fist**, **Dimensional Slash** and **Sleep Recovery**.

## Fake Moon

| Technique | Taught by | TP cost | Effect |
| :-- | :-- | --: | :-- |
| **Fake Moon** | Vegeta | 3,000 | Creates an artificial moon that triggers the **Great Ape (Oozaru)** transformation for tailed characters (Saiyans / anyone with a tail). Deals no damage; 45 s cooldown. |

---

## Technique XP and upgrades

Techniques gain **XP** when they hit (and more when they kill). Spend it in the Skills menu to upgrade a technique:

- **Ki attacks:** damage (+0.05 multiplier), size (+0.1), speed (+0.05), armor penetration (+1%) and cooldown (−2.5% per level, up to −50%) — only the stats allowed for its type (see the type table).
- **Strike attacks:** damage and cooldown (−2.5% per level, up to −50%).
- **Evasion techniques:** duration (+2.5% per level, up to +50%) and cooldown.

XP costs and gains are tuned per type in `techniques.json` (see [[Skills|Skills]]).

## Creating your own ki attacks

The **Technique Creator** (opened from the Skills menu) lets you design your own ki attack in two steps. Creating it costs **TP** based on how strong it is; it then works like any other ki attack (slots, XP, upgrades).

1. **Appearance.** The camera moves around your character and a **live preview** plays the attack on a loop — charge, fire and impact — exactly as that type looks in combat, at the size it would have with your current stats. Choose the **type** with the arrows (or **A/D**, **←/→**) and pick the three colours: **Core**, **Border** and **Outline**. Click a swatch, then set it with the hue, saturation and brightness sliders or type a hex code; the preview recolours instantly. The colours start from your aura colour. Drag to rotate the camera and scroll to zoom. The panel also shows the type's cast time and the current TP cost. Press **Continue** (or **Enter**) for the next step.
2. **Stats.** Name the technique (up to 24 characters), choose its **utility** (where allowed) and set **damage**, **size**, **speed** and **armor penetration** — only the stats the chosen type supports can be changed — plus an optional **secondary effect**. Hold an arrow to keep adjusting, and hold **Shift** for bigger steps. The screen shows the resulting Ki cost, cooldown, cast time and TP cost next to your available TP, and hovering the damage line shows how much damage (or healing) the attack would deal with your current stats. **Back** returns to the appearance step without losing anything. **Create Skill** only works if you can afford the TP cost, and you can't reuse the name of a technique you already own.

- **Utility — Damage or Heal.** **Small Ball**, **Shield** and **Area** attacks can be set to **heal** instead of damage (healing output is 40% of the damage value). Great for healers.
- **Secondary effects.** A **damage** attack can carry a **debuff**, and a **heal** attack a **buff**, on one stat: STR, SKP, DEF, PWR, health regen, Ki regen or stamina regen. Intensity is **5–50%** and duration **1–8 s**; a secondary effect makes the attack cost more Ki. Buffs only land on allies and debuffs on enemies, and a target can only hold one buff at a time.
- **Sharing.** Techniques can be exported as a code (`DMZK1:…`) and imported by other players.

These pair well with the **Spiritualist** and **Cleric** classes (see [[Player Classes|Player-Classes]]), whose passives boost ki-technique cooldowns and durations. Majins also heal more with healing techniques (see [[Racial Skills|Racial-Skills]]).

## Terrain destruction

Ki attacks tear up the ground they hit: blasts and explosions leave craters, and big beams and balls dig through terrain as they travel. The blocks are removed over a few ticks, with flying debris and dust, so even huge attacks don't freeze the server. **Disk** attacks (Kienzan and the like) slice a clean cut through the blocks they pass, and **Dimensional Slash** carves a crescent into the terrain. Dragon Balls and highly blast-resistant blocks (obsidian, bedrock, unbreakable DMZ blocks…) are never destroyed.

Whether ki attacks may break blocks at all, and which structures are protected, is set by the ki-griefing gamerules (see [[Gamerules|Gamerules]]); crater sizes per attack type are tuned in `techniques.json` (`destructionMultiplier`, `maxDestructionRadius` — see [[Skills|Skills]]).

## Beam clashes

When two **beams** (Wave or Beam type — Kamehameha, Galick Gun, Final Flash, Special Beam Cannon…) meet head-on, a **beam clash** starts. Both fighters are invulnerable while it lasts, and a timing meter appears: **right-click when the marker is inside the window** (PERFECT or GOOD; a miss wastes that sweep). Good presses push your beam forward, and your stats decide how hard each press pushes. The side that pushes the clash far enough wins and its beam breaks through; the loser is **exhausted** (stunned for 3.5 s). Smaller attacks (Small Balls, Lasers, Disks) that run into a firing beam are simply destroyed instead of clashing.

> Costs and which master teaches what are the **defaults** and can be changed in `skills.json` — see [[Skills|Skills]].

---

Related: [[Skills & Abilities|Abilities]] · [[Racial Skills|Racial-Skills]] · [[Masters|Masters]] · [[Skills|Skills]] · [[Combat|Combat]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Transformations & Mastery|Transformations-and-Mastery]]
