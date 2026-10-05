# NPC Dialogue

You can give master NPCs branching conversations with JSON alone, no Java required. A dialogue tree is a set of **nodes**: each node is one line the NPC says, plus the **choices** the player can answer with. Choices can lead to another node, be hidden behind **conditions**, and run **actions** such as changing alignment, giving TP, running a command or starting a quest.

Dialogue is per-**world** data, like quests and wishes.

## Where files go

```text
<world save>/dragonminez/dialogues/*.json
```

The folder is created the first time the server starts, together with an `_example.json` you can copy. Every `.json` file in the folder (no subfolders) holds **one tree for one NPC**. Files are loaded in alphabetical order; if two files target the same NPC, the later one wins.

Dialogue loads at server start and reloads with `/dmzreload story` (or `/dmzreload all`) — see [[Reloading and updating changes|Reloading-and-updating-changes]].

Source: `src/main/java/com/dragonminez/common/dialogue/` (`DialogueRegistry`, `DialogueParser`, `DialogueService`, `DialogueAction`).

## Which NPCs can use it

Dialogue trees work on **master NPCs** (the trainers placed by [[NPC Placement and Alignment|NPC-Placement-and-Alignment]], such as Roshi or Goku). The `npc` field is the master's id. The masters DMZ places by default use:

`roshi`, `goku`, `karin`, `dende`, `popo`, `gero`, `guru`, `kingkai` (King Kai), `toribot`, `enma`, `baba`, `grandkai`, `otherworld_announcer`

When a master has a tree, right-clicking it shows the tree **instead of** the master's usual options (Quests, Skills, Train and services — see [[Masters|Masters#talking-to-a-master]]). The tree uses the same dialogue window: the line appears in the middle of the bottom band and the choices are listed on the right. Give one of your choices the `OPEN_QUESTS` action so players can still reach the master's quests. The player must have created a character first; a master's alignment requirement does not stop the conversation (it only locks Skills, Train and new quests — see [[Masters|Masters]]).

The default quest NPCs (`dragonminez:quest_npc`, e.g. Bulma) keep their quest list and do not use dialogue trees.

## File format

```json
{
  "npc": "roshi",
  "start": "greet",
  "nodes": {
    "greet": {
      "line": "Well, if it isn't %player%! What brings you here?",
      "choices": [
        {
          "text": "I want to get stronger.",
          "goto": "training",
          "conditions": { "operator": "AND", "conditions": [ { "type": "LEVEL", "minLevel": 5 } ] }
        },
        {
          "text": "Give me your money!",
          "goto": "angry",
          "actions": [ { "type": "ALIGNMENT", "amount": -5 } ]
        },
        { "text": "Show me your quests.", "actions": [ { "type": "OPEN_QUESTS" } ] },
        { "text": "Goodbye." }
      ]
    },
    "training": {
      "line": "Ha! I like your spirit. Take these training points and come back later.",
      "choices": [
        { "text": "Thank you!", "actions": [ { "type": "TPS", "amount": 50 } ] }
      ]
    },
    "angry": {
      "line": "How dare you! Leave my sight at once!"
    }
  }
}
```

### Tree

| Field | Type | Notes |
| :-- | :-- | :-- |
| `npc` | String | **Required.** The master id the tree belongs to (case-insensitive). An id that starts with `_` keeps the file inactive — that is how `_example.json` stays off. |
| `start` | String | Id of the first node. Default `"start"`. |
| `nodes` | Object | **Required.** Node id → node. |

A tree is skipped (and the reason logged) when `npc` or `nodes` is missing, or when the `start` node does not exist.

### Node

