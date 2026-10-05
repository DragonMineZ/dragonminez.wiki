# Otherworld

The afterlife. When you die (with the Otherworld system enabled) you don't just respawn — your spirit travels to the Otherworld, marked with a **halo**, until you're revived. Dimension id: `dragonminez:otherworld`.

## Gravity

**Normal (×1.0)** by default (tunable in [[General Server|general-server]] / [[Gravity System|Gravity-System]]).

## Layout

The Otherworld is built in three layers, stacked from top to bottom. The sky changes as you move between them.

| Layer | Height | What's there |
| :-- | :-- | :-- |
| **Tournament clouds** | Upper cloud deck (around Y 271) | The **Otherworld Tournament grounds** (ring centre at 0, 355, −1200). |
| **Cloud realm** | Main cloud deck (around Y 112) | Where spirits arrive (0.5, 150, −44.5): **King Yemma**, **Fortuneteller Baba**, the **Grand Kai** and the **Hell Ogre**. **Snake Way** leads from here to **King Kai's Planet**, home of **King Kai** and **Toribot**. |
| **Hell** | Below the clouds (up to Y 96) | A rugged underworld of **Hell Ground**, **Hell Stone** and **Hell Deepstone**, with amethyst peaks, calcite crests and glowing froglight slopes. It's decorated with amethyst **crystal spikes**, giant **bone spines**, blackstone **thorn balls** and colourful **candy orbs** floating between Hell and the clouds. |

The cloud layers are made of **Otherworld Cloud** blocks. The Otherworld has **no ores** — it's a gameplay space, not a place to gather resources. The structures of the cloud realm (King Yemma's area, Snake Way, King Kai's Planet) come from pre-generated regions that DMZ copies into the world when the Otherworld is enabled.

### Hell

- **Red and Blue Ogres** spawn on Hell ground. They attack **Evil-aligned** players on sight, and anyone who hits them (see [[Bestiary-Hostiles|Bestiary-Hostiles]]).
- **Mini Janemba stampede:** spending a random **8 to 14 minutes** in Hell (below Y 96, survival/adventure only, never on Peaceful) sends a stampede of 20 Mini Janembas charging at you. The timer is re-rolled after each stampede and whenever you leave Hell.
- **Janemba**, a [[World Boss|World-Bosses]], sleeps in a ring of spikes at the very bottom of Hell, about 1000 blocks from the centre of the Otherworld. The **Hell Ogre** next to King Yemma tells you where to find it.

### Otherworld Tournament

Talk to the **Grand Kai** and press **Tournament** to be sent to the tournament grounds. The **Otherworld Tournament Announcer** hosts the tournament there and can send you back to the Grand Kai. The grounds are built automatically the first time the server runs with the Otherworld enabled. Until they are finished, the Grand Kai tells you how far along they are. The grounds are protected: survival players can't build or break blocks there (gamerule `allowBuildingInArenaStructures`). See [[Tournaments|Tournaments]].

`/dmzlocate otherworld_tournament` (run inside the Otherworld) gives you the ring's coordinates.

## Otherworld NPCs

| NPC | Where | What they do |
| :-- | :-- | :-- |
| **King Yemma** | Cloud realm | Sends you back to the living world (your spawn point) when you're alive or on a temporary return. |
| **Fortuneteller Baba** | Cloud realm | Grants a **temporary return** to the living world (see below). |
| **Grand Kai** | Cloud realm | Story dialogue; sends you to the Otherworld Tournament grounds. |
| **Hell Ogre** | Cloud realm | Quest NPC about Janemba; tells you where its lair is and whether it's awake. |
| **King Kai** / **Toribot** | King Kai's Planet | King Kai is a master (Good alignment needed to train with him); Toribot is an easter-egg NPC with his own dialogue — see [[Masters|Masters]]. |
| **Otherworld Tournament Announcer** | Tournament grounds | Hosts the Otherworld Tournament. |

## Purpose — death & revival

Otherworld is the backbone of DMZ's death system:

- On death you arrive at the spirit arrival point as a haloed spirit instead of respawning normally. Dead players who end up anywhere else are moved there. Creative and spectator players are never moved.
- While dead in the Otherworld you don't get hungry, and TP you earn is multiplied by `otherworldDeadTpMultiplier` (default **×2**).
- Dead players keep all their abilities (space pod, forms, techniques…).
- You can be **revived** back to the living world for good with the `revive` dragon wish or admin commands like `/dmzrevive`; the halo is managed with `/dmzhalo`. See [[Commands|Commands]] and [[Dragons & Wishes|Dragons-and-Wishes]].

### Fortuneteller Baba's temporary return

Fortuneteller Baba can send a dead player back among the living. Her revive has a cooldown after each death (`reviveCooldownSeconds`, default **180 s**).

- With `babaTemporaryRevive` **off**, Baba simply revives you (you are alive again).
- With `babaTemporaryRevive` **on** (default), you stay dead (you keep your halo) but get **`babaTempReturnSeconds`** (default **3600 s**, one hour) to walk the living world. Talk to **King Yemma** to actually travel there.
- The timer is **paused** while you are in the Otherworld or knocked out. A small panel on the HUD shows the time left, with a `(xN)` tag when it runs faster, `Paused` in the Otherworld and `KO` while knocked out.
- The timer runs **faster** in some worlds (`babaTimeMultiplierPerWorld`: Nether ×2, End ×3, Hyperbolic Time Chamber ×5, others ×1; `defaultBabaTimeMultiplier` for unlisted worlds), while you are transformed (stronger, less mastered forms drain more), and with every temporary return you use (×1.5 per extra return, capped at ×5).
- You get warnings as time runs out. When it runs out you're sent back to the spirit arrival point, and you must wait **one Overworld day** (sleeping speeds it up) before Baba can send you out again.
- During a temporary return a lethal hit **knocks you out** instead of killing you: you lose part of your remaining time, lie down for 30 seconds while slowly recovering health, ki and stamina, and nearby mobs leave you alone for a while. Sources that bypass invulnerability (such as `/kill` or the void) still kill you.
- `babaHardcoreEnabled` (default off) makes Baba's cooldown grow with every death (`babaHardcoreCooldownGrowth`, default `0.5`).

All of these keys live in the `gameplay` section of [[General Server|general-server]].

The whole system can be switched off with the **`otherworldActive`** server toggle (`worldGen` section). When it's off, deaths use vanilla respawn, the Otherworld regions aren't installed and the tournament grounds aren't built (see [[General Server|general-server]]).

## Getting there

- **Dying** with the Otherworld enabled.
- **Space Pod**, once you complete Bulma's **Otherworld Drive** sidequest (`bulma_otherworld_drive`) and the Otherworld is enabled. See [[Space Pod Destinations|Space-Pod-Destinations]].

---

Related: [[Dimensions|Dimensions]] · [[Dragons & Wishes|Dragons-and-Wishes]] · [[Commands|Commands]] · [[General Server|general-server]] · [[World Bosses|World-Bosses]] · [[Tournaments|Tournaments]]
