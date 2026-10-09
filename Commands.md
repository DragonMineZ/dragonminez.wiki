# Commands

DMZ's in-game commands. Most require operator/permission level — see [[Permissions|Permissions]] for who can run what.

> In the examples, `@s` = yourself, `@p` = nearest player, or use a player's name/selector. Unless noted, `[targets]` is **optional and defaults to yourself**, and always comes **last**.

## Core stat / progression commands

| Command | Syntax | Example |
| :-- | :-- | :-- |
| **`/dmzstats`** | `set\|add\|remove <STR\|SKP\|RES\|VIT\|PWR\|ENE\|ALL> <amount\|min\|max> [targets]` · `relocate [targets]` · `reset [targets] [keepPercentage] [keepSkills]` — `min` = 0, `max` = the server's `maxValue` stat cap | `/dmzstats set STR max @s` |
| **`/dmzpoints`** | `set\|add\|remove <amount> [targets]` — **Training Points only** (Attribute Points come from Attributes rewards and `/dmzstats relocate`) | `/dmzpoints add 10000 @s` |
| **`/dmzbonus`** | `add <STR\|SKP\|DEF\|STM\|VIT\|PWR\|ENE\|ALL> <+\|-\|*> <value> <bonusName> [applyMultipliers] [targets]` · `remove <stat> <bonusName> [targets]` · `clear <stat\|ALL> [targets]` — note: bonus stat keys are **DEF/STM**, not RES (they don't exactly match `/dmzstats`' core keys) | `/dmzbonus add STR + 500 eventbuff true @s` |
| **`/dmzform`** | `set <form> <level> [targets]` · `set all <level> [targets]` (sets **every** form and stack-form skill to that level) · `add <form> [targets]` (sets level 1) · `remove <form> [targets]` | `/dmzform set all 5 @s` |
| **`/dmzclass`** | `<class> [targets]` — sets a player's [[Player Classes|Player-Classes]] (fully positional, no `set` literal). `<class>` must be one your race actually offers (tab-completes to the classes of all loaded races); stat multipliers are re-applied on change. | `/dmzclass tank @s` |
| **`/dmzmastery`** | `set\|add <targetPlayer> <group> <form> <value>` · `set\|add <targetPlayer> current form\|stack <value>` · `set\|add <targetPlayer> ALL form\|stack\|all <value>` — **the target is required** (no self-default) and comes **right after `set`/`add`**, before the group/form. `<group>` tab-completes the target's race form groups plus every stack-form group. | `/dmzmastery set Steve current form 100` |
| **`/dmzskill`** | `set <skill\|all> <level> [targets]` · `add <skill\|all> [targets]` (level 1) · `remove <skill\|all> [targets]` — only "plain" skills (not ki/strike/evasion techniques, forms or stack forms). `all` applies to every plain skill at once (`add all` sets all of them to level 1). | `/dmzskill add ki_control @s` |
| **`/dmztech`** | `add\|remove <technique\|all> [targets]` · `experience add\|set\|remove <technique> <amount> [targets]` — covers ki, strike **and evasion** techniques; `all` adds/removes every predefined technique (techniques you already own are left untouched by `add all`) | `/dmztech add kamehameha @s` |
| **`/dmzcooldowns`** | `<slot 1-8> <cooldown> [targets]` — sets the remaining cooldown of the ki/strike technique equipped in that hotbar slot. Value is in **ticks** (20 ticks = 1 second); `0` clears it so the technique can fire immediately. Fails if the slot is empty. | `/dmzcooldowns 1 0 @s` |
| **`/dmzracial`** | `reset [targets]` — wipes a player's racial-skill progress (racial stat bonuses, Namekian assimilations, Majin absorptions, Cell Jr. (despawned), Zenkai uses and racial cooldowns) · `reply accept\|reject` — answer a pending Namekian **Assimilation** request sent to you (anyone can use it) | `/dmzracial reset @s` |
| **`/dmzalignment`** | `set <0-100> [targets]` · `add <amount> [targets]` · `remove <amount> [targets]` | `/dmzalignment set 100 @s` |
| **`/dmztail`** | `grow [targets]` · `cut [targets]` | `/dmztail grow @s` |
| **`/dmzhair`** | `resync [targets]` (re-sends appearance to nearby clients — fixes desynced/invisible hair) · `reset [targets]` (restores the race's default hair type/color and clears every custom hair style) | `/dmzhair reset @s` |
| **`/dmzweight`** | `<turtle_shell\|workout_weights\|piccolo_cape> <weight>` (self only, no `[targets]`) · bare `<weight>` defaults to `workout_weights` | `/dmzweight turtle_shell 500` |

### Resetting a character without losing stats

`/dmzstats` has two different "reset" tools — pick the right one depending on what you actually want to keep:

- **`/dmzstats relocate [targets]`** — a pure **stat respec**. It sets STR/SKP/RES/VIT/PWR/ENE back down to the race's base starting values and refunds every point you'd invested above that as **pending attribute points**, so you lose nothing — you just get to redistribute them from scratch. Nothing else (forms, skills, quests, techniques, master relationships) is touched.
- **`/dmzstats reset [targets] [keepPercentage] [keepSkills]`** — a **progress reset**. With no `keepPercentage` it wipes stats, Training Points, forms, skills, quests, techniques, cooldowns, bonus stats, master interactions and dynamic growth back to zero. To reset progress **without losing your stats**, pass `keepPercentage 100` (keeps 100% of your current STR/SKP/RES/VIT/PWR/ENE and Training Points) and `keepSkills true` (also keeps your learned skills, techniques and effects) — everything else (forms, quests, cooldowns, bonus stats, master interactions, dynamic growth) still gets cleared.

```
/dmzstats relocate @s
/dmzstats reset @s 100 true
```

## Effects, halo & revive

| Command | Syntax | Example |
| :-- | :-- | :-- |
| **`/dmzeffect`** | `give <effect> <durationSeconds\|-1> [targets]` (`-1` = permanent) · `remove <effect> [targets]` · `clear [targets]` — handles DMZ's character effects: `mightfruit`, `majin`, `mutant` (the Might Fruit and Majin power come from [[General Server|general-server]]) | `/dmzeffect give mightfruit 600 @s` |
| **`/dmzhalo`** | `on [targets]` · `off [targets]` | `/dmzhalo on @s` |
| **`/dmzrevive`** | `[targets]` (no args = revive yourself) — fully revives a dead player | `/dmzrevive @p` |

## Parties, quests & raids

| Command | Syntax | Example |
| :-- | :-- | :-- |
| **`/dmzparty`** | `invite <player>` · `accept [confirm]` · `reject` · `leave` · `list` · `kick <player>` · `disband` · `pvp` — no args lists your party. Nobody can join or be invited to a party while its [[tournament|Tournaments]] is underway. | `/dmzparty invite Steve` |
| **`/dmzquest`** | `list [player]` · `info <quest>` · `start\|finish\|fail\|reset <quest\|all> [player]` · `track <quest\|none> [player]` · `startsaga\|finishsaga\|resetsaga <saga\|all> [player]` · `questnpc spawn <npcId> [model] [texture]` \| `questnpc list` \| `questnpc remove` (`questnpc` needs OP level 2) — quest/saga IDs use `.` where JSON uses `:` (e.g. `saiyan_saga.1`) | `/dmzquest start saiyan_saga.1 @s` |
| **`/dmzraid`** | `start [type]` (at your position; defaults to `saiyan_assault`) · `stop` (cancels the nearest raid within 128 blocks) · `info` (state of the nearest raid) — needs OP level 2. See [[Raids|Raids]]. | `/dmzraid start saiyan_assault` |

## World bosses, tournaments, Dragon Balls & minigames

| Command | Syntax | Example |
| :-- | :-- | :-- |
| **`/dmzworldboss`** | `results` (anyone — reopens the summary of your most recent world boss fight) · `locate [boss]` (no boss = every lair) · `tp [boss]` · `reset [boss]` (despawns the boss and forgets its lair, so a new one is chosen and built) · `ready [boss]` (clears the respawn cooldown). `<boss>`: `janemba`, `turles`, `metal_cooler_core`, `tamagami_1`, `tamagami_2`, `tamagami_3`, `gomah`; without one, `tp`/`reset`/`ready` use the nearest lair in your current dimension (`janemba` if there is none). `reset` also restores the Tree of Might, Big Gete Star or Gomah's Horn Cradle in the loaded chunks. Everything except `results` needs OP level 2. See [[World Bosses|World-Bosses]]. | `/dmzworldboss locate turles` |
| **`/dmztournament`** | `ring <tournament>` — run while standing inside a tournament arena structure: saves your spot as that tournament's ring point · `cooldown clear <players> [tournament]` — clears tournament cooldowns (every tournament if none is given). Needs OP level 2. See [[Tournaments|Tournaments]]. | `/dmztournament cooldown clear @a` |
| **`/dmzdragonballs`** | `status [set]` — per set: balls placed, balls pending (generated once their chunk loads) and dragons waiting for a wish; with a set, every ball's coordinates (click to teleport) · `regenerate <set>` — tops a set back up to its configured number of copies (balls held by players aren't counted). Sets: `earth`, `namek`, plus any addon set. See [[Dragons & Wishes|Dragons-and-Wishes]]. | `/dmzdragonballs status earth` |
| **`/dmzminigame`** | `play <minigame> [targets] [masterBonus]` — opens a training minigame for the players (they need a created character; `masterBonus true` applies the master's mentor bonus) · `learn <minigame\|all> [targets]` — marks the minigame(s) as learned. Minigames: `rhythm`, `control`, `memory`, `precision`, `gravity`. See [[Training Points & Mastery|Training-Points-and-Mastery]]. | `/dmzminigame learn all @s` |

## Server / admin utility

| Command | Syntax | Example |
| :-- | :-- | :-- |
| **`/dmzlocate`** | `<structureId>` (DMZ structures; accepts `namespace:path` or bare path) — also accepts `otherworld_tournament` (the Otherworld tournament ring; only works while you're in the [[Otherworld|Dimension-Otherworld]]) | `/dmzlocate goku_house` |
| **`/dmzstructure`** | `here` — prints the structure you're standing in, its template and your position and yaw relative to it, with a **Copy NPC JSON** button · `npcs` — lists that structure's NPCs, where they are (click for a teleport command) and whether they have spawned yet. Needs `dragonminez:dmzstructure` or OP level 2. See [[NPC Placement & Alignment|NPC-Placement-and-Alignment]]. | `/dmzstructure here` |
| **`/dmzconfig`** | `<configFile> <keyOrSubtype> <rest>` — fully positional, no sub-literals; `<rest>` is a greedy string so nested keys/values are typed as-is. Needs `dragonminez:admin` or OP level 2. | `/dmzconfig general-server gameplay.tpPerHit 5` |
| **`/dmzreload`** | `[all\|config\|story\|wishes]` (no args = `all`) — `story` also reloads NPC dialogue | `/dmzreload config` |
| **`/dmzrestoreupdate`** | `[confirm]` — deletes the world's `wishes`, `sagas` and `quests` folders and regenerates them from the defaults. No args prints a warning with a clickable confirm button that expires after 15 seconds. Needs `dragonminez:admin` or OP level 2. | `/dmzrestoreupdate confirm` |
| **`/dmzdebug`** | `[target] [scope]` — **target (a player) comes before scope** when both are given; scope alone (no target) defaults target to yourself. Scope: `ALL\|STATS\|CHARACTER\|TECHNIQUES\|QUESTS` | `/dmzdebug @s STATS` |

> Type any command with no arguments in-game to see its full argument list and sub-commands.

---

Related: [[Permissions|Permissions]] · [[Gamerules|Gamerules]] · [[Stats & Attributes|Stats-and-Attributes]] · [[Effects|Effects]] · [[Reloading and updating changes|Reloading-and-updating-changes]]