| Field | Type | Notes |
| :-- | :-- | :-- |
| `line` | String | **Required.** What the NPC says. A translation key or plain text; supports [placeholders](#placeholders). A node without `line` is skipped. |
| `choices` | Array | The player's answers, listed as options. A node without choices just shows its line; the player leaves with **Close** or Esc. |

### Choice

| Field | Type | Notes |
| :-- | :-- | :-- |
| `text` | String | **Required.** Button text. A translation key or plain text; supports placeholders. A choice without `text` is skipped. |
| `goto` | String | Node to show next. Leave it out (or point it at a node that doesn't exist) to end the conversation. |
| `conditions` | Object | Optional. The choice is only shown when the conditions are met. Same format as quest `prerequisites` (see below). If the block can't be read, the whole choice is dropped rather than shown to everyone. |
| `actions` | Array | Optional. Actions run, in order, when the choice is picked (see below). |

### Conditions

`conditions` uses the quest condition-tree format: an `operator` (`AND` / `OR`) and a list of `conditions`, which can be nested. Every quest condition type works, for example:

```json
{ "operator": "OR", "conditions": [
    { "type": "RACE", "race": "saiyan" },
    { "type": "SAGA_QUEST", "sagaId": "saiyan_saga", "questId": 12 },
    { "type": "ALIGNMENT", "max": 40 }
] }
```

Available types: `SAGA_QUEST`, `QUEST`, `LEVEL`, `STAT`, `RACE`, `CLASS`, `SKILL`, `BIOME`, `DIMENSION`, `STRUCTURE`, `ALIGNMENT`, `TIME`. Field names are the same as in quests (e.g. `LEVEL` uses `minLevel`); see [[Custom Quests, Sagas & Sidequests|Custom-Quests-Sagas-and-Sidequests#prerequisites--requirements]].

Conditions are checked again on the server when the player picks the choice, so a hidden choice can't be forced.

### Actions

| `type` | Fields | What it does |
| :-- | :-- | :-- |
| `ALIGNMENT` | `amount` | Adds `amount` to the player's alignment (negative values lower it). |
| `TPS` | `amount` | Gives `amount` training points (only positive amounts). |
| `COMMAND` | `command` | Runs a command from the server with operator permissions. `%player%` is replaced with the player's name. |
| `START_QUEST` | `quest` | Starts a quest, using the same rules as starting it from the quest log (prerequisites, start requirements, party). Use the sidequest id (e.g. `"bulma_gero_blueprints"`) or `sagaId:questId` for a saga quest (e.g. `"saiyan_saga:3"`). If the quest can't be started, nothing happens. |
| `OPEN_QUESTS` | *(none)* | Switches the same window to the NPC's quest list (accept, turn in, see locked quests) and ends the tree (`goto` is ignored). |

`value` is accepted as a generic alias for `command` / `quest`. An action with an unknown `type` is skipped and logged.

## Placeholders

Lines and choice texts can contain these placeholders; they are filled in for the player reading them:

| Placeholder | Value |
| :-- | :-- |
| `%player%` | Player name |
| `%race%` | Race id |
| `%class%` | Class id |
| `%level%` | Player level |
| `%alignment%` | Alignment |
| `%deaths%` | Number of deaths |
| `%form%` | Active form (`base` when untransformed) |
| `%dimension%` | Dimension name (e.g. `overworld`) |

Placeholders also work inside your own translations. Java addons can add more with `DMZTextPlaceholders.register(...)` (see [[Creating a DMZ Addon|Creating-a-DMZ-Addon]]).

## Translations

`line` and `text` are shown translated when they match a translation key in a language file, and as written otherwise. The name tab above the line shows the NPC's usual name (its entity name, e.g. `entity.dragonminez.master_roshi`). See [[Custom Races|Custom-Races]] for how custom translations merge with Crowdin ones.

## Reload and validate

1. Save your file under `<world save>/dragonminez/dialogues/`.
2. Validate the JSON syntax (see [[How to JSON|How-to-JSON]]).
3. Run `/dmzreload story` — see [[Reloading and updating changes|Reloading-and-updating-changes]].
4. Check the server console: it logs how many trees were loaded, and names any node, choice or action that was skipped.
5. Talk to the NPC and walk through every branch, including the choices gated by conditions.
