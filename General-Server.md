# general-server.json

`general-server.json` controls server-wide and world-wide behavior for DragonMineZ. This file matters for dedicated servers, LAN worlds, and singleplayer saves where you want tighter control over progression, world generation, racial skills, world bosses, and data storage.

This page explains every setting in the file, what each value does, and the ranges DMZ enforces when it reads them.

Location: `config/dragonminez/general-server.json`. The server sends this file to every client that joins (and again after `/dmzreload config`), so clients always use the server's values. See [[Reloading and updating changes|Reloading-and-updating-changes]].

## Note about comments

The file DMZ generates is plain JSON without comments. DMZ's parser tolerates `//` comments and ignores keys that start with `_`, `$` or `//`, but every time DMZ rewrites the file (version upgrade, `/dmzconfig`, the in-game config editor) those comments and notes are removed. Keep your notes outside the file. See [[How to JSON|How-to-JSON]].

## File overview

Top-level sections:

| Section | Purpose |
| :-- | :-- |
| `configVersion` | Version stamp used for config upgrades. Do not hand-edit. |
| `worldGen` | Structures, Dragon Ball generation, Otherworld toggle, structure distances. |
| `gameplay` | Progression, TP gain/cost, story and side-quest toggles, Otherworld revive, food recovery, relic items, fusion, party, difficulty multipliers, capsules. |
| `racialSkills` | Enables and tunes each race's racial skill (one sub-object per race). See [[Racial Skills\|Racial-Skills]]. |
| `dynamicGrowth` | Practice-based stat growth — see [[Dynamic Growth\|Dynamic-Growth]]. |
| `gravity` | Gravity per dimension, gravity training, gravity device — see [[Gravity System\|Gravity-System]]. |
| `mutant` | The Mutant lottery and its rage meter. |
| `falseSuperSaiyan` | The hidden False Super Saiyan form for Saiyans. |
| `worldBoss` | World boss contribution, knockouts, revives and rewards — see [[World Bosses\|World-Bosses]]. |
| `crafting` | What the Kikono Station copies from the template item. |
| `storage` | Player data storage backend (NBT/JSON/database). |
| `developer` | In-chat JSON problem report. |
| `hair` | Limits for the hair editor. |

**Combat is not part of this file.** Stamina, blocking/parrying, mitigation, combat flight, and ki weapon tuning live in their own file — see [[Combat|Combat]] (`config/dragonminez/combat.json`).

## configVersion

| Key | Type | Change this? |
| :-- | :-- | :-- |
| `configVersion` | String (semantic version, e.g. `"2.2.0"`) | No. DMZ compares it with the mod's config version to decide whether the file must be upgraded. See [[How to JSON\|How-to-JSON]] for what happens when it is outdated. |

## worldGen

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `generateCustomStructures` | Boolean | `true` | Enables DMZ structures in world generation. |
| `generateDragonBalls` | Boolean | `true` | Enables Dragon Ball generation and re-scattering after a wish. |
| `otherworldActive` | Boolean | `true` | Keeps Otherworld gameplay systems active. If `false`, the Otherworld isn't used and vanilla respawn applies instead. |
| `dbSpawnRange` | Integer | `1000` | Spawn radius of the built-in Earth and Namek Dragon Balls around world spawn. Clamped to `100`-`6000`. |
| `dragonBallSets` | Integer | `1` | How many copies of each built-in Earth and Namek Dragon Ball are scattered (`1`-`10`; `0` counts as `1`). |
| `structureMinDistanceFromSpawn` | Integer | `500` | Minimum distance DMZ structures spawn from world origin (always at least 16 blocks below the maximum). |
| `structureMaxDistanceFromSpawn` | Integer | `10000` | Maximum distance DMZ structures spawn from world origin (enforced minimum of `3000`). |
| `structureMinDistanceBetween` | Integer | `500` | Minimum distance kept between individual DMZ structures. |
| `structureSpacing` | Integer | `6000` | Spacing in blocks (minimum `256`) for structure sets that use the `dragonminez:wide_random_spread` placement type. None of DMZ's built-in structures use it; it is there for datapacks. |
| `structureSeparation` | Integer | `2000` | Minimum separation in blocks for the same placement type (always below the spacing). |

## gameplay

The largest section — progression, TP, story, Otherworld, food, relics, fusion, party, and difficulty tuning.

### Core progression

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `forceCharacterCreation` | Boolean | `true` | Forces new players through character creation on first login. |
| `commandOutputOnConsole` | Boolean | `true` | Also logs DMZ command output to the server console. |
| `maxLevelValueInsteadOfStats` | Boolean | `true` | `true`: `maxValue` is the **level** cap and stat points can be spread freely as long as the total stays under `maxValue × 6`. `false`: each individual stat is also capped at `maxValue`. |
| `maxValue` | Integer | `1000000` | The cap read together with `maxLevelValueInsteadOfStats` (minimum `1000`). The total of all six stats can never exceed `maxValue × 6`, and the player level runs from 1 to `maxValue` across that range. |
| `vitCurveKnee` | Number | `16000.0` | VIT value at which health per VIT point reaches the class `VIT_scaling_max` (see [[Stats and Attributes\|Stats-and-Attributes]]). Below it, the per-point scaling rises quadratically from the class minimum; above it, it stays at the maximum. |
| `defCurveKnee` | Number | `20000.0` | Same curve for DEF (`DEF_scaling_max`), used for flat damage mitigation. |
| `levelFormRequisiteEnabled` | Boolean | `true` | Enforces the minimum player level a form can require (see [[Custom Forms\|Custom-Forms]]). |
| `sagaFormRequisiteEnabled` | Boolean | `true` | Enforces the saga quest a form can require before it unlocks. Ignored when `storyModeEnabled` is `false`. |
| `multiplicationInsteadOfAdditionForMultipliers` | Boolean | `false` | `false` = form, stack form and effect multipliers stack additively (easier to balance). `true` = they multiply each other (weaker at low values, synergy-heavy at high progression). |
| `ultimateFormFixedValue` | Boolean | `false` | `false`: the Ultimate stack form adds its bonus on top of the best base form the player owns. `true`: Ultimate only uses the multiplier written in its own form file. |

