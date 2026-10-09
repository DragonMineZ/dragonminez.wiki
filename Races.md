# Races

DMZ ships **7 playable races**, each with its own set of **racial skills** (unique passives/actives), appearance options, and transformation lines.

> This is the **reference** page (what each race *is* and its default setup). To *create or fully re-tune* a race, see [[Custom Races|Custom-Races]]; for its transformations see [[Custom Forms|Custom-Forms]] and [[Transformations & Mastery|Transformations-and-Mastery]]. How you pick and style your race in game is on [[Character Customization|Character-Customization]].

The default races are: **Human, Saiyan, Namekian, Frost Demon, Bio-Android, Majin, Glind**.

## What you can edit per race

Each race has a `config/dragonminez/races/<race>/` folder. In `character.json` you can edit:

- **Gender** (`hasGender`) — only Human, Saiyan, Majin and Glind use gender by default.
- **Model**: use the vanilla player skin (`useVanillaSkin`), a custom model, layering, model scaling, head bones, and which body types use slim arms (`slimBodyTypes`).
- **Default appearance**: body type, hair type, eyes, nose, mouth, tattoo — plus all colors (3 body colors, hair, both eyes, aura) and aura type (2D `auraType`, 3D `auraType3D` and its `aura3DStyle`).
- **Racial skill** assignment and **form-skill TP costs** (super/god/legendary/android forms).

Players themselves pick from the appearance options above in the character-creation screen; the number of body types, eyes, etc. is driven by how many textures exist for that race. Stat scalings live separately in `stats.json` (see [[Player Classes|Player-Classes]] and [[Custom Races|Custom-Races]]).

> **Tuning the racial skills.** Every racial skill below can be toggled and re-balanced (percentages, cooldowns, stack counts, level gates) in the `racialSkills` block of `general-server.json` — a master `enableRacialSkills` switch plus one sub-section per race (`human`, `saiyan`, `namekian`, `frostdemon`, `bioandroid`, `majin`, `glind`), each with its own `enabled` flag. Full details and every config key: [[Racial Skills|Racial-Skills]] and [[General Server|general-server]]. The percentages shown here are the **defaults**; the race-selection screen and the **Skills menu** always display your server's live values, with each racial skill listed as its own entry.
>
> Racial skills that need input are used by selecting the racial skill in the **X (combat radial) menu** and pressing or holding the **Action key (G)**. Permanent racial bonuses (Zenkai, Assimilation, Absorption) can be reset with `/dmzracial reset [targets]` (see [[Commands|Commands]]).

---

## Human

- **Racial skills:**
  - **Blood-Fueled Ki** — ki attacks cost **25% less Ki**. Part of the saved Ki is paid with your health instead (**12.5%** of the original cost), and that health is added as **bonus damage** to the attack's next hit. It never brings you below 2 health.
  - **Fast Learner** — your techniques gain **35%** more experience.
  - **Adrenaline** — dropping to **25%** health or below fills you with adrenaline for **15 s**: you take **30%** less damage and gain **+25%** attack speed and **+25%** movement speed. It can trigger again after **180 s**, once your health has risen back above that threshold.
