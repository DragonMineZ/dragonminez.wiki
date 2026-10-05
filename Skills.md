# Skills

Skill costs, per-race learnability and which master teaches what all live in one file: `config/dragonminez/skills.json`. Technique tuning (XP, cooldowns, cast times, ki-attack sizes and destruction) lives next to it in `config/dragonminez/techniques.json` — see [techniques.json](#techniquesjson) below.

Schema sources: `src/main/java/com/dragonminez/common/config/SkillsConfig.java` and `TechniqueConfig.java`.

For what each skill and technique does in game, see [[Skills & Abilities|Abilities]] and [[Techniques|Techniques]].

## Top-level structure

| Key | Type | Purpose |
| :-- | :-- | :-- |
| `configVersion` | String | Internal schema version. Do not hand-edit (see [[How to JSON\|How-to-JSON]]). |
| `kiSkills` | List of strings | Ki attack technique names (e.g. `kamehameha`, `final_flash`). |
| `strikeSkills` | List of strings | Strike attack technique names (e.g. `meteor`, `dragon_fist`). |
| `evasionSkills` | List of strings | Evasion technique names (`taiyoken`, `rage_scream`, `afterimage`, `sleep_recovery`, `dimensional_teleport`). |
| `formSkills` | List of strings | The transformation-tier skill names (`superforms`, `legendaryforms`, `godforms`, `androidforms`). |
| `stackSkills` | List of strings | The stack-form skill names (`kaioken`, `ultimate`). |
| `androidBlacklistedForms` | List of strings | Form skill names Androids are barred from learning (`superforms`, `legendaryforms`). |
| `skills` | Map | `skillName -> { costs, allowedRaces }`, see below. |
| `skillOfferings` | Map | `masterName -> [skillName, ...]`, see below. |

There is no separate `skill-offerings.json` — `skillOfferings` lives inside `skills.json` alongside `skills`.

> The category lists (`kiSkills`, `strikeSkills`, `evasionSkills`, `formSkills`, `stackSkills`, `androidBlacklistedForms`) describe what exists in code. They are **refreshed from the mod's defaults whenever the config is upgraded to a new version**, so edits to them are not carried over. `skills` and `skillOfferings` keep your edits.

## `skills` — per-skill cost/eligibility

```json
"skills": {
  "kamehameha": { "costs": [2000], "allowedRaces": [] },
  "kaioken": { "costs": [1000, 1500, 2500, 4000, 7500], "allowedRaces": [] },
  "potentialunlock": { "costs": [600, 1600, 2400, 3200, 4000, 4800, 5600, 6400, 7200, 8000, -1, 8800, 9600], "allowedRaces": [] }
}
```

| Field | Type | Notes |
| :-- | :-- | :-- |
| `costs` | List of integers | Training-point cost to upgrade to each level. Index 0 = level 1's cost, and so on. The number of entries is the skill's max level. A `-1` entry marks that level as not purchasable (it must be granted another way — e.g. Potential Unlock level 11 from Grand Elder Guru, or Ultimate from Old Kai). |
| `allowedRaces` | List of strings | Whitelist of races allowed to learn this skill. Empty list (or `"all"`) = every race can learn it. |

Form skills (`superforms`, `godforms`, `legendaryforms`, `androidforms`) are priced per race in `races/<race>/character.json` instead (see [[Custom Races|Custom-Races]]).

### Default skill costs

| Skill | Costs per level (TP) |
| :-- | :-- |
| `jump`, `sprint`, `meditation`, `kisense` | 300, 600, 900, 1200, 1500, 1800, 2100, 2400, 2700, 3000 |
| `fly` | 1500, 600, 900, 1200, 1500, 1800, 2100, 2400, 2700, 3000 |
| `kicontrol` | 3000 |
| `potentialunlock` | 600, 1600, 2400, 3200, 4000, 4800, 5600, 6400, 7200, 8000, **-1**, 8800, 9600 |
| `kiboost` | 2000, 4000, 6000, 8000 |
| `kimanipulation`, `instant_transmission`, `defense_penetration`, `healing_reduction`, `ki_infusion`, `kiprotection` | 600, 1200, 1800, 2200, 2600, 2800, 3000, 3200, 3600, 4000 |
| `kaioken` | 1000, 1500, 2500, 4000, 7500 |
| `ultimate` | **-1** (granted by Old Kai) |
| `fusion` | 25000, 5000, 10000, 15000, 20000 |

Every predefined technique has a single cost (its unlock price) — see the tables on [[Techniques|Techniques]].

## `skillOfferings` — who teaches which skills

```json
"skillOfferings": {
  "goku": ["kicontrol", "fly", "instant_transmission", "fusion", "kamehameha", "spiritbomb", "dragon_fist", "super_god_fist", "oozaru_fist"],
  "roshi": ["jump", "meditation", "kicontrol", "kamehameha", "afterimage"],
  "default": ["kicontrol", "jump"]
}
```

Keys are the **master id** (or the id of a quest NPC) offering the skill. `"default"` is the fallback list used by any master or NPC that has no entry of its own. Purchases are checked on the server: you must be within **10 blocks** of a master that offers the skill, your race must be allowed, and a master who refuses you because of your alignment won't teach you (see [[NPC Placement & Alignment|NPC-Placement-and-Alignment]]).

### Default offerings

| Master id | Skills offered |
| :-- | :-- |
| `roshi` | jump, meditation, kicontrol, kamehameha, afterimage |
| `goku` | kicontrol, fly, instant_transmission, fusion, kamehameha, spiritbomb, dragon_fist, super_god_fist, oozaru_fist |
| `kingkai` | kicontrol, kaioken, potentialunlock, kimanipulation, kaioken_attack, spiritbomb |
| `vegeta` | kicontrol, defense_penetration, potentialunlock, galick_gun, big_bang, final_flash, final_explosion, fake_moon, deadly_dance_vegetto, spirit_breaking_cannon |
| `oldkai` | kicontrol, ki_infusion, healing_reduction, soul_punisher |
| `gohan` | kicontrol, kiboost, kiprotection, kisense, masenko, makkanko, kamehameha, ki_barrage |
| `piccolo` | potentialunlock, kicontrol, masenko, makkanko, ki_barrage, kienzan, hellzone_grenade |
| `krillin` | kicontrol, sprint, kisense, kienzan, kienzan_doble, ki_barrage, taiyoken, afterimage, deadly_dance |
| `frieza` | kicontrol, fly, jump, sprint, kisense, meditation, potentialunlock, death_beam, emperor_death_beam, supernova, kienzan_doble, deadly_dance, meteor |
| `trunks` | kicontrol, kiboost, kiprotection, burning_attack, heat_dome, shining_sword_attack, galick_gun, ki_barrage, meteor |
| `cell` | kicontrol, instant_transmission, kimanipulation, ki_infusion, kiprotection, defense_penetration, healing_reduction, kiboost, kamehameha, kienzan, galick_gun, masenko, death_beam, ki_barrage, afterimage, deadly_dance, meteor |
| `yamcha` | kicontrol, ki_infusion, wolf_fang, sokidan, kamehameha, ki_barrage |
| `baba_earth` (Fortuneteller Baba) | kicontrol, meditation |
| `default` | kicontrol, jump |

## What you can and can't do via JSON

- **Retune existing skills:** yes — change `costs`, tighten/loosen `allowedRaces`, and add/remove a skill or technique from a master's `skillOfferings` list (for example, to let Roshi teach Kienzan).
- **Add a brand-new skill or predefined technique:** **no**, not via JSON alone. New skills need actual Java code and registration before you can reference their name here. JSON only controls cost/eligibility/offering for skills that already exist in code. (Players can still design their own ki attacks in the Technique Creator — see [[Techniques|Techniques]].)

---

## techniques.json

`config/dragonminez/techniques.json` tunes techniques **by kind**: one entry per ki-attack **type**, and one per predefined strike and evasion technique. It is synced to clients and reloaded with the rest of the config.

```json
{
  "KiAttacks": {
    "wave": { "castTimeTicks": 50, "damageMultiplier": 1.0, "kiCostMultiplier": 1.0, "baseSizeCap": 2.0, "transformedSizeCap": 5.0, "maxDestructionRadius": 12.0, "...": "..." }
  },
  "StrikeAttacks": {
    "dragon_fist": { "cooldownTicks": 320, "damageMultiplier": 1.0, "...": "..." }
  },
  "EvasionAttacks": {
    "taiyoken": { "cooldownTicks": 900, "...": "..." }
  }
}
```

### `KiAttacks` (keys: `small_ball`, `medium_ball`, `giant_ball`, `wave`, `laser`, `beam`, `disk`, `explosion`, `shield`, `barrage`, `area`)

| Field | Default | What it does |
| :-- | :-- | :-- |
| `minXPCost` | `100` | Base XP cost of an upgrade (grows with the technique's strength and the upgrades already bought). |
| `maxXPCost` | `-1` | Upper limit for an upgrade's XP cost (`-1` = no limit). |
| `xpCostMultiplier` | `1.0` | Multiplier on upgrade XP costs; above 1 each extra upgrade gets pricier. |
| `xpGainMultiplier` | `1.0` | Multiplier on XP gained. |
| `xpGainPerHit` / `xpGainPerKill` | `1` / `3` | XP gained per hit / per kill. |
| `kiCostMultiplier` | `1.0` | Multiplier on the Ki cost of this type. |
| `damageMultiplier` | `1.0` | Multiplier on the damage of this type. |
| `destructionMultiplier` | `1.0` | Multiplier on the block-destruction radius of this type (`0` = no terrain damage). |
| `maxDestructionRadius` | Giant Ball / Explosion `32`, Wave / Beam / Area `12`, others `6` | Hard cap on the destruction radius (`0` or less = no cap). |
| `castTimeTicks` | Small Ball / Laser `0`, Medium Ball / Disk `30`, Barrage / Shield / Area `40`, Wave / Beam `50`, Giant Ball / Explosion `60` | Time to charge to 100%. Small Ball and Laser are always instant. |
| `baseSizeCap` | Giant Ball `15`, Explosion `12`, Medium Ball `4.5`, Wave `2`, Beam / Disk `1.2`, Barrage `1.5`, others `0` | Largest size the attack grows to with Ki Power in base form (`0` = keep the technique's own size). |
| `transformedSizeCap` | Giant Ball / Explosion `25`, Medium Ball `7`, Wave `5`, Beam / Disk `2.3`, Barrage `2.5`, others `0` | Same, while transformed or using a stack form such as Kaioken. |
| `sizePowerFloor` / `sizePowerCeiling` | `100` / `1000000` | Ki Power at which an attack is at its own size / reaches the cap (the growth in between is logarithmic). |

Block destruction is also subject to the ki-griefing gamerules (see [[Gamerules|Gamerules]]).

### `StrikeAttacks` (one entry per strike technique id)

| Field | Default | What it does |
| :-- | :-- | :-- |
| `cooldownTicks` | Set per technique, e.g. `meteor_burst` 600, `dragon_fist` 320, `oozaru_fist` 280, `super_god_fist` / `kaioken_attack` / `spirit_breaking_cannon` 240, `deadly_dance_vegetto` 200, `meteor` / `deadly_dance` / `shining_sword_attack` 160, `wolf_fang` 140, `oozaru_slam` 120 | Technique cooldown (before upgrades). |
| `castTimeTicks` | `0` | Cast time shown in the technique details (strikes start as soon as you press the key). |
| `damageMultiplier` | `1.0` | Multiplier on the technique's damage. |
| `kiCostMultiplier` | `1.0` | Multiplier on the Ki cost. |
| `minXPCost` / `maxXPCost` / `xpCostMultiplier` | `100` / `-1` / `1.0` | Upgrade XP costs, as above. |
| `xpGainMultiplier` / `xpGainPerHit` / `xpGainPerKill` | `1.0` / `1` / `3` | XP gains, as above. |

### `EvasionAttacks` (one entry per evasion technique id)

| Field | Default | What it does |
| :-- | :-- | :-- |
| `cooldownTicks` | Set per technique, e.g. `taiyoken` 900, `afterimage` 200, `rage_scream` / `dimensional_teleport` 80 | Technique cooldown (before upgrades). |
| `damageMultiplier` | `1.0` | Multiplier on damage (Rage Scream). |
| `kiCostMultiplier` | `1.0` | Multiplier on the Ki cost. |
| `minXPCost` / `maxXPCost` / `xpCostMultiplier` | `100` / `-1` / `1.0` | Upgrade XP costs. |
| `xpGainMultiplier` / `xpGainPerHit` / `xpGainPerKill` | `1.0` / `2` / `0` | XP gains (evasion techniques gain XP each time they're used). |

## Reload and validate

1. Edit `config/dragonminez/skills.json` and/or `techniques.json`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload config` (or `/dmzreload`) — see [[Reloading and updating changes|Reloading-and-updating-changes]]. Connected players get the new values resynced automatically.
4. Check the skill menu in-game for the master you changed.