### TP gain

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `tpGainMultiplier` | Number | `1.0` | Global TP multiplier (the `GLOBAL` boost below). |
| `increaseTPGainRelativeToTPCost` | Number | `0.75` | Extra TP gain that grows as stat costs rise: `1 + value × √(current stat cost / stat cost at progressionReferenceLevel)`, capped at `1 + value`. `0` disables it. Applies to every TP source except training minigames (`TRAINING`). Not applied when manual TP purchases are disabled in [[Dynamic Growth\|Dynamic-Growth]]. |
| `progressionReferenceLevel` | Integer | `10000` | Player level whose stat cost gives the full `increaseTPGainRelativeToTPCost` bonus (minimum `2`, never above `maxValue`). |
| `attributeRewardPointRatio` | Number | `0.5` | Share of an **Attributes** reward (quests, Power Boost wishes) given as Attribute Points, rounded down; the rest is given as the TP those stat points cost the player at that moment. Clamped `0`-`1`. See [[Stats and Attributes\|Stats-and-Attributes]]. |
| `tpHealthRatio` | Number | `0.25` | TP earned from a kill, scaled by the target's max health. |
| `tpPerHit` | Integer | `2` | Flat TP per successful hit. |
| `passiveTpGain` | Integer | `1` | Flat TP gained passively over time. |
| `tpPer20BlocksTraveled` | Integer | `1` | TP gained per 20 blocks traveled. |
| `tpPerBlockMined` | Integer | `1` | TP gained per block mined. |
| `tpPerItemCrafted` | Integer | `1` | TP gained per item crafted. |
| `gravityBonusEnabled` | Boolean | `true` | Enables the [[Gravity System\|Gravity-System]] TP bonus. |
| `HTCTpMultiplier` | Number | `1.75` | TP multiplier inside the Hyperbolic Time Chamber (minimum `1.0`). |
| `otherworldDeadTpMultiplier` | Number | `2.0` | TP multiplier for dead players inside the Otherworld (minimum `1.0`). |
| `storyResetTPMultiplier` | Number | `0.5` | Story quest TP rewards after a story reset wish: run 1 = 100%, run 2 = 50%, run 3 = 25%, ... Clamped to `0`-`1`; `1.0` disables the decay. |
| `kamiBlessTpMultiplier` | Number | `1.2` | TP multiplier while under Kami's Blessing (minimum `1.0`). Counts as a `POTION` boost. |
| `kamiBlessDurationSeconds` | Integer | `300` | Duration of Kami's Blessing, given by Dende to players with good alignment. |
| `kamiBlessCooldownSeconds` | Integer | `1800` | Cooldown before Dende can bless the same player again. |

### TP cost formula

```text
TotalStats = STR + SKP + RES + VIT + PWR + ENE
StatCap    = maxValue × 6
Knee       = StatCap × 0.05
Multiplier = globalTPCostMultiplier × race tpCost multiplier

Variable   = TotalStats × 1.25                                                    (TotalStats ≤ Knee)
           = Knee × 1.25 + (Knee × 1.25 / 0.7) × ((TotalStats / Knee)^0.7 − 1)   (above the knee)
BaseCost   = minTPCost + Variable
Discount   = maxTPDiscount − TotalStats      (only while TotalStats < maxTPDiscount)

FinalCost  = max(minTPCost, BaseCost × Multiplier − Discount)
```

If `dynamicGrowth.attributeTpCostMultiplier` is above `1.0`, the final cost is multiplied by it (rounded up). When `dynamicGrowth.manualTpPurchasesEnabled` is `false`, stats can't be bought with TP at all. Stat points earned through Dynamic Growth are left out of `TotalStats` unless `dynamicGrowth.growthStatsCountForTpCost` is `true`.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `globalTPCostMultiplier` | Number | `1.0` | Global multiplier on stat TP costs (minimum `0.01`). |
| `minTPCost` | Integer | `16` | Base and minimum TP cost of one stat point. |
| `maxTPDiscount` | Integer | `140` | Early-game TP discount threshold — fades out as total stats rise. |

### TP gain boosts (`tpGainBoosts`)

Controls which multiplier *sources* apply to each TP-gain *source*. Keys are TP sources (`STORY`, `PASSIVE`, `TRAVEL`, `MINED`, `CRAFTED`, `KILL`, `HIT`, `TRAINING`); values are lists of boosts. DMZ writes them in upper case; lower-case names are accepted too.

| Boost | Multiplier it applies |
| :-- | :-- |
| `CLASS` | The player class TP multiplier. |
| `RACIALSKILL` | The Frost Demon racial TP boost (`racialSkills.frostdemon.tpBoost`). |
| `HTC` | `HTCTpMultiplier` inside the Hyperbolic Time Chamber. |
| `OTHERWORLD` | `otherworldDeadTpMultiplier` for dead players in the Otherworld. |
| `GRAVITY` | Gravity training bonus (only if `gravityBonusEnabled`). |
| `WEIGHTS` | Weighted equipment bonus. |
| `GLOBAL` | `tpGainMultiplier`. |
| `POTION` | TP effects, including Kami's Blessing. |
| `MUTANT` | `mutant.tpGainMultiplier` for Mutant players. |
| `DIFFICULTY` | The Easy/Hard TP multiplier of the player's story difficulty. |

