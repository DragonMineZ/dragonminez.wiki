# Sagas

The Saga system (Story Mode) recreates the Dragon Ball story as a chain of quests: fights against story characters, sparring sessions, deliveries and trips across Earth, Namek, the Sacred Planet, the Otherworld and the Demon Realm. Sagas are tracked in the **Quest Tree**, and every quest pays out **Attributes** — stat points plus [[Training Points|Training-Points-and-Mastery]] (some also give items or unlocks).

> The default sagas are generated as editable JSON in the world folder (`<world>/dragonminez/sagas` and `<world>/dragonminez/quests/<saga folder>`). Server owners can change, remove or add fights — see [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]]. Everything below describes the **defaults**. Story Mode itself can be turned off with `storyModeEnabled`, and default saga generation with `createDefaultSagas` ([[General Server|General-Server]]).

---

## Saga order

There are **nine** default sagas. A saga opens once you have completed **every quest of the saga before it**; inside a saga, quests unlock one after another.

| Order | Saga | Opens after | Quests | Takes you to |
| :-: | :-- | :-- | :-: | :-- |
| 1 | **Classic Saga** | — (available from the start) | 52 | Earth |
| 2 | **Saiyan Saga** | Classic Saga | 16 | Earth, then Namek |
| 3 | **Frieza Saga** | Saiyan Saga | 22 | Namek |
| 4 | **Android Saga** | Frieza Saga | 22 | Earth |
| 5 | **Future Saga** | Android Saga | 7 | Earth |
| 5 | **Buu Saga** | Android Saga | 42 | Earth, Hyperbolic Time Chamber, Sacred Planet |
| 6 | **GT Saga** | Buu Saga | 46 | Earth, Namek, Sacred Planet, Otherworld |
| 6 | **Daima Saga** | Buu Saga | 17 | Earth, Demon Realm |
| — | **Movies Saga** | Saiyan Saga quest 1 | 40 | Earth, Namek, Otherworld |

- The **Future** and **Buu** sagas both branch from the Android Saga, and the **GT** and **Daima** sagas both branch from the Buu Saga — play them in any order.
- The **Movies Saga** runs alongside the main story: its first quest opens after *Defeat Raditz* (Saiyan Saga #1), and each later movie only opens once you've reached the matching point of the main story (shown in the **Where** column below).
- When you start the first quest of a saga, a **title card** — *"A New Saga Begins"* and the saga's name — fades in on screen for you and every member of your party.

---

## Difficulty

The first time you open the Quest Tree you pick a story difficulty: **Easy**, **Normal** or **Hard**. **The choice is permanent.** The only way to change it later is the **Change Difficulty** wish (Shenron or Porunga — see [[Dragons & Wishes|Dragons-and-Wishes]]), which lets you choose again the next time you open the Quest Tree without resetting your saga progress.

Difficulty only affects enemies spawned for **you and your party**, never anyone else's, plus your own gains:

| | Easy | Normal | Hard |
| :-- | :-: | :-: | :-: |
| Enemy health | ×0.75 | ×1 | ×2 |
| Enemy damage | ×0.5 | ×1 | ×1.5 |
| Training Points (global multiplier) | ×1.25 | ×1 | ×1.25 |
| Quest rewards (Attributes, TP, items, alignment) | ×1 | ×1 | ×1.25 |
| Enemy AI | Novice | Smart | Elite (Expert for final bosses) |

Easy and Hard both raise your Training Point gains on purpose: on **Easy** the bonus helps you progress fast, on **Hard** it rewards the extra effort (and Hard also multiplies quest rewards). These are the defaults of the `easyMode…` / `hardMode…` multipliers in [[General Server|General-Server]] (`gameplay` section). Skill, form and technique unlocks given as rewards are never multiplied.

**Parties:** the party leader's difficulty applies to the whole party. You can only join a party playing on **your difficulty or higher**; joining a higher-difficulty party asks for confirmation and **permanently** raises your own difficulty (it doesn't revert when you leave).

---

## How saga fights work

