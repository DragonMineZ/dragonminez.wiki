# Menu

DMZ has two in-game menus: the **Character Menu** (a tabbed window for your stats, skills, quests…) and the **Utility Menu** (a radial wheel for transforming and using skills in a fight). Talking to an NPC opens the [NPC dialogue](#npc-dialogue).

## Opening them

| Key | Opens |
| :-- | :-- |
| **V** | **Character Menu** (stats, party, skills, quests, minigames, config) |
| **X** (hold) | **Utility Menu** (transformations, stack forms, movement, actions) |
| *Unbound* | **Open Party / Skills / Quests / Minigames / Config Tab** — optional shortcuts straight to one tab |

(All rebindable in Minecraft's Controls options — see [[Controls|Controls]] for every key.)

> **Tutorials:** the first time you open the race selection, character customization, the Stats, Skills and Quests menus (and your first look at the HUD after creating a character), a short interactive tutorial highlights each part of the screen. Press **Enter/Space** for the next step or **Esc** to skip. You can turn them off, or see them all again, from **Config → Interface**.

---

## Character Menu (V)

A tabbed window. Each tab is a button along the menu. Use the **+/-** size buttons (or the *Menu Panel Scale* option in Config) to make the menu bigger or smaller.

### Stats
Your main character page.
- Your **name, level, Battle Power**, alignment and class.
- The **six attribute buttons** — **STR, SKP, RES, VIT, PWR, ENE** — click to **spend Training Points** and raise that stat (see [[Stats & Attributes|Stats-and-Attributes]]). The **TPC** box shows the TP cost of the next point; if you have pending **Attribute Points** (AP, e.g. after a respec) they're spent first, at no TP cost.
- The **Statistics** list: damage, defense, health, ki, stamina, speed, form multipliers and drains, and more. Hover a row for details; hold **Shift** for advanced descriptions.
- **TP Multiplier** — hover it to see where each bonus comes from (class, gravity, weights, effects, Hyperbolic Time Chamber…).
- **Gravity** — your current gravity, stat penalty, weights and [[training zone|Weights]].
- The stats can be shown as a **list** or as a **hexagon** chart (*Hexagon Stats Display* in Config).

### Party
Create and manage your party — invite nearby players, accept or reject invitations, kick members, leave or disband, and toggle party PvP. Party members share quest progress, see each other on the [[party HUD|HUD-and-HUD-Editor]] and get markers over each other's heads. Joining a party switches you to the party's story difficulty (you're asked to confirm first). See also `/dmzparty` on [[Commands|Commands]].

### Skills
Learn and level your **skills, techniques and transformations** — spend Training Points here. Tabs: **Skills**, **Ki Attacks**, **Strike Attacks**, **Evasion Attacks** and **Forms**. Racial skills are listed here too, one entry per racial ability. Double-click an entry to buy it; techniques can be bound to a hotbar slot (**Bind to Slot**), and **Create Skill** opens the technique creator. See [[Skills & Abilities|Abilities]] and [[Techniques|Techniques]].

### Quests
The **quest tree**: your story-saga progress, objectives and rewards. The left panel lists every saga as a collapsible dropdown with its completed/total counter; quests with side branches expand the same way.

> **Story difficulty is chosen once.** The first time you open the quest menu you pick **Easy · Normal · Hard**. Difficulty scales the **health and damage of the enemies spawned by your quests** (only for you and your party) and your **training-point and quest-reward multipliers**. The choice is **permanent** — the only way to change it later is a **Dragon Ball wish**. In a party, everyone plays on the party's difficulty. See [[Sagas|Sagas]].

### Minigames
Training minigames — **Rhythm**, **Ki Control**, **Shadow Boxing**, **Precision**, **Gravity** and the **Shadow Dummy** — that reward Training Points. A minigame has to be **learned from its master** first (a few runs that reach the required level); after that you can play it from here at any time. See [[Training Points & Mastery|Training-Points-and-Mastery]].

### Config
Your personal DMZ settings, grouped in collapsible categories with a **search box** on top:

| Category | Options |
| :-- | :-- |
| **Interface** | **HUD Layout** (opens the [[HUD editor|HUD-and-HUD-Editor]], where you also pick the HUD style) · Always Visible HUD Values · Hide HUD Numbers · Party Markers · Ki Sense - Accumulative Damage · Advanced Description · Adv. Desc. (Percentage) · Hexagon Stats Display · Menu Panel Scale · Utility Menu Scale · Tutorials · Show Tutorials Again |
| **Gameplay** | Camera Movement while Flying · Flight Turn Sensitivity · Over Shoulder Camera (opens its own settings) · Reserve First Hotbar Slot · Stat Growth toggles (only when the server has [[Dynamic Growth|Dynamic-Growth]] on) |
| **Visuals** | My Aura - 3D Style · My Aura - 3D Type · Enemy Auras - 3D Style · Transformation Outlines · Enable Impact Frames · Use Animated First Person Model · Solar Flare - Invert Palette |
| **Audio** | Ki Sound Volume (%) |

- **Reserve First Hotbar Slot:** items you pick up (or receive from rewards, `/give`, etc.) never land in your first hotbar slot, so that slot stays empty unless you put something there yourself. The server keeps the setting, also after you die.
- **Ki Sound Volume (%):** volume of the ki sounds (charging, ki blasts, beams and their explosions), from 0 to 100%.

These are saved in `general-user.json` (the HUD layout in its own `hud_layout.json`) — see [[General User|General-User]].

---

## Utility Menu (X)

A radial wheel for the heat of battle. **Hold X** to open it, hover a slice and click; **release X** (or press Esc) to close it. The wheel has these slices:

| Slice | What it holds |
| :-- | :-- |
| **Super Forms** | Your Super/Legendary/Android form groups. |
| **Extra Forms** | Every other form group of your race (god forms, etc.). |
| **Stack Skills** | Stack forms like Kaioken. |
| **Movement** | Toggle **Fly**, **Jump** and **Sprint** skills. Hovering **Fly** opens its flight options: **Search Fly / Combat Fly**, **Flight Speed** and **Mode Lock**. |
| **Descend** | Power down one step: drops your stack form first, then your form; in base form it sets your Power Release to 0%. Only shown when there's something to drop. |
| **Actions** | **Racial Skill** (Zenkai, Assimilation, Absorption, Vital Drain…; for Saiyans also hide/show the tail), Namekian **Regeneration**, **Fusion**, **Limit Release**, **Ki Weapons**, and **Ki Actions** (Aura, Friendly Fist, Ki Protection, Ki Infusion). |

- **Forms:** click a form to **select** it as your next transformation (then charge it with **G**); **double-click** to transform instantly.
- **Limit Release:** pick a maximum Power Release (5% steps, up to your max). Charging stops at that limit. Click it again while a limit is active to remove it. You can also hover it and use the **mouse wheel** to raise or lower the limit by 5%.
- **Search Fly / Combat Fly:** switch your [[flight mode|Abilities]] (same as **Alt + F**).
- **Flight Speed:** cap your flight speed between 5% and 100% (5% steps); the cap also slows rising and descending. Click it again to go back to 100%, or hover it and use the **mouse wheel**.
- **Mode Lock:** remembers the flight mode you chose. When taking or dealing damage forces you from Search Fly into Combat Fly, you're switched back to your chosen mode as soon as the Combat Fly lock ends (see `combatFly*` in [[Combat|Combat]]).
- When a category has more than 5 entries, the last slot becomes **More**: it opens a list where you can **drag entries to reorder them**. Your order is saved in `config/dragonminez/radial_layout.json`.
- Addons can add their own slices to the two free slots of the wheel.

---

## NPC dialogue

**Right-click** a master or a quest NPC to talk to them. The dialogue opens as a band across the bottom of the screen — the NPC on the left, their line in the middle, your options on the right — and gathers everything that NPC offers in one menu: **Quests** (in story order: accept, turn in, see why a quest is still locked, look back at the ones you completed), **Skills**, **Train** (Shadow Clone and the master's minigame), the NPC's **services** (healing, Senzu Beans, weights, revive…) and **Tournament** for the tournament hosts.

- Options you can't use yet stay visible but locked — hover them to see why. Cooldowns show a live timer.
- Click an option, or use **↑/↓** + **Enter**, or the number keys **1–9**. **Space/Enter** or a click on the text shows the whole line at once.
- **Back** (or **Backspace** / right click) goes up one page, **Close** or **Esc** leaves.

What each NPC offers is listed on [[Masters|Masters]].

---

Related: [[Controls|Controls]] · [[HUD and HUD Editor|HUD-and-HUD-Editor]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Skills & Abilities|Abilities]] · [[Sagas|Sagas]] · [[Transformations & Mastery|Transformations-and-Mastery]] · [[Commands|Commands]]
