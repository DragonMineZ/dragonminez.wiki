# combat.json

`combat.json` controls stamina/blocking/parrying, damage mitigation, knockback, speed and passive dodging, ki charging and Ki Surge, combat flight, ki weapon tuning, and third-party weapon-mod compatibility. It is its own file — despite older wiki text implying otherwise, **this is not part of `general-server.json`.**

Location: `config/dragonminez/combat.json`. Schema source: `src/main/java/com/dragonminez/common/config/CombatConfig.java`.

For how defense and mitigation are applied step by step, see [[Stats & Attributes|Stats-and-Attributes]]. Technique-specific tuning (cooldowns, cast times, sizes, destruction) lives in `techniques.json` — see [[Skills|Skills]].

## Core combat & status

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `staminaConsumptionRatio` | Number | `0.083` | Stamina cost of a melee attack relative to its damage. |
| `blockStaminaCost` | Number | `0.25` | Stamina cost of a blocked hit, relative to the damage blocked. |
| `knockdownDurationSeconds` | Integer | `30` | How long a player stays **knocked down** when a hit would have killed them but the fight doesn't allow kills (party PvP, Friendly Fist, shadow-dummy sparring, or a Namekian/Majin preparing an absorption). |
| `baselineFormDrain` | Integer | `80` | Baseline value forms scale their energy drain against (see [[Custom Forms|Custom-Forms]] for per-form `energyDrain`). Also used to size the Ki cost of ki weapons. |
| `killPlayersOnCombatLogout` | Boolean | `true` | If a player logs out mid-combat, they die on next login. |
| `strikeGlobalCooldownTicks` | Integer | `60` | Shared cooldown after any strike attack, so owning several strikes doesn't let you chain them (halved when a strike misses). See [[Techniques|Techniques]]. |
| `accurateMobBattlePower` | Boolean | `true` | Calculates the Battle Power of non-DMZ mobs from their health, attack, armor, ranged attack and speed. When `false`, it's simply `max health + attack damage × 5`. |

## Blocking, parrying, poise

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enableBlocking` | Boolean | `true` | Master toggle for blocking. |
| `enableParrying` | Boolean | `true` | Master toggle for parrying (requires blocking enabled). |
| `parryWindowMs` | Integer | `150` | Starting a block this close to the hit (ms) turns it into a **parry**: no damage, the attacker is knocked back and staggered, non-player attackers are stunned, ki blasts are deflected and strike attacks are countered. |
| `parryStaminaCostPenalty` | Number | `2.0` | A parried attacker's melee attacks cost this much more stamina for 4 seconds. |
| `blockBreakStunDurationTicks` | Integer | `60` | Stun duration after a guard break. |
| `poiseDamageMultiplier` | Number | `0.25` | Fraction of incoming damage converted to poise damage while blocking (×1.5 against non-player attackers). When poise or stamina runs out, your guard breaks. |
| `poiseRegenCooldown` | Integer | `100` | Ticks before poise starts regenerating again after taking poise damage. |
| `blockDamageReductionCap` | Number | `0.65` | Maximum damage reduction while blocking. |
| `blockDamageReductionMin` | Number | `0.05` | Minimum damage reduction while blocking. |

## Damage mitigation

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `baseDamageReductionCap` | Number | `0.88` | Hard cap on the percentage reduction from defense. |
| `enchantmentDamageReductionCap` | Number | `0.93` | Hard cap on defense + Protection enchantments combined. |
| `defenseDecayOnGuardBreak` | Number | `0.66` | Fraction of your defense **lost** for hits taken while guard-broken. |
| `flatMitigationMaxAbsorbFraction` | Number | `0.82` | Max fraction of a hit that flat defense can absorb (clamped `0.0`-`1.0`). |
| `defenseReductionScale` | Number | `0.11` | Scale of the percentage-reduction curve, relative to the expected max defense (clamped to `>= 0.01`). Lower = defense reaches high reductions sooner. |
| `cancelDamageEventIfMitigationTooHigh` | Boolean | `true` | Fully negates hits that are tiny compared to your flat defense. |
| `cancelDamageMitigationThreshold` | Number | `2.5` | A hit is negated when your flat defense is at least this many times the incoming damage (minimum `1.0`). |
| `enableAdaptativeDefenseMitigation` | Boolean | `true` | Extra reduction for hits that are small compared to your flat defense. |
| `adaptativeMitigationParityRatio` | Number | `1.0` | Hit-to-flat-defense ratio at which the adaptive reduction equals `adaptativeMitigationParityValue`. |
| `adaptativeMitigationParityValue` | Number | `0.35` | Adaptive reduction at the parity ratio (smaller hits get more, bigger hits less). |
| `adaptativeMitigationZeroRatio` | Number | `14.0` | Hit-to-flat-defense ratio at which the adaptive reduction reaches 0. |
| `adaptativeDefenseMitigationCap` | Number | `0.65` | Maximum adaptive reduction. |

## Knockback

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enableDamageScaledKnockback` | Boolean | `true` | Scales knockback by how much of a hit got through your defense and how big it was. |
| `knockbackMinMultiplier` | Number | `0.15` | Knockback multiplier for a hit your defense almost fully absorbed. |
| `knockbackHeavyHitHealthFraction` | Number | `0.15` | Hits dealing at least this fraction of your max health count as **heavy** and knock you back harder. |
| `knockbackHeavyHitGain` | Number | `3.0` | Extra knockback per health fraction above the heavy-hit threshold (multiplier = `1 + (fraction − threshold) × gain`). |
| `knockbackMaxMultiplier` | Number | `2.5` | Maximum knockback multiplier. |

