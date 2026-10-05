# Gravity System

The Gravity system (dimension gravity, the Gravity Device block, and weight-based training zones) is configured under the `gravity` key of `general-server.json`. It's one of the largest single sections in that file (60+ fields), so it gets its own page rather than bloating [[General Server|general-server]].

Schema source: `GravityConfig` nested class in `src/main/java/com/dragonminez/common/config/GeneralServerConfig.java`. Applied mostly in `server/util/GravityLogic.java` and `GravityDeviceBlockEntity.java`.

> Player-facing guides: [[Weights|Weights]] and [[Gravity Device|Gravity-Device]].

## How it works, in short

A player's **raw gravity** is built like this:

```text
base      = highest of: dimension gravity, WorldGuard "dmz-gravity" region flag, Kaio NPC gravity (if one is nearby)
rawGravity = base + (Gravity Device gravity - 1)      // only while standing in an active device's room
```

That raw gravity is then reduced by the player's stats to get **net gravity** (if raw gravity is 1 or less, net gravity is 0). Higher net gravity means: more TP/mastery gain, stat penalties, movement/attack/jump/fly penalties, and higher stamina cost per attack. There's also a separate **weight-based training zone** system layered on top, based on how much "weight" the player is carrying relative to an ideal for their level — that's what produces the Comfortable/Ideal/Pushing Hard/Overloaded TP multiplier bands.

The **Gravity** row of the Stats menu shows all of this live: environmental and net gravity, stat penalty, TP bonus, your weight (raw → effective), ideal weight, training zone and the weight-training multiplier.

## Base gravity sources

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `enabled` | Boolean | `true` | Master toggle for the whole system. When `false`, gravity is always 1. |
| `gravityPerWorld` | Map (dimension id -> Number) | `minecraft:overworld: 1.0, minecraft:the_nether: 8.0, minecraft:the_end: 20.0, dragonminez:time_chamber: 10.0, dragonminez:otherworld: 1.0, dragonminez:namek: 1.0` | Base gravity per dimension. |
| `defaultWorldGravity` | Number | `1.0` | Fallback for dimensions not listed above. |
| `npcGravityValue` | Number | `10.0` | Gravity applied near a King Kai (Kaio) NPC. |
| `npcGravityRange` | Number | `100.0` | Radius (blocks) to detect a nearby King Kai NPC. |
| `machineGravityEnabled` | Boolean | `true` | Whether Gravity Device blocks contribute to gravity at all. |

With **WorldGuard** installed, the region flag `dmz-gravity` (a number) also sets a base gravity for the region; it's used when it's higher than the dimension's gravity.

