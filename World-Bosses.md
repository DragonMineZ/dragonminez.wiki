# World Bosses

World bosses are huge, persistent enemies that sleep in fixed **lairs** across DMZ's worlds. Anyone can walk in and wake them, everyone nearby fights together, and when the boss falls every fighter is ranked by **contribution** and rolls for rewards. A defeated boss comes back after an hour.

## The bosses

| Boss | Key | World | Lair | Health |
| :-- | :-- | :-- | :-- | :-- |
| **Janemba** → **Super Janemba** | `janemba` | [[Otherworld|Dimension-Otherworld]] | A ring of spikes at the very bottom of **Hell**, about 1000 blocks from the centre of the Otherworld. The **Hell Ogre** next to King Yemma tells you where. | 2,688,000 (Super Janemba: 2,940,000) |
| **Turles** | `turles` | Overworld | The clearing under the **Tree of Might** (swamps, at least 1000 blocks from 0, 0). | 15,600 |
| **Metal Cooler Core** | `metal_cooler_core` | [[Planet Namek|Dimension-Namek]] | The inner chamber of the **Big Gete Star**. | 187,200 |
| **Tamagami Number 3** | `tamagami_3` | [[Demon Realm|Dimension-Demon-Realm]] | A stone platform on the **Third Demon World**. | 936,000 |
| **Tamagami Number 2** | `tamagami_2` | Demon Realm | A stone platform on the **Second Demon World**. | 3,786,000 |
| **Tamagami Number 1** | `tamagami_1` | Demon Realm | A stone platform on the **First Demon World**. | 5,100,000 |

- **Janemba** summons Mini Janembas and turns into **Super Janemba** during the fight.
- **Turles** eats the Fruit of Might for a damage boost and uses **Kill Driver**, **Meteor Burst** and a grab.
- **Metal Cooler Core** fights from its chamber in three phases: floor lasers marked by red circles, cables that burst from purple circles and bind you (press sneak to escape), Metal Cooler guardians, a swarm of Metal Cooler copies, and a **Supernova** that you can only stop by firing beams at it and winning the power clash. Filling its overload meter exposes the Core to extra damage.
- **Tamagamis** turn into their **Powered Up** form when badly hurt. When defeated they don't die: each one drops a **Namek Dragon Ball** on its platform (Tamagami 3 → 3-star, 2 → 2-star, 1 → 1-star) and goes back to sleep for an hour.

## Lairs, waking and respawning

- Each lair's position is chosen once per world. The lair is prepared and the boss spawns when a player comes within **128 blocks** of it. Turles waits until the Tree of Might has been generated; the Tamagami lairs are searched for while players are in the Demon Realm.
- A sleeping boss **wakes up** when a survival or adventure player comes within **32 blocks** of its lair (the Metal Cooler Core only wakes for players inside its chamber; a Tamagami also wakes when you hit it). It then shows a boss bar to everyone within 64 blocks.
- If nobody is left fighting (no participant within range of the lair or the boss), the boss **goes back to sleep** at full health.
- After a boss is defeated, it **respawns after 1 hour** of game time.

Use `/dmzworldboss locate` to see where every lair is and whether its boss is alive, respawning or waiting to spawn. You can also buy maps: the **Time Patroller** in demon villages sells maps to the Tamagami lairs, and **Namekian Traders** sell a map to the Big Gete Star.

## Fighting

### Participants

Every player with a character within **150 blocks** of the boss (`contributionRange`) joins the fight. Joining puts the hidden **Revive** technique in your technique slot **4** (`reviveSlot`); whatever was there comes back when the fight ends or you leave the dimension.

### Knockouts instead of death

During a world boss fight, a lethal hit **knocks you down** instead of killing you: you drop to the ground, glow, and see a desaturated screen with the number of revives you have left. You stay down until an ally revives you.

- Each player has **3 lives** (`lives`) per fight. A life is only used when you're revived; with no lives left you can no longer be revived.
- If **every** participant is knocked out at the same time, the fight is lost: the downed players die and the boss goes back to sleep.
- If the fight ends any other way without a kill (the boss resets, `/dmzworldboss reset`…), downed players get back up and keep their lives.

### Reviving allies

Press the Revive technique's key while looking at (or locked on to) a downed ally within **6 blocks** (`reviveRange`). Hold still for **15 seconds** (`reviveCastSeconds`) — taking damage or moving more than a block cancels the cast and puts Revive on a 15 s cooldown. Several players can revive the same ally at once to get them up faster. A successful revive restores **25%** (`reviveRestoreRatio`) of the ally's health, ki and stamina and puts Revive on a **90 s** cooldown (`reviveCooldownSeconds`) for everyone who helped.

## Contribution

Your contribution is the sum of four totals, each multiplied by its weight in the config (all `1.0` by default):