## Ki Protection & Ki Infusion

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `kiProtectionMitigationPerLevel` | Number | `0.025` | Damage reduction per level of the Ki Protection skill. |
| `kiProtectionCostRatio` | Number | `0.15` | Ki spent per point of incoming damage while Ki Protection is active. |
| `kiInfusionDamagePerLevel` | Number | `0.025` | Bonus melee damage per level of Ki Infusion, as a fraction of your max Ki. |
| `kiInfusionBaseCostPct` | Number | `2.5` | Ki cost per hit (% of max Ki) at Ki Infusion level 1. |
| `kiInfusionMaxCostPct` | Number | `7.5` | Ki cost per hit (% of max Ki) at Ki Infusion level 10. |

See [[Skills & Abilities|Abilities]] for both skills.

## Speed & passive dodge

Speed comes from Resistance (see [[Stats & Attributes|Stats-and-Attributes]]). Players with the **Meditation** skill can automatically dodge basic melee attacks: against players you need to be faster than the attacker, against other enemies you need a higher Battle Power. A dodge costs stamina, and consecutive dodges get less likely.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enableSpeedSystem` | Boolean | `true` | Master toggle for Speed (movement bonus, step assist and passive dodge). |
| `speedReferenceStat` | Number | `10000.0` | Effective Resistance that adds +1.0 Speed at full Power Release. |
| `transformedSpeedCap` | Number | `2.0` | Extra Speed multiplier while transformed or using a stack form. |
| `speedMovementCap` | Number | `3.0` | Maximum movement-speed multiplier from Speed. |
| `speedStepAssistThreshold` | Number | `2.0` | Speed from which you step up blocks without jumping. |
| `speedStepAssistBonus` | Number | `0.5` | Extra step height given by step assist. |
| `enableSpeedDodge` | Boolean | `true` | Toggle for the passive dodge. |
| `speedDodgeRatioAtLevel1` / `speedDodgeRatioAtMaxLevel` | Number | `2.5` / `1.4` | How many times faster than an attacking player you must be to dodge, at Meditation level 1 / 10. |
| `speedDodgeFullChanceSpeedRatio` | Number | `2.0` | How far beyond the required speed ratio (as a multiple) you reach the maximum chance. |
| `speedDodgeBpRatioAtLevel1` / `speedDodgeBpRatioAtMaxLevel` | Number | `2.0` / `1.0` | How many times higher your Battle Power must be than a non-player attacker's, at Meditation level 1 / 10. |
| `speedDodgeFullChanceBpRatio` | Number | `10.0` | How far beyond the required BP ratio you reach the maximum chance. |
| `nonPlayerAttackerSpeed` | Number | `1.0` | Speed assumed for a non-player attacker that has no Battle Power. |
| `speedDodgeBaseChance` | Number | `0.10` | Dodge chance once you just meet the requirement. |
| `speedDodgeMaxChancePvp` / `speedDodgeMaxChancePve` | Number | `0.35` / `0.50` | Maximum dodge chance against players / other enemies at Meditation level 10. |
| `speedDodgeMeditationChanceFloor` | Number | `0.60` | At Meditation level 1 the maximum chance is this fraction of the values above. |
| `speedDodgeStreakMultiplier` | Number | `0.75` | Each consecutive dodge multiplies the next chance by this. |
| `speedDodgeStreakResetTicks` | Integer | `60` | Ticks without dodging that reset the streak. |
| `speedDodgeCooldownTicks` | Integer | `10` | Minimum ticks between two dodges. |
| `speedDodgeStaminaCostPct` | Number | `0.03` | Stamina spent per dodge (fraction of max stamina). |

## Mobility

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `enablePerfectEvasion` | Boolean | `true` | Master toggle for the perfect-evasion timing mechanic. |
| `perfectEvasionWindowMs` | Integer | `200` | Timing window (ms) for perfect evasion. After a perfect evasion, the next one can't trigger for 1.5 s (a dash during that time is a normal dash). |
| `dashCooldownSeconds` | Integer | `4` | Cooldown for a single dash (also used by the Instant Transmission tap). |
| `doubleDashCooldownSeconds` | Integer | `12` | Cooldown for a double dash. |
| `teleportCooldownSeconds` | Integer | `30` | Cooldown after an Instant Transmission warp to a master or player. |

## Ki charging & Ki Surge

Charging ki (default **C**) to full and **keep charging** fills the **Ki Surge** bar. When you first reach full Ki you release a **Ki Burst** that pushes back weaker enemies around you. Once the bar is full you enter a **Ki Surge**: a bigger burst damages and blows back everyone nearby (it can't kill), then for a while your ki attacks hit harder and fly faster, you charge, move, fly and attack faster, and your aura grows — but spending Ki costs more and drains the bar. Being stunned ends the surge.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `kiChargeInterruptOnHit` | Boolean | `true` | Taking a hit while charging ki stops the charge (and any surge progress, which starts the surge cooldown). |
| `kiChargeDeflectsProjectiles` | Boolean | `true` | While charging ki, non-ki projectiles (arrows, etc.) are deflected. |
| `kiChargeInterruptLockTicks` | Integer | `10` | Ticks you can't restart charging after being interrupted. |
| `enableKiSurge` | Boolean | `true` | Master toggle for Ki Burst and Ki Surge. |
| `kiBurstRadius` / `kiBurstKnockback` | Number | `8.0` / `1.4` | Radius and push of the Ki Burst on reaching full Ki (only enemies with lower Battle Power are pushed). |
| `surgeFillSeconds` | Number | `4.0` | Seconds of charging at full Ki needed to fill the surge bar. |
| `surgeDurationSeconds` | Number | `12.0` | How long a Ki Surge lasts. |
| `surgeCooldownSeconds` | Integer | `15` | Cooldown after a surge ends or is lost. |
| `surgeDrainPerKiFraction` | Number | `1.5` | Spending Ki during a surge also drains the bar (spending X% of max Ki removes 1.5 × X% of the bar). |
| `surgeBurstDamageRatio` | Number | `0.25` | Surge burst damage as a fraction of your max Ki (less with distance; never lethal). |
| `surgeBurstRadius` / `surgeBurstKnockback` | Number | `10.0` / `2.2` | Radius and push of the surge burst. |
| `surgeKiCostMultiplier` | Number | `1.25` | Ki cost multiplier during a surge. |
| `surgeKiDamageMultiplier` | Number | `1.15` | Ki attack damage multiplier during a surge. |
| `surgeKiSpeedMultiplier` | Number | `1.25` | Ki attack projectile speed multiplier during a surge. |
| `surgeKiChargeSpeedMultiplier` | Number | `1.20` | Technique charging speed multiplier during a surge. |
| `surgeMoveSpeedMultiplier` / `surgeFlySpeedMultiplier` | Number | `1.25` / `1.25` | Movement / flight speed multiplier during a surge. |
| `surgeAttackSpeedMultiplier` | Number | `1.40` | Attack speed multiplier during a surge. |
| `surgeAuraScaleMultiplier` / `surgeAuraSpeedMultiplier` | Number | `1.25` / `1.50` | Aura size / animation speed during a surge (visual only). |

An Android's Absorption Barrier can also force a Ki Surge when it overflows (see [[Racial Skills|Racial-Skills]]).

## Combat flight

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `combatFlyAutoSwitchOnDamage` | Boolean | `true` | When you take or deal damage while flying in Search Fly, you're switched to Combat Fly. |
| `combatFlyLockSeconds` | Integer | `8` | How long you stay locked in Combat Fly after an auto-switch. With **Mode Lock** on (radial menu), you go back to the flight mode you locked once this ends. |
| `combatFlyBaseSpeed` | Number | `0.30` | Base combat-flight speed. |
| `combatFlySprintSpeed` | Number | `0.50` | Combat-flight speed while sprinting. |
| `combatFlyHoldSpeedMultiplier` | Number | `1.6` | Speed multiplier while holding the movement key. |
| `combatFlyDrainMultiplier` | Number | `0.5` | Ki drain rate multiplier while combat-flying. |
| `combatFlyImpulseKiCostPct` | Number | `0.05` | Ki cost (%) for a flight impulse/boost. |
| `combatFlyImpulseCooldownTicks` | Integer | `25` | Cooldown (ticks) between flight impulses. |

## Attack pacing

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `upswingMultiplier` | Number | `0.5` | Scales the short attack cooldown applied when you stop breaking a block, relative to your normal attack cooldown (clamped `0.2`-`1.0`). |
| `allowAttackingMount` | Boolean | `false` | Whether players can attack while mounted. |
| `attackIntervalCap` | Integer | `2` | Minimum ticks between attacks, however high your attack speed is. |

**Melee windup.** A melee swing lands a moment after you press attack: the windup is the swing animation's length × the attack's `upswing` value from its [[weapon attributes|Weapon-Attributes]] × 0.95, between **3 and 7 ticks**. The server times the windup (with some tolerance for lag) and checks every target against the real attack hitbox and line of sight before the hit counts. You can't deal melee damage while blocking, and starting to block cancels a swing in progress.

## Ki weapons (`kiWeaponsConfig`)

A map keyed by weapon type (`blade`, `scythe`, `clawlance`) — the Ki Blade, Ki Scythe and Ki Claw Lance unlocked by the **Ki Manipulation** skill (see [[Skills & Abilities|Abilities]]). Each entry:

```json
"kiWeaponsConfig": {
  "blade": {
    "baseDamage": 0.0,
    "kiScalingDamage": 0.25,
    "baseKiCost": 0.0,
    "kiScalingCost": 0.075,
    "attackSpeed": -2.4,
    "forcedColor": "#FFFFFF",
    "weaponCombo": "dragonminez:sword"
  },
  "scythe": { "baseDamage": 0.0, "kiScalingDamage": 0.45, "baseKiCost": 0.0, "kiScalingCost": 0.105, "attackSpeed": -2.8, "forcedColor": "#FFFFFF", "weaponCombo": "dragonminez:scythe" },
  "clawlance": { "baseDamage": 0.0, "kiScalingDamage": 0.65, "baseKiCost": 0.0, "kiScalingCost": 0.175, "attackSpeed": -2.6, "forcedColor": "#FFFFFF", "weaponCombo": "dragonminez:trident" }
}
```

| Field | Type | Notes |
| :-- | :-- | :-- |
| `baseDamage` | Number | Flat bonus damage per hit. |
| `kiScalingDamage` | Number | Bonus damage = Ki Damage × this × (Ki Manipulation level × 0.1). |
| `baseKiCost` | Number | Flat Ki cost per attack. |
| `kiScalingCost` | Number | Extra Ki cost per attack = `baselineFormDrain` × this. |
| `attackSpeed` | Number | Vanilla-style attack-speed attribute modifier (negative = slower). |
| `forcedColor` | Hex string | Render color for the weapon's ki effect. |
| `weaponCombo` | String | Moveset the weapon uses (a [[Weapon Attributes|Weapon-Attributes]] id). |

## Weapon registry

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `weaponRegistryLogging` | Boolean | `false` | Logs weapon-registry resolution for debugging. |
| `weaponRegistryCompression` | Boolean | `true` | Compresses the synced weapon registry payload sent to clients. |

## Player combat relations

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `playerRelations` | Map (entity id -> `HOSTILE`/`NEUTRAL`/`FRIENDLY`) | `minecraft:player: HOSTILE`, `minecraft:villager: NEUTRAL`, `minecraft:iron_golem: NEUTRAL`, `guardvillagers:guard: NEUTRAL` | Per-entity override for how combat targeting treats that entity. Party members (unless party PvP is on) are always friendly, and tournament rivals always hostile. |
| `masteryBlacklistEntities` | List of entity ids | `minecraft:silverfish`, `dummmmmmy:target_dummy` | Entities excluded from mastery/combat-progress gains (e.g. training dummies). |
| `playerRelationToPassives` | `HOSTILE`/`NEUTRAL`/`FRIENDLY` | `HOSTILE` | Default relation toward passive mobs not otherwise listed. |
| `playerRelationToHostiles` | same | `HOSTILE` | Default relation toward hostile mobs not otherwise listed. |
| `playerRelationToOther` | same | `HOSTILE` | Default relation toward anything else. |

## Fallback compatibility for third-party weapons

When a weapon has no dedicated [[Weapon Attributes|Weapon-Attributes]] entry, DMZ matches its item id against a list of regexes to infer a sensible weapon category. Only items with an attack-damage modifier are considered.

| Key | Type | Default | What it does |
| :-- | :-- | :-- | :-- |
| `fallbackCompatibilityEnabled` | Boolean | `true` | Master toggle for this system. |
| `blacklistItemIdRegex` | String | `"pickaxe"` | Item ids matching this regex are never treated as a DMZ-style weapon. |
| `fallbackCompatibility` | List of `{ item_id_regex, weapon_attributes }` | 20 default entries | Ordered regex -> category mappings, first match wins. |

Default mappings (`item_id_regex` -> `weapon_attributes` category):

| Regex | Category |
| :-- | :-- |
| `claymore\|great_sword\|greatsword` | `dragonminez:claymore` |
| `great_hammer\|greathammer\|war_hammer\|warhammer\|maul` | `dragonminez:hammer` |
| `double_axe\|doubleaxe\|war_axe\|waraxe\|great_axe\|greataxe` | `dragonminez:double_axe` |
| `scythe` | `dragonminez:scythe` |
| `halberd\|glaive\|pike\|lance\|naginata` | `dragonminez:halberd` |
| `spear\|trident\|pitchfork\|javelin` | `dragonminez:spear` |
| `battlestaff\|staff\|quarterstaff\|pole` | `dragonminez:battlestaff` |
| `katana\|uchigatana\|nodachi\|tachi` | `dragonminez:katana` |
| `rapier\|foil` | `dragonminez:rapier` |
| `dagger\|knife\|shiv\|dirk\|kunai\|karambit\|wakizashi\|tanto` | `dragonminez:dagger` |
| `sickle\|kama` | `dragonminez:sickle` |
| `soul_knife` | `dragonminez:soul_knife` |
| `claw\|katar` | `dragonminez:claw` |
| `wand` | `dragonminez:wand` |
| `mace\|hammer\|flail` | `dragonminez:mace` |
| `axe` | `dragonminez:axe` |
| `coral_blade` | `dragonminez:coral_blade` |
| `twin_blade\|twinblade` | `dragonminez:twin_blade` |
| `cutlass\|scimitar\|machete` | `dragonminez:cutlass` |
| `sword\|blade` | `dragonminez:sword` (catch-all) |

If you're adding a weapon mod's item and want precise control instead of relying on regex inference, give it a real [[Weapon Attributes|Weapon-Attributes]] entry — the datapack entry always wins over the fallback guess.

## Reload and validate

1. Edit `config/dragonminez/combat.json`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload config` (or `/dmzreload`) — see [[Reloading and updating changes|Reloading-and-updating-changes]].
4. Test in-game: block/parry timing, ki weapon damage/cost, and (if relevant) a third-party weapon's inferred category.
