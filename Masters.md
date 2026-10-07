# Masters

**Masters** are the trainer NPCs who teach you [[Skills & Abilities|Abilities]], [[Techniques|Techniques]] and — for a few of them — run a **training minigame**. You interact with a master by right-clicking them: this opens the **NPC dialogue**, a single menu with everything that master offers — **Quests**, **Skills** (buy skills & techniques with [[Training Points|Training-Points-and-Mastery]]), **Train** (Shadow Clone sparring and the master's minigame) and the master's own **services** (see below).

> Some masters only train you if your [[alignment|Stats-and-Attributes]] fits (bands: **Good 61–100**, **Neutral 41–60**, **Evil 0–40**). They still talk to you — just more coldly — but **Skills**, **Train** and their **new quests** stay locked ("Requires an alignment of 61 or higher" / "40 or lower") until your alignment fits. Quests you already started can still be turned in, and their other services and tournaments stay open. The requirements are noted per master below. Hostility toward you is a **separate** system (`alignment_rules.json`).

Everything a master teaches is **data-driven** in `config/dragonminez/skills.json` (`skillOfferings`, one list per master id) and the minigames in `training.json` — the lists below are the **defaults**. A master with no list of its own uses the `default` list (Ki Control and Jump).

---

## Where to find each master

| Master | Where | Alignment for Skills, Train & quests | Training minigame |
| :-- | :-- | :-- | :-- |
| **Master Roshi** | Roshi's House (Overworld coast) | **Good (≥ 61)** | — |
| **Krillin** | Roshi's House, together with Roshi | **Good (≥ 61)** | **Ki Control** |
| **Goku** | Goku's House (Overworld plains) | **Good (≥ 61)** | — |
| **Gohan** | Goku's House, together with Goku | **Good (≥ 61)** | **Shadow Boxing** |
| **Piccolo** | Piccolo's House (Overworld plains) | None | — |
| **Majin Buu** | Buu's House (Overworld plains) | None | — |
| **Yamcha** | Yamcha's House (Overworld desert) | None | — |
| **Trunks** | Trunks' Ship (Overworld land biomes) | None | **Precision** |
| **Vegeta** | Vegeta's Pod (Overworld rocky) | None | **Gravity** |
| **Mr. Popo** | Kami's Lookout, and inside the Time Chamber | None | **Rhythm** (only inside the Time Chamber) |
| **Fortuneteller Baba** | Fortuneteller Baba's Palace (Overworld) | None | — |
| **Cell** | Cell Arena (Overworld plains) | **Evil (≤ 40)** | — |
| **Frieza** | Frieza's Ship (Planet Namek) | **Evil (≤ 40)** | — |
| **Old Kai** | Old Kai's Pillar (Sacred Planet) | **Good (≥ 61)** | **Ultimate Challenge** |
| **King Kai** | The **Otherworld**, on King Kai's Planet (reached via [[Otherworld\|Dimension-Otherworld]]) | **Good (≥ 61)** | — |

Use the Capsule Corp Assistant's treasure maps (see [[Bestiary-NPCs|Bestiary-NPCs]]) or [[Structures|Structures]] to find the buildings. Fortuneteller Baba (on Earth) and Cell also host [[Tournaments|Tournaments]]. **Toribot**, next to King Kai, is not a master — see [Toribot](#toribot).

---

## Talking to a master

Right-clicking a master (or a quest NPC such as Bulma) opens the dialogue at the bottom of the screen: the NPC on the left, what they say in the middle and your options on the right. You need to have created your character first.

| Option | Who has it | What it does |
| :-- | :-- | :-- |
| **Quests** | NPCs that give quests | Lists their quests in the order they unlock in the story: available, in progress, ready to turn in and locked ones. Quests you've already **completed** (greyed out, with a check mark) and repeatable quests on cooldown move to the bottom. Pick a quest to see its description, objectives and rewards, then **Accept** / **Reject** it, or **Turn in** a finished one — the window stays open. Once every quest of that NPC is done, the **Quests** option shows a check mark. |
| **Skills** | Every master in the table above except Mr. Popo | Opens the master's skill shop (see [What each master teaches](#what-each-master-teaches)). |
| **Train** | Every master in the table above (Mr. Popo only inside the Time Chamber) | **Shadow Clone** spawns a Shadow Dummy copy of you to spar with; masters with a [training minigame](#training-minigames) also list it here. |
| *Services* | Some masters and NPCs | See [Services](#services). |
| **Tournament** | Fortuneteller Baba (Earth), Cell, the Otherworld Tournament Announcer | Opens the tournament bracket — see [[Tournaments\|Tournaments]]. |

- An option you can't use right now stays in the list but **locked**: hover it to see why (wrong alignment, a skill level that's too low, a Flying Nimbus you already carry, full health…). Some masters answer in character when you click a locked service.
- Options with a cooldown (Korin's Senzu Beans, Kami's Blessing, Baba's revive, repeatable quests) show a **timer** that counts down live; the option unlocks by itself when it runs out.
- After a service the master replies and the window stays open. Teleports (King Yemma, Grand Kai, the Tournament Announcer), Dende's stat reset and the Shadow Clone close it.
- A locked quest tells you what's missing, e.g. which saga quest or side quest to complete first.
- **Controls:** click an option, or use **↑/↓** and **Enter**, or press **1–9**. Click the text (or press **Space/Enter**) to show the whole line at once. **Back** (or **Backspace** / right click) returns to the previous page; **Close** or **Esc** leaves.

---

## What each master teaches

Techniques are split into **Ki** (ranged energy), **Strike** (melee) and **Evasion** — see [[Techniques|Techniques]]. Plain **Skills/Abilities** are passive or utility unlocks — see [[Skills & Abilities|Abilities]]. Costs are paid in **Training Points**; a technique/skill still needs your **race** to allow it, so the menu only lists what your race can learn.

### Master Roshi — *the basics*
- **Skills:** Jump · Meditation · Ki Control
- **Ki:** Kamehameha
- **Evasion:** Afterimage

### Goku
- **Skills:** Ki Control · Flight · Instant Transmission · **Fusion** (the Fusion Dance — see [[Fusions|Fusions]])
- **Ki:** Kamehameha · Spirit Bomb
- **Strike:** Dragon Fist · Super God Fist · Oozaru Fist

### King Kai
- **Skills:** Ki Control · Potential Unlock · Ki Manipulation
- **Stack form:** **Kaioken** (see [[Transformations & Mastery|Transformations-and-Mastery]])
- **Ki:** Spirit Bomb
- **Strike:** Kaioken Attack

### Piccolo
- **Skills:** Potential Unlock · Ki Control
- **Ki:** Masenko · Special Beam Cannon · Ki Barrage · Kienzan · Hellzone Grenade

### Gohan  *(training: Shadow Boxing)*
- **Skills:** Ki Control · Ki Boost · Ki Protection · Ki Sense
- **Ki:** Masenko · Special Beam Cannon · Kamehameha · Ki Barrage

### Krillin  *(training: Ki Control)*
- **Skills:** Ki Control · Sprint · Ki Sense
- **Ki:** Kienzan · Double Kienzan · Ki Barrage
- **Strike:** Deadly Dance
- **Evasion:** Solar Flare · Afterimage

### Vegeta  *(training: Gravity)*
- **Skills:** Ki Control · Defense Penetration · Potential Unlock
- **Ki:** Galick Gun · Big Bang Attack · Final Flash · Final Explosion · Fake Moon
- **Strike:** Deadly Dance (Vegetto) · Spirit Breaking Cannon

### Trunks  *(training: Precision)*
- **Skills:** Ki Control · Ki Boost · Ki Protection
- **Ki:** Burning Attack · Heat Dome Attack · Galick Gun · Ki Barrage
- **Strike:** Shining Sword Attack · Meteor

### Yamcha
- **Skills:** Ki Control · Ki Infusion
- **Ki:** Spirit Ball · Kamehameha · Ki Barrage
- **Strike:** Wolf Fang

### Fortuneteller Baba (Earth)
- **Skills:** Ki Control · Meditation

### Old Kai
- **Skills:** Ki Control · Ki Infusion · Healing Reduction
- **Ki:** Soul Punisher
- Also runs the **Ultimate Challenge** — see below.

### Frieza  *(Evil)*
- **Skills:** Ki Control · Flight · Jump · Sprint · Ki Sense · Meditation · Potential Unlock
- **Ki:** Death Beam · Emperor's Death Beam · Supernova · Double Kienzan
- **Strike:** Deadly Dance · Meteor

### Cell  *(Evil)*
- **Skills:** Ki Control · Instant Transmission · Ki Manipulation · Ki Infusion · Ki Protection · Defense Penetration · Healing Reduction · Ki Boost
- **Ki:** Kamehameha · Kienzan · Galick Gun · Masenko · Death Beam · Ki Barrage
- **Strike:** Deadly Dance · Meteor
- **Evasion:** Afterimage

> Cell and Frieza cover a huge chunk of the technique roster on their own — but you need **Evil alignment (≤ 40)** to train with them, so a "good" character can't learn everything from a single master.

---

## Services

Besides teaching, several masters (and the other NPCs living next to them) offer services as options of their dialogue:

| NPC | Where | Service |
| :-- | :-- | :-- |
| **Master Roshi** | Roshi's House | **Weighted Gear** — gives you a **Turtle Shell** of the weight you type in. See [[Weights\|Weights]]. |
| **King Kai** | King Kai's Planet (Otherworld) | **Weighted Gear** — gives you **Workout Weights**. |
| **Piccolo** | Piccolo's House | **Heal me** (restores health, ki, stamina and poise) and **Weighted Gear** (a **Weighted Cape**). |
| **Mr. Popo** | Kami's Lookout / Time Chamber | Inside the Time Chamber: **Train** → **Shadow Clone** (spawns a Shadow Dummy copy of you to spar with) or the **Rhythm** game. Elsewhere: **Haircut** opens the hair editor (only for characters with hair). |
| **Korin** | Kami's Lookout | **Flying Nimbus** — a Flying Nimbus if your alignment is above 50, otherwise a Black Nimbus (only if you don't already carry one). **Senzu Beans** — 5 beans, once every 15 minutes. |
| **Dende** | Kami's Lookout | **Heal**, **Reset Stats** (full character reset, asks for confirmation), **Grow/Remove Tail** (races with a Saiyan tail) and **Kami's Blessing** (Good alignment only: ×1.2 TP for 5 minutes, 30-minute cooldown). |
| **Grand Elder Guru** | Grand Elder's House (Namek) | **Unlock Potential** — raises Potential Unlock from level 10 to 11 if your alignment is 50 or higher (below 50 he greets you coldly). |
| **Dr. Gero** | Gero's Lab | Converts a Human into an **Android** (switches you to the Android form line; not possible while fused). |
| **Babidi** | Babidi's Ship | **Receive the Mark** — gives you the Majin mark if your alignment is below 39. |
| **Old Kai** | Old Kai's Pillar | **Unleash Power** — starts the Ultimate Challenge (below). |
| **King Yemma** | Otherworld | **Return to Earth** — sends you back to the living world when you're alive or temporarily revived. |
| **Fortuneteller Baba** | Otherworld | **Revive / Borrow time** — revives a dead player (a temporary revive by default). See [[Otherworld\|Dimension-Otherworld]]. |
| **Grand Kai** | Otherworld | **Tournament** — teleports you to the Otherworld Tournament grounds; the **Otherworld Tournament Announcer** there sends you back. See [[Tournaments\|Tournaments]]. |

**Weighted Gear** (Roshi, King Kai, Piccolo) can be asked for once per conversation; talk to them again for more. Healing services are locked when you're already at full health, and don't work while you're knocked out after a temporary revive. The amounts above are server defaults (`senzuGiftAmount`, `senzuGiftCooldownTicks`, the `kamiBless…` settings and the maximum requestable weight in [[General Server|General-Server]]).

---

## Toribot

On **King Kai's Planet** in the Otherworld, right next to King Kai, stands **Toribot** — a little easter egg for fans. He teaches nothing and has no services or quests: talk to him and he'll greet you with one of his lines ("Beep boop! I am Toribot, thanks for visiting me!"), chatting about doodling new characters and claiming he drew this whole universe himself.

---

## Training minigames

Five masters run a **training minigame** — a skill challenge whose levels get harder up to a cap. It pays **Training Points** for the time you keep playing, scaled by the level you reach, your grade (performance) and your current TP cost; the server checks every run, so rewards can't be faked.

**Learning a minigame:** play it from its master's **Train** option and reach **level 5** in **3** runs. After that you can replay it anytime from the **Minigames** tab of the Character Menu (**V**). Playing a minigame you already know **from its master** gives a **+25% mentor bonus**.

| Minigame | Master | What you do |
| :-- | :-- | :-- |
| **Rhythm** | Mr. Popo | A four-lane rhythm highway: press **A S K L** (or the arrow keys) as each note crosses the hit line, and hold long notes. Play **Free Training** or any **music disc** you carry, at **Easy, Normal, Hard or Expert**, each with its own TP multiplier. Misses drain your health. |
| **Ki Control** | Krillin | Hold **Space / W / ↑ / left click** to push your ki bar up and release to let it fall, keeping the drifting ki orb inside the bar. The bar shrinks and the orb speeds up each level; the run ends when the meter empties. |
| **Shadow Boxing** | Gohan | Type the combo of keys (letters A–Z and digits 0–9) shown on screen, in order, before the timers run out. Letters follow your keyboard layout, so AZERTY and other layouts work. Combos grow up to 8 keys; you have 3 lives. |
| **Precision** | Trunks | Click each circle the moment its shrinking ring meets it (Perfect / Good); mistimed or ignored circles cost points. |
| **Gravity** | Vegeta | Pilot a Saiyan pod through a canyon of rock pillars by tapping the thruster (**Space / W / ↑ / left click**); hitting a rock or the ground costs one of 3 lives. |

### Old Kai's Ultimate Challenge

With an **alignment of 62 or higher** and **Potential Unlock level 10**, Old Kai's **Unleash Power** button starts the **Ultimate Challenge**: the five minigames back to back — **Ki Control, Gravity, Shadow Boxing, Precision, Rhythm** — each until you clear its target level (**10** levels, **6** for Rhythm). Clearing all five:

- unlocks the **Ultimate** skill (see [[Transformations & Mastery|Transformations-and-Mastery]]);
- gives you the **Z-Sword** — only the first time you complete it.

Both are needed for the Buu Saga quest *The Z Sword and Ultimate Power* (see [[Sagas|Sagas]]).

### Shadow Dummy (self-serve)

Not a master minigame, but it lives in the same **Minigames** tab. Once you've learned **Ki Control**, reached **Ki Manipulation level 5**, and killed a Shadow Dummy at least once, you can manifest a **Shadow Dummy** made of your own ki (25–75% of your stats). It fights on its own, but **you lose that same percentage of your stats while it lives** — a sparring partner that doubles as a mastery/combat-training target. See [[Training Points & Mastery|Training-Points-and-Mastery]].

---

Related: [[Structures|Structures]] · [[Skills & Abilities|Abilities]] · [[Techniques|Techniques]] · [[Training Points & Mastery|Training-Points-and-Mastery]] · [[Fusions|Fusions]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Bestiary-NPCs|Bestiary-NPCs]]
