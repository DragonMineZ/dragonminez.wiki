# HUD and HUD Editor

DMZ draws its own HUD for your **Health, Ki, Stamina and Power Release**, plus extra panels for your party, quests, techniques and special fights. Everything can be moved, resized, mirrored or hidden in the **HUD Editor**, and you can choose between four HUD styles.

> Open the editor from **Character Menu (`V`) → Config → Interface → HUD Layout**. Right after you create your character, a short tutorial points at your HUD and offers to open the editor.

## HUD styles

The style is picked with the **Style** button at the top of the HUD Editor.

| Style | What it looks like |
| :-- | :-- |
| **Xenoverse** *(default)* | One compact block in the top-left corner with your bars and form/release info. |
| **Modern** | A head portrait of your character next to Health, Ki and Stamina stacked in one block, drawn in the metallic style of the DMZ menus, with each bar split into four sections. |
| **Compact** | Three separate small bars — **Health**, **Ki & Release**, **Stamina** — that you place one by one. |
| **Vanilla** | Minecraft-style blocks beside the hotbar: **Health & Stamina** on the left, **Ki & Release** on the right. They stay glued to the hotbar (and follow the offhand slot) unless you drag them away; snap them back onto the hotbar to glue them again. |

Every style shares the same bar animations:

- Damage leaves a fading "chip", healing grows the bar, and the numbers pulse when they change. Big hits shake the Xenoverse, Modern and Compact HUDs.
- **Health** shifts smoothly from green to yellow to red as it drops, **Ki** uses your ki color and **Stamina** is orange.
- Every few seconds a light shine sweeps across your bars, cascading from Health to Ki to Stamina.
- Ki bars (yours, your party's and the [Ki Sense](#ki-sense-panels) panels) ripple with a flowing light that speeds up and brightens while you charge ki.
- Below **25% health** the Health bar beats like a heart (faster the lower it gets) and its frame flashes red.
- The whole HUD freezes while the game is paused (including the Escape menu in multiplayer).
- Numbers and labels use the DMZ font.

> Coming from 2.1.x: if you used the old *alternative HUD*, you start on the **Vanilla** style; otherwise on **Xenoverse**.

## HUD elements

### Main elements (per style)

| Element | Shown when |
| :-- | :-- |
| **Main HUD** (or the Compact / Vanilla blocks) | Always. |
| **Power Reserve** | Frost Demons: your stored ki reserve, in your ki color. |
| **Rage Meter** | Mutants (dark green) and the Saiyan False Super Saiyan charge (red). |
| **Party** | You're in a party: up to **3** allies (nearest first) with name, health and ki — live bars when they're nearby, their face and distance when they're far away. A downed ally is marked. |
| **Technique 1–4** | The four rows of the **technique hotbar** (see below). |

Side meters such as the Power Reserve and Rage Meter **slide out of the screen** while they're empty or don't apply to you, if they're placed against a screen edge; elements lined up behind them move up to fill the gap.

### Extras (shared by every style)

Switch the editor to the **Extras** view to place these:

| Element | What it shows |
| :-- | :-- |
| **Notifications** | One stack (top-right by default) for quest notices, party invites, update alerts, the **tracked quest**, the tutorial hint and the live [[tournament|Tournaments]] status — see below. |
| **Scouter** | The scouter readout while you wear a [[scouter|Items]] (not available in the Compact style). |
| **Baba Temporary Revive** | The time you have left in the world of the living when Fortuneteller Baba brought you back temporarily (shows *Paused* / *KO* when relevant). |
| **Boss Contribution** | During a [[World Boss|World-Bosses]] fight: the contribution ranking of the fighters. |

### Notifications

- **Pinned** entries stay while they apply: your **tracked quest** (title, the current objective with progress, a direction arrow and distance for location objectives, and the time left on timed quests), the **"Press [V] to begin your adventure!"** hint before you create a character, and the live tournament notice.
- **Temporary** entries (quest started/failed/objective done/completed, party invites, quest start errors, "update available") slide in for **5 seconds**; at most 5 are shown at once. Newer ones push older ones down.
- If you place the stack at the bottom of the screen, it grows upwards.

### Technique hotbar

Your 8 technique slots are shown as **four rows** (Technique 1–4), shared by **Bar 1** (`Alt` + 1–4) and **Bar 2** (`Ctrl` + 1–4):

- Holding a bar's modifier shows that bar's four slots, with the key and technique name.
- When you let go, the rows fade out — except slots on **cooldown**, which stay half-visible until they're ready, blink, and fade out a moment later.

### Ki Sense panels

While **Ki Sense** is in **Combat** mode (**F4**, see [[Abilities|Abilities]]), every living being you sense gets a small panel floating above its head, built like the Modern HUD:

- **Players** show Health, Ki (with the charging effect when they charge) and Stamina; any other creature shows only its Health bar.
- The Health number is always shown, even with **Hide HUD Numbers** on; the Ki and Stamina numbers follow your HUD number options.
- The panel shows the target's **Battle Power** above it, plus the damage and healing you see it take (summed up while **Ki Sense - Accumulative Damage** is on, as single popups otherwise; in % of max health with **Adv. Desc. (Percentage)** on).
- Panels shrink with distance (down to a readable minimum), fade in and out as targets enter or leave your sense range, and stay hidden in the HUD Editor.

### Party markers

With **Party Markers** on (Config → Interface), a pin with the ally's face over a tinted arrow floats over each party member's head, at any distance and through walls. Idle pins are small and slightly transparent; the pin closest to your crosshair grows and shows the ally's name and distance. Markers behind the camera are hidden. The server only shows allies in the **same dimension** within **2,000 blocks** (`partyMarkerRange` in [[General Server|general-server]]) who are alive and not hidden (an [[Anti-Ki Cloaking Device|Items]], a god form you can't sense, or 0% Power Release hides them). Markers turn red when the ally is down.