Default (generated) value — every source gets every boost except `DIFFICULTY`, which only applies to `STORY` (quest rewards):

```json
"tpGainBoosts": {
  "STORY":    ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT", "DIFFICULTY"],
  "PASSIVE":  ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "TRAVEL":   ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "MINED":    ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "CRAFTED":  ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "KILL":     ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "HIT":      ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"],
  "TRAINING": ["CLASS", "RACIALSKILL", "HTC", "OTHERWORLD", "GRAVITY", "WEIGHTS", "GLOBAL", "POTION", "MUTANT"]
}
```

Boosts stack additively: `1 + Σ(boost − 1)`, plus the `increaseTPGainRelativeToTPCost` bonus, which applies to every source except `TRAINING`. Each TP gain is boosted once. `STORY` covers TP that doesn't come from one of the other sources: `TPS` quest rewards, raid and tournament rewards, TP wishes and similar lump sums. The TP half of an `ATTRIBUTES` reward or wish is computed from the player's stat cost and is never boosted. Remove a boost from a source's list to stop that multiplier from applying to it (e.g. remove `GRAVITY` from `MINED` if you don't want mining TP boosted by gravity training). A source that is present with an empty list (`"MINED": []`) gets no boosts at all; a source missing from the map uses its default list.

### Story & side quests

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `storyModeEnabled` | Boolean | `true` | Master toggle for sagas. See [[Custom Quests, Sagas & Sidequests\|Custom-Quests-Sagas-and-Sidequests]]. |
| `createDefaultSagas` | Boolean | `true` | Generates DMZ's default sagas and saga quests in the world save if they're missing (needs `storyModeEnabled`). |
| `sideQuestsEnabled` | Boolean | `true` | Master toggle for side quests. |
| `createDefaultSideQuests` | Boolean | `true` | Generates DMZ's default side quests if they're missing. |
| `autoUpdateQuests` | Boolean | `true` | Upgrades DMZ's default quest, saga and side-quest files in the world save when a new DMZ version changes them, keeping your edits. `false` = default files are only written when missing. See [[Reloading and updating changes\|Reloading-and-updating-changes]]. |
| `defaultQuestPartyMultiplier` | Number | `1.45` | Party-size difficulty multiplier for quest objectives (clamped `1.0`-`5.0`). |

### Otherworld and Baba's revive

With the Otherworld active, a dead player is sent to the Otherworld. Baba can send them back to the living world for a limited time (temporary revive); King Yemma teleports them back when they are alive or temporarily revived. See [[Dimension: Otherworld|Dimension-Otherworld]].

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `reviveCooldownSeconds` | Integer | `180` | Time after death before Baba can revive the player. |
| `babaTemporaryRevive` | Boolean | `true` | `true`: Baba grants a timed return — the player keeps the halo and walks the living world until the timer runs out. `false`: Baba fully revives the player. |
| `babaTempReturnSeconds` | Integer | `3600` | Length of a temporary return (minimum `1`). The timer pauses in the Otherworld and while knocked out, and each new temporary return drains faster (up to 5×). Lethal hits during a temporary return knock the player out and cut the timer instead of killing them. |
| `babaTimeMultiplierPerWorld` | Map (dimension id -> number) | see below | How fast the temporary-return timer drains in each dimension. Active forms also drain it faster. |
| `defaultBabaTimeMultiplier` | Number | `1.0` | Drain speed for dimensions not listed above. |
| `babaHardcoreEnabled` | Boolean | `false` | If `true`, each death makes the next revive cooldown longer. |
| `babaHardcoreCooldownGrowth` | Number | `0.5` | With hardcore on: cooldown = `reviveCooldownSeconds × (1 + growth × (deaths − 1))`. |

Default `babaTimeMultiplierPerWorld`:

```json
"babaTimeMultiplierPerWorld": {
  "minecraft:overworld": 1.0,
  "minecraft:the_nether": 2.0,
  "minecraft:the_end": 3.0,
  "dragonminez:namek": 1.0,
  "dragonminez:time_chamber": 5.0,
  "dragonminez:sacredkaiplanet": 1.0
}
```

### Senzu

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `senzuCooldownTicks` | Integer | `240` | Cooldown between Senzu Bean uses (also used by the Medi-Bug ant). |
| `senzuGiftCooldownTicks` | Integer | `18000` | Cooldown for the periodic Senzu "gift". |
| `senzuGiftAmount` | Integer | `5` | How many Senzu Beans are gifted per cycle. |

### Food restoration (`food`)

Any food item's normal hunger/saturation restoration also restores a proportional slice of health, ki and stamina:

```json
"food": {
  "minHungerPoints": 2,
  "maxHungerPoints": 20,
  "minSaturationPoints": 0.4,
  "maxSaturationPoints": 2.0,
  "healthPercentageRecoveredPerHungerPoint": 0.01,
  "kiPercentageRecoveredPerHungerPoint": 0.01,
  "staminaPercentageRecoveredPerHungerPoint": 0.02,
  "healthPercentageRecoveredPerSaturationPoint": 0.001,
  "kiPercentageRecoveredPerSaturationPoint": 0.001,
  "staminaPercentageRecoveredPerSaturationPoint": 0.004,
  "blacklistedNamespaces": [],
  "blacklistedItems": []
}
```

