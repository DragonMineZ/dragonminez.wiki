# Gravity Device

The **Gravity Device** (gravity machine) is a block that raises gravity inside a sealed room, turning it into a personal training chamber. Combined with [[Weights|Weights]], it's the fastest way to grind stats, Training Points and mastery outside the [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]].

> This page covers **how to use** the machine. For the full gravity mechanics and config values, see the [[Gravity System|Gravity-System]] page.

## Crafting

Crafted at a normal crafting table:

| | | |
| :-: | :-: | :-: |
| Redstone Repeater | any **weight item** ([[Turtle Shell, Workout Weights or Weighted Cape|Weights]]) | Redstone Repeater |
| Block of Iron | **Radar's CPU (Earth)** | Block of Iron |
| Redstone Repeater | Anvil | Redstone Repeater |

## How it works

1. **Build a sealed room.** The device needs an enclosed room between **5 and 25 blocks on each side** by default (server owners can change these limits in [[Gravity System|Gravity-System]]). It scans the space and only works if the room is properly closed off.
2. **Place the Gravity Device** inside the room.
3. **Power it with Star Energy.** Like the [[Kikono Station|Armors]], the device runs on **Star Energy** — hook it up to a **Fuel Generator** (which burns furnace fuel) through **Energy Cables**. Its buffer holds up to **20,000 energy**.
4. **Set the target gravity** in the device's menu (type a value and press **Set**) — anywhere from **1× up to 1000×** — then press **Turn On**.
5. While it's on, powered and the room is valid, **everyone inside the room feels that gravity**, added on top of the dimension's own gravity.

The menu shows the stored energy and the device status:

| Status | Meaning |
| :-- | :-- |
| **Active: N× gravity** | Running normally. |
| **Invalid room (5-25 blocks each side)** | The room isn't sealed or is the wrong size — see below. |
| **Out of Star Energy** | Refuel the generator. |
| **Idle** | The device is turned off. |

**Energy cost:** it burns **1 energy per second for each × of gravity** (so 100× gravity = 100 energy/second). Higher gravity drains the buffer faster, so keep fuel flowing. If several devices overlap, the strongest one applies.

## Building the room

The device checks the room by **flood-filling outward** from itself in every direction, treating a spot as "inside the room" only if it's **completely empty** (no collision at all). This means:

- **Any solid block seals the room** — full blocks (stone, wood, glass, etc.) all work as walls, floor and ceiling.
- **Half-blocks don't seal it.** Slabs, stairs, fences, carpets, and anything else with a partial hitbox still count as "open" to the scan — even a single slab gap will make the room invalid (the gravity "leaks out" and the check fails because it can't stay inside the max size).
- **Doors and trapdoors always seal the room**, whether they're open or closed — you can use them as an entrance without breaking validity.
- The **empty space inside** must measure **between 5 and 25 blocks on every axis** by default. If it's smaller or bigger than that — or if there's any gap letting the scan escape past the max size — the menu shows **"Invalid room (5-25 blocks each side)"** and the device won't apply gravity.
- The device itself doesn't need to be centered or on the floor — just place it anywhere inside the sealed space.
- The room is re-checked every 5 seconds while the device is on, so breaking a wall switches the gravity off.

**Quick checklist:**
1. Build a fully enclosed box using only full blocks (or doors/trapdoors for the entrance) — no slabs, stairs, or other partial blocks anywhere in the walls, floor or ceiling.
2. Keep the inside dimensions within the 5–25 block range on all three axes.
3. Place the Gravity Device anywhere inside, power it, set a gravity, turn it on — the menu should show `Active`.

### Example:

<img width="1148" height="646" alt="Captura de pantalla 2026-07-09 150534" src="https://github.com/user-attachments/assets/3595b1a2-b8a2-438c-be62-f8341db2601a" />

## Using it with Weights

Gravity and [[Weights|Weights]] multiply each other — this is the key combo:

- Your **effective weight = worn weight × gravity**. So training weights that barely register at normal gravity are pushed into the **Ideal / Pushing Hard training zone** under a gravity machine, giving the big **×2–2.5 TP** multiplier.
- Gravity also adds a **flat bonus**: about **+2.5% TP and +0.25% mastery per point of net gravity**.

The trade-off: high gravity also **weakens and slows you** (movement, jumping and flight are penalized, and overloading yourself with too much weight cuts your stats). So find a gravity + weight combo that keeps your load in the **Ideal zone** for safe fast training, or push into the heavy zone for max gains while you accept being weaker.

### Gravity Room upgrades

Bulma can upgrade your device through two sidequests, **Gravity Room Mk.II** and **Gravity Room Mk.III**. Once completed, they cut the stat penalty from overloading on weights **while you're inside an active device's room** (Mk. III cuts more than Mk. II). The assist shrinks as you get stronger. See [[Gravity System|Gravity-System]] for the numbers.

**Recommended loop:** build a sealed room → power the device → equip weights → set a gravity you can handle → train (fight, spar, or grind) inside. See [[Training Points & Mastery|Training-Points-and-Mastery]] for everything that grants TP and mastery.

---

Related: [[Weights|Weights]] · [[Gravity System|Gravity-System]] · [[Training Points & Mastery|Training-Points-and-Mastery]] · [[Hyperbolic Time Chamber|Dimension-Hyperbolic-Time-Chamber]] · [[Armors|Armors]] · [[Items|Items]]
