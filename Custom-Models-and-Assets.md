# Custom Models and Assets

You can add custom race models and textures through resource assets and config values. You don't need to build 
a separate addon for this, but you do need to edit JSON config files and add assets to your resource pack.

## How model selection works

DMZ picks the model key in this order:

1. Active **stack form** `customModel` (from `config/dragonminez/forms/<group>.json`)
2. Active **race form** `customModel` (from `races/<race>/forms/<group>.json`)
3. Race `customModel` (from `races/<race>/character.json`)
4. The race's built-in default model (a custom race without `customModel` uses the Human model)

Reference:

- `src/main/java/com/dragonminez/client/model/DMZPlayerModel.java`

## Built-in model keys

You can point any race or form at a model that already ships with DMZ. These keys also bring that model's textures and faces with them:

| Family | Keys |
| :-- | :-- |
| Human / Saiyan | `human`, `saiyan`, `buffed`, `buffedg3`, `4arms`, `ssj4gt`, `ssj4d`, `oozaru` |
| Namekian | `namekian`, `namekian_orange`, `namekian_buffed` |
| Majin | `majin`, `majin_super`, `majin_ultra`, `majin_evil`, `majin_kid`, `janemba_imperfect`, `janemba_fat`, `janemba_super` |
| Frost Demon | `frostdemon`, `frostdemon_second`, `frostdemon_third`, `frostdemon_final`, `frostdemon_fifth`, `frostdemon_fp`, `frostdemon_mecha`, `frostdemon_metalcore` |
| Bio-Android | `bioandroid`, `bioandroid_base`, `bioandroid_semi`, `bioandroid_perfect`, `bioandroid_ultra`, `bioandroid_xeno`, `bioandroid_xenofp` |
| Glind | `glindtrueform`, `trascended` (uses the female model for female characters) |

The special key `finalbase` (used by the Ultimate stack form) switches back to the race's own base model for the built-in races.

Any other key is a **custom model key** and uses the conventions below.

## Geometry path conventions

Custom model files are looked up in this namespace/path (for race models **and** form models):

- `assets/dragonminez/geo/entity/races/<model_key>.geo.json`

If the race has `hasGender: true`, DMZ appends the gender suffix instead:

- `assets/dragonminez/geo/entity/races/<model_key>_male.geo.json`
- `assets/dragonminez/geo/entity/races/<model_key>_female.geo.json`

If the file is not found, the player falls back to the default Human model. This suffix behavior comes from `DMZPlayerModel#resolveCustomModel`.

Extra head parts chosen in character customization (the race's `headBones`) are taken from `assets/dragonminez/geo/entity/raceparts.geo.json` first, then from the race model itself, so you can add your own ear/horn bones directly to your model.

## Body texture conventions

For custom model keys, body textures live in a folder named after the **race key**: `assets/dragonminez/textures/entity/races/<race_key>/`.

**Layered races** (`isLayered: true` in `character.json`) use three grayscale layers per body type, tinted with the three body colors:

- `<model_key>_<bodyType>_layer1.png` (body color 1)
- `<model_key>_<bodyType>_layer2.png` (body color 2)
- `<model_key>_<bodyType>_layer3.png` (body color 3)
- With gender: `<model_key>_male_<bodyType>_layer1.png`, `<model_key>_female_<bodyType>_layer1.png`, and so on.

The number of body types offered in character customization is the number of consecutive `<model_key>[_male|_female]_<n>_layer1.png` files found starting at `0`. If the race has `useVanillaSkin: true`, body type `0` is the player's own Minecraft skin and your textures start at `1`. A missing `layer1` for a body type falls back to body type `0`.

**Non-layered races** (`isLayered: false`) use a single texture tinted with body color 1:

- `<model_key>.png`, or `<model_key>_male.png` / `<model_key>_female.png` with gender.

Reference:

- `src/main/java/com/dragonminez/client/util/SkinGathererProvider.java`
- `src/main/java/com/dragonminez/client/util/TextureCounter.java`

## Face texture conventions for custom races/models

Layered custom races draw their own face from this folder:

- `assets/dragonminez/textures/entity/races/<race_key>/faces/`

Naming pattern:

- `<model_key>_eye_<eyesType>_0.png` (white of the eye)
- `<model_key>_eye_<eyesType>_1.png` (eye color 1)
- `<model_key>_eye_<eyesType>_2.png` (eye color 2)
- `<model_key>_eye_<eyesType>_3.png` (eyebrows, hair color)
- `<model_key>_nose_<noseType>.png` (skin color)
- `<model_key>_mouth_<mouthType>.png` (skin color)

A missing index falls back to `_0`. The customization screen offers your own eyes, noses and mouths first (counted from the files above, starting at `0`), followed by all of the Human ones, so players can also give your race a Human face.

Non-layered custom races borrow the Human face entirely. When a race renders the player's Minecraft skin (body type `0` with `useVanillaSkin: true`), no face textures are drawn on top.

Reference:

- `src/main/java/com/dragonminez/client/render/layer/DMZSkinLayer.java` (`renderCustomFace`)

## How to assign your model key

Pick one place:

- Race default model in `races/<race>/character.json` -> `customModel`
- Specific form in `races/<race>/forms/<group>.json` -> `forms.<form>.customModel`
- Stack form in `forms/<group>.json` -> `forms.<form>.customModel`

Then add matching geo and textures in your resource pack assets. See [[Custom Races|Custom-Races]] and [[Custom Forms|Custom-Forms]] for the other fields.

## Transformation animations

A form's `transformationAnimation` can name any animation defined in the player animation files under `assets/dragonminez/animations/entity/races/` (`movement`, `combat`, `ki`, `transf`, `skp`, `evs`). To add your own, ship a copy of `transf.animation.json` in your resource pack that keeps the built-in entries and adds your animation, then reference its name from the form config.

## Minimal checklist

1. Set `customModel` in race or form config.
2. Add `geo/entity/races/<model_key>.geo.json` (plus `_male`/`_female` variants if the race has gender).
3. Add the body textures under `textures/entity/races/<race_key>/` (and gender variants if needed).
4. For layered races, add face textures for all used eye/nose/mouth indices.
5. Reload resources and run `/dmzreload`. (Sometimes you will need to restart the game.)