| Field | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `minHungerPoints` / `maxHungerPoints` | Integer | `2` / `20` | Food that restores fewer hunger points than the minimum gives no hunger-based recovery; anything above the maximum counts as the maximum. |
| `minSaturationPoints` / `maxSaturationPoints` | Number | `0.4` / `2.0` | Same rule for the food's saturation modifier. |
| `healthPercentageRecoveredPerHungerPoint` | Number | `0.01` | Fraction of max health restored per hunger point. |
| `kiPercentageRecoveredPerHungerPoint` | Number | `0.01` | Fraction of max ki restored per hunger point. |
| `staminaPercentageRecoveredPerHungerPoint` | Number | `0.02` | Fraction of max stamina restored per hunger point. |
| `healthPercentageRecoveredPerSaturationPoint` | Number | `0.001` | Fraction of max health restored per saturation point. |
| `kiPercentageRecoveredPerSaturationPoint` | Number | `0.001` | Fraction of max ki restored per saturation point. |
| `staminaPercentageRecoveredPerSaturationPoint` | Number | `0.004` | Fraction of max stamina restored per saturation point. |
| `blacklistedNamespaces` | List of strings | `[]` | Mod namespaces (e.g. `"farmersdelight"`) whose food is excluded from this recovery. |
| `blacklistedItems` | List of strings | `[]` | Specific item ids (e.g. `"minecraft:golden_apple"`) excluded from this recovery. |

### Relic items (Might Fruit, Majin, Sacred Water, Demon Eye)

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `mightFruitPower` | Number | `1.2` | Might Fruit effect multiplier. |
| `majinPower` | Number | `1.3` | Majin power-effect multiplier. |
| `sacredWaterMultiplier` | Number | `1.1` | Permanent all-stats multiplier from drinking Sacred Water (once per character). Clamped `1.0`-`100.0`. |
| `demonEyeMultiplier` | Number | `1.5` | All-stats multiplier while wearing the Demon Eye. Clamped `1.0`-`100.0`. |
| `demonEyeKiDrainPercent` | Number | `0.02` | Fraction of max ki drained per second while worn. |
| `demonEyeHealthDrainPercent` | Number | `0.02` | Fraction of max health drained per second once ki runs out (never below 1 health). |
| `demonEyeAlignmentLossIntervalSeconds` | Integer | `10` | Every this many seconds the wearer loses 1 alignment. `0` disables it. |
| `demonEyeMaxGrowth` | Number | `0.5` | How much the wearer grows in size (`0.5` = up to 50% bigger). |
| `demonEyeGrowthSeconds` | Integer | `300` | Time to reach the full size while wearing it. |
| `demonEyeBackHitsToRemove` | Integer | `3` | Melee hits from behind that knock the Demon Eye off. `0` disables it. |
| `demonEyeBackHitWindowSeconds` | Integer | `10` | Time window in which those hits must land. |

### Fusion

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `metamoruFusionThreshold` | Number | `0.5` | Stat threshold used by Metamoru fusion eligibility. |
| `fusionBoosts` | String list | `["STR", "SKP", "PWR"]` | Stats boosted by fusion. |
| `fusionDurationSeconds` | Integer | `900` | Fusion duration. |
| `fusionCooldownSeconds` | Integer | `1800` | Cooldown before fusing again. |

See [[Fusions|Fusions]].

### Capsules (`capsules`)

Stat capsule items grant stat points to the stat(s) configured here.

```json
"capsules": {
  "statSeparator": ", ",
  "values": {
    "<CAPSULE_TYPE>": { "stats": "STR, PWR", "points": 5 }
  }
}
```

| Field | Type | Notes |
| :-- | :-- | :-- |
| `statSeparator` | String | Separator used when a capsule lists multiple stats. |
| `values` | Map (capsule type -> `{ stats, points }`) | Per capsule type: which stat(s) it boosts, and how many points it grants (default `5`). |

### Party

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `partyMaxMembers` | Integer | `-1` | Max party size (`-1` = unlimited). |
| `partyMaxLevelGap` | Integer | `500` | Max level difference allowed between party members (`-1` = unlimited). |
| `partyTpShareRatio` | Number | `0.5` | Fraction of TP shared with party members (clamped `0`-`10`). Members only receive it in the same dimension and within the earner's Instant Transmission range. |
| `enemyHealthPerPartyPlayer` | Number | `1.25` | Enemy HP multiplier per additional party member. |
| `enemyDamagePerPartyPlayer` | Number | `1.1` | Enemy damage multiplier per additional party member. |
| `partyMarkerRange` | Integer | `2000` | Maximum distance (blocks, same dimension) at which party members' on-screen markers are shown. |

### Teleportation

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `instantTransmissionPlayerRangePerLevel` | Integer | `200` | Instant Transmission range (blocks) granted per Instant Transmission skill level. Also limits party TP sharing. |

### Difficulty multipliers

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `easyModeHPMultiplier` | Number | `0.75` | Enemy HP multiplier on Easy. |
| `easyModeDamageMultiplier` | Number | `0.5` | Enemy damage multiplier on Easy. |
| `easyModeTPMultiplier` | Number | `1.25` | TP gain multiplier on Easy (the `DIFFICULTY` boost). |
| `easyModeQuestRewardMultiplier` | Number | `1.0` | Quest reward multiplier on Easy. |
| `hardModeHPMultiplier` | Number | `2.0` | Enemy HP multiplier on Hard. |
| `hardModeDamageMultiplier` | Number | `1.5` | Enemy damage multiplier on Hard. |
| `hardModeTPMultiplier` | Number | `1.25` | TP gain multiplier on Hard. |
| `hardModeQuestRewardMultiplier` | Number | `1.25` | Quest reward multiplier on Hard. |

Normal difficulty always uses `1.0`. These apply to the story difficulty each player chooses, and to the enemies spawned for that player's quests.

### Cosmetics

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `helmetsThatKeepHair` | List of item ids | `["dragonminez:invencible_armor_helmet", "dragonminez:invencible_blue_armor_helmet"]` | Helmets that don't hide the player's hair when worn. |
| `pixelTattooPaintingEnabled` | Boolean | `true` | Allows custom painted tattoos. `false` hides the custom tattoo option in character customization, stops painted tattoos from being drawn and keeps players from uploading new ones; the shipped tattoos still work. |