## Resistance negation

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `resistanceStatDivisorRatio` | Number | `0.9` | Resistance divisor, as a ratio of `maxValue` (from `general-server.json`'s `gameplay` section). Higher = your stats negate gravity less. |
| `resistanceScale` | Number | `100.0` | Scales how much the negation term matters. |

```text
netGravity = rawGravity - [(avg of the 6 stats × their multipliers) / (maxValue × resistanceStatDivisorRatio)] × resistanceScale
```

> In v2.2 the default `gameplay.maxValue` is **1,000,000**, so this negation only becomes significant at very high stats.

## Stat reduction curve

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `statReductionEnabled` | Boolean | `true` | Master toggle. |
| `affectedStats` | String list | `["STR", "SKP", "PWR", "DEF", "STM"]` | Which stats get penalized. |
| `statReductionPerGravity` | Number | `0.01` | Reduction fraction per 1 point of net gravity. |
| `minStatReduction` | Number | `0.0` | Floor. |
| `maxStatReduction` | Number | `0.9` | Ceiling (i.e. never more than 90% reduction). |

```text
statReduction = min(maxStatReduction, clamp(netGravity × statReductionPerGravity, min, max) + weightPenalty)
```

The weight penalty (see [Weight training zones](#weight-training-zones-comfortable--ideal--pushing-hard--overloaded)) is added on top of the gravity reduction, and the total is still capped at `maxStatReduction`.

## Movement / attack / jump / fly penalties

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `hardStopThreshold` | Number | `75.0` | Net gravity at or above which flight is fully disabled, jumping takes the maximum penalty, and the gravity TP/mastery bonus drops to nothing. |
| `maxMovementPenalty` | Number | `0.95` | Max movement-speed reduction. |
| `maxAttackPenalty` | Number | `0.9` | Max attack-speed reduction. |
| `penaltyCurveFactor` | Number | `1.6` | Curve steepness for the movement, jump and fly penalties: `penalty = sqrt(netGravity / 100) * penaltyCurveFactor`, clamped to the relevant max. The attack-speed penalty uses `sqrt(netGravity / 100)` without this factor. |
| `physicalEnabled` | Boolean | `true` | Master toggle for jump/fall/fly penalties specifically. |
| `maxJumpPenalty` | Number | `0.95` | Max jump-height reduction. |
| `extraFallPerGravity` | Number | `0.02` | Extra fall-damage multiplier per point of net gravity. |
| `maxExtraFall` | Number | `0.6` | Ceiling on extra fall damage. |
| `maxFlyPenalty` | Number | `0.95` | Max flight-speed reduction (before the hard stop kicks in entirely). |

The weight stat penalty (see below) is also added to the movement and attack-speed penalties, still capped at `maxMovementPenalty` / `maxAttackPenalty`.

## TP/mastery bonus from gravity

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `tpEnabled` | Boolean | `true` | Master toggle for the gravity TP bonus **and** the whole weight-training system below. |
| `tpGravityBonusPerGravity` | Number | `0.025` | TP multiplier gained per point of net gravity: `1 + netGravity × 0.025`. |
| `masteryBonusPerGravity` | Number | `0.0025` | Form mastery bonus per point of net gravity: `1 + netGravity × 0.0025`. |
| `tpPeakMultiplier` | Number | `2.0` | The weight-training multiplier inside the **Ideal** band (see below). |

Both bonuses drop to nothing once net gravity reaches `hardStopThreshold`. Inside the [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]], the chamber's own dimension gravity is **not** counted for the TP bonus (the chamber has its own TP multiplier); a Gravity Device placed inside still counts.

## Weight training zones (Comfortable / Ideal / Pushing Hard / Overloaded)

This is a separate multiplier layered on top of the gravity-derived TP bonus, based on carried [[weight|Weights]] relative to an ideal for the player's level.

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `tpIdealBaseDivisor` | Number | `2.0` | Ideal weight = relative level / this. |
| `gravitySensitivity` | Number | `1.0` | How much raw gravity inflates effective weight: `loadFactor = 1.0 + (gravity - 1.0) * gravitySensitivity`. |
| `tpComfortRatioLow` | Number | `0.5` | Load ratio at which the multiplier reaches `tpComfortMultiplier`. |
| `tpIdealRatioLow` | Number | `0.75` | Ideal band starts here. |
| `tpIdealRatioHigh` | Number | `1.25` | Ideal band ends here; above it the stat penalty starts. |
| `tpOverloadRatio` | Number | `2.0` | The multiplier peaks at `tpHeavyMultiplier` here, then descends. |
| `tpOverloadHardRatio` | Number | `2.5` | At/above this ratio, the multiplier bottoms out to `1.0` and the penalty is at its max. |
| `tpComfortMultiplier` | Number | `1.5` | Multiplier at `tpComfortRatioLow`. |
| `tpHeavyMultiplier` | Number | `2.5` | Multiplier at `tpOverloadRatio`. |
| `maxWeightPenalty` | Number | `0.6` | Max stat penalty from being overloaded on weight. |
| `maxWeightRequested` | Number | `100000` | Highest weight (kg) a player can request from a master's weight service (Roshi, King Kai, Piccolo). |

Load ratio = effective weight (total worn weight × `loadFactor`) / ideal weight. The multiplier interpolates smoothly between the ratio thresholds: `1.0` at ratio `0` -> `tpComfortMultiplier` at `tpComfortRatioLow` -> `tpPeakMultiplier` across the ideal band -> `tpHeavyMultiplier` at `tpOverloadRatio` -> back down to `1.0` at `tpOverloadHardRatio`.

The weight **stat penalty** is `0` up to `tpIdealRatioHigh`, then grows linearly to `maxWeightPenalty` at `tpOverloadHardRatio`.

Players see 5 training zones in-game: **None** (no weights), **Comfortable** (ratio below `tpIdealRatioLow`), **Ideal** (`tpIdealRatioLow`–`tpIdealRatioHigh`), **Pushing Hard** (above the ideal band, below `tpOverloadHardRatio`), **Overloaded** (`tpOverloadHardRatio` and above).

### Gravity Room upgrades (Mk. II / Mk. III)

Bulma's sidequests **Gravity Room Mk.II** and **Gravity Room Mk.III** unlock dampeners that reduce the **weight stat penalty** while you stand inside an **active Gravity Device's** room. The relief fades as you get stronger:

```text
relief  = base × e^(−falloff × (avg of the 6 stats × multipliers) / maxValue)
penalty = weightPenalty × (1 − relief)
```

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `gravityRoomMk2Relief` | Number | `0.5` | Base relief after Mk. II. |
| `gravityRoomMk2Falloff` | Number | `3.0` | How fast the Mk. II relief fades with power. |
| `gravityRoomMk3Relief` | Number | `0.8` | Base relief after Mk. III (replaces Mk. II). |
| `gravityRoomMk3Falloff` | Number | `1.5` | How fast the Mk. III relief fades with power. |

## Drain from load and gravity

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `loadDrainComfort` | Number | `1.15` | Drain multiplier in the Comfortable zone. |
| `loadDrainIdeal` | Number | `1.3` | Drain multiplier in the Ideal zone. |
| `loadDrainHeavy` | Number | `1.5` | Drain multiplier in the Pushing Hard zone. |
| `loadDrainOverload` | Number | `2.0` | Drain multiplier in the Overloaded zone. |
| `consumptionPerGravity` | Number | `0.04` | Extra stamina cost of attacks per point of net gravity: `consumptionMultiplier = 1.0 + netGravity * consumptionPerGravity`. |

The load drain multiplier applies to the stamina cost of attacks and to the ki/health/stamina drain of active forms.

## Gravity Device block

| Key | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `deviceMinRoomSize` | Integer | `5` | Minimum size (blocks) of the enclosed room on each axis. |
| `deviceMaxRoomSize` | Integer | `25` | Maximum size of the enclosed room on each axis. |
| `deviceMaxGravity` | Integer | `1000` | Gravity cap the device can be set to. |
| `deviceEnergyCapacity` | Integer | `20000` | Star Energy storage capacity. |
| `deviceEnergyPerGravityPerSecond` | Number | `1.0` | Energy consumed per second per × of target gravity (100× gravity = 100 energy/s by default). |
| `deviceShaderGravityForMax` | Number | `60.0` | Gravity value at which the client-side visual shader reaches full intensity. |

The device validates its room with a flood-fill of the empty space around it: the enclosed space must be fully sealed (no gaps to the outside), and the enclosed air must measure between `deviceMinRoomSize` and `deviceMaxRoomSize` on every axis. The room is re-checked every 5 seconds while the device is on.

## Reload and validate

1. Edit the `gravity` block in `config/dragonminez/general-server.json`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload config` — see [[Reloading and updating changes|Reloading-and-updating-changes]].
4. Test in a Gravity Device or a high-gravity dimension: check TP gain rate, movement/attack penalties, and drain.

---

Related: [[Weights|Weights]] · [[Gravity Device|Gravity-Device]] · [[General Server|general-server]] · [[Training Points & Mastery|Training-Points-and-Mastery]]