- When a combat quest starts, its enemies are **spawned for you** near you, and only those quest-spawned enemies count toward the objective. Their health and damage come from the quest file, scaled by your difficulty and your **party size**.
- Many quests can only be **started in a specific place** — a biome, a structure or a dimension (the **Where** column). Some also open only after a set amount of real time has passed since they became available (training periods).
- **Spar** objectives are non-lethal: your sparring partner concedes instead of dying.
- **Survive waves** objectives spawn successive waves of enemies around you.
- If your whole party is wiped out, any active quest with a fight **fails** and its progress resets.
- Some enemies transform mid-fight (for example Zarbon, Frieza's 2nd form or Broly), switching to their next form with new stats.

### Enemy AI tiers

Story enemies decide what to do in real time. How smart they are depends on their **AI tier**, which comes from your difficulty unless the quest file sets an `AITier` explicitly:

| Tier | Used for | Behavior |
| :-- | :-- | :-- |
| **1 · Novice** | Easy difficulty, naturally spawned mobs | Slow reactions. Melee, random combos and the occasional ki attack (one at a time). No dashing, no Zanzoken. |
| **2 · Smart** | Normal difficulty, tournament fighters | Faster reactions. Picks ki attacks that fit the situation, dashes in, strafes, uses Zanzoken and teleports, and reads your guard. Groups focus the player attacking them. |
| **3 · Elite** | Hard difficulty, Cell Jr. | Everything Smart does plus kiting and flanking, remembers which of its attacks worked, leads its aim, raises a ki barrier against incoming attacks and **punishes you while you charge or transform**. Targets the weakest or most exposed party member. |
| **4 · Expert** | [[World Bosses\|World-Bosses]]; on **Hard**, the final bosses listed below | Elite with the fastest reactions, near-perfect dodging and aim. |

**Final bosses that use Expert AI on Hard:** Kid Buu, Super Janemba, Hirudegarn (Final Form), Broly (Legendary Super Saiyan), Bojack (Full Power), Metal Cooler Core, Super Android 13, Bio-Broly (Giant), Cooler (Final Form), Lord Slug (Giant), Omega Shenron, Super 17, Golden Great Ape Baby, Super Baby Vegeta 2, Hyper Meta-Rilldo and Lord Luud.

Each character also has its own **Zanzoken level** (none, 2, 4 or 6 after-image hops) and its own set of ki attacks and combos; the AI tier only decides how well they're used.

---

## Rewards

Every saga quest pays **Attributes** ("x40 Attributes"); some also give items (Senzu Beans, a Saiyan Space Pod, a Dragon Radar, the Dimension Sword…) or unlocks (the **Legendary Forms** skill levels from the Broly, Bio-Broly and Hirudegarn movies). Rewards are claimed from the Quest Tree once the quest is complete.

**Attributes** are split when you claim them: **half** arrive as **Attribute Points** you place in the stats menu, and the other half as the **Training Points** those stat points would cost you right now. Because the TP part follows your current stat cost, a reward is worth as much late in the game as early on. Hover a reward in the Quest Tree (or under it in an NPC's quest sheet) to see the split and roughly how much TP it is worth for you. Details: [[Stats & Attributes|Stats-and-Attributes]].

The values in the tables below are the **base** values: your difficulty's quest-reward multiplier is applied on top (Hard ×1.25), and after a story reset the Attributes shrink like TP rewards do (`storyResetTPMultiplier`). The server's TP boosts don't apply to them.

A reward can also be limited to certain difficulties (the `difficulty` field in the quest file); the Quest Tree groups such rewards and greys out the ones your difficulty can't receive. None of the default saga rewards use this.

---

## Dying during the story

If the [[Otherworld|Dimension-Otherworld]] is enabled, dying sends you there as a spirit. After a short cooldown, **Fortuneteller Baba** (in the Otherworld) can let you **"borrow time"**: a **temporary revive** (1 hour by default) during which you walk the living world as a spirit with a halo. The timer pauses while you're in the Otherworld, and drains faster while you're transformed, in some dimensions, and each time you borrow time again. A lethal hit while temporarily revived **knocks you out** instead of killing you, but it eats part of your remaining time and **fails your active fight quest**, just like a death would. Server owners can switch Baba back to a permanent revive (`babaTemporaryRevive`) in [[General Server|General-Server]]; the full rules are on the [[Otherworld|Dimension-Otherworld]] page.

---

## Quest list by saga

Columns: **#** (the quest's number: quests added to a saga later keep their own number, so the list is in play order rather than number order; this is the number lock messages and "after … #N" refer to), **Objective** (what to do — several lines are done in order), **Where** (where the quest can be started; "after … #N" means that quest of another saga must be completed first), **Reward** (base values).

> Janemba, Turles, Metal Cooler Core and the three Tamagamis also roam the world as [[World Bosses|World-Bosses]]. Fortuneteller Baba, Cell and the Otherworld Tournament host [[Tournaments|Tournaments]].

### Classic Saga

Kid Goku's adventures, from his first Dragon Ball hunt to Piccolo Jr. at the 23rd World Martial Arts Tournament: the Red Ribbon Army, Fortuneteller Baba's fighters, King Piccolo and three tournaments. Tournament fights take place in Plains biomes.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | A Fishy Welcome | Defeat Giant Fish | Earth — river, beach or ocean | 5 Attributes · 2× Cooked Giant Fish |
| 2 | The Monster of the Village | Defeat Warrior | Earth — a village | 6 Attributes |
| 3 | Oolong Unmasked | Defeat Oolong | Earth — a village | 6 Attributes |
| 4 | The Desert Bandit | Defeat Bandit Yamcha | Earth — Desert | 7 Attributes |
| 5 | Beneath the Full Moon | Defeat Oozaru | Earth — Desert | 8 Attributes |
| 6 | The Turtle Hermit | Find Kame House<br>Talk to Master Roshi | Earth | 2 Attributes |
| 7 | Milk Delivery Training | Give 3× Milk Bucket to Master Roshi | Earth | 2 Attributes |
| 8 | Sparring on the Island | Defeat Kid Goku<br>Defeat Kid Krillin | Earth — Kame House or a beach | 8 Attributes |
| 9 | Tournament: Giran | Defeat Giran | Earth — Plains | 9 Attributes |
| 10 | Tournament: Nam | Defeat Nam | Earth — Plains | 9 Attributes |
| 11 | The Mysterious Jackie Chun | Defeat Jackie Chun | Earth — Plains | 10 Attributes |
| 12 | Jackie Chun at 100% | Defeat Jackie Chun (Full Power) | Earth — Plains | 10 Attributes |
| 13 | The Red Ribbon Army | Defeat Colonel Silver | Earth — Plains | 10 Attributes |
| 14 | Muscle Tower: Sergeant Metallic | Defeat Sergeant Metallic | Earth — a snowy biome | 10 Attributes |
| 15 | Muscle Tower: Ninja Murasaki | Defeat Ninja Murasaki | Earth — a snowy biome | 10 Attributes |
| 16 | Muscle Tower: Android 8 | Defeat Android 8 | Earth — a snowy biome | 11 Attributes |
| 17 | General Blue | Defeat General Blue | Earth — Dripstone/Lush Caves | 11 Attributes |
| 18 | The World's Greatest Assassin | Defeat Kid Goku | Earth — Plains | 11 Attributes |
| 19 | The Sacred Water | Find Kami's Lookout<br>Give 1× Water Bucket to Korin | Earth | 2 Attributes · 1× Sacred Water · 1× Red Capsule (STR) · 1× Green Capsule (VIT) · 1× Blue Capsule (ENE) |
| 20 | Tao Pai Pai's Rematch | Defeat Tao Pai Pai | Earth — Plains | 12 Attributes |
| 21 | Red Ribbon Headquarters | Defeat General Red | Earth — at Red Ribbon Tower | 11 Attributes |
| 22 | Officer Black's Battle Robot | Defeat General Black's Robot | Earth — at Red Ribbon Tower | 13 Attributes |
| 23 | Fortuneteller Baba | Find Fortuneteller Baba's Palace<br>Talk to Fortuneteller Baba | Earth | 2 Attributes |
| 24 | Baba's Fighters: Fangs | Defeat Fangs the Vampire | Earth — at Fortuneteller Baba's Palace | 11 Attributes |
| 25 | Baba's Fighters: Invisible Man | Defeat Invisible Man | Earth — at Fortuneteller Baba's Palace | 11 Attributes |
| 26 | Baba's Fighters: The Mummy | Defeat Mummy | Earth — at Fortuneteller Baba's Palace | 12 Attributes |
| 27 | Baba's Fighters: Akkuman | Defeat Akkuman | Earth — at Fortuneteller Baba's Palace | 13 Attributes |
| 28 | Baba's Fighters: The Masked Warrior | Defeat Masked Warrior | Earth — at Fortuneteller Baba's Palace | 13 Attributes |
| 29 | Baba's Fighters: Kid Goku | Defeat Kid Goku | Earth — at Fortuneteller Baba's Palace | 14 Attributes |
| 30 | Heavy Shell Training | Give 1× Scute to Master Roshi | Earth | 2 Attributes |
| 31 | The 22nd World Tournament | Reach Plains | Earth | 2 Attributes |
| 32 | Tournament: Yamcha | Defeat Young Yamcha | Earth — Plains | 13 Attributes |
| 33 | Tournament: Chiaotzu | Defeat Chiaotzu | Earth — Plains | 13 Attributes |
| 34 | Tournament: Krillin | Defeat Kid Krillin | Earth — Plains | 14 Attributes |
| 35 | Tournament: Tien Shinhan | Defeat Young Tien Shinhan | Earth — Plains | 14 Attributes |
| 36 | Tournament: Kid Goku | Defeat Kid Goku | Earth — Plains | 15 Attributes |
| 37 | A Demon Strikes | Defeat Kid Krillin | Earth | 14 Attributes |
| 38 | Yajirobe | Defeat Yajirobe | Earth | 14 Attributes |
| 39 | Tambourine | Defeat Tambourine | Earth | 15 Attributes |
| 40 | King Piccolo | Defeat King Piccolo (Old) | Earth | 15 Attributes |
| 41 | Goku Strikes Back | Defeat Kid Goku | Earth | 15 Attributes |
| 42 | The Pilaf Gang's Robots | Defeat Pilaf's Robot<br>Defeat Shu's Robot<br>Defeat Mai's Robot | Earth | 15 Attributes |
| 43 | Pilaf Machine Fusion | Defeat Fused Pilaf Robot | Earth | 16 Attributes |
| 44 | Drum | Defeat Drum | Earth | 16 Attributes |
| 45 | King Piccolo Reborn | Defeat King Piccolo (Young) | Earth | 18 Attributes · 2× Senzu Bean |
| 46 | Training at the Lookout | Find Kami's Lookout<br>Give 5× Emerald to Mr. Popo | Earth | 4 Attributes |
| 47 | Tournament: Cyborg Tao | Defeat Cyborg Tao Pai Pai | Earth — Plains | 17 Attributes |
| 48 | Tournament: Chi-Chi | Defeat Chi-Chi | Earth — Plains | 17 Attributes |
| 49 | Tournament: Tien Shinhan | Defeat Tien Shinhan | Earth — Plains | 18 Attributes |
| 50 | Tournament: Piccolo | Defeat Majunia | Earth — Plains | 19 Attributes |
| 51 | Giant Piccolo | Defeat Majunia Giant | Earth — Plains | 20 Attributes |
| 52 | End of the Tournament | Find Goku's House<br>Talk to Goku | Earth | 2 Attributes · 3× Senzu Bean |

### Saiyan Saga

Raditz, training with Piccolo and at Kami's Lookout, the Saibamen, Nappa and Vegeta. The saga ends by repairing Vegeta's pod and flying to Namek: **Prepare for Namek** rewards a **Saiyan Space Pod**.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Defeat Raditz | Defeat Raditz | Earth — Plains | 20 Attributes |
| 2 | Piccolo Takes Gohan | Find Piccolo's House<br>Talk to Piccolo | Earth | 2 Attributes |
| 3 | Wilderness Training | Defeat Dinosaur | Earth — Plains | 20 Attributes · 8× Cooked Dino Meat |
| 4 | Gohan's Hidden Power | Defeat Oozaru | Earth — Plains | 25 Attributes |
| 5 | Sparring with Gohan | Defeat Kid Gohan | Earth | 25 Attributes |
| 6 | Provisions for the Lookout | Find Kami's Lookout<br>Give 6× Cooked Dino Meat to Mr. Popo | Earth | 3 Attributes |
| 7 | Sparring at the Lookout | Defeat Krillin<br>Defeat Yamcha<br>Defeat Tien Shinhan (Early) | Earth — at Kami's Lookout | 25 Attributes |
| 8 | Kill the Saibamen | Defeat 6× Saibamen | Earth — Plains | 25 Attributes |
| 9 | Hold Against Nappa | Defeat Nappa | Earth — Plains | 25 Attributes |
| 10 | Korin's Senzu Beans | Find Kami's Lookout<br>Talk to Korin | Earth | 2 Attributes · 3× Senzu Bean |
| 11 | Face Vegeta | Defeat Vegeta | Earth — Rocky | 25 Attributes |
| 12 | Defeat Oozaru Vegeta | Defeat Vegeta (Oozaru) | Earth — Rocky | 30 Attributes |
| 13 | Recovering at Kame House | Find Kame House<br>Give 12× Golden Carrot to Krillin | Earth | 3 Attributes |
| 14 | Repairing the Saiyan Pod | Find Vegeta's Saiyan Pod<br>Give 8× Block of Iron to Bulma<br>Give 4× Block of Redstone to Bulma<br>Give 4× Diamond to Bulma | Earth | 13 Attributes |
| 15 | Prepare for Namek | Talk to Bulma | Earth · opens 5 real-time min after it becomes available | 2 Attributes · 1× Saiyan Space Pod |
| 16 | Head to Namek | Travel to Namek | Earth | 2 Attributes |

### Frieza Saga

Frieza's army, the Ginyu Force and Frieza's four forms in the Ajissa Plains of Namek, with stops at the Namekian Ruins, the Grand Elder's House and Frieza's Ship, a spar with Nail and Porunga's summoning, then the escape back to Earth.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Landing on Namek | Defeat 8× Frieza's Soldiers | Namek — Ajissa Plains | 30 Attributes |
| 17 | The Ruined Village | Find Namekian Ruins | Namek | 2 Attributes |
| 2 | Cui's Pursuit | Defeat Cui | Namek — Ajissa Plains | 35 Attributes |
| 3 | Defend the Namekians | Defeat 16× Frieza's Soldiers | Namek — Ajissa Plains | 35 Attributes |
| 4 | The Cruel Dodoria | Defeat Dodoria | Namek — Ajissa Plains | 35 Attributes |
| 5 | Zarbon's True Form | Defeat Zarbon | Namek — Ajissa Plains | 40 Attributes |
| 18 | Journey to the Grand Elder | Find the Grand Elder's House<br>Talk to Grand Elder Guru | Namek | 3 Attributes |
| 6 | The Saiyan Prince | Defeat Vegeta (Namek) | Namek — Ajissa Plains | 40 Attributes |
| 19 | Raid Frieza's Ship | Find Frieza's Ship<br>Defeat 10× Frieza's Soldiers | Namek | 40 Attributes |
| 7 | Ginyu Force: Guldo | Defeat Guldo | Namek — Ajissa Plains | 40 Attributes |
| 8 | Recoome's Rampage | Defeat Recoome | Namek — Ajissa Plains | 45 Attributes |
| 9 | Burter and Jeice | Defeat Burter<br>Defeat Jeice | Namek — Ajissa Plains | 45 Attributes |
| 10 | Captain Ginyu | Defeat Ginyu | Namek — Ajissa Plains | 45 Attributes |
| 11 | Body Change Chaos | Defeat Goku (Ginyu) | Namek — Ajissa Plains | 45 Attributes |
| 20 | Guard the Medical Machine | Survive 3 waves of 4 Frieza's Soldiers | Namek — at Frieza's Ship | 45 Attributes |
| 21 | Nail's Resolve | Spar with Nail | Namek — at the Grand Elder's House | 50 Attributes |
| 22 | Summon Porunga | Summon Porunga with the Namekian Dragon Balls | Namek | 25 Attributes |
| 12 | Frieza, First Form | Defeat Frieza (1st Form) | Namek — Ajissa Plains | 50 Attributes |
| 13 | Frieza's Rising Horror | Defeat Frieza (2nd Form) | Namek — Ajissa Plains | 55 Attributes |
| 14 | Final Form Frieza | Defeat Frieza (Final Form) | Namek — Ajissa Plains | 55 Attributes |
| 15 | 100% Full Power | Defeat Frieza (Full Power) | Namek — Ajissa Plains | 60 Attributes |
| 16 | Escape the Collapsing World | Travel to Earth | Namek | 5 Attributes |

### Android Saga

Mecha Frieza and King Cold, Future Trunks' warning, Goku's heart virus, Dr. Gero's lab, the Androids and Cell, and the Cell Games. The two Shadow Dummy quests are training periods that open a while after they become available.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Mecha Frieza | Defeat Mecha Frieza | Earth — Rocky | 60 Attributes |
| 2 | King Cold | Defeat King Cold | Earth — Rocky | 60 Attributes |
| 16 | The Time Machine | Find Trunks' Ship | Earth | 5 Attributes |
| 3 | Warning from the Future | Talk to Trunks | Earth | 4 Attributes |
| 4 | Three Years of Preparation | Defeat 16× Shadow Dummies | Earth · opens 15 real-time min after it becomes available | 60 Attributes |
| 17 | Heart Virus Medicine | Find Goku's House<br>Give 8× Glistering Melon Slice to Goku | Earth | 6 Attributes |
| 5 | Android 19 | Defeat Android 19 | Earth — Rocky | 65 Attributes |
| 6 | Dr. Gero | Defeat Dr. Gero (Android) | Earth — Rocky | 65 Attributes |
| 18 | Gero's Blueprints | Find Gero's Lab<br>Obtain 16× Paper<br>Talk to Bulma | Earth | 7 Attributes |
| 7 | Track the Androids | Reach Mountains | Earth | 5 Attributes |
| 8 | Android 18 | Defeat Android 18 | Earth — Mountains | 65 Attributes |
| 9 | Android 17 | Defeat Android 17 | Earth — Mountains | 65 Attributes |
| 19 | The Gentle Giant | Spar with Android 16 | Earth — Mountains | 65 Attributes |
| 10 | Cell Emerges | Defeat Cell (Imperfect) | Earth — Plains | 70 Attributes |
| 11 | Semi-Perfect Cell | Defeat Cell (Semi-Perfect) | Earth — Plains | 70 Attributes |
| 20 | The Cell Games | Find the Cell Arena | Earth | 6 Attributes |
| 12 | Beyond Super Saiyan | Defeat 20× Shadow Dummies | Earth · opens 10 real-time min after it becomes available | 75 Attributes |
| 21 | A New Guardian | Find Kami's Lookout<br>Talk to Dende | Earth | 6 Attributes |
| 22 | Father and Son | Spar with Goku (Mid, Super Saiyan) | Earth — Plains | 75 Attributes |
| 13 | Perfect Cell | Defeat Perfect Cell | Earth — Plains | 75 Attributes |
| 14 | Cell Juniors | Defeat 7× Cell Jr. | Earth — Plains | 75 Attributes |
| 15 | Super Perfect Cell | Defeat Super Perfect Cell | Earth — Plains | 80 Attributes |

### Future Saga

Future Trunks' ruined timeline: the Androids, Future Gohan and Imperfect Cell.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | A Future in Ruins | Talk to Trunks | Earth | 4 Attributes |
| 2 | Resistance Training | Defeat Future Trunks<br>Defeat Future Gohan | Earth — Plains | 65 Attributes |
| 3 | Androids of the Future | Defeat Android 17<br>Defeat Android 18 | Earth — Plains | 70 Attributes |
| 4 | Future Gohan's Last Stand | Defeat Future Gohan (Super Saiyan) | Earth — Plains | 75 Attributes |
| 5 | Mountain Ambush | Defeat Android 18<br>Defeat Android 17 | Earth — Mountains | 80 Attributes |
| 6 | Imperfect Cell of the Future | Defeat Cell (Imperfect) | Earth — Plains | 85 Attributes |
| 7 | Future Restored | Talk to Trunks | Earth | 5 Attributes |

### Buu Saga

Flying lessons with Gohan, the World Tournament, Babidi's ship, Majin Buu in all his forms, spars with Gotenks, Ultimate Gohan and Vegetto, the Hyperbolic Time Chamber and the final battle on the Sacred Planet. **The Z Sword and Ultimate Power** needs Potential Unlock 10, the **Z-Sword** and the **Ultimate** skill — both come from [[Old Kai|Masters]]'s Ultimate Challenge.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Train with Goten and Gohan | Defeat Goten<br>Defeat Gohan (End) | Earth — Plains | 90 Attributes |
| 36 | Flying Lessons | Reach Fly level 1<br>Talk to Gohan | Earth | 14 Attributes |
| 2 | Gravity Device Components | Obtain 1× Dr. Kikono's Station<br>Obtain 1× Fuel Generator<br>Obtain 8× Energy Cable | Earth | 11 Attributes |
| 3 | Trunks and Vegeta Training | Defeat Trunks<br>Defeat Vegeta (End) | Earth · opens 10 real-time min after it becomes available | 95 Attributes |
| 4 | Enter the World Tournament | Talk to Piccolo | Earth — Plains | 6 Attributes |
| 37 | Tournament Preliminaries | Spar with Videl | Earth — Plains | 60 Attributes |
| 5 | Tournament: Goten | Defeat Goten | Earth — Plains | 75 Attributes |
| 6 | Tournament: Trunks | Defeat Trunks | Earth — Plains | 75 Attributes |
| 7 | Tournament: Krillin | Defeat Krillin | Earth — Plains | 75 Attributes |
| 8 | Tournament: Shin | Defeat Shin | Earth — Plains | 80 Attributes |
| 9 | Tournament: Spopovich | Defeat Spopovich | Earth — Plains | 80 Attributes |
| 10 | Find Babidi's Ship | Find Babidi's Spaceship | Earth | 8 Attributes |
| 11 | Babidi's Guard: Pui Pui | Defeat Pui Pui | Earth — at Babidi's Spaceship | 85 Attributes |
| 12 | Babidi's Guard: Yakon | Defeat Yakon | Earth — at Babidi's Spaceship | 85 Attributes |
| 13 | Dabura, King of Demons | Defeat Dabura | Earth — at Babidi's Spaceship | 90 Attributes |
| 14 | Majin Buu Awakens | Defeat Majin Buu | Earth — at Babidi's Spaceship | 95 Attributes |
| 15 | Goku and Vegeta Clash | Defeat Goku (End, Super Saiyan 2)<br>Defeat Majin Vegeta | Earth — Rocky | 100 Attributes |
| 16 | Buu's Second Rampage | Defeat Majin Buu | Earth — Rocky | 100 Attributes |
| 38 | Evacuate the City | Give 32× Bread to Bulma<br>Give 24× Steak to Bulma | Earth | 15 Attributes |
| 17 | Stop Babidi | Defeat Babidi | Earth — Rocky | 80 Attributes |
| 18 | Super Saiyan 3 | Defeat Goku (End, Super Saiyan 3) | Earth — Plains | 110 Attributes |
| 19 | Beach Training with Gotenks | Defeat Gotenks | Earth — Beach | 95 Attributes |
| 39 | Fusion Dance Practice | Spar with Gotenks (Super Saiyan) | Earth — Beach | 85 Attributes |
| 20 | Evil Buu | Defeat Evil Buu | Earth — Plains | 110 Attributes |
| 21 | Krillin and Android 18 | Defeat Krillin<br>Defeat Android 18 | Earth — Plains | 100 Attributes |
| 22 | Super Buu in the Time Chamber | Defeat Super Buu | Hyperbolic Time Chamber | 110 Attributes |
| 23 | Gotenks at Full Power | Defeat Gotenks (Super Saiyan 3) | Earth — Rocky | 110 Attributes |
| 24 | The Z Sword and Ultimate Power | Obtain 1× Z-Sword<br>Reach Ultimate level 1 | Sacred Planet · needs Potential Unlock 10 | 25 Attributes |
| 40 | Ultimate Gohan | Spar with Ultimate Gohan (End) | Sacred Planet | 95 Attributes |
| 25 | Super Buu Returns | Defeat Super Buu | Earth — Rocky | 120 Attributes |
| 26 | Super Buu Gotenks | Defeat Super Buu (Gotenks) | Earth — Rocky | 120 Attributes |
| 27 | Super Buu Gohan | Defeat Super Buu (Gohan) | Earth — Rocky | 130 Attributes |
| 28 | Face Vegetto | Defeat Goku (End, Super Saiyan 2)<br>Defeat Vegeta (End, Super Saiyan 2) | Earth — Rocky | 120 Attributes |
| 41 | Vegetto Unleashed | Spar with Vegetto (Super Saiyan) | Earth — Rocky | 110 Attributes |
| 29 | Return to the Sacred World | Travel to Sacred Planet | Sacred Planet | 10 Attributes |
| 30 | Kid Buu | Defeat Kid Buu | Sacred Planet | 130 Attributes |
| 42 | The Spirit Bomb Plan | Find Old Kai's Pillar<br>Talk to Old Kai | Sacred Planet | 10 Attributes |
| 31 | Goku's Final Stand | Defeat Goku (End, Super Saiyan 3) | Sacred Planet | 120 Attributes |
| 32 | Vegeta's Final Stand | Defeat Vegeta (End, Super Saiyan 2) | Sacred Planet | 120 Attributes |
| 33 | Satan and Majin Buu | Defeat Majin Buu | Sacred Planet | 110 Attributes |
| 34 | Destroy Kid Buu | Defeat Kid Buu | Sacred Planet | 140 Attributes |
| 35 | Return to Earth | Travel to Earth | Earth | 11 Attributes |

### Movies Saga

The DBZ movies, from Garlic Jr. to Hirudegarn. Each movie opens at the matching point of the main story. *Broly's Second Coming*, *Giant Bio-Broly* and *Super Hildegarn* unlock the three levels of the **Legendary Forms** skill, and Super Janemba drops the **Dimension Sword**.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Kami's Lookout Warning | Find Kami's Lookout<br>Talk to Dende | Earth | 2 Attributes |
| 2 | Garlic Jr. in the Wasteland | Defeat Garlic Jr. | Earth — Rocky · after Saiyan Saga #11 | 25 Attributes |
| 3 | Garlic Jr. Transformed | Defeat Garlic Jr. (Transformed) | Earth — Rocky · after Saiyan Saga #12 | 25 Attributes |
| 4 | Frozen Biome Signal | Reach Snowy Plains | Earth — Snowy Plains · after Saiyan Saga #12 | 2 Attributes |
| 5 | Controlled Allies | Defeat Kid Gohan<br>Defeat Krillin | Earth — Snowy Plains · after Saiyan Saga #12 | 25 Attributes |
| 6 | Dr. Wheelo | Defeat Dr. Wheelo | Earth — Snowy Plains · after Saiyan Saga #12 | 30 Attributes |
| 7 | Tree of Might Wasteland | Reach Rocky | Earth — Rocky · after Saiyan Saga #12 | 2 Attributes |
| 8 | Turles' Goku | Defeat Goku (Mid) | Earth — Rocky · after Saiyan Saga #12 | 30 Attributes |
| 9 | Oozaru Gohan | Defeat Oozaru | Earth — Rocky · after Saiyan Saga #12 | 30 Attributes |
| 10 | Turles | Defeat Turles | Earth — Rocky · after Saiyan Saga #12 | 35 Attributes |
| 11 | Slug's Soldiers | Defeat 8× Slug's Soldiers | Earth — Plains · after Saiyan Saga #12 | 35 Attributes |
| 12 | Lord Slug | Defeat Lord Slug | Earth — Plains · after Saiyan Saga #12 | 35 Attributes |
| 13 | Giant Lord Slug | Defeat Lord Slug (Giant) | Earth — Plains · after Saiyan Saga #12 | 40 Attributes |
| 14 | Cooler's Armored Squadron | Defeat Neiz<br>Defeat Salza<br>Defeat Dore | Earth — Rocky · after Frieza Saga #5 | 40 Attributes |
| 15 | Cooler | Defeat Cooler | Earth — Rocky · after Frieza Saga #14 | 60 Attributes |
| 16 | Cooler's Fifth Form | Defeat Cooler (Final Form) | Earth — Rocky · after Frieza Saga #15 | 65 Attributes |
| 17 | Big Gete Star | Defeat 10× Gete Robots | Namek — Ajissa Plains · after Frieza Saga #16 | 65 Attributes |
| 18 | Metal Cooler | Defeat Metal Cooler | Namek — Ajissa Plains · after Frieza Saga #16 | 65 Attributes |
| 19 | Metal Cooler Core | Defeat Metal Cooler Core | Namek — Ajissa Plains · after Frieza Saga #16 | 70 Attributes |
| 20 | Androids in the Ice | Defeat Android 14<br>Defeat Android 15 | Earth — Snowy Plains · after Android Saga #6 | 70 Attributes |
| 21 | Android 13 | Defeat Android 13 | Earth — Snowy Plains · after Android Saga #11 | 85 Attributes |
| 22 | Super Android 13 | Defeat Super Android 13 | Earth — Snowy Plains · after Android Saga #13 | 90 Attributes |
| 23 | Broly Base | Defeat Broly | Earth — Rocky · after Android Saga #15 | 90 Attributes |
| 24 | Paragus | Defeat Paragus | Earth — Rocky · after Android Saga #15 | 90 Attributes |
| 25 | Legendary Broly | Defeat Broly (Legendary Super Saiyan) | Earth — Rocky · after Android Saga #15 | 95 Attributes |
| 26 | Bojack's Allies | Defeat Bujin<br>Defeat Bido<br>Defeat Zangya | Earth — Plains · after Android Saga #15 | 95 Attributes |
| 27 | Gokua | Defeat Kogu | Earth — Plains · after Android Saga #15 | 95 Attributes |
| 28 | Bojack | Defeat Bojack | Earth — Plains · after Android Saga #15 | 95 Attributes |
| 29 | Full Power Bojack | Defeat Bojack (Full Power) | Earth — Plains · after Android Saga #15 | 100 Attributes |
| 30 | Broly's Second Coming | Defeat Broly (Super Saiyan) | Earth — Snowy Plains · after Buu Saga #22 | 140 Attributes · Legendary Forms level 1 |
| 31 | Goten and Trunks | Defeat Goten<br>Defeat Trunks | Earth — Snowy Plains · after Buu Saga #22 | 140 Attributes |
| 32 | Legendary Broly Returns | Defeat Broly (Legendary Super Saiyan) | Earth — Snowy Plains · after Buu Saga #30 | 150 Attributes |
| 33 | Bio-Broly | Defeat Bio-Broly | Earth — Swamp · after Buu Saga #35 | 150 Attributes |
| 34 | Giant Bio-Broly | Defeat Bio-Broly (Giant) | Earth — Swamp · after Buu Saga #35 | 160 Attributes · Legendary Forms level 2 |
| 35 | Otherworld Tournament | Defeat Pikkon | Otherworld · after Buu Saga #34 | 160 Attributes |
| 36 | Janemba | Defeat Janemba | Otherworld · after Buu Saga #34 | 160 Attributes |
| 37 | Super Janemba | Defeat Super Janemba | Otherworld · after Buu Saga #34 | 170 Attributes · 1× Dimension Sword |
| 38 | Hildegarn's Upper Half | Defeat Hirudegarn (Upper Half) | Earth — Plains · after GT Saga #30 or after Daima Saga #11 | 210 Attributes |
| 39 | Complete Hildegarn | Defeat Hirudegarn | Earth — Plains · after GT Saga #30 or after Daima Saga #11 | 210 Attributes |
| 40 | Super Hildegarn | Defeat Hirudegarn (Final Form) | Earth — Plains · after GT Saga #30 or after Daima Saga #11 | 230 Attributes · Legendary Forms level 3 |

### GT Saga

The Black Star Dragon Ball hunt on Namek, Baby, Super 17 and the Shadow Dragons. **Parts for Bulma** trades a Saiyan Space Pod (and other parts) for a **Dragon Radar**; **The Cracked Dragon Balls** asks you to summon Shenron with the Earth Dragon Balls.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | A New Pupil | Defeat Uub | Earth — Plains | 130 Attributes |
| 2 | Parts for Bulma | Give 4× Radar's Piece to Bulma<br>Give 8× Block of Redstone to Bulma<br>Give 8× Block of Iron to Bulma<br>Give 1× Saiyan Space Pod to Bulma | Earth | 55 Attributes · 1× Dragon Radar (Earth) |
| 3 | The Hired Blade | Defeat Ledgic | Namek | 150 Attributes |
| 4 | The Para Para Brothers | Defeat Bon Para<br>Defeat Don Para<br>Defeat Son Para | Namek | 150 Attributes |
| 5 | Lord Luud | Defeat Lord Luud | Namek | 160 Attributes |
| 6 | General Rilldo | Defeat General Rilldo | Namek | 150 Attributes |
| 7 | Meta-Rilldo | Defeat Meta-Rilldo | Namek | 160 Attributes |
| 8 | Hyper Meta-Rilldo | Defeat Hyper Meta-Rilldo | Namek | 170 Attributes |
| 9 | Back to Earth | Travel to Earth | Namek | 14 Attributes |
| 10 | Goten Under Control | Defeat Goten (Possessed by Baby) | Earth — Plains | 160 Attributes |
| 11 | Gohan Under Control | Defeat Gohan (Possessed by Baby) | Earth — Plains | 160 Attributes |
| 12 | Piccolo's Test | Defeat Piccolo (Kami) | Earth — Mountains | 160 Attributes |
| 13 | Vegeta's Pride | Defeat Vegeta (GT) | Earth — Rocky | 150 Attributes |
| 14 | Baby's Army | Defeat Baby Vegeta<br>Defeat Gohan (Possessed by Baby)<br>Defeat Goten (Possessed by Baby)<br>Defeat Trunks (Possessed by Baby) | Earth — Rocky | 190 Attributes |
| 15 | Uub Steps In | Defeat Uub | Earth — Plains | 170 Attributes |
| 16 | Super Baby Vegeta 2 | Defeat Super Baby Vegeta 2 | Earth — Rocky | 180 Attributes |
| 17 | Majuub | Defeat Majuub | Earth — Rocky | 170 Attributes |
| 18 | The Elder Kai's Advice | Find Old Kai's Pillar<br>Talk to Old Kai | Sacred Planet | 15 Attributes |
| 19 | The Tail Returns | Defeat Goku (GT) | Sacred Planet | 150 Attributes |
| 20 | The Golden Great Ape | Defeat Super Baby Vegeta 2 | Earth — Rocky | 170 Attributes |
| 21 | The Last Tuffle | Defeat Baby | Earth — Rocky | 200 Attributes · 3× Senzu Bean |
| 22 | Trunks Falls | Defeat Trunks (GT) | Earth — Plains | 160 Attributes |
| 23 | Trapped in Hell | Defeat Frieza (Final Form)<br>Defeat Perfect Cell | Otherworld | 180 Attributes |
| 24 | Saibamen Breakout | Defeat 8× Saibamen | Otherworld | 170 Attributes |
| 25 | Hell's Escapees | Defeat General Blue<br>Defeat Hyper Meta-Rilldo<br>Defeat Pui Pui<br>Defeat Yakon<br>Defeat Nappa | Otherworld | 190 Attributes |
| 26 | The Z Fighters Fall | Defeat Gohan (GT)<br>Defeat Goten (GT)<br>Defeat Trunks (GT)<br>Defeat Majuub<br>Defeat Pan<br>Defeat Vegeta (GT) | Earth — Plains | 200 Attributes |
| 27 | Super 17 | Defeat Super 17 | Earth — Rocky | 210 Attributes |
| 28 | Super Saiyan 4 | Defeat Goku (Super Saiyan 4) | Earth — Rocky | 210 Attributes |
| 29 | Android 18's Resolve | Defeat Android 18 (GT)<br>Defeat Goku (GT) | Earth — Plains | 180 Attributes |
| 30 | Super 17 Returns | Defeat Super 17 | Earth — Rocky | 230 Attributes · 3× Senzu Bean |
| 31 | The Cracked Dragon Balls | Summon Shenron with the Earth Dragon Balls | Earth | 120 Attributes |
| 32 | The Two-Star Dragon | Defeat Liang Xing Long | Earth — Swamp | 200 Attributes |
| 33 | The Five-Star Dragon | Defeat Wu Xing Long | Earth — Mountains | 210 Attributes |
| 34 | The Six-Star Dragon | Defeat Liu Xing Long | Earth — Beach | 210 Attributes |
| 35 | The Seven-Star Dragon | Defeat Qi Xing Long | Earth — Forest | 220 Attributes |
| 36 | The Four-Star Dragon | Defeat Neo Shenron | Earth — Desert | 230 Attributes |
| 37 | The Three-Star Dragon | Defeat Eis Shenron | Earth — a snowy biome | 230 Attributes |
| 38 | The One-Star Dragon | Defeat Syn Shenron | Earth — Rocky | 240 Attributes |
| 39 | Omega Shenron | Defeat Omega Shenron | Earth — Rocky | 250 Attributes |
| 40 | Super Saiyan 4 Returns | Defeat Goku (Super Saiyan 4) | Earth — Rocky | 230 Attributes |
| 41 | Friends at Full Power | Defeat Trunks (GT, Super Saiyan)<br>Defeat Gohan (GT, Super Saiyan)<br>Defeat Goten (GT, Super Saiyan)<br>Defeat Pan<br>Defeat Majuub | Earth — Rocky | 230 Attributes |
| 42 | Two Super Saiyan 4s | Defeat Goku (Super Saiyan 4)<br>Defeat Vegeta (Super Saiyan 4) | Earth — Rocky | 240 Attributes |
| 43 | Omega Strikes Back | Defeat Omega Shenron | Earth — Rocky | 270 Attributes |
| 44 | Gogeta | Defeat Gogeta (Super Saiyan 4) | Earth — Rocky | 270 Attributes |
| 45 | Lend Me Your Energy | Defeat Trunks (GT)<br>Defeat Gohan (GT)<br>Defeat Goten (GT)<br>Defeat Pan<br>Defeat Majuub<br>Defeat Vegeta (GT) | Earth — Plains | 240 Attributes |
| 46 | Omega Shenron's End | Defeat Omega Shenron | Earth — Rocky | 290 Attributes · 5× Senzu Bean |

### Daima Saga

Gomah's wish, the three floors of the [[Demon Realm|Dimension-Demon-Realm]], the Tamagamis and King Gomah. **To the Demon Realm** has Bulma tune your space pod: completing it unlocks the **Demon Realm** destination in the pod menu.

| # | Quest | Objective | Where | Reward |
| :-: | :-- | :-- | :-- | :-- |
| 1 | Vegeta's Training | Spar with Vegeta (Daima) | Earth — Plains | 130 Attributes |
| 2 | Gomah's Wish | Find Goku's House<br>Talk to Goku | Earth | 10 Attributes |
| 3 | To the Demon Realm | Give 16× Ender Pearl to Bulma<br>Give 8× Crying Obsidian to Bulma<br>Give 8× Block of Redstone to Bulma<br>Give 16× Amethyst Shard to Bulma | Earth | 55 Attributes |
| 4 | The Third Demon World | Reach the Third Demon World | Anywhere | 10 Attributes |
| 5 | Demon Bandits | Defeat 10× Bandits | Demon Realm — Third Demon World | 150 Attributes |
| 6 | Glorio's Test | Spar with Glorio | Demon Realm — Third Demon World | 170 Attributes |
| 7 | Tamagami Number 3 | Defeat 3× Tamagami Number 3 | Demon Realm — Third Demon World | 180 Attributes |
| 8 | A New Majin Is Born | Defeat Majin Kuu | Demon Realm — Third Demon World | 180 Attributes |
| 9 | The Second Demon World | Reach the Second Demon World | Demon Realm | 14 Attributes |
| 10 | Tamagami Number 2 | Defeat Tamagami Number 2 | Demon Realm — Second Demon World | 200 Attributes |
| 11 | Majin Duu Appears | Defeat Majin Duu | Demon Realm — Second Demon World | 210 Attributes · 3× Senzu Bean |
| 12 | The First Demon World | Reach the First Demon World | Demon Realm | 17 Attributes |
| 13 | Tamagami Number 1 | Defeat Tamagami Number 1 | Demon Realm — First Demon World | 240 Attributes |
| 14 | Ultra Vegeta 1 | Defeat Vegeta (Mini) | Demon Realm — First Demon World | 250 Attributes |
| 15 | The Great Assault | Survive 2 waves of 5 Gomah Soldiers<br>Survive 1 more wave of 5 Gomah Soldiers | Demon Realm — First Demon World | 250 Attributes |
| 16 | King Gomah | Defeat Gomah (Mini) | Demon Realm — First Demon World | 270 Attributes |
| 17 | The Demon Eye | Defeat Gomah (Third Eye) | Demon Realm — First Demon World | 290 Attributes · 5× Senzu Bean |

---

Related: [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]] · [[World Bosses|World-Bosses]] · [[Tournaments|Tournaments]] · [[Raids|Raids]] · [[Bestiary|Bestiary]] · [[Entities|Entities]]