## racialSkills

Enables and tunes race-specific racial skills (see [[Racial Skills|Racial-Skills]]). Each race has its own sub-object. Files from older versions that still use the old flat keys (`saiyanZenkaiAmount`, `majinAbsoprtionSkill`, ...) are converted to this layout automatically when the file is upgraded.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enableRacialSkills` | Boolean | `true` | Global on/off switch for every racial skill. |

Ratios below are fractions (`0.25` = 25%).

### Human (`human`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables the Human racial skill. |
| `techniqueXpBonus` | `0.35` | Fast Learner: techniques gain this much more experience. |
| `adrenalineThreshold` | `0.25` | Adrenaline triggers when health drops to this fraction or below (it re-arms once health is back above it). |
| `adrenalineSeconds` | `15` | Adrenaline duration. |
| `adrenalineDamageReduction` | `0.30` | Damage reduction during Adrenaline. |
| `adrenalineAttackSpeed` | `0.25` | Attack speed bonus during Adrenaline. |
| `adrenalineMoveSpeed` | `0.25` | Movement speed bonus during Adrenaline. |
| `adrenalineCooldownSeconds` | `180` | Adrenaline cooldown. |
| `androidBarrierEnabled` | `true` | Enables the Absorption Barrier for Androids (Humans upgraded by Dr. Gero). |
| `androidBarrierMaxSeconds` | `10` | Maximum time the barrier can be held. |
| `androidBarrierCooldownSeconds` | `30` | Cooldown after releasing the barrier. |
| `androidBarrierBrokenCooldownSeconds` | `180` | Cooldown after the barrier shatters. |
| `androidBarrierKiConversion` | `0.50` | Fraction of an absorbed ki blast's damage restored as ki. |
| `androidBarrierSurgeOverflow` | `0.50` | Overflowing max ki by this fraction triggers a Ki Surge. |
| `androidBarrierBreakOverflow` | `0.75` | Overflowing max ki beyond this fraction shatters the barrier; the excess backfires as damage. |
| `androidBarrierSize` | `2.6` | Barrier size. |
| `androidKiRegenMultiplier` | `2.0` | Ki regeneration multiplier for Androids. |

### Saiyan (`saiyan`) — Zenkai

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables Zenkai. |
| `minLevel` | `100` | Minimum player level for Zenkai to trigger. |
| `cooldownSeconds` | `900` | Zenkai cooldown. |
| `knockoutSeconds` | `10` | Time the Saiyan stays down (invulnerable) after a Zenkai. |
| `knockoutHealthRegen` | `0.40` | Health recovered over the knockout. |
| `knockoutStaminaRegen` | `0.80` | Stamina recovered over the knockout. |
| `knockoutEnergyRegen` | `0.80` | Ki recovered over the knockout. |
| `overkillThreshold` | `1.0` | A lethal blow that dealt more than this fraction of max health doesn't trigger Zenkai. |
| `peakWindowSeconds` | `10` | Window in which the hardest hit taken is remembered for the boost size. |
| `maxBuffHitRatio` | `0.25` | Hits of at least this fraction of max health give the full boost. |
| `minBuffPct` / `maxBuffPct` | `0.01` / `0.10` | Stat boost range, scaled by the hardest hit. |
| `permanentMaxBuffs` | `3` | How many full-strength boosts are permanent. Any other boost is temporary. |
| `tempBuffMinSeconds` / `tempBuffMaxSeconds` | `120` / `240` | Duration range of a temporary boost. |
| `releaseBonusPerZenkai` | `0.05` | Limitless Power: each full-strength Zenkai raises the Power Release limit by this much. |
| `releaseBonusCap` | `0.15` | Maximum total Power Release bonus. |
| `buffStats` | `["STR", "SKP", "PWR"]` | Stats boosted by Zenkai. |

### Namekian (`namekian`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables Assimilation and Regeneration. |
| `assimilationAmount` | `4` | Maximum number of assimilations. The latest one is lost on death. |
| `assimilationCooldownSeconds` | `600` | Assimilation cooldown. |
| `assimilationHealthRegen` | `0.35` | Health healed when assimilating. |
| `assimilationStatBoost` | `0.075` | Fraction of the Namekian's own stats permanently gained per assimilation. |
| `assimilationBoosts` | `["STR", "SKP", "PWR"]` | Stats boosted by assimilation. |
| `assimilationOnNamekNpcs` | `true` | Also allows assimilating Namekian warriors, traders and Piccolo (otherwise only Namekian players). |
| `assimilationRequestTimeoutSeconds` | `30` | Time a target player has to accept the request (knocked-down players are assimilated without asking). |
| `regenChannelSeconds` | `3` | Regeneration channel time. |
| `regenHealthRatio` | `0.25` | Health recovered over the channel. |
| `regenEnergyCost` / `regenStaminaCost` | `0.30` / `0.20` | Ki and stamina spent by Regeneration. |
| `regenCooldownSeconds` | `45` | Regeneration cooldown (half if interrupted by damage). |
| `waterRegenBonus` | `0.25` | Water Affinity: regeneration bonus while underwater or after drinking a potion. |
| `waterRegenSeconds` | `5` | Duration of that bonus. |

### Frost Demon (`frostdemon`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables the Frost Demon racial skill. |
| `tpBoost` | `1.25` | Prodigious Strength TP multiplier (the `RACIALSKILL` boost). |
| `masteryGainBonus` | `0.25` | Forms gain this much more mastery. |
| `kiTechniqueResistance` | `0.125` | Damage reduction against ki techniques. |
| `strikeTechniqueResistance` | `0.05` | Damage reduction against strike techniques. |
| `reserveChargeReleaseThreshold` | `25` | Power Reserve charges only while Power Release is at or below this value. |
| `reserveMaxRatio` | `0.50` | Reserve size as a fraction of max ki. |
| `reserveFullChargeSeconds` | `30` | Time to fill the reserve. |
| `reserveDurationSeconds` | `10` | How long a full reserve feeds a form (transformed at 100% Power Release): no ki upkeep and stronger form bonuses. |
| `reserveFormBonus` | `0.15` | Form bonus increase while the reserve feeds the form. |
| `reserveChargeForms` | `["second", "third", "final"]` | Forms (besides base) in which the reserve can charge. |

### Bio-Android (`bioandroid`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables the Bio-Android racial skill. |
| `cooldownSeconds` | `180` | Vital Drain cooldown. |
| `drainRatio` | `0.25` | Total fraction of the target's max health drained by Vital Drain. |
| `drainTpRatio` | `0.50` | TP gained (Imperfect form) when Vital Drain kills the target, relative to the drained health. |
| `explodeChargeSeconds` | `5` | Self-Destruct hold time (Semi-Perfect form). |
| `explodeRevertSeconds` | `4` | Time the swelling takes to revert when the charge is released early. |
| `explodeDamageRatio` | `5.0` | Explosion damage at the center, as a multiple of the user's max health (less farther away). |
| `explodeRadius` | `36` | Explosion radius in blocks. |
| `explodeKillsUser` | `false` | `true`: the explosion kills the user. `false`: the user survives, knocked down. |
| `explodeKnockdownSeconds` | `30` | Knockdown duration when the user survives. |
| `explodeCooldownSeconds` | `600` | Self-Destruct cooldown. |
| `cellJrMax` | `3` | Cell Jr. per player at a time (Perfect form). |
| `cellJrStatRatio` | `0.20` | Cell Jr. health and damage relative to the owner. |
| `cellJrOwnerPenalty` | `0.10` | Owner stat reduction per living Cell Jr. |
| `cellJrChargeCooldownSeconds` | `240` | Recharge time of a destroyed Cell Jr.'s slot. |
| `cellJrLeashRange` | `64` | A Cell Jr. farther than this from its owner disappears. |
| `cellJrGlobalCap` | `30` | Maximum Cell Jr. alive on the whole server. |

### Majin (`majin`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables Absorption. |
| `absorptionAmount` | `3` | Maximum number of absorptions. All are lost on death. |
| `absorptionCooldownSeconds` | `600` | Absorption cooldown. |
| `absorptionHealthRegen` | `0.30` | Health healed when absorbing. |
| `absorptionStatCopy` | `0.04` | Fraction of the target's stats gained (mobs use their max health). |
| `absorptionBoosts` | `["STR", "SKP", "PWR"]` | Stats boosted by absorption. |
| `absorptionOnMobs` | `true` | Also allows absorbing mobs (otherwise only players). |
| `slotEjectCooldownSeconds` | `300` | Ejecting an absorption locks its slot for this long. |
| `foodHealBonus` | `0.25` | Sweet Tooth: food heals this much more. |
| `kiHealDealtBonus` | `0.25` | Healing ki techniques used by a Majin heal this much more. |
| `kiHealReceivedBonus` | `0.25` | Majins receive this much more healing from ki techniques. |
| `healTechniqueCostReduction` | `0.10` | Healing techniques cost this much less ki. |
| `healTechniqueCooldownReduction` | `0.10` | Healing techniques recharge this much faster. |

### Glind (`glind`)

| Key | Default | What it does |
| :-- | :-- | :-- |
| `enabled` | `true` | Enables the Glind racial skill. |
| `divineKi` | `true` | Ki Sense, Scouters and Instant Transmission can't find a Glind unless the seeker has unlocked a God Form or is under Kami's Blessing. |
| `meditationDodgeMultiplier` | `1.5` | Multiplier on the Meditation dodge chance against melee. |
| `regenMultiplier` | `1.25` | Health, ki and stamina regeneration multiplier. |
| `healingReductionBase` | `0.20` | Healing reduction applied for 6 seconds to players the Glind hits. |
| `healingReductionStackEfficiency` | `0.5` | Effectiveness of the Glind's Healing Reduction skill and enchantment on top of the base (the total is capped at 40%). |
| `evilAttackerMaxAlignment` | `25` | A Glind at or below this alignment... |
| `goodTargetMinAlignment` | `60` | ...deals bonus damage to players at or above this alignment. |
| `goodAttackerMinAlignment` | `75` | A Glind at or above this alignment... |
| `evilTargetMaxAlignment` | `40` | ...deals bonus damage to players at or below this alignment. |
| `playerDamageBonus` | `0.10` | Bonus damage against players of the opposite alignment. |
| `frostDemonDamageBonus` | `0.15` | Same bonus against Frost Demons (replaces `playerDamageBonus`). |
| `majinDamageBonus` | `0.05` | Same bonus against Majins (replaces `playerDamageBonus`). |
| `npcDamageBonus` | `0.075` | Bonus damage against any non-player target. |

## mutant

The `mutant` block controls a periodic server-wide lottery: every interval, a handful of players are rolled for a chance to become a **Mutant**. Mutants get TP and mastery multipliers and a rage meter that lets them use the forms of the `legendaryGroupName` group, even without owning them, while the meter is full or active.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enabled` | Boolean | `true` | Master toggle. |
| `rollIntervalMinutes` | Integer | `30` | Minutes between lottery rolls (minimum `1`). |
| `playersPerRoll` | Integer | `1` | Players considered per roll. |
| `chance` | Number | `0.20` | Chance (`0`-`1`) a considered player becomes Mutant. |
| `maxHolders` | Integer | `1` | Max concurrent Mutant holders server-wide. |
| `legendaryGroupName` | String | `"legendaryforms"` | The [[Custom Forms\|Custom-Forms]] group the rage meter gives access to. |
| `tpGainMultiplier` | Number | `1.25` | TP multiplier while Mutant (the `MUTANT` boost). |
| `masteryGainMultiplier` | Number | `1.50` | Form mastery gain multiplier while Mutant. |
| `rageBorrowedFormBonus` | Number | `0.5` | A legendary form the Mutant doesn't own (borrowed through the rage meter) is worth the player's best unlocked non-legendary form (with its mastery) plus this much on each stat bonus (scaled per stat like the legendary form), capped at the legendary form at full mastery. Minimum `0`. |
| `powerBonusBoostWithSkill` | Number | `0.33` | An owned legendary form gets its bonus raised by this fraction while rage is active. |
| `keepMutantOnDeath` | Boolean | `false` | If `false`, dying removes Mutant status. |
| `rage` | Object | see below | Rage meter tuning. |