## Numbers on the HUD

| Option (Config → Interface) | Effect |
| :-- | :-- |
| **Always Visible HUD Values** | Off (default): the numbers on your bars appear when a value changes and fade out about 2.5 seconds later. On: they're always shown. |
| **Hide HUD Numbers** | Hides the numbers on your bars, side meters and party rows completely (bars only). |

## The HUD Editor

Opening the editor dims the screen and shows every HUD of the current view with sample values (empty meters and an empty party are filled in so you can place them).

| Action | How |
| :-- | :-- |
| **Move** | Drag an element. It soft-snaps (5 px) to screen edges, the screen centre and other elements, with guide lines. |
| **Resize** | Drag one of the 8 handles around the selected element. |
| **Nudge** | Arrow keys move the selected element by 1 (hold **Shift** for 5). |
| **Mirror** | Right-click an element: flips it horizontally. Available for the Main HUD of the Xenoverse/Modern styles, the Party panel, the Scouter and the technique rows. |
| **Show / Hide** | Hide an element you don't want, or show it again. |
| **Reset** | Resets the selected element — or, with nothing selected, every element of the current view — to its default placement. |
| **Undo / Redo** | Buttons at the top, or **Ctrl+Z** / **Ctrl+Y** (**Ctrl+Shift+Z** also redoes). The last 5 changes are kept. |
| **Style** | Cycles the HUD style. |
| **Extras** | Switches between the main elements and the extras (and back with **Main HUD**). |
| **Done / Esc** | Saves the layout. |
| **Cancel** | Restores the layout and style you had when you opened the editor. |

**Technique rows** move as a group: hold **Shift** while dragging to move all four rows, right-clicking one row mirrors all of them, resizing a row rescales the group, and Reset on a row resets all four.

Positions and sizes are stored relative to your screen height, so a layout covers the same share of the screen at any window size or GUI scale (the Vanilla and Compact blocks keep their pixel size because they sit next to the hotbar).

## Sharing a layout — `hud_layout.json`

Your style and every placement are saved in their own client-side file, **`config/dragonminez/hud_layout.json`**:

```json
{
  "configVersion": "...",
  "style": "xenoverse",
  "layout": {
    "xenoverse": { "main": { "anchorX": 0.0, "anchorY": 0.0, "offsetX": 3.0, "offsetY": 3.0, "scale": 1.2, "visible": true, "hotbar": false, "mirrored": false } },
    "extras": { "notifications": { "anchorX": 1.0, "anchorY": 0.0, "offsetX": -6.0, "offsetY": 6.0, "scale": 0.9, "visible": true, "hotbar": false, "mirrored": false } }
  }
}
```

- `style`: `xenoverse`, `modern`, `compact` or `vanilla`.
- `layout.<style>.<element>`: `main`, `compact_health`, `compact_ki`, `compact_stamina`, `minecraft_left`, `minecraft_right`, `party`, `reserve`, `rage`, `skill_1` … `skill_4`. `layout.extras.<element>`: `notifications`, `scouter`, `baba_timer`, `boss_contribution`.
- Each placement: `anchorX`/`anchorY` (0 = left/top, 0.5 = centre, 1 = right/bottom), `offsetX`/`offsetY`, `scale`, `visible`, `hotbar` (Vanilla blocks glued to the hotbar) and `mirrored`. Missing entries use the default placement.

To share your layout, send this one file. Drop a received file into your `config/dragonminez` folder and **open the HUD Editor** — it re-reads the file when it opens, no restart needed. The file is never sent by servers, so every player keeps their own layout.

---

Related: [[Menu|Menu]] · [[Controls|Controls]] · [[General User|General-User]] · [[Techniques|Techniques]] · [[Items|Items]]
