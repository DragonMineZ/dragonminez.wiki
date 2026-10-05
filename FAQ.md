# FAQ

Quick fixes for the most common issues players and server owners run into. If your problem isn't here, check the related reference pages linked at the bottom.

## "Priceless" forms / broken form values

A form shows **"Priceless"** in the skills menu when its skill level has no TP cost and no quest grants it. If that happens to DMZ's own forms, your form or skill config files are broken or were edited into an invalid state.

DMZ upgrades outdated config files on its own after an update (see [[How to JSON|How-to-JSON]]), so first check the server log or the JSON load report in chat for a file that failed to load, fix it and run `/dmzreload config`.

**Last resort:** close the game/server, move the `dragonminez` folder out of your `config` folder (keep it as a backup), then start back up. DMZ regenerates the config from its current defaults.

> This only resets **config** (`config/dragonminez`), not your world save or player progress. Any custom edits you made to those config files will be gone from the new files, so copy back what you need from your backup. See [[Reloading and updating changes|Reloading-and-updating-changes]].

## Quests bugged after updating from an older version

DMZ upgrades the default quest, saga and side-quest files of your world automatically when it starts (with `autoUpdateQuests` on, the default), keeping your edits. If quests are still stuck or bugged after an update, it's usually leftover story data from the previous version.

**Fix:** run `/dmzrestoreupdate` and confirm it (click the button, or run `/dmzrestoreupdate confirm` within 15 seconds). It **deletes** everything in the world's `dragonminez/wishes`, `sagas` and `quests` folders and regenerates the defaults for the current version, so back up any custom quests or wishes first. See [[Commands|Commands]].

## My config edits were reset / didn't apply

- **Syntax error:** DMZ couldn't read the file. It runs on default values for that file and leaves your file untouched; the log (and the JSON load report in chat) shows the file, line and column. Fix it and run `/dmzreload config`.
- **After a DMZ update:** outdated files are regenerated with the new defaults and your changed values merged back in. The previous file is in `config/dragonminez/oldBackup/`.
- **Typo in a key name:** unknown keys are ignored and listed in the JSON load report.
- **Edited `general-user.json` by hand:** that file is read by the client; restart the game, or change the option from the in-game Configuration screen.

See [[How to JSON|How-to-JSON]].

## Players see a "JSON load report" in chat when they join

That report lists JSON files that failed to load and default files DMZ upgraded. Fix the listed files and `/dmzreload`, or turn the report off with `developer.reportJsonProblemsInChat` in [[General Server|General-Server]].

## Mod structures aren't spawning

First check that `generateCustomStructures` is `true` in [[General Server|General-Server]]. You can also place DMZ structures manually with the vanilla `/place` command:

```
/place structure dragonminez:<structure>
```

For example, `/place structure dragonminez:goku_house`. Type `/place structure dragonminez:` and use tab-completion to see every available structure. See [[Structures|Structures]].

> Tip: `/dmzlocate <structure>` finds where an already-generated structure is, e.g. `/dmzlocate goku_house` (see [[Commands|Commands]]).

## Changing the flight mode

There are two flight modes, **Combat** and **Search**. Hold the **Second Function** key (default `Left Alt`) and press the **Fly** key (default `F`) to switch between them. You need the Ki Control and Fly skills. See [[Controls|Controls]] and [[Skills & Abilities|Abilities]].

---

Related: [[Commands|Commands]] · [[Controls|Controls]] · [[Reloading and updating changes|Reloading-and-updating-changes]] · [[How to JSON|How-to-JSON]]
