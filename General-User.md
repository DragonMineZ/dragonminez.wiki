# general-user.json

`general-user.json` stores the personal, client-side settings of DragonMineZ: HUD behavior, menu scale, flight camera, over-shoulder camera, aura style, tutorials and other visual options. It never affects server balance, and it is the only file in `config/dragonminez` that the server does **not** send to clients — every player keeps their own copy.

Location: `config/dragonminez/general-user.json` in the client's game folder.

Almost every option here can be changed in-game from the **Configuration** screen of the character menu (Interface, Gameplay, Visuals and Audio categories), which saves this file for you. Editing the file by hand is only needed for the few keys that have no button.

> The HUD layout (style, position and scale of every HUD element) is not stored here: it lives in `config/dragonminez/hud_layout.json` and is edited with the HUD editor. See [[HUD and HUD Editor|HUD-and-HUD-Editor]].

## Full example

```json
{
  "configVersion": "2.2.0",
  "firstPersonAnimated": true,
  "impactFramesEnabled": false,
  "reserveFirstHotbarSlot": false,
  "kiSoundVolume": 100,
  "alwaysVisibleHudValues": false,
  "hideHudNumbers": false,
  "partyMarkers": true,
  "advancedDescription": true,
  "advancedDescriptionPercentage": true,
  "hexagonStatsDisplay": false,
  "menuScaleMultiplier": 0.75,
  "utilityMenuScaleMultiplier": 1.0,
  "cameraMovementDuringFlight": true,
  "flightTurnSensitivity": 0.75,
  "tutorialsEnabled": true,
  "tutorialsSeen": [],
  "showAccumulativeDamage": true,
  "rhythmAudioOffsetMs": 60,
  "taiyokenInvertPalette": false,
  "transformationOutlines": true,
  "aura3DPersonal": false,
  "aura3DEntities": false,
  "aura3DStyle": "smooth",
  "hairPhysicsQuality": "HIGH",
  "overShoulderMode": 2,
  "overShoulderLeft": false,
  "overShoulderBack": 3.0,
  "overShoulderUp": 0.35,
  "overShoulderSide": 1.45,
  "overShoulderSmoothing": 0.4
}
```

## configVersion

| Key | Type | Change this? |
| :-- | :-- | :-- |
| `configVersion` | String (e.g. `"2.2.0"`) | No. DMZ uses it to upgrade the file after a mod update, keeping the values you changed. See [[How to JSON\|How-to-JSON]]. |

## Interface