### mutant.rage

The meter fills from damage dealt to worthy targets and damage taken. A full meter while in a legendary-group form starts the active phase, which drains it; when it empties, a borrowed form is reverted. Out of combat it drains on its own. Death resets it.

| Key | Default | What it does |
| :-- | :-- | :-- |
| `gainPerDealtHealthFraction` | `60.0` | Rage gained per full health bar of damage dealt (proportional to the fraction removed). |
| `gainPerReceivedHealthFraction` | `150.0` | Rage gained per full health bar of damage taken. |
| `maxGainPerHit` | `25.0` | Maximum rage from a single hit. |
| `significantTargetHealthRatio` | `0.10` | Damage dealt only counts against players or mobs whose max health is at least this fraction of the attacker's. |
| `significantDamageTakenRatio` | `0.01` | Damage taken only counts when it is at least this fraction of max health. |
| `varietyBonusPerStep` | `0.25` | Extra gain for each change of attack type (melee, strike, ki). |
| `varietyMaxSteps` | `4` | Maximum variety steps. |
| `varietyWindowSeconds` | `4.0` | Time window for an attack-type change to count. |
| `activeDurationSeconds` | `10.0` | How long a full meter lasts once active. |
| `activeGainMultiplier` | `0.35` | Gain multiplier while active. |
| `fullIdleSeconds` | `15.0` | Out-of-combat time before a full meter starts draining. |
| `partialIdleSeconds` | `8.0` | Out-of-combat time before a partial meter starts draining. |
| `idleDrainSeconds` | `3.0` | Time for an idle meter to drain completely. |