| Category | What counts |
| :-- | :-- |
| **Damage dealt** | Damage to the boss and its minions (physical, strike, ki and other). |
| **Damage mitigated** | Damage blocked by your defense, by blocking, and by your ki barriers (including barriers you put on allies). |
| **Damage received** | Damage you took from the boss and its minions. |
| **Healing done** | Healing on yourself and on allies (food, Senzu Beans and the revive restore don't count). |

Your **share** is your points divided by everyone's points. During the fight, the **boss contribution** panel on your HUD shows up to 8 fighters (always including you), alternating between share and points, with bars tinted in each player's aura colour. When the boss falls the panel stays on screen for 15 seconds (`meterLingerSeconds`). You can move it with the HUD editor.

## Rewards

When the boss is defeated, everyone in range sees a victory title with their placement and share. Every contributor (with at least `minContributionShare` of the points) then rolls each reward of that boss:

- A reward with a 100% chance is **guaranteed**, and its amount (TPs, item count) scales with your points: the top contributor gets the full amount, and everyone else at least **50%** of it (`guaranteedRewardMinRatio`).
- Other rewards are rolled with their chance, boosted by your rank: **MVP +25%**, **2nd +15%**, **3rd +10%** (`rankChanceBonus`).
- A reward that teaches a predefined technique also unlocks it.

Each contributor gets a chat summary of what they received with a **[More info]** link. It opens the **results screen** (also available with `/dmzworldboss results` for 30 minutes after the fight): rank badges, a four-colour contribution bar per player (red damage, blue mitigated, orange received, green healed; hover for the breakdown), and each player's chances and received rewards. Click a player to see theirs.

### Default rewards

| Boss | Rewards |
| :-- | :-- |
| Janemba | 1,350,000 TPs · Dimension Sword (50%) · **Dimensional Warp** technique (20%) |
| Turles | 50,000 TPs · Fruit of the Tree of Might (50%) · **Kill Driver** technique (25%) · **Meteor Burst** technique (15%) |
| Metal Cooler Core | 750,000 TPs · 4 Gete Ingots · **Supernova (Cooler)** technique (20%) · each of the six Gete capsules (12% each) |
| Tamagami Number 3 | 1,500,000 TPs · Tamagami Hammer (30%) |
| Tamagami Number 2 | 2,000,000 TPs · Tamagami Trident (30%) |
| Tamagami Number 1 | 2,700,000 TPs · Tamagami Sword (30%) |

## Commands

| Command | Permission | What it does |
| :-- | :-- | :-- |
| `/dmzworldboss results` | Everyone | Opens the results screen of your last world boss fight (kept for 30 minutes). |
| `/dmzworldboss locate [boss]` | Level 2 | Without a boss: lists every lair with clickable coordinates, distance and status (alive, respawning in…, waiting to spawn). With a boss key: just that one. |
| `/dmzworldboss tp [boss]` | Level 2 | Teleports you to a lair. |
| `/dmzworldboss reset [boss]` | Level 2 | Ends the fight, removes the boss and clears its lair state and respawn timer, so the lair is set up again and the boss respawns. |
| `/dmzworldboss ready [boss]` | Level 2 | Clears the respawn timer so the boss can spawn (or wake) right away. |

`tp`, `reset` and `ready` default to `janemba` when no boss is given. Boss keys: `janemba`, `turles`, `metal_cooler_core`, `tamagami_3`, `tamagami_2`, `tamagami_1`.

## Configuration — `worldBoss` in `general-server.json`

| Key | Default | Notes |
| :-- | :-- | :-- |
| `contributionRange` | `150` | Distance from the boss within which players join the fight (min 16). |
| `audienceRefreshSeconds` | `5` | How often the list of participants is refreshed. |
| `meterLingerSeconds` | `15` | How long the HUD panel stays after the kill. |
| `damageWeight` / `mitigatedWeight` / `receivedWeight` / `healedWeight` | `1.0` | Points per point of each category. |
| `lives` | `3` | Revives each player can receive per fight. |
| `reviveSlot` | `4` | Technique slot (1–8) the Revive technique uses. |
| `reviveCastSeconds` | `15` | Revive cast time. |
| `reviveCooldownSeconds` | `90` | Cooldown after a successful revive. |
| `reviveInterruptCooldownSeconds` | `15` | Cooldown after an interrupted revive. |
| `reviveRange` | `6.0` | Max distance to a downed ally. |
| `reviveRestoreRatio` | `0.25` | Health/ki/stamina restored by a revive. |
| `knockoutTitleSeconds` | `5` | How long the knockout title stays on screen. |
| `rankChanceBonus` | `[0.25, 0.15, 0.10]` | Extra chance for the 1st, 2nd and 3rd contributors. |
| `guaranteedRewardMinRatio` | `0.5` | Minimum share of a guaranteed reward's amount. |
| `minContributionShare` | `0.0` | Minimum share (0–1) needed to get any reward. |
| `rewards` | see above | Map of boss key → list of rewards. |

Each entry in `rewards.<bossKey>` uses the same fields as a quest reward (`type`, `item`/`count`, `amount`, `skill`/`level`, `command`, `formGroup`/`formName`, `code`…, see [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests]]) plus a `chance` from `0` to `1` (default `1`):

```json
"rewards": {
  "turles": [
    { "type": "TPS", "amount": 50000, "chance": 1.0 },
    { "type": "ITEM", "item": "dragonminez:might_tree_fruit", "count": 1, "chance": 0.5 }
  ],
  "janemba": []
}
```

A boss missing from `rewards` uses its default rewards; an empty list (`"janemba": []`) disables its drops.

---

Related: [[Dimensions|Dimensions]] · [[Structures|Structures]] · [[Raids|Raids]] · [[Commands|Commands]] · [[General Server|general-server]]