| Key | Type | Default | In-game option | Description |
| :-- | :-- | :-- | :-- | :-- |
| `alwaysVisibleHudValues` | Boolean | `false` | Always Visible HUD Values | `false`: the numbers on the HUD bars fade out shortly after the value stops changing. `true`: they stay visible. |
| `hideHudNumbers` | Boolean | `false` | Hide HUD Numbers | Hides the numbers on the HUD bars and party HUD completely. |
| `partyMarkers` | Boolean | `true` | Party Markers | Shows on-screen markers over your party members (within the server's `partyMarkerRange`). |
| `showAccumulativeDamage` | Boolean | `true` | Ki Sense - Accumulative Damage | Shows the accumulated damage dealt to a target in the Ki Sense display. |
| `advancedDescription` | Boolean | `true` | Advanced Description | Shows the value of each HUD bar (health, ki, stamina) next to it. |
| `advancedDescriptionPercentage` | Boolean | `true` | Adv. Desc. (Percentage) | `true`: those values are shown as a percentage (`75%`). `false`: as current / maximum (`150 / 200`). |
| `hexagonStatsDisplay` | Boolean | `false` | Hexagon Stats Display | Shows the stats screen as a hexagon chart instead of the list view. |
| `menuScaleMultiplier` | Number | `0.75` | Menu Panel Scale | Scale of the DMZ menu panels. The in-game option ranges from `0.5` to `2.5`. |
| `utilityMenuScaleMultiplier` | Number | `1.0` | Utility Menu Scale | Scale of the utility menu (default key `X`). The in-game option ranges from `0.5` to `2.5`. |
| `tutorialsEnabled` | Boolean | `true` | Tutorials | Shows the interactive tutorials. |
| `tutorialsSeen` | List of strings | `[]` | Show Tutorials Again (button) | Ids of the tutorials you have already completed. The button clears this list. |

The **HUD Layout** button in the same category opens the HUD editor ([[HUD and HUD Editor|HUD-and-HUD-Editor]]).

## Gameplay

| Key | Type | Default | In-game option | Description |
| :-- | :-- | :-- | :-- | :-- |
| `cameraMovementDuringFlight` | Boolean | `true` | Camera Movement while Flying | Tilts (banks) the camera with the flight turns. |
| `flightTurnSensitivity` | Number | `0.75` | Flight Turn Sensitivity | Mouse turn sensitivity while flying, clamped `0.2`-`2.0`. |
| `overShoulderMode` | Integer | `2` | Over Shoulder Camera -> Mode | Over-shoulder third-person camera: `0` = Disabled, `1` = Lock-On Only, `2` = Always. |
| `overShoulderLeft` | Boolean | `false` | Over Shoulder Camera -> Side | `true` puts the camera over the left shoulder, `false` over the right one. |
| `overShoulderBack` | Number | `3.0` | Over Shoulder Camera | Camera distance behind the player. |
| `overShoulderUp` | Number | `0.35` | Over Shoulder Camera | Camera height offset. |
| `overShoulderSide` | Number | `1.45` | Over Shoulder Camera | Camera sideways offset. |
| `overShoulderSmoothing` | Number | `0.4` | Over Shoulder Camera | How quickly the camera follows (higher = snappier). Values `≤ 0` reset to `0.4`; capped at `1.0`. |
| `rhythmAudioOffsetMs` | Integer | `60` | Rhythm minigame calibration | Audio delay compensation for the Rhythm training minigame, in milliseconds. Set by the calibration screen of that minigame. |
| `reserveFirstHotbarSlot` | Boolean | `false` | Reserve First Hotbar Slot | Keeps hotbar slot 1 free: items you pick up, quest rewards and `/give` never go into it. The choice is sent to the server and saved with your player data. |

When the server has [[Dynamic Growth|Dynamic-Growth]] enabled, the Gameplay category also shows one **Stat Growth** toggle per stat. Those toggles are stored in your player data on the server, not in this file.

## Visuals

| Key | Type | Default | In-game option | Description |
| :-- | :-- | :-- | :-- | :-- |
| `aura3DPersonal` | Boolean | `false` | My Aura - 3D Style | Draws your aura with the 3D shader aura instead of the 2D sprite aura. Your choice is shared with the server, so other players also see your aura in the style you picked. |
| `aura3DStyle` | String | `"smooth"` | My Aura - 3D Type | 3D aura type for your aura: `smooth`, `sparking` or `god`. `god` only works for the Glind race (other races show `smooth`, and the setting comes back if you play a Glind again). Any other value falls back to `smooth`. |
| `aura3DEntities` | Boolean | `false` | Enemy Auras - 3D Style | Draws the auras of NPCs and enemies with the 3D shader aura. (Other players use the style they picked themselves.) |
| `transformationOutlines` | Boolean | `true` | Transformation Outlines | Shows the outline effect while transforming. |
| `impactFramesEnabled` | Boolean | `false` | Enable Impact Frames | Enables the impact-frame screen flashes some hits and ki attacks trigger. |
| `firstPersonAnimated` | Boolean | `true` | Use Animated First Person Model | Uses the animated DMZ model in first person. |
| `taiyokenInvertPalette` | Boolean | `false` | Solar Flare - Invert Palette | Inverts the colors of the Solar Flare (Taiyoken) blinding flash. |
| `hairPhysicsQuality` | String | `"HIGH"` | — (file only) | Hair physics quality: `HIGH`, `LOW` or `OFF`. `LOW` uses fewer simulation steps; far-away players always use reduced or no physics. Unknown values count as `HIGH`. |

## Audio

| Key | Type | Default | In-game option | Description |
| :-- | :-- | :-- | :-- | :-- |
| `kiSoundVolume` | Integer | `100` | Ki Sound Volume (%) | Volume of DMZ's ki sounds (charging, ki blasts, beams and lasers), from `0` to `100` %, on top of Minecraft's own volume sliders. |

## Removed and moved keys

Files from older versions are upgraded automatically on the first launch:

- `alternativeHud`, `hudStyle` and `hudLayout` are moved into `hud_layout.json` (the HUD style becomes the layout's style).
- `xenoverseHudPosX`, `xenoverseHudPosY`, `xenoverseHudScale`, `healthBarPosX`, `healthBarPosY`, `energyBarPosX`, `energyBarPosY`, `staminaBarPosX`, `staminaBarPosY`, `techniqueHotbarRightSide` and `liveCrowdinTranslations` are removed. HUD positions are now set in the HUD editor.

## Reloading

This file is read by the client. Changes made from the Configuration screen apply immediately. If you edit the file by hand, restart the game to apply them (in singleplayer, `/dmzreload config` also re-reads it). A dedicated server never reads or sends your copy.