- **Hair:** yes (selectable hairstyles and the [[hair editor|Character-Customization]]).
- **Gender:** yes.
- **Default body type:** 0 (uses the player's Minecraft skin + extra body types, per gender).
- **Legendary forms:** yes (see below).

### Android sub-race

Humans (and **only** humans) can convert into **Androids** — a **sub-race** of the human race — through **Dr. Gero**. This is a major, defining choice:

- **It is permanent.** Once you become an Android you **cannot revert** to a normal human.
- **Different transformations.** As an Android you lose access to the human **Super forms** and **Legendary forms**, and instead gain the **Android forms** line (Android Base → Super Android → Fused Android). A normal human has the opposite: Super/Legendary forms but no Android forms.
- **Racial skills change.** Blood-Fueled Ki is replaced by:
  - **Android Core** — ki attacks cost **50% less Ki** with no health cost and your Ki regeneration is **doubled**, but your ki attacks deal **15% less damage**.
  - **Absorption Barrier** — hold **G** with the racial skill selected to raise a barrier for up to **10 s**. Ki blasts that hit it deal no damage and restore **50%** of their power as Ki, and other projectiles are blocked. Overflowing your max Ki by **50%** triggers a **Ki Surge**; past **75%** the barrier shatters and the excess backfires on you. Cooldown **30 s** (**180 s** if shattered).
  - Fast Learner and Adrenaline are kept.

See [[Transformations & Mastery|Transformations-and-Mastery]].

## Saiyan

- **Racial skills:**
  - **Zenkai** — from **level 100**, a lethal blow from an enemy leaves you at 1 health instead (unless it dealt more than **100%** of your max health). You stay down for **10 s**, invulnerable, recovering **40%** health, **80%** Ki and **80%** stamina, and your **STR/SKP/PWR** rise by **1% to 10%** depending on the hardest hit you took in the last **10 s**. Hits of at least **25%** of your max health grant the full boost, which is **permanent** up to **3 times**; any other boost lasts **120–240 s**. Cooldown **900 s**.
  - **Limitless Power** — each full-strength Zenkai raises your **Power Release limit** by **5%**, up to **+15%** in total.
- **Tail:** Saiyans have a **tail**, needed for the **Oozaru** forms.
- **False Super Saiyan:** a hidden rage form only Saiyans can reach — see [[Transformations & Mastery|Transformations-and-Mastery]].
- **Hair:** yes (selectable hairstyles and the [[hair editor|Character-Customization]]).
- **Gender:** yes.
- **Default body type:** 0 (vanilla skin + extra body types, per gender).
- **Legendary forms:** yes — the Legendary Super Saiyan line (shown in game as the **Mutant** group).

## Namekian

- **Racial skills:**
  - **Assimilation** — hold **G** for 4 seconds while aiming at another Namekian (or, by default, a Namekian warrior, trader or Piccolo) within 3 blocks. Players must accept unless they are knocked down. The target is absorbed: you heal **35%** of your max health and **permanently** gain **7.5%** of your own **STR/SKP/PWR**. Up to **4** assimilations, with a **600 s** cooldown; you lose the latest one when you die. While the skill is selected, your finishing blows knock enemies down instead of killing them.
  - **Regeneration** — use it from the X menu to recover **25%** of your max health over **3 s**, spending **30%** of your Ki and **20%** of your stamina. Taking damage interrupts it. Cooldown **45 s** (half if interrupted).
  - **Water Affinity** — being underwater or drinking any potion boosts your health, Ki and stamina regeneration by **25%** for **5 s**.
- **Hair:** no — uses **antennae** (`ears1–3`).
- **Gender:** no.
- **Default body type:** 0 (3 body types available).
- **Legendary forms:** yes.

## Frost Demon

- **Racial skills:**
  - **Prodigious Strength** — you gain **25%** more TP from every source, stacking with other boosts such as the Hyperbolic Time Chamber.
  - **Evolutionary Mastery** — your forms gain **25%** more mastery.
  - **Hardened Body** — you take **12.5%** less damage from Ki techniques and **5%** less from strike techniques.
  - **Power Reserve** — in base form or in your Second, Third or Final Form, with Power Release at **25%** or less, you store Ki in a reserve of up to **50%** of your max Ki (full in **30 s**). Transformed at **100%** Power Release, the reserve feeds your form for up to **10 s**: no Ki upkeep and **15%** stronger form bonuses. The reserve has its own meter on the HUD.
- **Hair:** no — uses **horns** (`horns1–5`).
- **Gender:** no.
- **Default body type:** 0 (3 base body types; it also has dedicated final/fifth-form bodies). Smaller default model scale (0.7375).
- **Legendary forms:** yes (shown in game as the **Artificial** group).

## Bio-Android

- **Racial skills — Bio-Evolution:** your racial skill changes with your form.
  - **Vital Drain** (base/Imperfect and Semi-Perfect forms) — press **G** next to a target within 3 blocks: you appear behind it and both of you are stunned for **6 s** while you drain **5%** of its max health per second, healing that much and gaining five times as much Ki. Draining it down to 1 health kills it, granting TP in the Imperfect form. Cooldown **180 s**.
  - **Self-Destruct** (Semi-Perfect form only) — select it in the X menu, hold **G** for **5 s** and release to explode: everything within **36** blocks takes up to **500%** of your max health as damage (less the farther it is), and the terrain is torn apart. You survive at **1%** health, knocked down for **30 s** and unable to heal. Cooldown **600 s**.
  - **Cell Jr.** (Perfect form and above) — hold **G** for **5 s** to summon a Cell Jr. with **20%** of your health and damage, up to **3** at a time. Each living Cell Jr. lowers your stats by **10%**, and the slot of a destroyed one recharges in **240 s**. Press **Alt+G** to dismiss them all.
- **Hair:** no (no head appendage bones); the hair color picker colors parts of the body instead.
- **Gender:** no.
- **Default body type:** 0 (6 body types, `base_0–5`).
- **Legendary forms:** yes (shown in game as the **Bio-Corruption** group).

## Majin

- **Racial skills:**
  - **Absorption** — hold **G** for 4 seconds while aiming at a weaker player or mob within 8 blocks, or at a knocked-down player. The target is absorbed: you heal **30%** of your max health and **permanently** gain **4%** of its **STR/SKP/PWR** (mobs use their max health). Up to **3** absorptions, with a **600 s** cooldown; ejecting one from the X menu locks its slot for **300 s**, and you lose them all when you die. While the skill is selected, your finishing blows knock enemies down instead of killing them.
  - **Sweet Tooth** — food heals you **25%** more.
  - **Healing Magic** — your healing ki techniques heal **25%** more and you receive **25%** more healing from them; healing techniques also cost **10%** less Ki and recharge **10%** faster.
- **Hair:** uses the **head tentacle** (`majin1–3`), and can also wear a hairstyle.
- **Gender:** yes.
- **Default body type:** 0 (3 body types per gender).
- **Legendary forms:** yes (shown in game as the **Demon** group).

## Glind

An ancient race with lilac skin, almost identical to Humans at first sight. Their ki carries a divine trace that slips past scouters and the senses of mortal warriors.

- **Racial skills** (all passive, nothing to activate):
  - **Divine Ki** — Ki Sense, Scouters and Instant Transmission can't find you unless the seeker is a Glind too, has unlocked a **God Form** or is under **Kami's Blessing** (see [[Effects|Effects]]). Lock On still works.
  - **Celestial Body** — your health, Ki and stamina regeneration are **25%** higher, and your Meditation dodge chance against melee attacks is **50%** higher.
  - **Divine Punishment** — your attacks reduce the healing of players you hit by **20%** for **6 s**. Your Healing Reduction skill and enchantment stack on top at **50%** effectiveness, up to **40%** in total.
  - **Light and Darkness** — you deal **10%** more damage to players of the opposite alignment (**15%** against Frost Demons, **5%** against Majins): with **25** alignment or less you punish players at **60** or more, and with **75** or more you punish players at **40** or less. Against any non-player foe you always deal **7.5%** more damage.
- **Model:** the Human body and face parts with Glind colors (no Minecraft-skin option), plus **ears** (`ears1`) as a head part.
- **Aura:** Glinds can pick the exclusive **God** 3D aura style (see [[Character Customization|Character-Customization]]).
- **Hair:** yes (selectable hairstyles and the [[hair editor|Character-Customization]]); the ears can be worn together with a hairstyle.
- **Gender:** yes (male and female models, including the Transcended form).
- **Default body type:** 1 (2 body types per gender; the second male body type has slim arms).
- **Legendary forms:** yes — Transcended, Dark King and the two **Time Power** forms (see [[Transformations & Mastery|Transformations-and-Mastery]]).

---

## About Legendary Forms

**All 7 races have a legendary form line with 3 tiers**, but by default its TP cost is `-1` on every tier, meaning it **can't be bought** with training points. There are two ways to use them:

- **Earn them in the story.** The **Movies Saga** quests grant the Legendary forms skill one level at a time (levels 1, 2 and 3 — see [[Sagas|Sagas]]).
- **Borrow them as a Mutant.** A random player can become a **Mutant** (the `mutant` lottery in [[General Server|general-server]]). Mutants fill a **rage meter** in combat; while it is full or active they can use legendary forms they don't own yet, at reduced power. See [[Transformations & Mastery|Transformations-and-Mastery]].

Server owners can also give the tiers real TP costs in `character.json`.

---

Related: [[Player Classes|Player-Classes]] · [[Character Customization|Character-Customization]] · [[Transformations & Mastery|Transformations-and-Mastery]] · [[Fusions|Fusions]] · [[Custom Races|Custom-Races]] · [[Custom Forms|Custom-Forms]]