## falseSuperSaiyan

A hidden Saiyan form that can't be bought or selected: it is granted by a rage meter that charges while a Saiyan without Super Saiyan is badly hurt, and it ends when the meter empties. Mutants never get it (the Mutant rage meter takes priority).

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enabled` | Boolean | `true` | Master toggle. |
| `groupName` | String | `"falseform"` | Form group of the False Super Saiyan form. |
| `formName` | String | `"falsesupersaiyan"` | Form name inside that group. |
| `minLevel` | Integer | `100` | Minimum player level to charge it. |
| `maxLevel` | Integer | `200` | The player level must be below this value. |
| `healthThreshold` | Number | `0.25` | The meter only charges at or below this fraction of max health. |
| `requireZenkaiSpent` | Boolean | `false` | If `true`, it only charges while Zenkai is on cooldown or after all permanent Zenkai boosts are used. |
| `gainPerDealtHealthFraction` | Number | `60.0` | Meter gained per full health bar of damage dealt to worthy targets. |
| `gainPerReceivedHealthFraction` | Number | `150.0` | Meter gained per full health bar of damage taken. |
| `maxGainPerHit` | Number | `25.0` | Maximum meter from a single hit. |
| `significantTargetHealthRatio` | Number | `0.10` | Worthy-target rule, as in `mutant.rage`. |
| `significantDamageTakenRatio` | Number | `0.01` | Minimum damage taken that counts. |
| `activeGainMultiplier` | Number | `0.5` | Gain multiplier once transformed. |
| `idleGainPerSecond` | Number | `10.0` | Meter gained per second while the requirements are met (`0` = only hits fill it). |
| `combatGraceSeconds` | Number | `2.0` | Time after the last hit before the meter can drain. |
| `drainSeconds` | Number | `8.0` | Time to drain a full meter when the requirements are no longer met. |
| `activeDrainSeconds` | Number | `12.0` | Time to drain a full meter once transformed. |

## worldBoss

Tuning for the world boss fights (see [[World Bosses|World-Bosses]]). Contribution points are the four totals (damage dealt, damage mitigated, damage received, healing) multiplied by their weights.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `contributionRange` | Integer | `150` | Players within this range of the boss take part in the fight (minimum `16`). |
| `audienceRefreshSeconds` | Integer | `5` | How often the participant list is refreshed. |
| `meterLingerSeconds` | Integer | `15` | How long the contribution HUD stays on screen after the kill. |
| `damageWeight` | Number | `1.0` | Weight of damage dealt to the boss and its minions. |
| `mitigatedWeight` | Number | `1.0` | Weight of damage mitigated (defense, blocks, barriers). |
| `receivedWeight` | Number | `1.0` | Weight of damage received. |
| `healedWeight` | Number | `1.0` | Weight of healing done. |
| `lives` | Integer | `3` | Revives each participant can receive per fight. |
| `reviveSlot` | Integer | `4` | Technique slot (1-8) that holds the revive technique during the fight. |
| `reviveCastSeconds` | Integer | `15` | Cast time to revive a downed ally (several casters stack). |
| `reviveCooldownSeconds` | Integer | `90` | Revive cooldown after a successful revive. |
| `reviveInterruptCooldownSeconds` | Integer | `15` | Revive cooldown after the cast is interrupted. |
| `reviveRange` | Number | `6.0` | Range to start a revive. |
| `reviveRestoreRatio` | Number | `0.25` | Health, ki and stamina restored by a revive. |
| `knockoutTitleSeconds` | Integer | `5` | Duration of the knockout title. |
| `rankChanceBonus` | Number list | `[0.25, 0.15, 0.10]` | Drop chance bonus for the 1st, 2nd and 3rd best contributors. |
| `guaranteedRewardMinRatio` | Number | `0.5` | Guaranteed rewards (`chance` 1.0) scale from this fraction up to 100% with the player's points compared to the best player. |
| `minContributionShare` | Number | `0.0` | Minimum share of total points needed to receive rewards. |
| `rewards` | Map (boss key -> reward list) | see below | Rewards per boss. |

Each reward entry uses the same fields as a quest reward (`type`, `item`/`count`, `amount`, `skill`/`level`, `command`, `formGroup`/`formName`, ...) plus `chance` (`0`-`1`, default `1.0`). Boss keys: `janemba`, `turles`, `metal_cooler_core`, `tamagami_3`, `tamagami_2`, `tamagami_1`, `gomah`. A boss missing from the map uses its built-in rewards; write `"<boss key>": []` to disable drops for one boss.

```json
"rewards": {
  "janemba": [
    { "type": "TPS", "amount": 1350000, "chance": 1.0 },
    { "type": "ITEM", "item": "dragonminez:dimensional_sword", "count": 1, "chance": 0.5 },
    { "type": "SKILL", "skill": "dimensional_teleport", "level": 1, "chance": 0.2 }
  ]
}
```

## crafting

What the Kikono Station copies from the template item into the crafted result.

| Key | Type | Default | What it copies |
| :-- | :-- | :-- | :-- |
| `copyEnchantmentsFromTemplate` | Boolean | `true` | Enchantments. |
| `copyWeaponLevelFromTemplate` | Boolean | `false` | Weapon level (Weapon Leveling compat). |
| `copyWeaponLevelProgressFromTemplate` | Boolean | `false` | Weapon level progress (Weapon Leveling compat). |
| `copyApotheosisRarityFromTemplate` | Boolean | `false` | Apotheosis rarity. |
| `copyApotheosisAffixesFromTemplate` | Boolean | `false` | Apotheosis affixes. |
| `copyApotheosisSocketsFromTemplate` | Boolean | `false` | Apotheosis sockets. |
| `copyApotheosisGemsFromTemplate` | Boolean | `false` | Apotheosis gems (only when sockets are copied too). |

## storage

Chooses where player data is saved. Case matters for `storageType`.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `storageType` | String | `"NBT"` | `NBT`, `JSON`, or `DATABASE`. |
| `host` | String | `"localhost"` | Database host (DATABASE only). |
| `port` | Integer | `3306` | Database port (DATABASE only). |
| `database` | String | `"dragonminez"` | Database name. |
| `table` | String | `"player_data"` | Table name. |
| `username` | String | `"root"` | Database user. |
| `password` | String | `"password"` | Database password — change this in production. |
| `poolSize` | Integer | `10` | Database connection pool size (minimum `1`). |
| `threadPoolSize` | Integer | `4` | Threads used for asynchronous loads and saves (minimum `1`). |

### Operational notes

- `NBT`: player data only rides on vanilla's own player save (`.dat`).
- `JSON`: each player is also saved to `<world>/dragonminez/playerdata_json/<uuid>.json`.
- `DATABASE`: each player is also saved to a MariaDB database (`jdbc:mariadb`), using `host`, `port`, `database`, `table`, `username` and `password`.
- The vanilla `.dat` save is **always** written. With `JSON` or `DATABASE`, the extra store is loaded on login and overrides the vanilla values; it is saved on logout and every 5 minutes.
- If the database connection fails, DMZ does **not** switch to another backend: it logs the error and player data is only kept in the vanilla `.dat` save. Check the server log if data doesn't seem to persist.
- Don't switch `storageType` on a server with players currently online; do it with the server empty, and take a backup first. See [[Notice to Server Owners/Developers|Notice-to-server-owners-developers]].

## developer

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `reportJsonProblemsInChat` | Boolean | `true` | On login, shows every player a summary of the JSON files that failed to load (configs, quests, wishes, dragon ball packs) and of the default files that were auto-upgraded. The server log has the full details. |

## hair

Limits for the hair editor (see [[Character Customization|Character-Customization]]). The server trims any hair style that exceeds them.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `maxSegmentsPerStrand` | Integer | `12` | Maximum segments per strand (clamped `1`-`32`). |
| `maxStrandLength` | Map (hair slot -> number) | `20.0` for `base`, `ssj`, `ssj2`, `ssj3`, `ssj4` | Maximum strand length per hair slot (clamped `0.5`-`128`). |
| `maxStrandWidth` | Number | `8.0` | Maximum strand width (clamped `0.25`-`16`). |
| `maxRootOffset` | Number | `2.0` | Maximum offset of a strand root (clamped `0`-`4`). |
| `maxTotalSegmentsPerStyle` | Integer | `600` | Maximum segments in a whole hair style (clamped `1`-`2176`). |

## Reload and validate

1. Edit `config/dragonminez/general-server.json`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload config` (or `/dmzreload`) — see [[Reloading and updating changes|Reloading-and-updating-changes]]. Single values can also be changed live with `/dmzconfig general-server <section> <key> <value>`.
4. If the file has a syntax error, DMZ keeps running on the default values, leaves your file untouched and reports the file, line and column in the log (and in chat on login, see `developer`). Fix it and reload again.
