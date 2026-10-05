# How to JSON

You don't need to know Java to configure DMZ, but the JSON has to be *valid* JSON, and DMZ has some specific behaviors around versioning you should know about before you start editing.

## Ground rules

- **Standard JSON.** No trailing commas, keys and strings in double quotes. DMZ's config parser tolerates `//` comments and skips keys that start with `_`, `$` or `//` without warning, but DMZ drops them whenever it rewrites a file (version upgrade, `/dmzconfig`, the in-game config editor). Keep long notes outside the file.
- **UTF-8 encoding.** Config is read/written as UTF-8 (`ConfigLoader.java`). Don't save files as UTF-16 or with a BOM your editor might add silently.
- **Use a real editor.** VS Code, Notepad++, or IntelliJ will catch bracket/quote mismatches before they hit the server. Notepad works but won't warn you about syntax errors.
- **Validate before you deploy.** A single misplaced comma will fail to parse. Paste the file into any JSON validator (or your editor's built-in linter) before restarting/reloading a live server.

## What happens when DMZ can't parse your file

DMZ never overwrites a file it can't read. If a config file has a syntax error:

- DMZ logs `<file> has malformed JSON; using defaults this session and leaving your file untouched`, with the line, column and path of the error.
- For that session the game runs on the built-in default values of that file. Your file stays exactly as you left it.
- Fix the syntax and run `/dmzreload` (or restart) to apply your values.

The same applies to the other JSON DMZ loads: a malformed custom form, raid, tournament, quest, saga, side quest or wish file is **skipped** (not regenerated) and reported.

### The JSON load report

All these problems are collected in one report. With `developer.reportJsonProblemsInChat` enabled in [[General Server|General-Server]] (the default), every player sees a short summary in chat on login: the files that failed (`[!]`) and the default files that were auto-upgraded (`[~]`). The report also flags **unknown keys** (usually a typo such as `"tpGainMultipler"`): the key is ignored and the rest of the file still loads. The server log has the full details.

## `configVersion` and automatic upgrades

Every config file (`general-server.json`, `combat.json`, race `character.json`/`stats.json`, forms, `entities.json`, raids, tournaments, ...) carries a `configVersion` string in `X.Y.Z` form, e.g. `"2.2.0"`. **Do not hand-edit it.** DMZ compares it with the mod's own config version on every load:

- **Current version** — the file is loaded as-is.
- **Older or missing version** (any non-`X.Y.Z` value, such as the old numeric `21.0`, counts as outdated) — DMZ upgrades the file:
  1. The old file is **moved** to `config/dragonminez/oldBackup/<same relative path>` (e.g. `oldBackup/races/saiyan/forms/superforms.json`).
  2. A fresh file is generated from the new defaults.
  3. Your old values are merged back in with a **three-way merge** against the defaults of the previous release, which ship inside the mod jar (`data/dragonminez/previousConfigs/`):
     - you never changed a value (it still equals the previous release's default) → it takes the **new** default, so balance changes reach you;
     - you changed a value → **your value is kept**;
     - keys added in the new version are added with their default; entries you added to maps (e.g. extra entity ids) are kept.
     - If there is no previous-release copy of a file (custom races, newly added files), every value that differs from the new default is kept.
  4. The log shows `Regenerating <file>. Reason: Outdated version (...)` and how many of your values were preserved.

Values the merge can't carry over (for example a value of the wrong type, like a string where a number is expected) fall back to the default. After an update, compare the new file with its copy in `oldBackup/` if something looks off.

Changing `configVersion` by hand either forces an unwanted upgrade or makes DMZ treat an outdated file as current, so new keys and balance fixes won't be merged in.

## Custom and user-defined files

- **Custom races** (any folder under `config/dragonminez/races/` that isn't a default race) go through the same version check: their `character.json` and `stats.json` are upgraded with the merge above, keeping every value you set. DMZ never generates default forms for them.
- **Custom form files** (form groups that aren't DMZ defaults, in `races/<race>/forms/` or `forms/`) keep their content; when their version is outdated a copy is moved to `oldBackup/` and the file is re-saved with the current version.
- **Extra raid and tournament files** you add are loaded as-is.
- **Custom quests, sagas and side quests** you create in the world save are never modified. Only the default files DMZ generated are upgraded (see below).
- Files whose name starts with `old_` in the forms, raids and tournaments folders are ignored, so you can park a file there without it being loaded.

## Quest files and `defaultsVersion`

Default quest, saga and side-quest files in `<world>/dragonminez/` carry a `"defaultsVersion"` field instead of `configVersion`. When a new DMZ version ships changed defaults and `autoUpdateQuests` is on (see [[General Server|General-Server]]), DMZ runs a similar three-way merge on them (against `data/dragonminez/previousQuests/` in the jar). If both you and the new version changed the same field, **your value is kept** and the conflict is listed in `<world>/dragonminez/quest_update_report.txt`. Before changing a file, DMZ copies it to `<world>/dragonminez/oldBackup/`. Details in [[Reloading and updating changes|Reloading-and-updating-changes]].

## Common mistakes

- Forgetting to rename `raceName`/`groupName`/id-like fields consistently between the folder name and the JSON content — DMZ keys many lookups off both.
- Copy-pasting a form/race file and forgetting to change internal identifiers, causing one entry to silently override another.
- Editing a file while the server is running and expecting it to apply live — see [[Reloading and updating changes|Reloading-and-updating-changes]] for what actually needs a reload vs. a restart.
- Editing the copy in `oldBackup/` thinking it's still active — it isn't; DMZ never reads it back in.
- Typos in key names — the key is ignored (and reported), so your value never applies.

## Where to check your syntax against a schema

Every config page in this wiki names its backing Java class (e.g. `RaceCharacterConfig.java`, `FormConfig.java`, `GeneralServerConfig.java` in `com.dragonminez.common.config`). When in doubt about a field name or type, that class is the ground truth — the wiki describes it, but the code defines it. The easiest reference is a freshly generated file: start a test instance, then copy the file DMZ writes.
